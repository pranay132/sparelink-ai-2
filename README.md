# SPARELINK AI 2.0

Enterprise-oriented metro spare-parts and emergency procurement starter.

## Stack
- Frontend: Next.js (App Router), TypeScript, Tailwind CSS
- Backend: FastAPI, SQLAlchemy
- Database: PostgreSQL via Docker Compose

> The included inventory and request records are DEMO DATA. No official Nagpur Metro system is connected.

## Run in GitHub Codespaces

Open this repository in Codespaces, then in the terminal:

```bash
cp .env.example .env
docker compose up --build
```

- Frontend: forwarded port 3000
- API docs: forwarded port 8000/docs
- PostgreSQL: port 5432 (keep private)

If Codespaces does not automatically open ports, use the **Ports** tab and set ports 3000 and 8000 to **Private** unless you intentionally want to share them.

## Local development without Docker

Backend:
```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Frontend:
```bash
cd frontend
npm install
npm run dev
```

The Next.js API proxy uses `http://localhost:8000` by default for local development. In Docker Compose it routes internally to the backend service.

## Next implementation milestones
1. Replace demo records with database-backed CRUD.
2. Add authentication and role-based authorization.
3. Add supplier onboarding, quotation workflow and audit logs.
4. Implement AI-assisted search with human-reviewed compatibility results.
5. Integrate official data only through approved APIs and credentials.

## Security
- Never commit `.env`, API keys, passwords, or production credentials.
- Do not use real operational data until access and security requirements are approved.
- Keep database ports private in Codespaces.
