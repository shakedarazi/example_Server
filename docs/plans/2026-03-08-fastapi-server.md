# FastAPI Server Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a production-quality FastAPI server with Users & Posts, JWT auth, PostgreSQL, and a clean service-layer architecture.

**Architecture:** Routers handle HTTP, services handle business logic, repositories handle DB access. FastAPI native DI (`Depends()`) wires everything together. Custom exceptions in the service layer are mapped to HTTP responses via global handlers.

**Tech Stack:** Python 3.12+, FastAPI, SQLAlchemy (async), asyncpg, Alembic, Pydantic v2, pydantic-settings, passlib[bcrypt], python-jose, pytest, httpx

---

## Task 1: Project Setup & Configuration

**Files:**
- Create: `pyproject.toml`
- Create: `app/__init__.py`
- Create: `app/core/__init__.py`
- Create: `app/core/config.py`
- Create: `.env.example`
- Create: `.env` (local only, gitignored)
- Create: `.gitignore`

**Step 1: Initialize project with dependencies**

```bash
mkdir fastapi-server && cd fastapi-server
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install fastapi uvicorn[standard] sqlalchemy[asyncio] asyncpg alembic \
    pydantic-settings passlib[bcrypt] python-jose[cryptography] \
    pytest pytest-asyncio httpx
pip freeze > requirements.txt
```

**Step 2: Create `.gitignore`**

```
.env
.venv/
__pycache__/
*.pyc
.pytest_cache/
```

**Step 3: Create `.env.example` and `.env`**

```env
DATABASE_URL=postgresql+asyncpg://postgres:password@localhost:5432/fastapi_db
SECRET_KEY=your-secret-key-at-least-32-chars-long
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

**Step 4: Create `app/core/config.py`**

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

    database_url: str
    secret_key: str
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30


settings = Settings()
```

**Step 5: Commit**

```bash
git init
git add .
git commit -m "chore: project setup and configuration"
```

---

## Task 2: Database Setup & ORM Models

**Files:**
- Create: `app/db/__init__.py`
- Create: `app/db/base.py`
- Create: `app/db/models/__init__.py`
- Create: `app/db/models/user.py`
- Create: `app/db/models/post.py`

**Step 1: Create `app/db/base.py`**

```python
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase

from app.core.config import settings

engine = create_async_engine(settings.database_url, echo=True)
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)


class Base(DeclarativeBase):
    pass


async def get_db() -> AsyncSession:
    async with AsyncSessionLocal() as session:
        yield session
```

**Step 2: Create `app/db/models/user.py`**

```python
import uuid
from datetime import datetime, timezone

from sqlalchemy import Boolean, DateTime, String, func
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.db.base import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    email: Mapped[str] = mapped_column(String(255), unique=True, nullable=False)
    username: Mapped[str] = mapped_column(String(100), unique=True, nullable=False)
    hashed_password: Mapped[str] = mapped_column(nullable=False)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )

    posts: Mapped[list["Post"]] = relationship("Post", back_populates="author", cascade="all, delete-orphan")
```

**Step 3: Create `app/db/models/post.py`**

```python
import uuid
from datetime import datetime

from sqlalchemy import DateTime, ForeignKey, Index, String, Text, func
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.db.base import Base


class Post(Base):
    __tablename__ = "posts"
    __table_args__ = (Index("idx_posts_user_id", "user_id"),)

    id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    title: Mapped[str] = mapped_column(String(255), nullable=False)
    content: Mapped[str] = mapped_column(Text, nullable=False)
    user_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("users.id", ondelete="CASCADE"), nullable=False
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )

    author: Mapped["User"] = relationship("User", back_populates="posts")
```

**Step 4: Commit**

```bash
git add app/db/
git commit -m "feat: add SQLAlchemy async engine and ORM models"
```

---

## Task 3: Alembic Migrations

**Files:**
- Create: `alembic.ini`
- Create: `alembic/env.py`
- Create: `alembic/versions/` (directory)

**Step 1: Initialize Alembic**

```bash
alembic init alembic
```

**Step 2: Update `alembic/env.py`** — replace the generated file with:

