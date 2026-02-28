# CLAUDE.md — Dash Appraisals

## Project Overview

Dash Appraisals is a full-stack web application for a property appraisal business serving the metro Atlanta, Georgia area. It features a React landing page with service information, team bios, service areas, and a contact form, backed by a FastAPI + MongoDB API.

## Architecture

```
Dash-Appraisals/
├── backend/              # FastAPI backend
│   ├── server.py         # Main app — routes, models, MongoDB connection
│   └── external_integrations/  # Placeholder for third-party integrations
├── frontend/             # React 19 SPA (Create React App)
│   ├── src/
│   │   ├── App.js        # Root component — state-based page routing
│   │   ├── App.css       # Custom animations, glass effects, scrollbar styles
│   │   ├── components.js # ALL UI components in a single file
│   │   ├── index.js      # React entry point
│   │   └── index.css     # Tailwind directives + base styles
│   ├── public/index.html # HTML shell (includes PostHog analytics)
│   ├── package.json      # Dependencies and scripts
│   ├── tailwind.config.js
│   └── postcss.config.js
├── tests/                # Python test directory (empty — __init__.py only)
├── scripts/
│   └── update-and-start.sh  # Supervisor-based dev restart script
├── Dockerfile            # 3-stage production build (Node → Python → Nginx Alpine)
├── entrypoint.sh         # Production: runs Uvicorn + Nginx
├── nginx.conf            # Reverse proxy: / → React, /api → FastAPI:8001
├── requirements.txt      # Python dependencies
├── .env.example          # Environment variable template
└── .devcontainer/        # Dev container setup (Code Server, MongoDB, Supervisor)
```

## Tech Stack

| Layer      | Technology                                                    |
| ---------- | ------------------------------------------------------------- |
| Frontend   | React 19, Tailwind CSS 3, Framer Motion 12, Axios             |
| Backend    | FastAPI, Uvicorn, Pydantic                                    |
| Database   | MongoDB (Motor async driver)                                  |
| Proxy      | Nginx (port 8080)                                             |
| Deployment | Docker multi-stage build (Node 20 → Python 3.11 → Nginx Alpine) |

## Backend

### Entry Point

`backend/server.py` — single-file FastAPI app.

### Models

- **StatusCheck** — `id` (UUID), `client_name` (str), `timestamp` (datetime)
- **StatusCheckCreate** — `client_name` (str)

### API Routes

All routes are prefixed with `/api`:

| Method | Path          | Description                  |
| ------ | ------------- | ---------------------------- |
| GET    | `/api/`       | Health check ("Hello World") |
| POST   | `/api/status` | Create a status check        |
| GET    | `/api/status` | List all status checks       |

### Database

MongoDB via `motor.motor_asyncio.AsyncIOMotorClient`. Connection configured through environment variables `MONGO_URL` and `DB_NAME`. The client is closed on app shutdown.

### Middleware

CORS is wide open (all origins, methods, headers) — suitable for development only.

### Environment Variables (Backend)

| Variable   | Purpose                    |
| ---------- | -------------------------- |
| `MONGO_URL` | MongoDB connection string  |
| `DB_NAME`  | MongoDB database name      |

See `.env.example` for additional variables: `SUPABASE_URL`, `SUPABASE_KEY`, `FRONTEND_URL`, `MOCK_AUTH`.

## Frontend

### Framework

React 19 with Create React App. No TypeScript.

### Routing

