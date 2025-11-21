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

## 🚀 Local Deployment (Development Environment)

### 1️⃣ Environment Setup

First, inspect `.env.example`. It contains configuration values required for the local environment.

You will need the development team to provide the correct `.env` values before installing and running the project.

Example **`.env.example`**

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

### 2️⃣ Request Access to Strapi

Once your .env file is configured, contact a Strapi administrator and request:
- Access to the Strapi admin dashboard
- Your login credentials (you may receive an email invitation to set your password)
You will need these credentials once the backend is running locally.

### 3️⃣ Start Docker (Local Development)

Run the following command in the root folder to start the backend:
```bash
docker compose --env-file .env -f docker-compose.yml up postgresql strapiDev
```

If you want to run containers in the background, add the ```-d``` flag:

### 4️⃣ Access Strapi

Once the container is running, open the [**Admin Panel**](http://localhost:1337/admin). Login using the credentials you received from the admin team.

````markdown

## 🔁 Production Deployment (VPS)

Deploying the backend on the VPS is fully automated through **CI/CD**.

---

### ✔ Standard Deployment Flow

1. Make a **Pull Request from `dev` to `main`**
2. The CI/CD pipeline:
   - Builds a new Docker image
   - Pushes it to the server
   - Stops and removes the existing container
   - Restarts the backend with the new version

No manual intervention is normally required.

---

### ❗ If Something Goes Wrong

If the deployment fails or the backend does not start correctly:

### Run the local deployment script (on the VPS)

```bash
~/omgg-backend/deploy.sh
````

Everything is already configured, and no modification should be needed.

---

### 📁 Production Folder Overview

```
/
├── .env.prod
├── deploy.sh
├── docker-compose.prod.yml
└── public/
```

If logs are needed, you can use:

```bash
docker ps
docker logs <container_name>
```

---

## 🌐 Nginx Proxy Manager

### What is Nginx Proxy Manager?

**Nginx Proxy Manager** is a web interface that allows you to easily manage **Nginx reverse proxies**.

It simplifies:

* Domain and virtual host setup
* SSL certificate generation (Let’s Encrypt)
* HTTPS redirection
* Routing traffic to Docker services

It is used to route traffic for both:

* **OMGG Website (Frontend)**
* **OMGG Backend (Strapi)**

---

### Why do we use it?

* Provides a **GUI instead of manual Nginx configuration**
* Enables **automatic HTTP → HTTPS redirection**
* Allows management of multiple services on a single VPS
* Supports **automatic certificate renewal**

---

### 🔐 Access the Dashboard

```
http://91.134.33.129:8081/login
```

Credentials are shared only with authorized team members.

---

## 📞 Need Help?

For further explanations or technical support, please contact:

**@jovanhillion**

```
```
