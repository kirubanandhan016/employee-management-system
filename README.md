# PeoplePulse EMS — Enterprise Employee Management System

A full-stack, production-style **Employee Management System (EMS)** built with **Python FastAPI**, **PostgreSQL**, **SQLAlchemy 2.0**, **Alembic**, and **React (Vite + Tailwind CSS)**.

---

## 1. Key Features & Role-Based Access Control (RBAC)

### User Roles
| Capability | Admin | HR Manager | Employee |
| :--- | :---: | :---: | :---: |
| User role management (`/users`) | Full | — | — |
| Employee directory CRUD, search, filter, deactivate, delete | Full | Full | Self only |
| Department CRUD & employee assignment | Full | Full | Read directory |
| Daily check-in / check-out & attendance history | All | All | Self only |
| Leave application & cancellation | All | All | Self only |
| Leave approval / rejection | Full | Full | — |
| Salary record creation & updates | Full | Full | — |
| Salary record deletion | Full | — | — |
| View salary records & summaries | All | All | Self only |
| Analytics dashboard | Company-wide | Company-wide | Personal KPIs |

### Security Highlights
- **Argon2id** password hashing via `argon2-cffi` (salted, memory-hard, Python 3.12+ native).
- **JWT Bearer** authentication (`PyJWT`) with expiration and role claims.
- Public `/auth/register` always enforces `employee` role (prevents privilege escalation).
- Strict response schemas (`UserResponse`) never expose `hashed_password`.
- Server-side `net_salary` computation (`basic_salary + allowances - deductions >= 0`).

---

## 2. System Architecture & Folder Structure

