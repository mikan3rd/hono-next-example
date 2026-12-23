# ref: https://bun.sh/guides/ecosystem/docker

# use the official Bun image
# see all versions at https://hub.docker.com/r/oven/bun/tags
FROM oven/bun:1.4.5 AS base
WORKDIR /app

# install with --production (exclude devDependencies)
FROM base AS install
COPY package.json bun.lock /app/
COPY packages/backend_app/package.json /app/packages/backend_app/
COPY packages/frontend_app/package.json /app/packages/frontend_app/
COPY packages/e2e/package.json /app/packages/e2e/
RUN bun install --frozen-lockfile --production --filter backend_app

# copy production dependencies and source code into final image
FROM oven/bun:1.4.2-distroless AS release
WORKDIR /app
ENV NODE_ENV="production"
ENV BACKEND_APP_PORT="4300"
COPY --from=install /app/node_modules node_modules
COPY package.json tsconfig.json /app/
COPY packages/backend_app /app/packages/backend_app

# run the app
WORKDIR /app/packages/backend_app
USER nonroot
EXPOSE ${BACKEND_APP_PORT}/tcp
CMD [ "run", "src/server.ts" ]


FROM base AS dev
COPY package.json bun.lock /app/
COPY packages/backend_app/package.json /app/packages/backend_app/
COPY packages/frontend_app/package.json /app/packages/frontend_app/
COPY packages/e2e/package.json /app/packages/e2e/
RUN bun install --frozen-lockfile
WORKDIR /app/packages/backend_app
