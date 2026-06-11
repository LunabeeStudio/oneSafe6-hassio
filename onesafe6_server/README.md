# oneSafe 6 Server

Self-hosted [oneSafe 6](https://onesafe.app) sync server, packaged as a local Home
Assistant App. It runs **two** processes in one container:

- a **sync server** on published port **`8080`** that stores your already-encrypted
  item blobs and serves them back to your other oneSafe devices, and
- a **read-only admin dashboard** exposed through **Home Assistant Ingress** (a sidebar
  panel — no published port), for observing accounts and synced items.

The server is **zero-knowledge for item contents**: clients encrypt before they
`POST` and decrypt after they `GET`; the server only ever stores ciphertext.

> ⚠️ **Dev-only.** This is an explicitly non-production prototype from the oneSafe 6
> monorepo. It has no TLS on the sync port, no rate limiting, and no schema
> migrations. Run it on a trusted LAN, for development and self-hosting experiments
> only — never expose it to the internet. See the **Documentation** tab for the full
> security model.

## The two fat JARs are not baked in

This image is a thin JRE + s6 shell: it does **not** contain the server code. You build
two fat JARs on a machine with the full oneSafe 6 toolchain (JDK 21 + Android SDK) and
stage them by hand into this App's config folder:

- `server.jar` — the sync server
- `server-admin.jar` — the admin backoffice

Updating the server is then just "overwrite the `.jar` + Restart" — no image rebuild.

## Quick start

1. Build both fat JARs on your toolchain machine (see the **Documentation** tab).
2. Copy them into this App's config folder (reachable via the Samba / SSH add-on at
   `addon_configs/onesafe6_server/`) as `server.jar` and `server-admin.jar`.
3. In the **Configuration** tab, set `jwt_secret` and `admin_password`.
4. **Start** the App, then point your oneSafe client at `http://<ha-host>:8080` and
   open the **oneSafe Admin** sidebar panel.

Full install, configuration, update, and security details are on the **Documentation**
tab.
