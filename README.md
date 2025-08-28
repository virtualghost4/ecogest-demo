## ⚙️ Requisitos

- Docker
- Docker Compose
- Node.js (opcional, solo si quieres correr sin Docker)

---

## 🚀 Levantar el proyecto

1. Copia el archivo de ejemplo `.env.example` a `.env` y configura tus variables:

cp .env.example .env

    Levanta los contenedores:

docker-compose up -d

    Backend corriendo en: http://localhost:4000

    Frontend corriendo en: http://localhost:3000

--- 

## 📝 Variables de entorno

# MySQL
MYSQL_ROOT_PASSWORD=tu_root_password
MYSQL_DATABASE=nombre_de_tu_db
MYSQL_USER=usuario_db
MYSQL_PASSWORD=password_db

# Backend
NODE_ENV=development
DB_HOST=mysql
DB_PORT=3306
DB_USER=usuario_db
DB_PASSWORD=password_db
DB_NAME=nombre_de_tu_db

    ⚠️ No subas tu archivo .env real al repositorio. Usa .env.example.

## 🛠️ Comandos útiles

    Detener contenedores:

docker-compose down

    Ver logs:

docker-compose logs -f

    Reconstruir contenedores:

docker-compose up --build -d
