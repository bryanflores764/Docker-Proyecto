FROM node:20-alpine

WORKDIR /app

# Instala solo dependencias de producción (omite nodemon).
COPY package*.json ./
RUN npm ci --omit=dev

# Copia el código fuente (node_modules y .env quedan fuera vía .dockerignore).
COPY . .

EXPOSE 8010

CMD ["node", "server.js"]