```python
import asyncio
from logging.config import fileConfig

from alembic import context
from sqlalchemy.ext.asyncio import create_async_engine

from app.core.config import settings
from app.db.base import Base
from app.db.models import user, post  # noqa: F401 — ensures models are registered

config = context.config
fileConfig(config.config_file_name)

target_metadata = Base.metadata


def run_migrations_offline() -> None:
    context.configure(
        url=settings.database_url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )
    with context.begin_transaction():
        context.run_migrations()


async def run_migrations_online() -> None:
    connectable = create_async_engine(settings.database_url)
    async with connectable.connect() as connection:
        await connection.run_sync(
            lambda conn: context.configure(conn, target_metadata=target_metadata)
        )
        async with connection.begin():
            await connection.run_sync(lambda _: context.run_migrations())


def run() -> None:
    if context.is_offline_mode():
        run_migrations_offline()
    else:
        asyncio.run(run_migrations_online())


run()
```

**Step 3: Generate and run initial migration**

```bash
alembic revision --autogenerate -m "create users and posts tables"
alembic upgrade head
```

Expected: Two tables created in PostgreSQL with indexes.

**Step 4: Commit**

```bash
git add alembic/ alembic.ini
git commit -m "feat: add Alembic migrations for users and posts"
```

---

## Task 4: Security Utilities

**Files:**
- Create: `app/core/security.py`
- Create: `app/core/exceptions.py`

**Step 1: Create `app/core/exceptions.py`**

```python
class NotFoundError(Exception):
    def __init__(self, detail: str = "Resource not found"):
        self.detail = detail


class ForbiddenError(Exception):
    def __init__(self, detail: str = "Not authorized"):
        self.detail = detail


class AuthError(Exception):
    def __init__(self, detail: str = "Not authenticated"):
        self.detail = detail


class ConflictError(Exception):
    def __init__(self, detail: str = "Resource already exists"):
        self.detail = detail
```

**Step 2: Create `app/core/security.py`**

```python
from datetime import datetime, timedelta, timezone

from jose import JWTError, jwt
from passlib.context import CryptContext

from app.core.config import settings
from app.core.exceptions import AuthError

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


def hash_password(password: str) -> str:
    return pwd_context.hash(password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)


def create_access_token(subject: str) -> str:
    expire = datetime.now(timezone.utc) + timedelta(
        minutes=settings.access_token_expire_minutes
    )
    payload = {"sub": subject, "exp": expire}
    return jwt.encode(payload, settings.secret_key, algorithm=settings.algorithm)


def decode_access_token(token: str) -> str:
    try:
        payload = jwt.decode(token, settings.secret_key, algorithms=[settings.algorithm])
        subject: str | None = payload.get("sub")
        if subject is None:
            raise AuthError()
        return subject
    except JWTError:
        raise AuthError("Invalid or expired token")
```

**Step 3: Write tests for security utils**

Create `tests/__init__.py` and `tests/test_security.py`:

```python
import pytest
from app.core.security import create_access_token, decode_access_token, hash_password, verify_password
from app.core.exceptions import AuthError


def test_hash_and_verify_password():
    hashed = hash_password("secret123")
    assert verify_password("secret123", hashed)
    assert not verify_password("wrong", hashed)


def test_create_and_decode_token():
    token = create_access_token("user-id-123")
    subject = decode_access_token(token)
    assert subject == "user-id-123"


def test_decode_invalid_token_raises_auth_error():
    with pytest.raises(AuthError):
        decode_access_token("not.a.valid.token")
```

**Step 4: Run tests**

```bash
pytest tests/test_security.py -v
```

Expected: 3 PASS

**Step 5: Commit**

```bash
git add app/core/ tests/
git commit -m "feat: add security utilities and custom exceptions"
```

---

## Task 5: Schemas (Pydantic)

**Files:**
- Create: `app/schemas/__init__.py`
- Create: `app/schemas/token.py`
- Create: `app/schemas/user.py`
- Create: `app/schemas/post.py`

**Step 1: Create `app/schemas/token.py`**

