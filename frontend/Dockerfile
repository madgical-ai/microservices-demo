# ---------- Build stage: compile the React app ----------
FROM node:22-alpine AS build

WORKDIR /app

# No lockfile is committed, so use `npm install` (npm ci requires package-lock.json)
COPY package.json ./
RUN npm install

# Copy source and build the production bundle.
# DISABLE_ESLINT_PLUGIN avoids the CRA 5 / eslint-config-react-app "jest/globals"
# environment error when the ESLint plugin set is resolved without a lockfile.
COPY public ./public
COPY src ./src
RUN DISABLE_ESLINT_PLUGIN=true npm run build

# ---------- Runtime stage: serve static files with nginx ----------
FROM nginx:alpine

# Custom nginx config: serves the React build and proxies /api/* to services
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy the compiled React app into the nginx web root
COPY --from=build /app/build /usr/share/nginx/html

# Run nginx as the non-root `nginx` user
RUN chown -R nginx:nginx /usr/share/nginx/html \
    && chown -R nginx:nginx /var/cache/nginx \
    && chown -R nginx:nginx /var/log/nginx \
    && touch /var/run/nginx.pid \
    && chown nginx:nginx /var/run/nginx.pid

USER nginx

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
