FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
# Refuse to build on an unpatched Node 22: CVE-2026-111497 (Brotli, fixed 22.23.4) and the
# 2026-11-11 security release (HTTP/2 + TLS, fixed 22.23.5)
RUN node -e 'const [a,b,c]=process.versions.node.split(".").map(Number);process.exit(a>22||(a===22&&(b>23||(b===23&&c>=5)))?0:1)' \
    || (echo "Node $(node -v) is vulnerable (2026-11-11 security release), need >= 22.23.5" && exit 1)
COPY --from=builder /app/public ./public
COPY --from=builder --chown=node:node /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

USER node

EXPOSE 3000
CMD ["npm", "start"]
