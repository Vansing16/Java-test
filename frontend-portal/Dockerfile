From node:22-alpine AS builder
WORKDIR /app

COPY package*.json ./  
RUN npm ci

COPY . .
RUN npm test

FROM node:22-alpine
WORKDIR /app

ENV NODE_ENV=production

RUN apk add --no-cache curl

COPY package.json package-lock.json ./
RUN npm install --omit=dev

COPY --from=builder /app/server.js /app/config.js ./
COPY --from=builder /app/public ./public
RUN chown -R node:node /app

USER node
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 CMD curl -f http://localhost:3000/health || exit 1
CMD ["node", "server.js"]