```python
from pydantic import BaseModel


class Token(BaseModel):
    access_token: str
    token_type: str = "bearer"
```

**Step 2: Create `app/schemas/user.py`**

```python
import uuid
from datetime import datetime

from pydantic import BaseModel, EmailStr


class UserCreate(BaseModel):
    email: EmailStr
    username: str
    password: str


class UserUpdate(BaseModel):
    email: EmailStr | None = None
    username: str | None = None


class UserResponse(BaseModel):
    model_config = {"from_attributes": True}

    id: uuid.UUID
    email: str
    username: str
    is_active: bool
    created_at: datetime
```

**Step 3: Create `app/schemas/post.py`**

```python
import uuid
from datetime import datetime

from pydantic import BaseModel


class PostCreate(BaseModel):
    title: str
    content: str


class PostUpdate(BaseModel):
    title: str | None = None
    content: str | None = None


class PostResponse(BaseModel):
    model_config = {"from_attributes": True}

    id: uuid.UUID
    title: str
    content: str
    user_id: uuid.UUID
    created_at: datetime
    updated_at: datetime
```

**Step 4: Install email-validator (required for EmailStr)**

```bash
pip install email-validator
```

**Step 5: Commit**

```bash
git add app/schemas/
git commit -m "feat: add Pydantic schemas for users, posts, and tokens"
```

---

## Task 6: Repositories

**Files:**
- Create: `app/repositories/__init__.py`
- Create: `app/repositories/user_repo.py`
- Create: `app/repositories/post_repo.py`

**Step 1: Create `app/repositories/user_repo.py`**

```python
import uuid

from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.models.user import User


class UserRepository:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def get_by_id(self, user_id: uuid.UUID) -> User | None:
        result = await self.db.execute(select(User).where(User.id == user_id))
        return result.scalar_one_or_none()

    async def get_by_email(self, email: str) -> User | None:
        result = await self.db.execute(select(User).where(User.email == email))
        return result.scalar_one_or_none()

    async def get_by_username(self, username: str) -> User | None:
        result = await self.db.execute(select(User).where(User.username == username))
        return result.scalar_one_or_none()

    async def create(self, email: str, username: str, hashed_password: str) -> User:
        user = User(email=email, username=username, hashed_password=hashed_password)
        self.db.add(user)
        await self.db.commit()
        await self.db.refresh(user)
        return user

    async def update(self, user: User, **kwargs) -> User:
        for key, value in kwargs.items():
            setattr(user, key, value)
        await self.db.commit()
        await self.db.refresh(user)
        return user

    async def delete(self, user: User) -> None:
        await self.db.delete(user)
        await self.db.commit()
```

**Step 2: Create `app/repositories/post_repo.py`**

```python
import uuid

from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.models.post import Post


class PostRepository:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def get_by_id(self, post_id: uuid.UUID) -> Post | None:
        result = await self.db.execute(select(Post).where(Post.id == post_id))
        return result.scalar_one_or_none()

    async def list_all(self, offset: int, limit: int) -> list[Post]:
        result = await self.db.execute(
            select(Post).order_by(Post.created_at.desc()).offset(offset).limit(limit)
        )
        return list(result.scalars().all())

    async def create(self, title: str, content: str, user_id: uuid.UUID) -> Post:
        post = Post(title=title, content=content, user_id=user_id)
        self.db.add(post)
        await self.db.commit()
        await self.db.refresh(post)
        return post

    async def update(self, post: Post, **kwargs) -> Post:
        for key, value in kwargs.items():
            setattr(post, key, value)
        await self.db.commit()
        await self.db.refresh(post)
        return post

    async def delete(self, post: Post) -> None:
        await self.db.delete(post)
        await self.db.commit()
```

**Step 3: Commit**

```bash
git add app/repositories/
git commit -m "feat: add user and post repositories"
```

---

## Task 7: Services

**Files:**
- Create: `app/services/__init__.py`
- Create: `app/services/auth_service.py`
- Create: `app/services/user_service.py`
- Create: `app/services/post_service.py`

**Step 1: Create `app/services/auth_service.py`**

