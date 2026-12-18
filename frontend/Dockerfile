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

# Generate a self-contained nginx config that listens on 3000, serves static
# files, and proxies /api/auth/ and /api/data/ to the auth-service and
# data-service containers using runtime DNS resolution so nginx starts
# cleanly even before the upstream services resolve.
RUN printf '%s\n' \
  'resolver 169.254.169.253 127.0.0.11 valid=10s ipv6=off;' \
  'server {' \
  '    listen 3000;' \
  '    server_name localhost;' \
  '' \
  '    location /api/auth/ {' \
  '        set $auth_upstream http://auth-service:4000;' \
  '        rewrite ^/api/auth/(.*)$ /$1 break;' \
  '        proxy_pass $auth_upstream;' \
  '        proxy_set_header Host $host;' \
  '        proxy_set_header X-Real-IP $remote_addr;' \
  '        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;' \
  '        proxy_set_header X-Forwarded-Proto $scheme;' \
  '    }' \
  '' \
  '    location /api/data/ {' \
  '        set $data_upstream http://data-service:8000;' \
  '        rewrite ^/api/data/(.*)$ /$1 break;' \
  '        proxy_pass $data_upstream;' \
  '        proxy_set_header Host $host;' \
  '        proxy_set_header X-Real-IP $remote_addr;' \
  '        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;' \
  '        proxy_set_header X-Forwarded-Proto $scheme;' \
  '    }' \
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
