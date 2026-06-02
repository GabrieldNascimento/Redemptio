# Redemptio

A sales management API rebuilt from scratch with Node.js, TypeScript and Express to explore modern backend development practices.

## Purpose

Redemptio is a personal learning project focused on backend development using the Node.js ecosystem.

The project is a complete rewrite of a previous sales system originally developed with ASP.NET Core Web API and MySQL. The goal is not only to rebuild the system, but also to deepen knowledge of TypeScript, Express, software architecture and backend best practices.

---

## Tech Stack

### Backend

- Node.js
- TypeScript
- Express

### Database

- MySQL
- Prisma (planned)

### Authentication

- JWT (planned)

### Validation

- Zod (planned)

### Testing

- Vitest (planned)

---

## Architecture

The application follows a layered architecture:

```text
Controller
    ↓
Service
    ↓
Repository
    ↓
Database
```

---

## Project Structure

```text
src/
├── controllers/
├── services/
├── repositories/
├── dtos/
├── middlewares/
├── errors/
├── auth/
├── database/
├── routes/
├── utils/
├── types/
├── config/
├── app.ts
└── server.ts
```

---

## Planned Features

### Phase 1

- Controllers
- Services
- Repositories
- DTOs
- JWT Authentication
- Authorization
- Custom Exceptions
- Pagination

### Phase 2

- Prisma ORM
- Transactions
- Logging
- Caching

### Phase 3

- CQRS
- Commands
- Queries
- Handlers

### Phase 4

- Domain Events
- RabbitMQ Messaging

### Phase 5

- Microservices

---

## Getting Started

Install dependencies:

```bash
npm install
```

Create environment variables:

```bash
cp .env.example .env
```

Run in development mode:

```bash
npm run dev
```

Build the project:

```bash
npm run build
```

Run production build:

```bash
npm start
```

---

## Status

🚧 Under development

Currently setting up the project structure and core architecture.
