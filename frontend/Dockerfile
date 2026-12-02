##############
# BUILD STAGE
##############
FROM node:22-alpine AS builder

LABEL maintainer="AI DevOps Agent"
LABEL description="React frontend application"
LABEL version="0.1.0"
LABEL name="frontend"

WORKDIR /app

# Copy package manifest first for layer caching.
# NOTE: this repo does not commit a package-lock.json, so we cannot copy one.
COPY package.json ./

# Install dependencies. `npm install` (not `npm ci`) because there is no lockfile.
# Pin npm to v8: react-scripts 5.0.1's dependency tree (webpack 5 / eslint-config-react-app)
# does not resolve cleanly with npm 10's stricter peer handling on a fresh, lockfile-less
# install -- npm 8 (the resolver contemporaneous with react-scripts 5) installs it correctly.
#
# `typescript@4.9` is installed explicitly (not persisted) because this repo's package.json
# declares no `typescript`, yet `eslint-plugin-jest@25` / `@typescript-eslint/utils@5`
# (pulled in via react-scripts 5's eslint-config-react-app) need the `typescript` peer at
# load time. Without it they crash ("Cannot read properties of undefined (reading 'Any')"),
# eslint drops the `jest` plugin, and the build fails with:
#   [eslint] Environment key "jest/globals" is unknown
# TS 4.9 is the latest major compatible with react-scripts 5 / babel-preset-react-app.
RUN npm install -g npm@8 && npm install && npm install --no-save typescript@4.9.5

# Copy source code
COPY . .

# Build the application
RUN npm run build

##############
# RUNTIME STAGE
##############
FROM nginx:alpine

LABEL maintainer="AI DevOps Agent"
LABEL description="React frontend application"
LABEL version="0.1.0"
LABEL name="frontend"

# Copy nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy built assets from builder stage
COPY --from=builder /app/build /usr/share/nginx/html

# Make nginx listen on 3000 (matches docker-compose "3000:3000" and the README, and lets a
# non-root process bind the port), then prepare the runtime for a non-root user: nginx needs
# write access to its config, logs, cache, and pid file.
RUN sed -i 's/listen 80;/listen 3000;/' /etc/nginx/conf.d/default.conf && \
    adduser -D -H appuser && \
    chown -R appuser:appuser /usr/share/nginx/html /etc/nginx /var/cache/nginx /var/log/nginx && \
    touch /var/run/nginx.pid && \
    chown -R appuser:appuser /var/run/nginx.pid

USER appuser

EXPOSE 3000

# nginx serves the SPA on /; there is no /health endpoint in nginx.conf
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
  CMD wget -q -O /dev/null http://localhost:3000/ || exit 1

CMD ["nginx", "-g", "daemon off;"]