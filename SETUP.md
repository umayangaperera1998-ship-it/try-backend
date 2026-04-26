# Todo App Backend - Setup Guide

## Overview
This is a NestJS backend application for a Todo app using PostgreSQL and Prisma ORM.

## Project Structure
- **User Model**: id, email, password, role (ADMIN/USER)
- **Todo Model**: id, title, isCompleted, userId

## Prerequisites
- Node.js (v18 or higher)
- PostgreSQL (v12 or higher)
- npm or yarn

## Installation Steps

### 1. Database Setup

First, ensure PostgreSQL is installed and running on your system.

#### Option A: Using Docker (Recommended)
```bash
docker run --name todo-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=todo_db \
  -p 5432:5432 \
  -d postgres:15
```

#### Option B: Local PostgreSQL
Create a database manually:
```bash
psql -U postgres
CREATE DATABASE todo_db;
\q
```

### 2. Configure Environment Variables

The `.env` file is already configured with:
```
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/todo_db?schema=public"
```

Update the credentials if your PostgreSQL setup is different.

### 3. Run Database Migration

Once your PostgreSQL server is running:
```bash
npx prisma migrate dev --name init
```

This will:
- Create the database tables (users, todos)
- Generate the Prisma Client

### 4. Verify Prisma Client

If you need to regenerate the Prisma Client:
```bash
npx prisma generate
```

## Running the Application

### Development Mode
```bash
npm run start:dev
```

The server will start on `http://localhost:3000`

### Production Mode
```bash
npm run build
npm run start:prod
```

## API Endpoints

### Todo Endpoints

#### Create a Todo
```bash
POST /todos
Content-Type: application/json

{
  "title": "Buy groceries",
  "userId": 1
}
```

#### Get All Todos
```bash
GET /todos
```

#### Get Todos by User
```bash
GET /todos?userId=1
```

#### Get Single Todo
```bash
GET /todos/:id
```

#### Update a Todo
```bash
PATCH /todos/:id
Content-Type: application/json

{
  "title": "Buy groceries and cook",
  "isCompleted": true
}
```

#### Delete a Todo
```bash
DELETE /todos/:id
```

## Testing the API

### Using curl

1. First, create a user manually in the database:
```bash
npx prisma studio
```
This opens a GUI where you can add a test user.

2. Then test the todo endpoints:
```bash
# Create a todo
curl -X POST http://localhost:3000/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "My first todo", "userId": 1}'

# Get all todos
curl http://localhost:3000/todos

# Get a specific todo
curl http://localhost:3000/todos/1

# Update a todo
curl -X PATCH http://localhost:3000/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"isCompleted": true}'

# Delete a todo
curl -X DELETE http://localhost:3000/todos/1
```

## Prisma Studio

To view and manage your database data:
```bash
npx prisma studio
```

This opens a web interface at `http://localhost:5555`

## Project Files

### Key Files Created:
- `prisma/schema.prisma` - Database schema with User and Todo models
- `src/prisma/prisma.service.ts` - Prisma service for database connection
- `src/prisma/prisma.module.ts` - Global Prisma module
- `src/todo/todo.controller.ts` - REST API endpoints for todos
- `src/todo/todo.service.ts` - Business logic for todo operations
- `src/todo/dto/create-todo.dto.ts` - DTO for creating todos
- `src/todo/dto/update-todo.dto.ts` - DTO for updating todos

## Next Steps

Consider adding:
1. **Authentication** - JWT-based auth with Passport
2. **User Module** - CRUD operations for users
3. **Validation** - class-validator and class-transformer for DTOs
4. **Authorization** - Guards to check user roles
5. **Error Handling** - Global exception filters
6. **Logging** - Winston or Pino logger
7. **Testing** - Unit and E2E tests

## Troubleshooting

### Database Connection Issues
- Ensure PostgreSQL is running: `pg_isready`
- Check DATABASE_URL in `.env` file
- Verify database exists: `psql -U postgres -l`

### Migration Errors
- Reset database: `npx prisma migrate reset`
- Check schema: `npx prisma validate`

### Build Errors
- Clear node_modules: `rm -rf node_modules && npm install`
- Regenerate Prisma Client: `npx prisma generate`
