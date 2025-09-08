FROM node:24

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

# Expose frontend dev server port
EXPOSE 5173


CMD ["npm", "run", "dev"]


