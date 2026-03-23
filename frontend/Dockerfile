# -----------------------------
# Stage 1: Build Angular
# -----------------------------
FROM node:20 AS builder

WORKDIR /app
COPY . .
RUN npm install && npm run build

# -----------------------------
# Stage 2: Nginx with Config
# -----------------------------
FROM nginx:alpine

# Copy Angular build
COPY --from=builder /app/dist/frontend/browser /usr/share/nginx/html

# Copy custom nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]