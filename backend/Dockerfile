FROM node:22-alpine AS build
RUN apk add --no-cache openssl
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
# Keep the Prisma CLI (a devDependency) at the locked version for `migrate deploy` at startup.
RUN npx prisma generate && npm run build \
  && PV=$(node -p "require('./node_modules/prisma/package.json').version") \
  && npm prune --omit=dev && npm install --no-save "prisma@$PV"

FROM node:22-alpine
RUN apk add --no-cache openssl
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build /app/package.json ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY --from=build /app/prisma ./prisma
CMD ["sh", "-c", "npx prisma migrate deploy && node dist/main"]