```python
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.exceptions import AuthError, ConflictError
from app.core.security import create_access_token, hash_password, verify_password
from app.repositories.user_repo import UserRepository
from app.schemas.token import Token


class AuthService:
    def __init__(self, db: AsyncSession):
        self.repo = UserRepository(db)

    async def register(self, email: str, username: str, password: str) -> Token:
        if await self.repo.get_by_email(email):
            raise ConflictError("Email already registered")
        if await self.repo.get_by_username(username):
            raise ConflictError("Username already taken")
        user = await self.repo.create(
            email=email, username=username, hashed_password=hash_password(password)
        )
        return Token(access_token=create_access_token(str(user.id)))

    async def login(self, email: str, password: str) -> Token:
        user = await self.repo.get_by_email(email)
        if not user or not verify_password(password, user.hashed_password):
            raise AuthError("Invalid credentials")
        return Token(access_token=create_access_token(str(user.id)))
```

**Step 2: Create `app/services/user_service.py`**

```python
import uuid

from sqlalchemy.ext.asyncio import AsyncSession

from app.core.exceptions import ConflictError, NotFoundError
from app.db.models.user import User
from app.repositories.user_repo import UserRepository


class UserService:
    def __init__(self, db: AsyncSession):
        self.repo = UserRepository(db)

    async def get_by_id(self, user_id: uuid.UUID) -> User:
        user = await self.repo.get_by_id(user_id)
        if not user:
            raise NotFoundError("User not found")
        return user

    async def update(self, user: User, email: str | None, username: str | None) -> User:
        updates = {}
        if email and email != user.email:
            if await self.repo.get_by_email(email):
                raise ConflictError("Email already in use")
            updates["email"] = email
        if username and username != user.username:
            if await self.repo.get_by_username(username):
                raise ConflictError("Username already taken")
            updates["username"] = username
        return await self.repo.update(user, **updates)

    async def delete(self, user: User) -> None:
        await self.repo.delete(user)
```

**Step 3: Create `app/services/post_service.py`**

```python
import uuid

from sqlalchemy.ext.asyncio import AsyncSession

from app.core.exceptions import ForbiddenError, NotFoundError
from app.db.models.post import Post
from app.db.models.user import User
from app.repositories.post_repo import PostRepository


class PostService:
    def __init__(self, db: AsyncSession):
        self.repo = PostRepository(db)

    async def list_posts(self, page: int, size: int) -> list[Post]:
        return await self.repo.list_all(offset=(page - 1) * size, limit=size)

    async def get_post(self, post_id: uuid.UUID) -> Post:
        post = await self.repo.get_by_id(post_id)
        if not post:
            raise NotFoundError("Post not found")
        return post

    async def create_post(self, title: str, content: str, author: User) -> Post:
        return await self.repo.create(title=title, content=content, user_id=author.id)

    async def update_post(
        self, post_id: uuid.UUID, current_user: User, title: str | None, content: str | None
    ) -> Post:
        post = await self.get_post(post_id)
        if post.user_id != current_user.id:
            raise ForbiddenError()
        updates = {k: v for k, v in {"title": title, "content": content}.items() if v is not None}
        return await self.repo.update(post, **updates)

    async def delete_post(self, post_id: uuid.UUID, current_user: User) -> None:
        post = await self.get_post(post_id)
        if post.user_id != current_user.id:
            raise ForbiddenError()
        await self.repo.delete(post)
```

**Step 4: Commit**

```bash
git add app/services/
git commit -m "feat: add auth, user, and post services"
```

---

## Task 8: Dependencies & Main App

**Files:**
- Create: `app/core/dependencies.py`
- Create: `app/main.py`

**Step 1: Create `app/core/dependencies.py`**

```python
import uuid

from fastapi import Depends
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.exceptions import AuthError, NotFoundError
from app.core.security import decode_access_token
from app.db.base import get_db
from app.db.models.user import User
from app.repositories.user_repo import UserRepository

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")


async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db),
) -> User:
    user_id_str = decode_access_token(token)  # raises AuthError if invalid
    repo = UserRepository(db)
    user = await repo.get_by_id(uuid.UUID(user_id_str))
    if not user or not user.is_active:
        raise AuthError("User not found or inactive")
    return user
```

