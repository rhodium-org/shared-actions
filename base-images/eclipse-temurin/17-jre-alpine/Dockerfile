# Golden hardened base — eclipse-temurin:17-jre-alpine with OS packages patched.
# Final-stage base for the fleet's Java (JRE) runtimes. Alpine-based, so it
# carries the same OS-layer openssl/libcrypto3 CVEs. See
# base-images/node/22-alpine/Dockerfile for the full rationale. (Application
# JAR/library CVEs are the consumer's concern and are caught by the app's own
# os,library gate.) Rebuilt daily; published PUBLIC for anonymous PR pulls.
FROM mirror.gcr.io/library/eclipse-temurin:17-jre-alpine@sha256:2b4113ae80e31f103b284dd3bc3e008add670cf8555417b5b289fa1128f2f0a3

# Cache-buster — without it the patch layer below is restored from the registry
# buildcache and never actually re-runs. See base-images/node/22-alpine.
ARG PATCH_EPOCH
RUN echo "patch epoch ${PATCH_EPOCH}" && apk upgrade --no-cache
