# FastAPI Server Design — Users & Posts API

**Date:** 2026-03-08
**Stack:** Python, FastAPI, PostgreSQL, SQLAlchemy (async), Alembic, JWT
**Architecture:** Service Layer with FastAPI native DI (`Depends()`)

---

## 1. Project Structure

```
app/
├── main.py                  # FastAPI app init, lifespan, middleware
├── core/
│   ├── config.py            # Settings via pydantic-settings (.env)
│   ├── security.py          # JWT encode/decode, password hashing
│   ├── dependencies.py      # Shared Depends() — db session, current user
│   └── exceptions.py        # Custom exception classes
├── db/
│   ├── base.py              # SQLAlchemy async engine + session factory
│   └── models/
│       ├── user.py          # User ORM model
│       └── post.py          # Post ORM model (FK → user)
├── routers/
│   ├── auth.py              # POST /auth/register, POST /auth/login
│   ├── users.py             # GET /users/me, PATCH /users/me, DELETE /users/me
│   └── posts.py             # Full CRUD /posts
├── services/
│   ├── auth_service.py      # Register/login logic
│   ├── user_service.py      # User business logic
│   └── post_service.py      # Post business logic + ownership checks
├── repositories/
│   ├── user_repo.py         # DB queries for users
│   └── post_repo.py         # DB queries for posts
└── schemas/
    ├── user.py              # Pydantic request/response schemas
    ├── post.py
    └── token.py             # JWT token schema
```

---

## 2. Database & Data Model

```sql
-- Users table
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) UNIQUE NOT NULL,
    username        VARCHAR(100) UNIQUE NOT NULL,
    hashed_password TEXT NOT NULL,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

-- Posts table
CREATE TABLE posts (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title      VARCHAR(255) NOT NULL,
    content    TEXT NOT NULL,
    user_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Indexes
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_users_email ON users(email);
```

**Key decisions:**
- `UUID` over `SERIAL int` — avoids enumerable IDs, safer for public APIs
- `ON DELETE CASCADE` — deleting a user removes their posts
- `TIMESTAMPTZ` — always timezone-aware datetimes
- Index on `posts.user_id` — critical for "get posts by user" queries (O(log n) vs O(n))
- Migrations managed via **Alembic**

---

## 3. API Routes & Auth Flow

### Auth
| Method | Path | Description | Auth |
|--------|------|-------------|------|
| POST | `/auth/register` | Create user, return JWT | Public |
| POST | `/auth/login` | Verify credentials, return JWT | Public |

### Users
| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/users/me` | Get current user profile | Protected |
| PATCH | `/users/me` | Update username/email | Protected |
| DELETE | `/users/me` | Delete own account | Protected |

### Posts
| Method | Path | Description | Auth |
|--------|------|-------------|------|
| GET | `/posts` | List all posts (paginated) | Public |
| GET | `/posts/{id}` | Get single post | Public |
| POST | `/posts` | Create post | Protected |
| PATCH | `/posts/{id}` | Update own post | Protected |
| DELETE | `/posts/{id}` | Delete own post | Protected |

### Auth Flow
```
Register/Login → bcrypt verify → JWT signed (HS256, 30min expiry)
                                       ↓
Protected route → Bearer token → Depends(get_current_user)
                                       ↓
                              decode JWT → load user from DB → inject
```

**Key decisions:**
- Ownership check (`post.user_id == current_user.id`) lives in `post_service.py`
- Pagination on `GET /posts` via `?page=1&size=20`
- Passwords hashed with **bcrypt** via `passlib`
- JWT secret from env via `pydantic-settings`

---

## 4. Error Handling

Custom exception classes in `core/exceptions.py`:
```python
class NotFoundError(Exception): ...
class ForbiddenError(Exception): ...
class AuthError(Exception): ...
```

Global handlers in `main.py` map these to HTTP responses:
- `NotFoundError` → 404
- `ForbiddenError` → 403
- `AuthError` → 401
- Pydantic validation → 422 (FastAPI built-in)
- Unhandled → 500 (logs full traceback, returns safe message)

---

## 5. Testing Strategy

```
tests/
├── conftest.py          # test DB setup, async client, fixtures
├── test_auth.py         # register, login, invalid credentials
├── test_users.py        # get/update/delete me, auth required
└── test_posts.py        # CRUD, ownership, pagination, not found
```

- **Async test client** via `httpx.AsyncClient` + `ASGITransport`
- **Test DB** — separate PostgreSQL DB or SQLite in-memory
- Edge cases: unauthenticated access, wrong owner, nonexistent resource, empty pagination
