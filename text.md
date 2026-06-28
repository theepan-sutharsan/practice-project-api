# New Project Scaffold Prompt

Copy everything below the line and paste into a new Cursor chat. Attach or paste your entity/routes `.md` file at the bottom.

---

Build a new full-stack CRUD application using the same architecture, tech stack, and code patterns as my reference project (Flask API + Next.js client). I will provide a separate markdown file with entity definitions, fields, relationships, and API routes — use that as the source of truth for domain logic. Do not invent entities or endpoints beyond what that file specifies.

---

## Repository layout

Two top-level folders (separate repos or monorepo):

```
project-root/
├── api/          # Flask REST API
└── client/       # Next.js admin + role-based frontend
```

---

## API — tech stack

- Python 3.12+
- Flask 3.x (application factory pattern)
- Flask-SQLAlchemy + SQLAlchemy 2.x
- MySQL via PyMySQL (`mysql+pymysql://...`)
- python-dotenv for config
- Flask-JWT-Extended for auth (Bearer tokens)
- flask-cors enabled in `run.py`
- gunicorn in requirements (production)

---

## API — folder structure & patterns

```
api/
├── .env / .env.example
├── requirements.txt
├── run.py                      # create_app(), CORS, db.create_all()
└── app/
    ├── __init__.py             # create_app() factory, JWT user lookup, error handlers, register_blueprints()
    ├── config.py               # Config class loading env vars (DB_*, JWT_*)
    ├── extensions.py           # shared db + jwt instances
    ├── utils.py                # shared helpers (e.g. utc_now)
    ├── middleware.py           # roles_required(*roles) decorator using verify_jwt_in_request + current_user
    ├── models/
    │   └── {entity}_model.py   # SQLAlchemy model + to_dict()
    ├── controllers/
    │   └── {entity}_controller.py
    └── routes/
        ├── __init__.py         # register_blueprints(app)
        └── {entity}_routes.py  # Blueprint with url_prefix="/api/{entities}"
```

### Per-entity API conventions

**Model (`{entity}_model.py`)**

- `__tablename__` plural snake_case
- `id` = Integer PK, autoincrement
- `created_at` = DateTime, default `utc_now`
- `to_dict()` serializes all fields (dates as `.isoformat()`)

**Controller (`{entity}_controller.py`)**

- Private helpers: `_validate_{entity}_payload(data, entity_id=None)`, field parsers as needed
- Validation returns list of error strings → `{"errors": [...]}` with 400
- Single-field / business errors → `{"error": "..."}` with appropriate status
- CRUD functions: `create_{entity}`, `get_{entities}`, `get_{entity}`, `update_{entity}`, `delete_{entity}`
- Success responses:
  - Create 201: `{"message": "...", "{entity}": {...}}`
  - Read list 200: `{"{entities}": [...]}`
  - Read one 200: `{"{entity}": {...}}`
  - Update 200: `{"message": "...", "{entity}": {...}}`
  - Delete 200: `{"message": "..."}`
- Not found 404: `{"error": "{Entity} not found."}`
- Always `db.session.rollback()` in except blocks
- Check unique constraints in validation before insert/update

**Routes (`{entity}_routes.py`)**

- Blueprint: `Blueprint("{entities}", __name__, url_prefix="/api/{entities}")`
- Thin route handlers — delegate to controller only
- Protect routes with `@roles_required(...)` per my spec (roles: admin, lecturer, student, etc.)

**Auth (`/api/auth`)**

- POST `/register` — email, password, role (default "student")
- POST `/login` — returns `access_token` + `user` object
- User model with hashed password (`set_password` / `check_password`)

**App factory**

- Import all models before `db.create_all()`
- JWT `@user_lookup_loader` loads User by `sub` claim
- Global error handlers for DB connection failures (OperationalError, ProgrammingError)

---

## Client — tech stack

- Next.js 16 (App Router)
- React 19 + TypeScript
- Tailwind CSS 4
- shadcn/ui components (`@/components/ui/*`)
- axios via shared `@/lib/api-client`
- react-hook-form + zod (`@hookform/resolvers/zod`)
- sonner for toast notifications
- lucide-react icons
- next-themes (dark/light)
- @tanstack/react-table for advanced list views (optional per entity)

---

## Client — folder structure & patterns

