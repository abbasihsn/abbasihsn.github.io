# Build stage: the source code exists only here and is not copied to the final image
FROM node:22-alpine AS build

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# Final stage: nginx running as a non-root user, serving only the built files
FROM nginxinc/nginx-unprivileged:1.30-alpine

COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 8080
