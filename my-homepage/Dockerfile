# Build stage: the source code exists only here and is not copied to the final image
FROM node:22-alpine AS build

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# Final stage: nginx running as a non-root user, serving only the built files
FROM nginxinc/nginx-unprivileged:1.30-alpine

# Install the security updates released after the base image was built,
# then drop back to the non-root nginx user
USER root
RUN apk upgrade --no-cache
USER 101

COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 8080
