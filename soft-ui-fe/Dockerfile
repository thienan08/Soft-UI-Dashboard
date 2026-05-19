FROM node:16-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm install --legacy-peer-deps
RUN npm install ajv@8 ajv-keywords@5 --legacy-peer-deps
COPY . .

ARG REACT_APP_BACKEND_SERVER=/api/
ENV REACT_APP_BACKEND_SERVER=$REACT_APP_BACKEND_SERVER

RUN npm run build

# Bước 2 — Production stage
FROM nginx:alpine

# Copy file build từ stage 1
COPY --from=builder /app/build /usr/share/nginx/html

# Copy nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]