```text
employee_mangement/
├── backend/
│   ├── alembic/                 # Database migrations
│   │   └── versions/
│   ├── app/
│   │   ├── core/                # Config, Argon2/JWT security, exception handlers
│   │   ├── dependencies/        # Auth & RBAC FastAPI dependencies
│   │   ├── models/              # SQLAlchemy 2.0 ORM models (6 tables)
│   │   ├── routers/             # REST API routers (/api/v1/*)
│   │   ├── schemas/             # Pydantic v2 validation & response schemas
│   │   ├── services/            # Business logic & pagination layer
│   │   ├── database.py          # Engine & session lifecycle
│   │   ├── main.py              # FastAPI app, CORS, lifespan seeder
│   │   └── seed.py              # Idempotent demo data seeder
│   ├── tests/                   # Pytest integration & RBAC test suite
│   ├── alembic.ini
│   ├── Dockerfile
│   ├── pytest.ini
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/          # Reusable UI (DataTable, Charts, Modal, ConfirmDialog)
│   │   ├── context/             # AuthContext
│   │   ├── hooks/               # useAuth, useDebounce
│   │   ├── layouts/             # Responsive Sidebar + Header layout
│   │   ├── pages/               # Admin, HR, Employee dashboards & CRUD pages
│   │   └── services/            # Axios client & API modules
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── .env.example
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 3. Database Entity-Relationship Diagram

```mermaid
erDiagram
    users ||--o| employees : "links_to"
    departments ||--o{ employees : "contains"
    employees ||--o{ attendance : "logs"
    employees ||--o{ leave_requests : "submits"
    users ||--o{ leave_requests : "reviews"
    employees ||--o{ salary_records : "receives"
    users ||--o{ salary_records : "creates"

    users {
        int id PK
        string email UK
        string full_name
        string hashed_password
        enum role
        bool is_active
    }

    departments {
        int id PK
        string name UK
        string code UK
        text description
        int manager_id FK
    }

    employees {
        int id PK
        int user_id FK
        string employee_code UK
        string first_name
        string last_name
        string email UK
        int department_id FK
        string job_title
        enum employment_type
        enum status
        date hire_date
        numeric base_salary
    }

    attendance {
        int id PK
        int employee_id FK
        date date
        datetime check_in
        datetime check_out
        enum status
        numeric work_hours
    }

    leave_requests {
        int id PK
        int employee_id FK
        enum leave_type
        date start_date
        date end_date
        int days_count
        enum status
        int reviewed_by FK
    }

    salary_records {
        int id PK
        int employee_id FK
        int pay_month
        int pay_year
        numeric basic_salary
        numeric allowances
        numeric deductions
        numeric net_salary
        enum payment_status
    }
```

---

## 4. Quick Start with Docker Compose

1. Copy the root environment template:
   ```bash
   cp .env.example .env
   ```
2. Edit `.env` and replace `POSTGRES_PASSWORD` and `SECRET_KEY` with unique random values. Use a hex database password so the PostgreSQL URL is valid without additional URL encoding. Demo seeding is disabled by default.
3. Build and launch PostgreSQL, FastAPI (with Alembic migrations), and React:
   ```bash
   docker compose up --build
   ```
4. Access the services:
   - **Frontend App**: http://localhost:3000
   - **Swagger / OpenAPI Docs**: http://localhost:8000/docs
   - **ReDoc**: http://localhost:8000/redoc
   - **Health Check**: http://localhost:8000/health

---

## 5. Local Development Setup (Without Docker)

### Backend
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Update DATABASE_URL in backend/.env to point to your PostgreSQL database
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

### Frontend
```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```
The React app runs at http://localhost:5173.

---

## 6. Running Automated Tests

```bash
cd backend
pytest
```
Tests run against an isolated in-memory SQLite database with foreign keys enabled and verify:
- Registration, JWT login, logout, password change, and Admin user role management
- Employee CRUD, search, filters, pagination, deactivation, and deletion
- Department CRUD, employee assignment, and safe-delete conflict protection (`409`)
- Attendance check-in/out, duplicate prevention, hours calculation, and reporting
- Leave application, date & overlap validation, cancellation, and HR/Admin approvals
- Salary calculation (`net_salary`), duplicate pay-period blocking, and strict RBAC privacy
- Role-scoped dashboard analytics

---

## 7. Optional Demo Data

Demo seeding is disabled by default. To enable it for a local portfolio demo, set `SEED_DEMO_DATA=true` and provide three unique, private values in the root `.env` file: `DEMO_ADMIN_PASSWORD`, `DEMO_HR_PASSWORD`, and `DEMO_EMPLOYEE_PASSWORD`. The seeder hashes these values with Argon2id. Do not reuse real passwords, publish demo credentials, or enable demo seeding in a public deployment.

---

## 8. Core REST API Endpoints (`/api/v1`)

- **Auth**: `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`, `POST /auth/change-password`
- **Users (Admin)**: `GET /users`, `POST /users`, `PATCH /users/{user_id}`
- **Departments**: `GET /departments`, `GET /departments/{id}`, `POST /departments`, `PUT /departments/{id}`, `DELETE /departments/{id}`, `POST /departments/{id}/assign-employees`
- **Employees**: `GET /employees/me`, `PATCH /employees/me`, `GET /employees`, `POST /employees`, `GET /employees/{id}`, `PUT /employees/{id}`, `POST /employees/{id}/deactivate`, `DELETE /employees/{id}`
- **Attendance**: `POST /attendance/check-in`, `POST /attendance/check-out`, `POST /attendance`, `GET /attendance`, `GET /attendance/report`
- **Leaves**: `POST /leaves`, `GET /leaves`, `PATCH /leaves/{id}/review`, `POST /leaves/{id}/cancel`
- **Salaries**: `GET /salaries/summary`, `GET /salaries`, `POST /salaries`, `PUT /salaries/{id}`, `DELETE /salaries/{id}`
- **Dashboard**: `GET /dashboard/overview`


## Engineering documentation

- [System architecture](docs/ARCHITECTURE.md)
- [Database ER diagram](docs/ER_DIAGRAM.md)
- [API request examples](docs/API_EXAMPLES.md)
- Swagger/OpenAPI: `http://localhost:8000/docs` after starting the stack.
- Root, backend, and frontend environment templates are provided as `.env.example` files. Copy the relevant template and replace placeholders locally; never commit secrets.
- Backend tests: run `pytest` from `backend/`; see the test suite and CI workflow.

## Screenshots and deployment

A verified public deployment URL and real screenshots are not documented yet. Capture the Admin, HR, and Employee views plus Swagger UI using seeded demo data only. Never expose real employee or salary information. Store approved images under `docs/screenshots/` and add a public URL only after deploying and verifying both frontend and backend health.
