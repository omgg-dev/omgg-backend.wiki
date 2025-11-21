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
