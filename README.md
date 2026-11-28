# pong-ping-go

A backend API for a **ping pong (table tennis) scoreboard and ranking** app, REST plus WebSocket, written in **Go** with a clean architecture (domain / handler / service / repository), PostgreSQL as the datastore with an in-memory fallback.

## Features

- **Room**, **Player**, and **Match** management
- **Leaderboard** (player rankings)
- **WebSocket** for realtime score updates (`internal/handler/ws_handler.go`)
- Database migrations via `golang-migrate`
- Structured JSON logging (`slog`) and graceful shutdown
- API test collections with **Bruno** (`bruno/pong-ping-v2/`)

## Tech Stack

| Component | Technology |
|---|---|
| Language | Go 1.25 |
| HTTP | net/http (internal router) |
| WebSocket | gorilla/websocket |
| Database | PostgreSQL (jackc/pgx v5) + in-memory repository |
| Migrations | golang-migrate v4 |
| Env | joho/godotenv |
| Hot reload | air (`.air.toml`) |
| Frontend | `web/` (Vite + pnpm) |

## Prerequisites

- Go 1.25+
- PostgreSQL
- pnpm (for the frontend)

## Installation

```bash
make setup          # go mod tidy + pnpm install (web)
# set DATABASE_URL in .env
```

## Running

```bash
make dev            # backend (air) + frontend (vite) together
# or separately:
make dev-backend
make dev-frontend
```

The server listens on `PORT` (default `8080`).

## Database Migrations

```bash
make migrate-up       # apply migrations
make migrate-down     # rollback
make migrate-version  # check version
```

## Project Structure

```
├── cmd/pingping/       # Server entry point
├── cmd/migrate/        # Migration tool
├── internal/
│   ├── config/         # Loads DATABASE_URL and PORT
│   ├── domain/         # Entities: room, player, match
│   ├── handler/        # HTTP + WebSocket handlers
│   ├── service/        # Business logic
│   ├── repository/     # postgres & memory
│   └── middleware/     # logger
├── bruno/              # Bruno API test collection
├── web/                # Frontend
└── Makefile
```

## License

No license declared.
