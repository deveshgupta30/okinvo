# syntax=docker/dockerfile:1.7
ARG NODE_IMAGE=node:24.24.0-alpine

FROM ${NODE_IMAGE} AS base
ENV PNPM_HOME=/pnpm PATH=/pnpm:$PATH NEXT_TELEMETRY_DISABLED=1
# `apk upgrade` picks up Alpine security fixes newer than the pinned node image (zlib, for one).
RUN npm i -g pnpm@11.29.1 && apk upgrade --no-cache && apk add --no-cache tini
WORKDIR /app

FROM base AS deps
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
# An override in pnpm-workspace.yaml installs this local package (minimatch 11 behind the old API), see its index.cjs.
COPY vendor/minimatch-callable ./vendor/minimatch-callable
RUN --mount=type=cache,id=pnpm,target=/pnpm/store pnpm install --frozen-lockfile

FROM deps AS build
COPY . .
# prisma.config.ts reads DATABASE_URL via env(), which throws when unset; generate never connects,
# so the placeholder is scoped to this one command and never becomes an image ENV.
RUN DATABASE_URL=postgresql://build:build@localhost:5432/build pnpm prisma generate \
 && pnpm build                                     # next.config.ts: output: "standalone"

# ── Migration image: Prisma CLI + schema only ──
FROM deps AS migrate
COPY prisma ./prisma
COPY prisma.config.ts ./
# The schema engine is fetched by @prisma/engines' postinstall (allow-listed in package.json
# `pnpm.onlyBuiltDependencies`). Verify it is present now - the runtime network has no egress - 
# and let the unprivileged user own the directory so the CLI never tries to write as root.
# Only production dependencies stay (`prisma` is one: deploys need the CLI), so linters and test
# tooling never reach the image. The CLI then runs with node directly, so npm, npx, corepack,
# yarn and pnpm all leave with their bundled dependencies (scanners flag npm's, and pnpm ships
# its own tar, ip-address and brace-expansion for node-gyp).
RUN pnpm prune --prod \
 && DATABASE_URL=postgresql://build:build@localhost:5432/build pnpm prisma --version \
 && chown -R node:node /app/node_modules/.pnpm/@prisma+engines* \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack /opt/yarn-v* \
           /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack /usr/local/bin/yarn /usr/local/bin/yarnpkg \
           /usr/local/lib/node_modules/pnpm /usr/local/bin/pnpm /usr/local/bin/pnpx /pnpm
USER node
ENTRYPOINT ["tini", "--"]
CMD ["node", "node_modules/prisma/build/index.js", "migrate", "deploy"]

# ── Runtime image ──
FROM ${NODE_IMAGE} AS runner
ARG BUILD_SHA=""
ARG BUILD_DATE=""
ENV NODE_ENV=production PORT=3000 HOSTNAME=0.0.0.0 NEXT_TELEMETRY_DISABLED=1 \
    OKINVO_BUILD_SHA=$BUILD_SHA OKINVO_BUILD_DATE=$BUILD_DATE
# The runtime only runs `node server.js`: npm, npx, corepack and yarn leave with their bundled
# dependencies (Trivy flags npm's), which also keeps the image smaller.
RUN apk upgrade --no-cache && apk add --no-cache tini && addgroup -S -g 1001 app && adduser -S -u 1001 -G app app \
 && mkdir -p /data/storage && chown -R app:app /data \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack /opt/yarn-v* \
           /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack /usr/local/bin/yarn /usr/local/bin/yarnpkg
WORKDIR /app
COPY --from=build --chown=app:app /app/.next/standalone ./
COPY --from=build --chown=app:app /app/.next/static ./.next/static
COPY --from=build --chown=app:app /app/public ./public
COPY --from=build --chown=app:app /app/THIRD_PARTY_NOTICES.md ./
USER app
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=20s CMD wget -qO- http://127.0.0.1:3000/api/health/live || exit 1
ENTRYPOINT ["tini", "--"]
CMD ["node", "server.js"]
