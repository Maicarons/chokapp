# CHOKAPP

App Discovery & Sharing Platform — Monorepo

## Structure

| Directory | Description | Tech Stack | Port |
|---|---|---|---|
| `chok-admin/` | Admin Panel | Vue 3 + Element Plus + Vite | 5173 |
| `chok-client/` | Cross-platform App | Flutter + GetX | 8080 |
| `chok-server/` | Backend API | Go + SQLite | 8888 |
| `chok-data/` | Static App Data | JSON + Python scripts | — |
| `chok-doc/` | Documentation | VitePress | — |

## Quick Start

```bash
# Server
cd chok-server && go run main.go

# Admin
cd chok-admin && npm install && npm run dev

# Client
cd chok-client && flutter pub get && flutter run -d chrome

# Docs
cd chok-doc && npm install && npm run docs:dev
```