**Step 2: Create `app/main.py`**

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

from app.core.exceptions import AuthError, ConflictError, ForbiddenError, NotFoundError
from app.routers import auth, posts, users

app = FastAPI(title="FastAPI Server", version="1.0.0")

# --- Exception Handlers ---

@app.exception_handler(NotFoundError)
async def not_found_handler(request: Request, exc: NotFoundError):
    return JSONResponse(status_code=404, content={"detail": exc.detail})


@app.exception_handler(ForbiddenError)
async def forbidden_handler(request: Request, exc: ForbiddenError):
    return JSONResponse(status_code=403, content={"detail": exc.detail})


@app.exception_handler(AuthError)
async def auth_error_handler(request: Request, exc: AuthError):
    return JSONResponse(status_code=401, content={"detail": exc.detail})


@app.exception_handler(ConflictError)
async def conflict_handler(request: Request, exc: ConflictError):
    return JSONResponse(status_code=409, content={"detail": exc.detail})


# --- Routers ---
app.include_router(auth.router, prefix="/auth", tags=["auth"])
app.include_router(users.router, prefix="/users", tags=["users"])
app.include_router(posts.router, prefix="/posts", tags=["posts"])


@app.get("/health")
async def health():
    return {"status": "ok"}
```

**Step 3: Commit**

```bash
git add app/core/dependencies.py app/main.py
git commit -m "feat: add DI dependencies and main app with exception handlers"
```

---

## Task 9: Routers

**Files:**
- Create: `app/routers/__init__.py`
- Create: `app/routers/auth.py`
- Create: `app/routers/users.py`
- Create: `app/routers/posts.py`

**Step 1: Create `app/routers/auth.py`**

```python
from fastapi import APIRouter, Depends
from fastapi.security import OAuth2PasswordRequestForm
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.base import get_db
from app.schemas.token import Token
from app.schemas.user import UserCreate
from app.services.auth_service import AuthService

router = APIRouter()


@router.post("/register", response_model=Token, status_code=201)
async def register(body: UserCreate, db: AsyncSession = Depends(get_db)):
    return await AuthService(db).register(body.email, body.username, body.password)


@router.post("/login", response_model=Token)
async def login(form: OAuth2PasswordRequestForm = Depends(), db: AsyncSession = Depends(get_db)):
    return await AuthService(db).login(form.username, form.password)
```

> Note: `OAuth2PasswordRequestForm` uses `username` field for the email — this is an OAuth2 spec constraint. The form sends `username` and `password` as form data (not JSON).

**Step 2: Create `app/routers/users.py`**

```python
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.dependencies import get_current_user
from app.db.base import get_db
from app.db.models.user import User
from app.schemas.user import UserResponse, UserUpdate
from app.services.user_service import UserService

router = APIRouter()


@router.get("/me", response_model=UserResponse)
async def get_me(current_user: User = Depends(get_current_user)):
    return current_user


