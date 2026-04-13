# Copilot Multi Agents

This repository contains a multi-agent system built on top of GitHub Copilot, designed to collaboratively solve complex software development tasks. Each agent has a specific role, and they work together under the coordination of an orchestrator agent.

It is heavily inspired by the [coordinated-agent-team](https://github.com/q3ok/coordinated-agent-team) repository, but skimmed down to a more minimal set of agents and responsibilities, and with a focus on software development tasks.

## Todo Application

This repository includes a modern todo application built with a FastAPI backend and React + TypeScript frontend.

### Architecture

The application follows a clean separation of concerns:

```
┌─────────────────────────────────────────────┐
│   Frontend (React + TypeScript)             │
│   - Vite development server                 │
│   - Tailwind CSS styling                    │
│   - Jest + React Testing Library            │
└────────────────┬────────────────────────────┘
                 │ HTTP/REST
┌────────────────▼────────────────────────────┐
│   Backend (FastAPI)                         │
│   - SQLAlchemy ORM                          │
│   - SQLite database                         │
│   - pytest test suite                       │
└─────────────────────────────────────────────┘
```

### Features

- ✨ Full CRUD operations on todos
- 📝 Create todos with title and description
- ✏️ Edit existing todos inline
- ✅ Mark todos as complete/incomplete
- 🗑️ Delete todos
- 📱 Responsive design for desktop and mobile
- 🔄 Real-time API integration
- ✓ Comprehensive test coverage

### Quick Start

#### Backend Setup

```bash
cd app/backend

# Install dependencies
pip install -e .
pip install -e ".[dev]"

# Run tests
pytest

# Start the development server
uvicorn src.main:app --reload --port 8000
```

Backend will be available at `http://localhost:8000`

API Documentation:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

#### Frontend Setup

```bash
cd app/frontend

# Install dependencies
npm install

# Run tests
npm test

# Start the development server
npm run dev
```

Frontend will be available at `http://localhost:5173`

### Project Structure

```
.
├── app/
│   ├── backend/
│   │   ├── src/
│   │   │   ├── main.py           # FastAPI application setup
│   │   │   ├── models.py         # SQLAlchemy ORM + Pydantic schemas
│   │   │   ├── database.py       # Database connection and CRUD
│   │   │   ├── config.py         # Configuration settings
│   │   │   └── routers/
│   │   │       └── todos.py      # Todo API routes
│   │   ├── tests/                # Pytest test suite
│   │   ├── pyproject.toml        # Backend dependencies
│   │   └── README.md             # Backend documentation
│   └── frontend/
│       ├── src/
│       │   ├── App.tsx           # Root component
│       │   ├── components/       # React components
│       │   ├── services/         # API client
│       │   └── types/            # TypeScript definitions
│       ├── tests/                # Jest test suite
│       ├── package.json          # Frontend dependencies
│       ├── vite.config.ts        # Vite configuration
│       ├── tailwind.config.js    # Tailwind CSS config
│       └── README.md             # Frontend documentation
└── README.md                     # This file
```

### API Endpoints

- `GET /todos` - List all todos
- `POST /todos` - Create a new todo
- `GET /todos/{id}` - Get a single todo
- `PUT /todos/{id}` - Update a todo
- `DELETE /todos/{id}` - Delete a todo
- `GET /health` - Health check

### Development

Both backend and frontend support hot-reload during development:

```bash
# Terminal 1: Backend
cd app/backend
uvicorn src.main:app --reload

# Terminal 2: Frontend
cd app/frontend
npm run dev
```

### Testing

```bash
# Backend tests
cd app/backend
pytest -v

# Frontend tests
cd app/frontend
npm test
```

### Environment Variables

#### Backend
Create `app/backend/.env`:
```
DATABASE_URL=sqlite:///./todos.db
```

#### Frontend
Create `app/frontend/.env`:
```
VITE_API_URL=http://localhost:8000
```

### Technology Stack

**Backend:**
- FastAPI - Modern Python web framework
- SQLAlchemy - Python ORM
- SQLite - Lightweight database
- pytest - Testing framework
- uv - Python package manager

**Frontend:**
- React 18 - UI library
- TypeScript - Type-safe JavaScript
- Vite - Build tool and dev server
- Tailwind CSS - Utility-first CSS framework
- Jest - JavaScript testing framework
- React Testing Library - Component testing library