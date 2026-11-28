# Stage 1: Build Quasar application
FROM node:22-alpine AS build

WORKDIR /app

# Copy project files first
COPY . .

# Install dependencies
RUN npm ci

# Build production application
RUN npm run build

# Stage 2: Serve application with Nginx
FROM nginx:alpine

COPY --from=build /app/dist/spa /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