State-based routing in `App.js` via `currentPage` / `setCurrentPage` — NOT using react-router-dom (though it's installed). Pages: `home`, `services`, `about`, `areas`, `contact`.

### Components

All components live in `frontend/src/components.js` as named exports:

| Component         | Purpose                                          |
| ----------------- | ------------------------------------------------ |
| `Navigation`      | Fixed top nav with mobile hamburger menu         |
| `HeroSection`     | Landing hero with animated logo and CTA          |
| `TapeMeasure`     | Interactive animated measurement tool            |
| `ServicesSection`  | 3 service cards (Residential, Commercial, Consulting) |
| `AboutSection`    | Team member cards with bios and contact info     |
| `AreasSection`    | Service area grid (8 Georgia counties)           |
| `ContactSection`  | Contact form + company info cards                |
| `Footer`          | Company info, quick links, contact details       |

### Styling

- **Tailwind CSS 3** — utility-first, configured to scan `src/**/*.{js,jsx,ts,tsx}`
- **Custom CSS** (`App.css`) — animations (fadeIn, extend, pulse, float), glass morphism, gradient text, shine hover effects, custom scrollbar
- **Accessibility** — focus states, high-contrast mode, reduced-motion support

### Key Libraries

- **framer-motion** — animations, scroll effects, viewport-triggered transitions
- **axios** — HTTP client (installed, not yet wired up to backend)

### Frontend Scripts

```bash
cd frontend
yarn start      # Dev server on port 3000
yarn build      # Production build
yarn test       # Run tests
```

## Development Setup

### Prerequisites

- Node.js 18+ with Yarn
- Python 3.11+
- MongoDB

### Local Development

1. Copy `.env.example` to `.env` in the project root and in `backend/`
2. Set `MONGO_URL` and `DB_NAME` environment variables
3. Install and start:

```bash
# Backend
cd backend
pip install -r ../requirements.txt
uvicorn server:app --host 0.0.0.0 --port 8001 --reload

# Frontend (separate terminal)
cd frontend
yarn install
yarn start
```

### Dev Container

The `.devcontainer/` directory provides a full environment with MongoDB, Code Server, and Supervisor managing backend + frontend processes. Ports: 3000 (frontend), 8001 (backend), 8080 (nginx), 27017 (MongoDB).

### Restart Script

`scripts/update-and-start.sh` — kills ports 3000/8001, reinstalls dependencies (Poetry for backend, Yarn for frontend), restarts via Supervisor.

## Docker / Production

### Build

```bash
docker build --build-arg FRONTEND_ENV="KEY1=val1,KEY2=val2" -t dash-appraisals .
```

The 3-stage Dockerfile:
1. Builds React app (Node 20)
2. Prepares Python backend (Python 3.11)
3. Combines into Nginx Alpine with Uvicorn

### Run

```bash
docker run -p 8080:8080 \
  -e MONGO_URL=mongodb://... \
  -e DB_NAME=dash_appraisals \
  dash-appraisals
```

`entrypoint.sh` starts Uvicorn on port 8001, waits 30s for readiness, then starts Nginx on port 8080. Signal handling ensures clean shutdown.

### Nginx Routing

- `/` → React static files (`/usr/share/nginx/html`)
- `/api/*` → Proxied to FastAPI on `127.0.0.1:8001`
- SPA fallback: all unmatched routes serve `index.html`

## Testing

### Python

```bash
pytest                    # Run tests
pytest --cov             # With coverage
```

Tools available in `requirements.txt`: pytest, pytest-cov, pytest-mock, black, flake8, mypy, isort.

### Frontend

```bash
cd frontend && yarn test
```

### Linting & Formatting

```bash
# Python
black backend/            # Format
flake8 backend/           # Lint
mypy backend/             # Type check
isort backend/            # Sort imports

# JavaScript
cd frontend && npx eslint src/
```

## Conventions

- **Backend**: Single `server.py` file pattern. Pydantic models defined inline. Async MongoDB operations via Motor.
- **Frontend**: All components in one file (`components.js`). State-based routing (no react-router). Tailwind for styling. Framer Motion for all animations.
- **Commit messages**: Short, descriptive summaries.
- **No TypeScript** in the frontend — plain JavaScript with JSX.
- **Environment variables**: Use `.env` files; never commit secrets. `REACT_APP_` prefix for frontend env vars.

## Common Tasks

| Task                     | Command                                              |
| ------------------------ | ---------------------------------------------------- |
| Start backend (dev)      | `cd backend && uvicorn server:app --reload --port 8001` |
| Start frontend (dev)     | `cd frontend && yarn start`                          |
| Build frontend           | `cd frontend && yarn build`                          |
| Run Python tests         | `pytest`                                             |
| Run frontend tests       | `cd frontend && yarn test`                           |
| Format Python code       | `black backend/`                                     |
| Lint Python code         | `flake8 backend/`                                    |
| Type check Python        | `mypy backend/`                                      |
| Docker build             | `docker build -t dash-appraisals .`                  |
| Full dev restart         | `bash scripts/update-and-start.sh`                   |
