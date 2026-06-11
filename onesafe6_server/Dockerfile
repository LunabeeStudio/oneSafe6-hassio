# Home Assistant App image for the oneSafe 6 sync server.
#
# This image is built ON THE DEVICE by the Home Assistant Supervisor straight
# from this Dockerfile (a local App — there is no registry, no `docker push`).
# BUILD_FROM is injected by the Supervisor from build.yaml's per-arch entry.
#
# It is a THIN SHELL on purpose: it adds a JRE and lays down the s6 service
# tree, and nothing else. In particular it does NOT build and does NOT bake in
# the server fat JAR. Two reasons:
#
#   1. The JAR can't be built here. The oneSafe6 monorepo's settings.gradle.kts
#      pulls in Android modules that need the full Android SDK just to CONFIGURE
#      Gradle, so a clean JDK-only on-device build can't produce it (same reason
#      the repo's main oneSafe6_server/Dockerfile copies a prebuilt JAR in too).
#   2. Keeping the JAR out of the image makes updates trivial: the operator
#      overwrites /config/server.jar and hits Restart — no image rebuild. The
#      JAR is mounted at runtime via the `addon_config:rw` map (see config.yaml)
#      and exec'd by the s6 run script (rootfs/etc/s6-overlay/.../onesafe-server/run).
#
# The base image (build.yaml) is a Home Assistant aarch64 base: it already ships
# s6-overlay v3 + bashio and runs s6 as the container entrypoint, which is why
# config.yaml sets `init: false`.
ARG BUILD_FROM
FROM ${BUILD_FROM}

# Headless JRE 21 — the runtime the fat JAR needs (main-class
# io.ktor.server.netty.EngineMain). The HA base is Alpine, so this comes from
# Alpine's package repo; --no-cache keeps the on-device image small.
RUN apk add --no-cache openjdk21-jre-headless

# Lay down the s6 service tree (and only that): the `onesafe-server` longrun,
# its `type`/`run` files, and the `user` bundle enable file. No JAR is copied.
COPY rootfs /
