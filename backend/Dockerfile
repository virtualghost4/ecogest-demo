# imagen base oficial (multiarch; compatible M1)
FROM node:22-alpine

WORKDIR /usr/src/app

# copiar package.json y package-lock para instalar deps primero (cache layer)
COPY package*.json ./

# instalar dependencias (dev incluidas; en dev preferimos tener dev deps)
RUN npm install

# copiar todo lo demás
COPY . .

# crear usuario no-root
RUN addgroup -S app && adduser -S app -G app
USER app

EXPOSE 4000

CMD ["npm", "run", "dev"]