# Golden hardened base — nginx:alpine with OS packages patched.
# Final-stage base for the fleet's SPA frontends (node builds the bundle, nginx
# serves it — Trivy scans the nginx final stage, so THIS is where the Alpine
# openssl/libcrypto3 CVE must be fixed). See base-images/node/22-alpine/Dockerfile
# for the full rationale. Rebuilt daily; published PUBLIC for anonymous PR pulls.
FROM mirror.gcr.io/library/nginx:alpine@sha256:25a0ee122bb000ec1286aa01f6dd34c8e01fb1a2c730e723398c513093cdc2c8

# Cache-buster — without it the patch layer below is restored from the registry
# buildcache and never actually re-runs. See base-images/node/22-alpine.
ARG PATCH_EPOCH
RUN echo "patch epoch ${PATCH_EPOCH}" && apk upgrade --no-cache
