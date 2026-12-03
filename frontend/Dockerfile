FROM node:22-alpine AS builder

LABEL maintainer="AI DevOps Agent"
LABEL description="React frontend application"
LABEL version="0.1.0"
LABEL name="frontend"

WORKDIR /app

COPY package.json ./

RUN npm install && npm install --no-save typescript@4.9.5

COPY . .

RUN npm run build

FROM nginx:alpine

LABEL maintainer="AI DevOps Agent"
LABEL description="React frontend application"
LABEL version="0.1.0"
LABEL name="frontend"

COPY --from=builder /app/build /usr/share/nginx/html

# Generate a self-contained nginx config that listens on 3000 and only serves
# static files. The repo's nginx.conf proxies to auth-service/data-service,
# which do not resolve inside this standalone frontend container and would
# crash nginx at startup (host not found in upstream).
RUN printf '%s\n' \
  'server {' \
  '    listen 3000;' \
  '    server_name localhost;' \
  '' \
  '    location / {' \
  '        root /usr/share/nginx/html;' \
  '        index index.html index.htm;' \
  '        try_files $uri $uri/ /index.html;' \
  '    }' \
  '}' > /etc/nginx/conf.d/default.conf && \
  adduser -D -H appuser && \
  chown -R appuser:appuser /usr/share/nginx/html /etc/nginx /var/cache/nginx /var/log/nginx && \
  touch /var/run/nginx.pid && \
  chown -R appuser:appuser /var/run/nginx.pid

USER appuser

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
  CMD wget -q -O /dev/null http://localhost:3000/ || exit 1

CMD ["nginx", "-g", "daemon off;"]