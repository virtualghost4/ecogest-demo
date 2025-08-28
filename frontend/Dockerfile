# Etapa 1: build
FROM node:22-alpine 
#AS build

WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install

COPY . .
#RUN npm run build

# Etapa 2: servir con Nginx
#FROM nginx:1.25

# Copiamos el build de Vite (queda en /dist)
#COPY --from=build /app/dist /usr/share/nginx/html

# Exponer el puerto de Nginx
EXPOSE 3000

#CMD ["nginx", "-g", "daemon off;"]
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--port", "3000"]