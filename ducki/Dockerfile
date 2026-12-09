# Home Assistant builds this add-on on the device itself: the DucKI source is cloned from the
# public repository at DUCKI_REF (set below) and built here - no prebuilt image, no registry,
# no CI. The steps mirror the main repository's Dockerfile; keep both in step.
#
# Building needs roughly 3-4 GB of RAM and takes 10-40 minutes depending on the device.
#
# The base image is fixed here on purpose: current Supervisor versions ignore build.yaml and pass
# BUILD_FROM=ghcr.io/home-assistant/base (Alpine, no apt-get). node:22-bookworm-slim is
# multi-arch, so Docker picks the right one for amd64/aarch64 by itself.
#
# DUCKI_REF: the tag of github.com/davidduckwitz/ducKI-Agent to build - keep it equal to
# config.yaml's version.

# ---------------------------------------------------------------------------------------------
FROM node:22-bookworm-slim AS build
ARG DUCKI_REPO=https://github.com/davidduckwitz/ducKI-Agent.git
ARG DUCKI_REF=v1.0.37
ENV CI=true COREPACK_ENABLE_DOWNLOAD_PROMPT=0 \
    PUPPETEER_SKIP_DOWNLOAD=true YOUTUBE_DL_SKIP_DOWNLOAD=true
# python-is-python3: yt-dlp-exec's preinstall checks for a `python` command.
RUN apt-get update \
 && apt-get install -y --no-install-recommends git ca-certificates python3 python-is-python3 make g++ \
 && rm -rf /var/lib/apt/lists/* \
 && corepack enable
RUN git clone --depth 1 --branch "${DUCKI_REF}" "${DUCKI_REPO}" /src
WORKDIR /src

RUN pnpm install --frozen-lockfile --filter "@ducki/server..." --filter "@ducki/web..."
RUN pnpm --filter "@ducki/server..." run build
# Relative asset URLs: the server adds a <base> per request for the Ingress path prefix.
RUN pnpm --filter @ducki/web exec tsc -b && pnpm --filter @ducki/web exec vite build --base=./
# Runtime dependencies only, for the server and the workspace packages it imports.
RUN pnpm install --frozen-lockfile --prod --filter "@ducki/server..." --config.confirmModulesPurge=false
RUN set -e; mkdir -p /out/apps/web /out/apps/server /out/docker; \
    cp -a node_modules package.json pnpm-workspace.yaml /out/; \
    cp -a apps/web/dist /out/apps/web/dist; \
    cp -a docker/start.mjs /out/docker/; \
    cd apps/server; cp -a package.json dist node_modules prompts skills /out/apps/server/; \
    if [ -d plugins ]; then cp -a plugins /out/apps/server/plugins-builtin; fi; \
    cd /src/packages; for pkg in */; do \
      mkdir -p "/out/packages/$pkg"; \
      cp -a "$pkg/package.json" "/out/packages/$pkg"; \
      for sub in dist node_modules; do [ -e "$pkg/$sub" ] && cp -a "$pkg/$sub" "/out/packages/$pkg"; done; \
    done; \
    echo "${DUCKI_REF#v}" > /out/BUILD_ID

# ---------------------------------------------------------------------------------------------
FROM node:22-bookworm-slim
ARG WITH_CHROMIUM=true
# ffmpeg: video/audio tools. git/python3/curl: what the agent's shell and coding tools expect.
# chromium: the `browser` tool.
RUN apt-get update \
 && apt-get install -y --no-install-recommends tini ca-certificates curl git python3 ffmpeg fonts-dejavu-core \
 && if [ "$WITH_CHROMIUM" = "true" ]; then apt-get install -y --no-install-recommends chromium fonts-noto-color-emoji; fi \
 && rm -rf /var/lib/apt/lists/*

COPY --from=build /out /opt/ducki

ENV NODE_ENV=production \
    HOST=0.0.0.0 \
    PORT=3001 \
    DUCKI_DATA_DIR=/data \
    DUCKI_CONTAINER=1
ENTRYPOINT ["/usr/bin/tini", "--", "node", "/opt/ducki/docker/start.mjs"]
