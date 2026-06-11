# oneSafe 6 Server — Documentation

A local Home Assistant App that runs the self-hosted [oneSafe 6](https://onesafe.app)
sync server **and** its read-only admin backoffice in a single container. It is built
from the oneSafe 6 monorepo and is **dev-only**: a prototype for development and
trusted-LAN self-hosting, not a production-hardened service. Read the
[Security model](#security-model) section before you decide where to run it.

## What runs inside

The App supervises two processes (each its own s6 longrun, each from a hand-staged fat
JAR mounted at `/config`):

| Process | Port | Exposure | Reads/writes |
| --- | --- | --- | --- |
| **Sync server** | `8080` (published) | Plaintext HTTP on the host network | Reads/writes `/data/onesafe.db` + encrypted blobs under `/data` |
| **Admin backoffice** | `8081` (in-container only) | **Home Assistant Ingress** — sidebar panel, no published port | Opens the *same* `/data/onesafe.db` **read-only** (`?mode=ro`) |

The sync server is what your oneSafe devices talk to. The admin backoffice is a
browser dashboard for the operator (account list, synced-item tree, KPIs) — it never
writes, and by default it never reads encrypted columns.

Both fat JARs are **mounted, not baked into the image** (the oneSafe 6 monorepo can't
build the JAR inside a clean JDK-only container — Gradle needs the full Android SDK just
to configure). The image is a thin JRE 21 + s6 shell; you supply the JARs.

## Install

### 1. Add the App

Drop this `onesafe6_server/` folder into your Home Assistant `/addons/` directory (the
local add-ons folder, reachable via the Samba / SSH add-on at `addons/`), then in Home
Assistant go to **Settings → Add-ons → Add-on Store → ⋮ → Check for updates**. The
**oneSafe 6 Server** App appears under **Local add-ons**.

> This App is `aarch64`-only — it targets ARM64 Home Assistant OS boxes (Pi-class).

### 2. Build the two fat JARs

On a machine with the full oneSafe 6 toolchain (JDK 21 + Android SDK), from the repo
root:

```sh
./gradlew :oneSafe6_server:buildFatJar
# -> oneSafe6_server/build/libs/*-all.jar

./gradlew :oneSafe6_server:server-admin:buildFatJar
# -> oneSafe6_server/server-admin/build/libs/*-all.jar  (already bundles the Wasm SPA)
```

> **Shortcut:** `./tools/server-build-hassio.sh` runs both builds and stages the jars
> already renamed to `server.jar` / `server-admin.jar` (steps 2–3 in one). Pass
> `--dest /path/to/mounted/addon_configs/onesafe6_server` to build straight onto the box and
> skip step 3 entirely; `--sync-only` / `--admin-only` rebuild just one; `--skip-build`
> re-stages without rebuilding.

### 3. Stage the JARs

Copy each `*-all.jar` into this App's config folder, **renamed** exactly as below. On
the Home Assistant host that folder is reachable via the Samba / SSH add-on at
`addon_configs/onesafe6_server/`:

| Build output | Stage as |
| --- | --- |
| `oneSafe6_server/build/libs/*-all.jar` | `addon_configs/onesafe6_server/server.jar` |
| `oneSafe6_server/server-admin/build/libs/*-all.jar` | `addon_configs/onesafe6_server/server-admin.jar` |

If a JAR is missing when the App starts, its s6 service logs one actionable line and
retries every ~30 s — it self-heals the moment you copy the file in, no manual restart
needed.

### 4. Configure and start

Set the options (next section), then **Start**. The sync server logs
`Starting oneSafe 6 sync server on :8080 ...` and the admin logs
`Starting oneSafe 6 admin backoffice on :8081 via Ingress ...` once it sees the DB
file.

## Configuration

Set these on the App's **Configuration** tab:

| Option | Maps to (env) | Required | Purpose |
| --- | --- | --- | --- |
| `jwt_secret` | `ONESAFE_JWT_SECRET` | **Yes** | HMAC secret the sync server uses to sign its JWTs. The App always runs the server in prod mode, which hard-aborts startup if this is empty. Use a strong random value, e.g. `openssl rand -hex 32`. |
| `admin_password` | `ONESAFE_ADMIN_PASSWORD` | **Yes** | HTTP Basic password for the admin dashboard (the username is always `admin`). Also mandatory in prod mode. |
| `allow_decrypt` | `ONESAFE_ADMIN_ALLOW_DECRYPT` | No (default **off**) | Opt-in "decrypt a safe" capability in the admin. **Leave off unless you understand the exposure** — see [Security model](#security-model). |

`jwt_secret` and `admin_password` render as masked password inputs.

### Network

The sync server's container port `8080` is published to the host at `8080` by default.
You can remap the **host** port in the App's **Network** panel without editing anything
— the server always listens on `8080` inside the container. Point your oneSafe client
at `http://<ha-host>:<host-port>`.

There is deliberately **no published admin port**: the admin backoffice is reachable
**only** through the Home Assistant Ingress sidebar panel ("oneSafe Admin").

### State and backups

All persisted state lives flat under `/data` (the App's Supervisor-managed persistent
volume):

- `/data/onesafe.db` — the SQLite database
- encrypted blobs alongside it under `/data`

`/data` survives Restart and container recreation, and is **captured in a Home Assistant
backup of this App**. Back the App up before any change that could alter the schema (see
below).

## Updating

Because the JARs are mounted and not baked into the image, updating the server is:

1. Rebuild the relevant fat JAR on your toolchain machine.
2. Overwrite `server.jar` (and/or `server-admin.jar`) in
   `addon_configs/onesafe6_server/`.
3. **Restart** the App.

No image rebuild. The trade-off is that the **image is not self-contained**: the
operator must keep both JARs present in the config folder, or the corresponding service
will not start.

## Security model

This App is an explicitly **dev-only** prototype. The points below define exactly what
it does and does not protect.

### Ingress is the point (admin)

The admin backoffice is served **only** behind Home Assistant Ingress. Home Assistant
terminates **TLS** and gates the panel behind **its own authentication** before the
admin's own HTTP Basic prompt even appears. This is the single largest security
improvement over the monorepo's raw `docker-compose` deploy — which publishes the admin
Basic auth over plaintext and leaves adding a TLS reverse proxy to the operator. Here,
**HA Ingress *is* that reverse proxy**, with no code change.

### The sync port is plaintext (`:8080`)

The sync server itself has **no TLS** — `:8080` is plaintext HTTP. Treat it as
LAN-only, or put your own TLS-terminating reverse proxy in front of it. Do **not**
expose `:8080` to the internet.

### Decrypt needs a secure context

When `allow_decrypt` is **on**, the admin exposes an endpoint that serves a user's vault
*ciphertext* so the browser can decrypt a synced safe **client-side** with the master
password — the server never derives a key or sees plaintext. The browser decrypt path
relies on `crypto.subtle` (WebCrypto), which is **`undefined` on a non-secure origin**.
Behind Ingress on a Home Assistant reached over **plain `http`**, decrypt will **not
work** (the panel origin is not a secure context). It works only when Home Assistant is
served over **https** (or, for direct dev access, over `http://localhost` /
`http://127.0.0.1`).

Because `allow_decrypt` is **off by default**, this is moot unless you turn it on. And
when it is on, the endpoint hands the full encrypted vault to any holder of the admin
Basic password, enabling **offline master-password brute-force** — the server cannot
throttle guesses it never sees. Enable it only in a trusted, short-lived dev/demo
context, never on anything internet-reachable.

### No schema migrations

The sync server creates its tables idempotently (`CREATE TABLE IF NOT EXISTS`) but has
**no real migrations**. A future schema change will **not** migrate an existing
`/data/onesafe.db` — a column add/rename can leave the DB inconsistent with the new
code. **Back up the App (or start fresh) before installing a server build that changes
the schema.**

### Other caveats

The sync server has no rate limiting on auth routes, a 1-hour JWT TTL with no
refresh/revocation, and (with sharing enabled) leaks usernames / the social graph / the
item-tree structure to the server. These are inherited from the underlying server
prototype. The authoritative, severity-tagged list lives in
[`oneSafe6_server/PROD_TODO.md`](../../PROD_TODO.md) (see the **Home Assistant App** and
**Server-wide blockers** sections).

## Troubleshooting

- **A service keeps restarting with a "Missing /config/…jar" log line.** The fat JAR
  isn't staged (or is named wrong). Copy it to
  `addon_configs/onesafe6_server/server.jar` / `server-admin.jar` and it will pick up
  within ~30 s.
- **A service keeps restarting with an "Empty jwt_secret / admin_password" log line.**
  Set the option on the **Configuration** tab and Save.
- **The admin panel logs `Waiting for the sync server to create /data/onesafe.db …`.**
  Normal on a fresh boot — the admin waits for the sync server to create the DB, which
  happens within a second or two of first start.
- **The admin panel is blank.** Confirm the bundled Wasm SPA loads under the Ingress
  path; if it does not, this is the one unverified bit of the Ingress integration — see
  `PROD_TODO.md` → Home Assistant App.
- **Decrypt does nothing / errors about a secure context.** Your Home Assistant is on
  plain `http`; see [Decrypt needs a secure context](#decrypt-needs-a-secure-context).
