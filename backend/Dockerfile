# Backend Dockerfile
FROM node:14-alpine

# Set working directory inside container
WORKDIR /app

# Copy package.json first (better for caching)
COPY package.json .

# Install dependencies
RUN npm install

# Copy rest of backend code
COPY . .

# Expose port for backend
EXPOSE 5000

# Start the backend server
CMD ["npm", "start"]
