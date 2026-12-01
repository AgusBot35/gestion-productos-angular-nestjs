# Gestión de productos · Full Stack

Aplicación web full stack para gestionar un catálogo de productos y categorías, con registro e inicio de sesión de usuarios, verificación por email y panel de administración. Incluye además un servidor **MCP** que expone la API como herramientas para asistentes de IA.

> Trabajo Práctico Final de Desarrollo · jun–jul 2026

![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

## Funcionalidades

**Cuentas y seguridad**
- Registro e inicio de sesión con **JWT**; contraseñas hasheadas con **bcrypt**.
- Verificación de email mediante un token enviado por correo, con reenvío.
- Recuperación y restablecimiento de contraseña por email.
- Cambio de email y de contraseña, y eliminación de la cuenta propia.
- Roles **ADMIN** y **USER**: el primer usuario registrado queda como administrador.

**Catálogo**
- CRUD de productos (nombre, precio, stock y categoría) con búsqueda por nombre, ordenamiento (id, precio, nombre, stock) y paginación.
- Actualización de stock.
- CRUD de categorías y listado de productos por categoría.
- Crear, editar y eliminar productos y categorías está restringido al rol ADMIN.

**Administración**
- Listado de usuarios y cambio de rol (solo ADMIN).

**Servidor MCP**
- Expone la API (autenticación, usuarios, productos y categorías) como herramientas para asistentes de IA compatibles con el protocolo MCP.

## Stack

| Capa | Tecnologías |
|---|---|
| Frontend | Angular 21, TypeScript, Bootstrap 5, RxJS (componentes standalone, rutas con lazy loading, guards e interceptor JWT) |
| Backend | NestJS 11, TypeScript, TypeORM, Passport JWT, class-validator, bcrypt, Nodemailer |
| Base de datos | PostgreSQL |
| MCP | `@modelcontextprotocol/sdk`, Zod, Axios, tsx (transporte stdio) |

## Estructura del proyecto

```
.
├── back/    # API REST (NestJS)
├── front/   # SPA (Angular)
├── mcp/     # Servidor MCP
└── docs/    # Consigna y presentación
```

El backend está organizado en módulos (`auth`, `users`, `products`, `categories`, `mail`). Cada módulo separa controladores, servicios, repositorios (patrón repositorio sobre TypeORM) y DTOs validados con `class-validator`. La autenticación y los roles se resuelven con guards, y hay middlewares de logging y de tiempo de respuesta.

## Requisitos

- Node.js 20.19 o superior
- PostgreSQL
- Una cuenta SMTP para enviar los correos (por ejemplo Gmail con contraseña de aplicación)

## Puesta en marcha

### 1. Base de datos

Creá una base vacía en PostgreSQL. Las tablas se generan solas al iniciar el backend.

```sql
CREATE DATABASE gestion_productos;
```

### 2. Backend

```bash
cd back
npm install
cp .env.example .env   # completá las variables (ver tabla más abajo)
npm run start:dev      # http://localhost:3000
```

### 3. Frontend

```bash
cd front
npm install
npm start              # http://localhost:4200
```

La URL de la API se configura en `front/src/environments/environment.ts` (`apiUrl`, por defecto `http://localhost:3000`).

### 4. Servidor MCP (opcional)

```bash
cd mcp
npm install
npm start
```

## Variables de entorno (`back/.env`)

| Variable | Descripción |
|---|---|
| `PORT` | Puerto de la API (por defecto `3000`) |
| `POSTGRES_HOST`, `POSTGRES_PORT` | Host y puerto de PostgreSQL |
| `POSTGRES_NAME`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Base de datos y credenciales |
| `BCRYPT_COST` | Costo del hash de bcrypt (por ejemplo `12`) |
| `JWT_SECRET` | Secreto con el que se firman los tokens |
| `JWT_EXPIRES_SEC` | Vigencia del token, en segundos |
| `USERS_SOURCE` | `local` usa el archivo `users.json`; cualquier otro valor consulta JSONPlaceholder |
| `SMTP_HOST`, `SMTP_PORT` | Servidor SMTP (por ejemplo `smtp.gmail.com` y `587`) |
| `SMTP_USER`, `SMTP_PASS` | Credenciales SMTP; el correo se envía desde `SMTP_USER` |
| `FRONTEND_URL` | URL del frontend, usada para armar los enlaces de verificación y de recuperación (por ejemplo `http://localhost:4200`) |

## Endpoints principales

**Autenticación** (`/auth`)
`POST /register` · `POST /login` · `POST /verify-email` · `POST /resend-verification` · `GET /me` · `POST /forgot-password` · `POST /resend-forgot-password-email` · `POST /reset-password`

**Usuarios** (`/users`)
`GET /` (ADMIN) · `PATCH /:id/role` (ADMIN) · `PATCH /me/password` · `PATCH /me/email` · `DELETE /me`

**Productos** (`/products`)
`GET /` (filtros `name`, `sortBy`, `order`, `page`, `limit`) · `GET /:id` · `POST /`, `PUT /:id`, `PATCH /:id/stock`, `DELETE /:id` (ADMIN)

**Categorías** (`/categories`)
`GET /` · `GET /:id` · `GET /:id/products` · `POST /`, `PUT /:id`, `DELETE /:id` (ADMIN)

## Servidor MCP

El servidor usa transporte **stdio** y, si encuentra credenciales en el entorno, inicia sesión automáticamente contra la API. Herramientas disponibles:

- **Autenticación:** `auth_login`, `auth_register`, `auth_me`, `delete_my_account`
- **Usuarios:** `list_users`, `update_user_role`, `update_my_password`, `update_my_email`
- **Productos:** `list_products`, `get_product`, `create_product`, `update_product`, `delete_product`
- **Categorías:** `list_categories`, `get_category`, `create_category`, `update_category`, `delete_category`

Variables de entorno del servidor: `API_C_URL` (por defecto `http://localhost:3000`), `API_C_EMAIL` y `API_C_PASSWORD`.

Ejemplo de configuración en un cliente MCP:

```json
{
  "mcp": {
    "api-productos": {
      "type": "local",
      "command": ["npx", "tsx", "mcp/src/index.ts"],
      "enabled": true,
      "environment": {
        "API_C_URL": "http://localhost:3000",
        "API_C_EMAIL": "tu-usuario@ejemplo.com",
        "API_C_PASSWORD": "tu-contraseña"
      }
    }
  }
}
```

## Autores

- **Esteban Abad** · Estudiante de Ingeniería en Sistemas de Información.
- **Agustin Bonvin** · Estudiante de Ingeniería en Sistemas de Información.
- **Lorenzo Rivas Piva** · Estudiante de Ingeniería en Sistemas de Información.