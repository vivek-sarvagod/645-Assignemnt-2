# SWE645 HW2 – Dockerfile
# Vivek Sarvagod | Course: SWE-645-001 | Homework Assignment#2
# Purpose: Containerizes the HW1 Part 2 web application using Nginx as the web server.

FROM nginx:1.25-alpine

# Install curl for healthchecks (optional)
RUN apk add --no-cache curl

# Remove default Nginx static files
RUN rm -rf /usr/share/nginx/html/*

# Copy application source files to Nginx web root
COPY src/ /usr/share/nginx/html/

# Expose port 80 for HTTP traffic
EXPOSE 80

# Nginx starts automatically via the base image default CMD