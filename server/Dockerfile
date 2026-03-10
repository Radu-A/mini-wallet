FROM node:20-alpine
WORKDIR /app
# Copiamos solo los archivos de dependencias primero (Aprovecha la caché de Docker)
COPY package*.json ./
RUN npm install
# Copiamos el resto del código
COPY . .
# Compilamos TypeScript a JavaScript
RUN npm run build
EXPOSE 5000
# En producción/pruebas, ejecutamos el código compilado, no el entorno dev
CMD ["npm", "run", "start"]