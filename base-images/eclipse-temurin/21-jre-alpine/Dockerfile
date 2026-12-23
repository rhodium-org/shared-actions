# Golden hardened base — eclipse-temurin:21-jre-alpine with OS packages patched.
# Final-stage base for the fleet's Java (JRE) runtimes. See the 17-jre-alpine
# sibling and base-images/node/22-alpine/Dockerfile for the full rationale.
FROM mirror.gcr.io/library/eclipse-temurin:21-jre-alpine@sha256:5d7689f47d670aca766b9503a70bccc2d73b4eb9221ae8f714ae958313c4ce70

# Cache-buster — without it the patch layer below is restored from the registry
# buildcache and never actually re-runs. See base-images/node/22-alpine.
ARG PATCH_EPOCH
RUN echo "patch epoch ${PATCH_EPOCH}" && apk upgrade --no-cache
