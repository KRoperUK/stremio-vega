# Build the web app, then run the Node streaming server (which also serves the
# built app as static files). ffmpeg + ffprobe are installed in the runtime.

# Digest-pinned: the tag is kept in the comment so Dependabot can still see
# and bump it, but the build resolves the exact image by digest so a retag
# upstream cannot change what we build.
# ---- build the web app ------------------------------------------------------
FROM node:22-bookworm-slim@sha256:bb1bfa8eeb0ecbb463fc52f1b689d147b73f53cc57ab6cf0d22eb27504e27070 AS appbuild
WORKDIR /app
COPY app/package.json app/package-lock.json ./
RUN npm ci
COPY app/ ./
RUN npm run build

# ---- runtime: server + ffmpeg ----------------------------------------------
FROM node:22-bookworm-slim@sha256:bb1bfa8eeb0ecbb463fc52f1b689d147b73f53cc57ab6cf0d22eb27504e27070
RUN apt-get update \
 && apt-get install -y --no-install-recommends ffmpeg ca-certificates \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /srv
COPY server/package.json server/package-lock.json ./
RUN npm ci --omit=dev
COPY server/ ./
# Static app build served by the Node server from ./public.
COPY --from=appbuild /app/dist ./public
# Run as non-root: the server only listens on $PORT and keeps no local state
# (probe cache and injected token live in memory), so it needs no privileges.
RUN chown -R node:node /srv
USER node

ENV PORT=8080
EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --retries=3 --start-period=15s \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.PORT||8080)+'/api/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

CMD ["node", "src/index.js"]
