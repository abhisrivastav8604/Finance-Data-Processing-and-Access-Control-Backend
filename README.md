# Finance Data Processing and Access Control Backend

A robust Express.js backend for a Finance Dashboard system with role-based access control (RBAC), user authentication, financial records management, and comprehensive summary APIs.

## Tech Stack
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** SQLite (for simplicity and zero-configuration setups)
- **ORM:** Prisma
- **Validation:** Zod
- **Authentication:** JWT & bcrypt
- **Language:** TypeScript

## Setup & Running

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Run Database Migrations**
   ```bash
   npx prisma migrate dev
   ```

3. **Start the Development Server**
   ```bash
   npm run dev
   ```

## Design Overview

### Roles
The system enforces Role-Based Access Control:
- **VIEWER**: Can read records but cannot modify them or view summary analytics.
- **ANALYST**: Can read individual records and access dashboard summary analytics APIs. Cannot create/update/delete records or manage users.
- **ADMIN**: Has unrestricted access to create, update, and manage all records, summaries, and users.

### File Structure
- `src/controllers`: Request handlers for auth, user management, records, and dashboard endpoints.
- `src/routes`: API route definitions bridging express and controllers.
- `src/middleware`: Custom logic for JWT verification, RBAC `authorize` guard, and global error handling.
- `src/schemas`: Zod runtime validation logic.
- `src/prisma.ts`: Centralizes Prisma client initialization.

### Assumptions & Trade-offs
- Used `SQLite` mainly to simplify testing and evaluation. It handles small scales extremely well, but for real production, swapping to PostgreSQL only requires changing the Prisma provider.
- Enforced soft-locking for inactive accounts (users marked `INACTIVE` cannot log in or make API calls).
- Used UUIDs instead of standard auto-increment IDs for enhanced security.
- Authentication utilizes standard JWTs instead of full session management for a lightweight HTTP stateless approach.

## Key APIs

### Auth
- `POST /api/auth/register` (Creates a user)
- `POST /api/auth/login` (Returns JWT token)

### Users
- `GET /api/users` (Admin only)
- `PATCH /api/users/:id/role` (Admin only)
- `PATCH /api/users/:id/status` (Admin only)

### Financial Records
- `GET /api/records` (Viewer, Analyst, Admin)
- `POST /api/records` (Admin only)
- `PATCH /api/records/:id` (Admin only)
- `DELETE /api/records/:id` (Admin only)

### Dashboard Summaries
- `GET /api/dashboard/summary` (Analyst, Admin)
- `GET /api/dashboard/categories` (Analyst, Admin)
- `GET /api/dashboard/recent` (Analyst, Admin)

## Quality & Resilience
- **Input validation** via `zod` to prevent malformed queries from hitting the data layers.
- **Global Error Handler** formats generic errors, stopping potential stack trace leaks.
- Async request wrapper via `express-async-errors` guarantees no unhandled promise rejections crashing the application.
