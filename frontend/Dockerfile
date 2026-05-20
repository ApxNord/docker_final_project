# =============================================================================
# Frontend Dockerfile - React + TypeScript с Nginx и SSL
# Multi-stage build для минимального размера финального образа
# =============================================================================

# -------------------------------------------------------------------------
# Stage 1: Dependencies - установка зависимостей npm
# -------------------------------------------------------------------------
FROM node:18-alpine AS deps
WORKDIR /app

COPY package*.json ./
RUN npm ci && npm cache clean --force

# -------------------------------------------------------------------------
# Stage 2: Builder - компиляция React приложения
# -------------------------------------------------------------------------
FROM node:18-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

RUN npm run build

# -------------------------------------------------------------------------
# Stage 3: Runner - Nginx для раздачи статики с SSL поддержкой
# -------------------------------------------------------------------------
FROM nginx:alpine AS runner

RUN apk add --no-cache curl

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/build /usr/share/nginx/html

RUN chown -R nginx:nginx /usr/share/nginx/html && \
    chmod -R 755 /usr/share/nginx/html

ENV API_URL=http://backend:3001

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:80/health || exit 1

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
