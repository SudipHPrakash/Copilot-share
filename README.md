# Streamlit → API + React + SQLite (End-to-end migration scaffold)

This repository is an **end-to-end runnable scaffold** that migrates your Streamlit app into:
- **FastAPI backend** (HTTPS, secure cookie sessions, PBKDF2)
- **React + MUI frontend** (tables using MUI DataGrid)
- **SQLite** persistence

## What is included
- ✅ Login/logout with secure cookie sessions
- ✅ Admin user management endpoints + basic UI
- ✅ Projects (create/list)
- ✅ Radio CLI: CRUD for Radios/Mapping/Carriers/RiLinks + validate + generate (placeholder)
- ✅ RET: Cell dump parse + persist latest dump

## What remains to fully match your Streamlit logic
- Port the full `RADIO_LIBRARY` and script generator (`generate_bulk_for_site`) from your original Streamlit file into `backend/app/core`.
- Port the full RET multi-step workflow (basic input, RET input, unit config, label generation, script zip output).

This scaffold was designed so you can migrate module-by-module without blocking on UI.

## Run (Windows)

### Backend
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
./scripts/create_dev_cert.ps1
./run_backend.ps1
```

Open: https://localhost:8443/docs

### Frontend
```powershell
cd frontend
npm install
npm run dev
```

Open: http://localhost:5173

> Default admin: **admin / admin** (change ASAP).
