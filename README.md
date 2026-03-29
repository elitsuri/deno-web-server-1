# Deno Web Server

> Secure web server built with Deno, Oak, and PostgreSQL

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
TypeScript, Bun, Elysia, PostgreSQL, Drizzle ORM

## 🏗️ Architecture
Backend service with TypeScript, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/deno-web-server
cd deno-web-server

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
