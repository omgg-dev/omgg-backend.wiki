# 📦 OMGG Backend — Deployment & Infrastructure Documentation

This documentation explains how the OMGG backend is structured and deployed using **Docker**, **docker-compose**, and a **CI/CD pipeline**, on an hosted VPS.

---

## 🗂 Project Structure

Below is an overview of the main files used for development and production:
```bash
/
├── ...
├── Dockerfile
├── Dockerfile.prod
├── .env
├── .env.example
├── .dockerignore
└── docker-compose.yml
```

Most of these files are self-documented, so do not hesitate to open and explore them if you want to understand how they work.

---

# 🚀 Local Deployment (Development Environment)

## 1️⃣ Environment Setup

First, inspect `.env.example`. It contains configuration values required for the local environment.

You will need the development team to provide the correct `.env` values before installing and running the project.

### Example `.env.example`

```env
NODE_ENV="" # production or development

# Server
HOST=0.0.0.0
PORT=1337

# Secrets
APP_KEYS="toBeModified1,toBeModified2"
API_TOKEN_SALT=tobemodified
ADMIN_JWT_SECRET=tobemodified
TRANSFER_TOKEN_SALT=tobemodified
ENCRYPTION_KEY=tobemodified
JWT_SECRET=tobemodified

# Database
DATABASE_CLIENT="tobemodified"
DATABASE_HOST="tobemodified"
DATABASE_PORT=5432
DATABASE_NAME="tobemodified"
DATABASE_USERNAME="tobemodified"
DATABASE_PASSWORD="tobemodified"

# Database SSL
DATABASE_SSL=false
DATABASE_SSL_REJECT_UNAUTHORIZED=false

# Server.ts
WEBHOOKS_POPULATE_RELATIONS=false
PUBLIC_URL="tobemodified"
```

Some variables are only necessary in production (for example PUBLIC_URL or WEBHOOKS_POPULATE_RELATIONS). However, the secrets, database values, and basic server configuration must always be set before deployment.

## 2️⃣ Request Access to Strapi

Once your .env file is configured, contact a Strapi administrator and request:
- Access to the Strapi admin dashboard
- Your login credentials (you may receive an email invitation to set your password)
You will need these credentials once the backend is running locally.

## 3️⃣ Start Docker (Local Development)

Run the following command in the root folder to start the backend:
```bash
docker compose --env-file .env -f docker-compose.yml up postgresql strapiDev
```

If you want to run containers in the background, add the ```-d``` flag:

## 4️⃣ Access Strapi

Once the container is running, open the [**Admin Panel**](http://localhost:1337/admin). Login using the credentials you received from the admin team.