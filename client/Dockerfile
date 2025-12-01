# Stage-1 & spacify a name 'builder'
FROM  node:18-alpine AS builder

# Create a directory  and go to directory 
WORKDIR /app

# Copy the package.json file to my current directory for install necessary dependence  
COPY package.json .

# Install the dependence
RUN npm ci

# Copy other file to my current directory
COPY . .

# Build optimise static file
RUN npm run build

# Stage-2-Server
FROM nginx:1.25.2-alpine-slim

# They explicitly delete default nginx HTML before copying.
RUN rm -rf /usr/share/nginx/html/*

# Copy static file to my nignx folder for serve static contain
COPY --from=builder /app/build /usr/share/nginx/html

# Open the port for react
EXPOSE 80

# Run nginx in foreground
CMD ["nginx", "-g", "daemon off;"]
