#build stage#
FROM node:16-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

#run stage#
FROM node:16-alpine
WORKDIR /app
# Chỉ copy những thứ cần thiết để chạy
COPY package*.json ./
RUN npm install --only=production

COPY --from=builder /app/build ./build
COPY --from=builder /app/ormconfig.json ./ormconfig.json

EXPOSE 5000

CMD ["node", "build/index.js"]
