# Use an official lightweight Nginx image
FROM nginx:alpine

# Copy your website files into Nginx’s default public folder
COPY . /usr/share/nginx/html

# Expose port 80 (HTTP)
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
