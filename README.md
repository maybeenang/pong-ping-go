# pong-ping-go

Backend API untuk aplikasi **ping-pong (table tennis) scoreboard/ranking** — REST + WebSocket, ditulis dalam **Go** dengan arsitektur clean (domain / handler / service / repository), PostgreSQL sebagai datastore dengan fallback in-memory.

## Fitur

- Manajemen **Room**, **Player**, dan **Match**
- **Leaderboard** (peringkat pemain)
- **WebSocket** untuk update skor realtime (`internal/handler/ws_handler.go`)
- Migrasi database via `golang-migrate`
- Logging terstruktur (`slog` JSON) + graceful shutdown
- Koleksi API testing dengan **Bruno** (`bruno/pong-ping-v2/`)

## Teknologi

| Komponen | Teknologi |
|---|---|
| Bahasa | Go 1.25 |
| HTTP | net/http (router internal) |
| WebSocket | gorilla/websocket |
| Database | PostgreSQL (jackc/pgx v5) + repository in-memory |
| Migrasi | golang-migrate v4 |
| Env | joho/godotenv |
| Hot reload | air (`.air.toml`) |
| Frontend | `web/` (Vite + pnpm) |

## Prasyarat

- Go 1.25+
- PostgreSQL
- pnpm (untuk frontend)

## Instalasi

```bash
make setup          # go mod tidy + pnpm install (web)
cp .env.example .env 2>/dev/null || true
# set DATABASE_URL di .env
```

## Menjalankan

```bash
make dev            # backend (air) + frontend (vite) bersamaan
# atau terpisah:
make dev-backend
make dev-frontend
```

Server berjalan di `PORT` (default `8080`).

## Migrasi Database

```bash
make migrate-up       # terapkan migrasi
make migrate-down     # rollback
make migrate-version  # cek versi
```

## Struktur Proyek

```
├── cmd/pingping/       # Entry point server
├── cmd/migrate/        # Tool migrasi
├── internal/
│   ├── config/         # Load env (DATABASE_URL, PORT)
│   ├── domain/         # Entity: room, player, match
│   ├── handler/        # HTTP + WebSocket handlers
│   ├── service/        # Business logic
│   ├── repository/     # postgres & memory
│   └── middleware/     # logger
├── bruno/              # Koleksi API testing (Bruno)
├── web/                # Frontend
└── Makefile
```

## Lisensi

Tidak ada lisensi yang dideklarasikan.
