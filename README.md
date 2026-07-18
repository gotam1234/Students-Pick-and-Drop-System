# Student Registration Module
**SafeX Solutions — Student Pick-and-Drop System | Group 86 | Week 2**

This is the **Student Registration Module**: the flow where a parent enrolls
their child in the pick-and-drop service and assigns them to a route and stop.
It follows the tech stack and API/DB conventions agreed in the group's
*Team Development Guidelines* (React frontend, Django + DRF backend,
PostgreSQL, REST under `/api/...`).

```
student-registration-module/
├── backend/     Django + DRF API (registration app)
├── frontend/    React (Vite) registration UI
└── README.md
```

## 1. Backend setup (Django + DRF)

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt

# Optional: connect to the shared PostgreSQL DB (matches team schema).
# If these are not set, the app falls back to SQLite automatically —
# handy for solo development before the shared DB is ready.
export DB_NAME=pickdrop_db
export DB_USER=postgres
export DB_PASSWORD=yourpassword
export DB_HOST=localhost
export DB_PORT=5432

python manage.py migrate
python manage.py createsuperuser   # optional, for /admin/
python manage.py runserver 8000
```

API will be live at `http://127.0.0.1:8000/api/registration/`.

### Seeding demo routes/stops
The Routes and Stops tables are owned by other members' modules; while
developing standalone, seed a couple of rows so the form has something to
show:

```bash
python manage.py shell -c "
from registration.models import Route, Stop
r = Route.objects.create(route_name='Route A - Gulshan', start_location='Gulshan', end_location='School')
Stop.objects.create(stop_name='Gulshan Chowrangi', latitude=24.9184, longitude=67.0827, route=r)
"
```

## 2. Frontend setup (React + Vite)

```bash
cd frontend
npm install
cp .env.example .env      # points the app at the local API
npm run dev
```

App runs at `http://localhost:3000`.

## 3. API Endpoints

| Method | Endpoint                                | Description                          |
|--------|------------------------------------------|---------------------------------------|
| GET    | `/api/registration/routes/`               | List available routes                |
| GET    | `/api/registration/stops/?route=<id>`     | List stops for a route                |
| GET    | `/api/registration/students/`             | List registered students (searchable via `?search=`) |
| POST   | `/api/registration/students/`             | Register a new student                |
| GET    | `/api/registration/students/<id>/`        | Retrieve one student                  |
| PUT/PATCH | `/api/registration/students/<id>/`     | Update a student's details            |
| DELETE | `/api/registration/students/<id>/`        | Remove a student from the service     |
| GET    | `/api/registration/students/count/`       | Total registered count                |

Example request:

```bash
curl -X POST http://127.0.0.1:8000/api/registration/students/ \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "Ali Khan",
    "parent_name": "Ahmed Khan",
    "parent_phone": "03001234567",
    "address": "House 12, Gulshan",
    "route": 1,
    "stop": 1
  }'
```

## 4. Integration notes for the team

- `Students` table matches the schema in the Team Guidelines exactly:
  `id, full_name, parent_name, parent_phone, address, route_id, stop_id, created_at`.
- `Route`/`Stop` models here are **minimal stand-ins** for the models the
  Routes Management and Stops Management modules will build — same `id`
  scheme, so this module can point at the shared tables directly once
  they're merged, with no data migration needed.
- All endpoints live under `/api/registration/...`, consistent with the
  group's API standard.
- No changes were made to any shared settings other than registering this
  app, its URLs, DRF/CORS/django-filter, and the DB env-var switch — safe
  to merge without touching other members' modules.

## 5. Documentation

See [`DOCUMENTATION.md`](./DOCUMENTATION.md) for what was built, how it
works, and how to demo it.
