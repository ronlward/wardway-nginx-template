FROM nginx:alpine

# Install bash, curl, and openssl for troubleshooting + flexibility
RUN apk add --no-cache bash curl openssl

# Copy any custom configuration (users will mount their own conf.d, but this ensures defaults)
COPY conf.d /etc/nginx/conf.d
COPY html /usr/share/nginx/html

# Expose ports
EXPOSE 80 443

CMD ["nginx", "-g", "daemon off;"]
