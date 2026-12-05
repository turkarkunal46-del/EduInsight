# EduInsight AI

Clean, modular full-stack foundation for **EduInsight AI**.

## Project Structure

```text
EduInsight-AI/
├── frontend/          # React + Vite (JavaScript + CSS)
├── backend/           # Node.js + Express (ES Modules)
├── .gitignore
└── README.md
```

## Getting Started

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

Runs on `http://localhost:5000` (configurable via `PORT` in `backend/.env`).

Available endpoints:
- `GET /` — Welcome message
- `GET /api/health` — Health check status

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Runs on `http://localhost:5173`.
# EduInsight
