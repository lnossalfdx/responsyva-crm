# Responsyva CRM

Frontend (React + Vite) com backend realtime (Express + WebSocket) para sincronização multiusuário e persistência no Supabase.

## 1) Frontend
```bash
npm install
npm run dev
```

## 2) Backend
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

## 3) Variáveis do Frontend
Crie `.env` na raiz:
```bash
VITE_API_URL=http://localhost:8787
VITE_WS_URL=ws://localhost:8787/ws
```

## 4) Supabase
No SQL Editor do Supabase, execute:
- `backend/supabase.sql`

Depois preencha no `backend/.env`:
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`

## Observação
Sem `VITE_API_URL`/`VITE_WS_URL`, o sistema continua funcionando em modo local (fallback).
