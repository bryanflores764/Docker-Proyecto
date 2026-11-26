# Sistema de Gestión NoSQL

Aplicación CRUD de administración de productos con **Node.js + Express**, conectada a **MongoDB Atlas** y ejecutada con **Docker**.

## Autor

**Bryan Ronaldo Flores Aviles**

## Descripción

Este proyecto permite registrar, consultar, actualizar y eliminar productos (documentos) almacenados en una base de datos MongoDB Atlas. Incluye una interfaz web sencilla construida con Bootstrap y una API REST con Express.

## Tecnologías

- Node.js
- Express
- MongoDB Atlas (driver `mongodb`)
- Docker
- Bootstrap 5 (frontend)

## Requisitos

- Node.js 20 o superior
- Docker y Docker Compose (opcional, para ejecución con contenedores)
- Una cuenta de MongoDB Atlas con un cluster configurado

## Configuración

Las variables de entorno se definen en el archivo `.env`:

```
MONGODB_USERNAME="tu_usuario"
MONGODB_PASSWORD="tu_contraseña"
MONGODB_URI="mongodb+srv://..."
DB_NAME=Inventario
PORT=8010
```

> El archivo `.env` contiene credenciales sensibles y **no** debe subirse al control de versiones (ya está excluido en `.dockerignore` y `.gitignore`).

## Ejecución

### Con Docker

```bash
docker compose up --build
```

La aplicación quedará disponible en `http://localhost:8010`.

Para detener los contenedores:

```bash
docker compose down
```

### Sin Docker

```bash
npm install
npm start
```

O en modo desarrollo con recarga automática:

```bash
npm run dev
```

## Endpoints de la API

| Método | Ruta                  | Descripción                |
|--------|-----------------------|----------------------------|
| GET    | `/api/productos`      | Listar todos los productos |
| POST   | `/api/productos`      | Registrar un producto      |
| PUT    | `/api/productos/:id`  | Actualizar un producto     |
| DELETE | `/api/productos/:id`  | Eliminar un producto       |

## Estructura del proyecto

```
app/
├── Dockerfile
├── docker-compose.yml
├── .env
├── .dockerignore
├── package.json
├── server.js
├── public/
│   └── index.html
└── README.md
```
