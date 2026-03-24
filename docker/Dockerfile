# Stage 1: Build Tailwind CSS
FROM node:22-alpine AS builder

WORKDIR /app

# Copy package files and install dependencies
COPY v2/package*.json ./
RUN npm ci

# Copy source files
COPY v2/ ./

# Build Tailwind CSS for production
RUN npm run build:prod

# Stage 2: Serve with nginx
FROM nginx:alpine

# Copy nginx configuration
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf

# Copy built files from builder stage
COPY --from=builder /app/index.html /usr/share/nginx/html/
COPY --from=builder /app/dist/ /usr/share/nginx/html/dist/
COPY --from=builder /app/images/ /usr/share/nginx/html/images/

# Expose port 80
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]