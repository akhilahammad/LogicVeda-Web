# StockRoom

StockRoom is a team project developed using React, Node.js, TypeScript, PostgreSQL, Prisma, and Redis.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Backend | Node.js 22, Express, TypeScript |
| Database | PostgreSQL 16 |
| ORM | Prisma 6 |
| Cache / Queue | Redis 7 |
| Containerization | Docker, Docker Compose |
| Version Control | Git, GitHub |

## Prerequisites

Install the following before starting:

- Node.js 22
- npm
- Git
- Docker Desktop
- Visual Studio Code (recommended)

## Project Structure

```text
StockRoom/
├── backend/
│   ├── prisma/
│   ├── src/
│   ├── .env.example
│   └── package.json
├── frontend/
│   └── package.json
├── docker-compose.yml
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/akhilahammad/StockRoom.git
cd StockRoom
```

### 2. Start PostgreSQL and Redis

Run this command from the project root:

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

### 3. Configure the backend

```bash
cd backend
npm install
```

Create your local environment file by copying the example:

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

Update `.env` with your local database credentials.

### 4. Set up the database

```bash
npx prisma migrate dev
```

### 5. Start the backend

```bash
npm run dev
```

Backend URL: `http://localhost:5000`

Health check: `http://localhost:5000/health`

Database health check: `http://localhost:5000/health/database`

### 6. Start the frontend

Open a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend URL: `http://localhost:5173`

## Useful Commands

| Command | Purpose |
|---|---|
| `docker compose up -d` | Start PostgreSQL and Redis |
| `docker compose ps` | Check container status |
| `docker compose down` | Stop containers |
| `npm run dev` | Start development server |
| `npm run build` | Build the application |
| `npx prisma migrate dev` | Apply database migrations |

## Team Guidelines

- Work on separate branches.
- Do not push directly to `main`.
- Create Pull Requests for changes.
- Never commit `.env` files or passwords.
- Keep dependencies and project configuration updated.

## Important

This repository currently provides the development environment and application skeleton. Application features will be developed separately.