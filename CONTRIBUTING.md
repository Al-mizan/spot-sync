# Contributing to SpotSync

Thank you for your interest in contributing to SpotSync!

## Prerequisites

- **Go 1.26+** (`go.mod` targets `1.26.4`)
- **Docker** and **Docker Compose** (recommended for local PostgreSQL and hot reload)
- **make** (optional, for Makefile helpers)

## Local Setup

1. Fork and clone the repository.
2. Copy `.env.example` to `.env` and fill in local values (never commit `.env` or real secrets):
   ```bash
   cp .env.example .env
   ```
3. Start the dev environment:
   - **Docker (with Air hot reload via `.air.toml`):**
     ```bash
     docker compose -f docker-compose.dev.yaml up -d
     ```
     Note that `docker-compose.dev.yaml` maps PostgreSQL to host port **`5433`** (`"5433:5432"`), while the `api` container connects internally via `host=db port=5432`.
   - **Native Go:** Point `DSN` to your PostgreSQL instance (`5432` for standalone local PostgreSQL, or `5433` for the Compose `db` container), then run `make run` or `air -c .air.toml`.
4. Database tables are migrated automatically on server startup via `GORM AutoMigrate` in `internal/server/http.go`.

## Code Style & Conventions

- Follow `.editorconfig` (tabs and LF line endings for `.go`, `Makefile`, `go.mod`, `go.sum`; 2-space indentation for YAML/JSON).
- Keep domain code organized under `internal/domain/<domain>/` (`dto/`, `entity.go`, `repository.go`, `service.go`, `handler.go`, `register.go`).
- Register Echo v5 routes without trailing slashes (no `RemoveTrailingSlash` middleware is enabled).
- Keep reservation capacity checks atomic inside a GORM transaction using `FOR UPDATE` row-level locking.

## Checks Before Opening a PR

Run the Makefile checks:

```bash
make fmt
make vet
make test
make build
```

> Note: There are currently no `*_test.go` files in the repository. When fixing bugs or adding features, include focused unit or integration tests where practical.

## Pull Requests

- Use clear, scoped commits (for example, `fix: ...`, `feat: ...`, `docs: ...`).
- Keep changes focused on a single issue or feature and update `README.md` if endpoints, config, or workflows change.
- By contributing, you agree that your contributions will be licensed under the repository's MIT `LICENSE`.
