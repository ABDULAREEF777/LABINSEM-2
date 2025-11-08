# --- STAGE 1: Build the Static Assets (using Node) ---
FROM node:20-alpine AS build

# Set the working directory
WORKDIR /app

# Copy package files to install dependencies
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy all source files
COPY . .

# Build the application. Vite usually creates a 'dist' directory.
RUN npm run build 

# --- STAGE 2: Serve the Application (using NGINX) ---
FROM nginx:alpine

# Expose the standard HTTP port
EXPOSE 80

# Copy the custom NGINX configuration (you already have nginx.conf in your directory)
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy the static assets from the build stage into the NGINX web root
# Ensure 'dist' is the correct build output directory for your Vite app
COPY --from=build /app/dist /usr/share/nginx/html

# The default NGINX command will run, serving the files
CMD ["nginx", "-g", "daemon off;"]