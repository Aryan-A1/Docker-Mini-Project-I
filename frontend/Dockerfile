# Frontend Dockerfile
FROM node:14-alpine

WORKDIR /app

# Copy package.json first
COPY package.json .

# Install dependencies
RUN npm install

# Copy rest of the frontend code
COPY . .

# Expose React's default port
EXPOSE 3000

# Start React app
CMD ["npm", "start"]
