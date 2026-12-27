# Build stage: the source code exists only here and is not copied to the final image
FROM node:22-alpine AS build

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# Final stage: the official nginx image, serving only the built files
FROM nginx:1.30-alpine

# Install the security updates released after the base image was built
RUN apk upgrade --no-cache && rm /etc/nginx/conf.d/default.conf

COPY nginx.conf /etc/nginx/nginx.conf
COPY --from=build /app/build /usr/share/nginx/html

# Run as the non-root nginx user; nginx.conf keeps all writable paths in /tmp
USER 101
EXPOSE 8080
