<div align="center">

# 🛒 VECommerce

### Venezuela-first E-commerce Platform
*Plataforma de E-commerce Full-Stack — Venezuela primero*

**🌐 English** | [🇪🇸 Español](#-español)

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=F59E0B&center=true&vCenter=true&width=700&lines=FastAPI+%2B+Next.js+Monorepo;PostgreSQL+%2B+Redis+%2B+MinIO;JWT+Auth+%2B+bcrypt+%2B+Alembic;Stripe+Payments+%2B+Docker+Compose" alt="Typing SVG" />
</p>

[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](#)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](#)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](#)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#)
[![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](#)

> ⚠️ **Showcase only — Source code is private.**

</div>

---

## 🎯 What is VECommerce?

**VECommerce** is a production-ready monorepo e-commerce platform built specifically for the Venezuelan market. It combines a **FastAPI REST backend** with a **Next.js TypeScript frontend**, backed by PostgreSQL, Redis for caching, MinIO for file storage, and Stripe for payments.

---

## 🏗️ Architecture

```
vecommerce/
├── api/                    ← FastAPI Backend (Python)
│   ├── app/
│   │   ├── routers/        ← auth.py, products.py, orders.py
│   │   ├── models/         ← SQLAlchemy ORM models
│   │   ├── schemas.py      ← Pydantic validation schemas
│   │   ├── core/           ← JWT, security, config
│   │   ├── db/             ← Database session management
│   │   └── seed.py         ← Initial data seeding
│   ├── alembic/            ← Database migrations
│   └── requirements.txt
│
└── web/                    ← Next.js Frontend (TypeScript)
    ├── app/
    │   ├── page.tsx        ← Home / product listing
    │   ├── login/          ← Auth pages
    │   ├── cart/           ← Shopping cart
    │   └── globals.css
    ├── components/
    ├── lib/
    └── tailwind.config.ts
```

---

## ⚡ Core Features

### 🔐 Authentication & Security
- **JWT tokens** with `python-jose`
- **bcrypt password hashing** with `passlib`
- Protected routes on both frontend and backend

### 🛍️ E-commerce Engine
- **Product catalog** — listing, filtering, detail pages
- **Shopping cart** — add/remove items, quantity management
- **Order management** — create, track, and manage orders
- **Stripe integration** — secure payment processing

### 🗄️ Data Layer
- **PostgreSQL** — primary database via SQLAlchemy ORM
- **Alembic** — database migration management
- **Redis** — session caching and performance optimization
- **MinIO** — S3-compatible file/image storage

### 🐳 DevOps
- **Docker Compose** — one command full-stack startup
- Environment-based configuration with Pydantic Settings

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | FastAPI 0.115, Python, Uvicorn |
| **Frontend** | Next.js, TypeScript, Tailwind CSS |
| **Database** | PostgreSQL + SQLAlchemy + Alembic |
| **Cache** | Redis 5.x |
| **Storage** | MinIO (S3-compatible) |
| **Auth** | JWT (python-jose) + bcrypt (passlib) |
| **Payments** | Stripe |
| **DevOps** | Docker, Docker Compose |

---

<details>
<summary>🇪🇸 Español</summary>

## 🎯 ¿Qué es VECommerce?

**VECommerce** es una plataforma de e-commerce monorepo lista para producción, construida específicamente para el mercado venezolano. Combina un backend **FastAPI REST** con un frontend **Next.js TypeScript**, respaldado por PostgreSQL, Redis para caché, MinIO para almacenamiento y Stripe para pagos.

## ⚡ Características Principales

- 🔐 **JWT + bcrypt** — Autenticación segura con tokens y hashing de contraseñas
- 🛍️ **Catálogo + Carrito + Órdenes** — Flujo completo de e-commerce
- 💳 **Stripe** — Procesamiento de pagos integrado
- 🗄️ **PostgreSQL + Alembic** — Base de datos relacional con migraciones
- 🗃️ **Redis** — Caché de sesiones y optimización de rendimiento
- 📦 **MinIO** — Almacenamiento de imágenes compatible con S3
- 🐳 **Docker Compose** — Stack completo con un solo comando

</details>

---

<div align="center">
  <b>Juan Alberto Cortez Urrea</b> — 18 años, Caracas, Venezuela 🇻🇪<br/>
  <a href="https://github.com/Juan23456788977">GitHub</a> ·
  <a href="mailto:cortezurreajuanalberto@gmail.com">Email</a> ·
  <a href="https://github.com/Juan23456788977/cortan-showcase">Ver Cortan v2.0</a>
</div>
