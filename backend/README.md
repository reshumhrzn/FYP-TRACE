# Backend authentication

## Setup

1. Create a PostgreSQL database and copy `.env.example` to `.env`.
2. Set `DATABASE_URL` and replace `JWT_SECRET` with at least 32 random bytes.
3. Apply the schema with `psql "$env:DATABASE_URL" -f src/db/schema.sql` from PowerShell, or execute `src/db/schema.sql` using your PostgreSQL client.
4. Run `npm start` (or `npm run dev`).

New registrations always receive the `member` role. To grant administrative access, update a trusted account directly in PostgreSQL:

```sql
UPDATE users SET role = 'admin' WHERE email = 'admin@example.com';
```

## Authentication API

- `POST /api/auth/register` with `{ "email": "...", "password": "..." }` creates a member and returns a JWT.
- `POST /api/auth/login` with the same fields returns a JWT.
- `GET /api/auth/me` returns the authenticated user.

Send tokens as `Authorization: Bearer <token>`. Tokens use HS256 and expire after one hour. All `/api/demo` routes require authentication; `/api/demo/tamper` and `/api/demo/reset` additionally require the `admin` role. Passwords must be 8–72 UTF-8 bytes and are stored as bcrypt hashes.
