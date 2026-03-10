FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 5173
# El --host es CRUCIAL en Docker para que Vite exponga la red fuera del contenedor
CMD ["npm", "run", "dev", "--", "--host"]