@router.patch("/me", response_model=UserResponse)
async def update_me(
    body: UserUpdate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    return await UserService(db).update(current_user, body.email, body.username)


@router.delete("/me", status_code=204)
async def delete_me(
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    await UserService(db).delete(current_user)
```

**Step 3: Create `app/routers/posts.py`**

```python
import uuid

from fastapi import APIRouter, Depends, Query
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.dependencies import get_current_user
from app.db.base import get_db
from app.db.models.user import User
from app.schemas.post import PostCreate, PostResponse, PostUpdate
from app.services.post_service import PostService

router = APIRouter()


@router.get("/", response_model=list[PostResponse])
async def list_posts(
    page: int = Query(1, ge=1),
    size: int = Query(20, ge=1, le=100),
    db: AsyncSession = Depends(get_db),
):
    return await PostService(db).list_posts(page, size)


@router.get("/{post_id}", response_model=PostResponse)
async def get_post(post_id: uuid.UUID, db: AsyncSession = Depends(get_db)):
    return await PostService(db).get_post(post_id)


@router.post("/", response_model=PostResponse, status_code=201)
async def create_post(
    body: PostCreate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    return await PostService(db).create_post(body.title, body.content, current_user)


@router.patch("/{post_id}", response_model=PostResponse)
async def update_post(
    post_id: uuid.UUID,
    body: PostUpdate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    return await PostService(db).update_post(post_id, current_user, body.title, body.content)


@router.delete("/{post_id}", status_code=204)
async def delete_post(
    post_id: uuid.UUID,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    await PostService(db).delete_post(post_id, current_user)
```

**Step 4: Run the server to verify it starts**

```bash
uvicorn app.main:app --reload
```

Expected: Server running at http://localhost:8000. Check http://localhost:8000/docs for Swagger UI.

**Step 5: Commit**

```bash
git add app/routers/
git commit -m "feat: add auth, users, and posts routers"
```

---

## Task 10: Tests — Setup & Auth

**Files:**
- Create: `tests/conftest.py`
- Create: `tests/test_auth.py`

**Step 1: Create `tests/conftest.py`**

```python
import asyncio
import pytest
import pytest_asyncio
from httpx import AsyncClient, ASGITransport
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.pool import StaticPool

from app.db.base import Base, get_db
from app.main import app

TEST_DATABASE_URL = "sqlite+aiosqlite:///:memory:"


@pytest_asyncio.fixture(scope="session")
async def engine():
    engine = create_async_engine(
        TEST_DATABASE_URL,
        connect_args={"check_same_thread": False},
        poolclass=StaticPool,
    )
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield engine
    await engine.dispose()


@pytest_asyncio.fixture()
async def db(engine):
    session_factory = async_sessionmaker(engine, expire_on_commit=False)
    async with session_factory() as session:
        yield session
        await session.rollback()


@pytest_asyncio.fixture()
async def client(db):
    async def override_get_db():
        yield db

    app.dependency_overrides[get_db] = override_get_db
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as ac:
        yield ac
    app.dependency_overrides.clear()
```

Install aiosqlite for in-memory SQLite tests:
```bash
pip install aiosqlite pytest-asyncio
```

Add `pytest.ini`:
```ini
[pytest]
asyncio_mode = auto
```

**Step 2: Create `tests/test_auth.py`**

```python
import pytest
from httpx import AsyncClient


async def test_register_success(client: AsyncClient):
    response = await client.post("/auth/register", json={
        "email": "test@example.com",
        "username": "testuser",
        "password": "secret123"
    })
    assert response.status_code == 201
    data = response.json()
    assert "access_token" in data
    assert data["token_type"] == "bearer"


async def test_register_duplicate_email(client: AsyncClient):
    payload = {"email": "dup@example.com", "username": "user1", "password": "pass"}
    await client.post("/auth/register", json=payload)
    payload["username"] = "user2"
    response = await client.post("/auth/register", json=payload)
    assert response.status_code == 409


async def test_login_success(client: AsyncClient):
    await client.post("/auth/register", json={
        "email": "login@example.com", "username": "loginuser", "password": "pass123"
    })
    response = await client.post("/auth/login", data={
        "username": "login@example.com", "password": "pass123"
    })
    assert response.status_code == 200
    assert "access_token" in response.json()


async def test_login_wrong_password(client: AsyncClient):
    await client.post("/auth/register", json={
        "email": "bad@example.com", "username": "baduser", "password": "correct"
    })
    response = await client.post("/auth/login", data={
        "username": "bad@example.com", "password": "wrong"
    })
    assert response.status_code == 401
```

**Step 3: Run tests**

```bash
pytest tests/test_auth.py -v
```

Expected: 4 PASS

**Step 4: Commit**

```bash
git add tests/
git commit -m "test: add conftest and auth endpoint tests"
```

---

## Task 11: Tests — Users & Posts

**Files:**
- Create: `tests/test_users.py`
- Create: `tests/test_posts.py`

**Step 1: Create `tests/test_users.py`**

```python
import pytest
from httpx import AsyncClient


async def _register_and_token(client: AsyncClient, email: str, username: str) -> str:
    r = await client.post("/auth/register", json={
        "email": email, "username": username, "password": "pass123"
    })
    return r.json()["access_token"]


async def test_get_me(client: AsyncClient):
    token = await _register_and_token(client, "me@test.com", "meuser")
    response = await client.get("/users/me", headers={"Authorization": f"Bearer {token}"})
    assert response.status_code == 200
    assert response.json()["email"] == "me@test.com"


async def test_get_me_unauthenticated(client: AsyncClient):
    response = await client.get("/users/me")
    assert response.status_code == 401


async def test_update_me(client: AsyncClient):
    token = await _register_and_token(client, "update@test.com", "updateuser")
    response = await client.patch(
        "/users/me",
        json={"username": "newname"},
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 200
    assert response.json()["username"] == "newname"


async def test_delete_me(client: AsyncClient):
    token = await _register_and_token(client, "del@test.com", "deluser")
    response = await client.delete("/users/me", headers={"Authorization": f"Bearer {token}"})
    assert response.status_code == 204
```

**Step 2: Create `tests/test_posts.py`**

```python
from httpx import AsyncClient


async def _register_and_token(client: AsyncClient, email: str, username: str) -> str:
    r = await client.post("/auth/register", json={
        "email": email, "username": username, "password": "pass123"
    })
    return r.json()["access_token"]


async def test_create_post(client: AsyncClient):
    token = await _register_and_token(client, "poster@test.com", "poster")
    response = await client.post(
        "/posts/",
        json={"title": "Hello", "content": "World"},
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 201
    assert response.json()["title"] == "Hello"


async def test_list_posts_public(client: AsyncClient):
    response = await client.get("/posts/")
    assert response.status_code == 200
    assert isinstance(response.json(), list)


async def test_get_post_not_found(client: AsyncClient):
    response = await client.get("/posts/00000000-0000-0000-0000-000000000000")
    assert response.status_code == 404


async def test_update_post_wrong_owner(client: AsyncClient):
    token1 = await _register_and_token(client, "owner@test.com", "owner")
    token2 = await _register_and_token(client, "other@test.com", "other")

    create = await client.post(
        "/posts/",
        json={"title": "Mine", "content": "Only mine"},
        headers={"Authorization": f"Bearer {token1}"}
    )
    post_id = create.json()["id"]

    response = await client.patch(
        f"/posts/{post_id}",
        json={"title": "Stolen"},
        headers={"Authorization": f"Bearer {token2}"}
    )
    assert response.status_code == 403


async def test_delete_post_owner(client: AsyncClient):
    token = await _register_and_token(client, "del2@test.com", "del2user")
    create = await client.post(
        "/posts/",
        json={"title": "Delete me", "content": "Bye"},
        headers={"Authorization": f"Bearer {token}"}
    )
    post_id = create.json()["id"]
    response = await client.delete(
        f"/posts/{post_id}",
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 204
```

**Step 3: Run all tests**

```bash
pytest tests/ -v
```

Expected: All tests PASS

**Step 4: Commit**

```bash
git add tests/
git commit -m "test: add user and post endpoint tests"
```

---

## Task 12: Final Verification

**Step 1: Run full test suite**

```bash
pytest tests/ -v --tb=short
```

Expected: All tests PASS, no warnings.

**Step 2: Start server and verify Swagger docs**

```bash
uvicorn app.main:app --reload
```

Open http://localhost:8000/docs — verify all endpoints are listed with correct schemas.

**Step 3: Manual smoke test via curl**

```bash
# Register
curl -X POST http://localhost:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"smoke@test.com","username":"smokeuser","password":"test123"}'

# Login
curl -X POST http://localhost:8000/auth/login \
  -d "username=smoke@test.com&password=test123"

# Use returned token for protected routes
TOKEN="<paste token here>"
curl http://localhost:8000/users/me -H "Authorization: Bearer $TOKEN"
```

**Step 4: Final commit**

```bash
git add .
git commit -m "chore: final verification and cleanup"
```