```
client/
├── app/
│   ├── layout.tsx              # ThemeProvider, AuthProvider, Toaster
│   ├── page.tsx                # public landing
│   ├── auth/
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── admin/
│   │   ├── layout.tsx          # sidebar, role-gated shell (admin/lecturer)
│   │   ├── dashboard/page.tsx
│   │   └── {entities}/
│   │       ├── page.tsx        # list
│   │       ├── new/page.tsx    # create
│   │       └── [id]/
│   │           ├── page.tsx    # detail/view
│   │           └── edit/page.tsx
│   └── {role}/                 # e.g. students/ for student portal
│       ├── layout.tsx
│       └── ...
├── components/
│   ├── ui/                     # shadcn primitives
│   └── auth-guard.tsx          # AuthenticatedRoute, GuestRoute
├── providers/
│   └── auth-provider.tsx       # login/register/logout, localStorage token+user
├── lib/
│   ├── api-client.ts           # axios instance + Bearer interceptor
│   └── utils.ts                # cn() helper
├── types/
│   └── {entity}.ts             # TypeScript types matching API to_dict()
├── services/
│   └── {entity}.ts             # typed API calls (get/create/update/delete)
└── sections/
    └── {entity}/
        ├── {entity}-new-edit-form.tsx   # react-hook-form + zod + Card UI
        ├── columns.tsx                  # (if using DataTable)
        ├── data-table*.tsx              # (if using TanStack Table)
        └── view/
            ├── {entity}-list-view.tsx
            ├── {entity}-create-view.tsx
            ├── {entity}-edit-view.tsx
            └── {entity}-profile-view.tsx
```

### Client conventions

**Pages (`app/.../page.tsx`)**

- Server components by default
- Wrap content in `<AuthenticatedRoute allowedRoles={[...]}>` with page title + description header
- Import view components from `@/sections/{entity}/view/*` — keep pages thin

**Services (`services/{entity}.ts`)**

- Import `apiClient` from `@/lib/api-client`
- Export typed async functions: `get{Entities}`, `get{Entity}`, `create{Entity}`, `update{Entity}`, `delete{Entity}`
- Export `Create{Entity}Payload` / `Update{Entity}Payload` interfaces
- Match API response shapes exactly (`{ entities: Entity[] }`, `{ entity: Entity }`, etc.)

**Types (`types/{entity}.ts`)**

- Mirror API `to_dict()` field names (snake_case)

**Views (`sections/`)**

- `"use client"` on all interactive views
- List view: fetch on mount, table UI, delete confirmation Dialog, toast on success/error
- Form: zod schema (camelCase form fields) → map to snake_case API payload on submit
- Use shadcn Card, Field, Input, Button, Calendar/Popover for dates
- Redirect with `useRouter()` after create/update

**Auth**

- `apiClient` attaches `Authorization: Bearer {token}` from localStorage
- `AuthProvider` stores token + user in localStorage
- `AuthenticatedRoute` redirects unauthenticated users to `/auth/login`
- `GuestRoute` redirects logged-in users to role-appropriate dashboard
- Role-based sidebar links filtered by `user.role`

**UI style**

- Admin pages: heading (`text-3xl font-extrabold`), muted subtitle, bordered card containers
- Consistent action buttons: Eye (view), Pencil (edit), Trash2 (delete)
- Mobile-responsive admin sidebar with collapse + mobile drawer

---

## Environment

**API `.env`**

```
DB_USER, DB_PASSWORD, DB_HOST, DB_NAME
JWT_SECRET_KEY, JWT_ACCESS_TOKEN_EXPIRES_MINUTES
FLASK_DEBUG
```

**Client `.env.local`**

```
NEXT_PUBLIC_API_URL=http://127.0.0.1:5000
```

---

## What to deliver

1. Full API scaffold for every entity in my spec (model, controller, routes, blueprint registration)
2. Auth endpoints + User model (if not already in spec, include minimal JWT auth)
3. Full client scaffold: types, services, sections, and admin pages for each entity
4. Role-based route protection matching my spec
5. `.env.example` files for both api and client
6. README with setup steps (venv, pip install, mysql create database, npm install, run commands)

---

## Rules

- Follow the patterns above exactly — same naming, response shapes, file layout, and separation of concerns
- Do not refactor into different patterns (no NestJS, no Prisma, no tRPC, no Redux, no server actions for CRUD unless specified)
- Minimize scope: implement only what my entity/routes markdown defines
- Match existing error response format (`errors` array vs single `error` string)
- Keep route handlers thin; business logic lives in controllers
- Keep Next.js pages thin; UI logic lives in `sections/`

---

## Entity & route specification

<!-- yours -->
