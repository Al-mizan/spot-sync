# 🚗 SpotSync - Smart Parking & EV Charging Reservation

<div align="center">
  <img src="https://img.shields.io/badge/go-v1.26+-00ADD8?style=for-the-badge&logo=go" alt="Go Version" />
  <img src="https://img.shields.io/badge/echo-v5-00ADD8?style=for-the-badge&logo=go" alt="Echo Framework" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/gorm-v1-00ADD8?style=for-the-badge&logo=go" alt="GORM" />
  <img src="https://img.shields.io/badge/JWT-Auth-black?style=for-the-badge&logo=JSON%20web%20tokens" alt="JWT Authentication" />
  <img src="https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</div>

<br />

> A centralized platform for busy airports and malls to manage parking zones, specifically handling the high-demand reservation of limited EV charging spots.

**Live URL:** [https://spotsync-api-dq4j.onrender.com/](https://spotsync-api-dq4j.onrender.com/)

## ✨ Features

- **Robust Authentication:** Secure JWT-based authentication using `bcrypt` for password hashing.
- **Role-Based Access Control (RBAC):** Distinct `driver` and `admin` roles with specific permissions.
- **Concurrency-Safe Reservations:** Implements GORM Database Transactions and Row-Level Locking (`FOR UPDATE`) to prevent race conditions and overbooking (the "EV Spot Bottleneck" problem).
- **Soft Deletes:** Implements safe data retention strategies by utilizing GORM's automatic soft deletion.
- **Domain-Driven Design (DDD):** Clean, modular architecture separating layers (Delivery/HTTP, Use Case/Service, Domain, Repository).
- **Dynamic Capacity Calculation:** Real-time tracking of available parking spots based on active reservations.

## 🛠️ Technology Stack

- **Language:** Go (Golang) v1.26
- **Web Framework:** Echo v5 (`github.com/labstack/echo/v5`)
- **ORM:** GORM (`gorm.io/gorm`)
- **Database:** PostgreSQL (NeonDB / Supabase)
- **Validation:** Go Playground Validator (`github.com/go-playground/validator/v10`)
- **Authentication:** JWT (`github.com/golang-jwt/jwt/v5`)
- **Deployment:** Docker & Render

## 🏗️ Architecture

SpotSync follows a Domain-Driven Design (DDD) inspired layered architecture to ensure separation of concerns, scalability, and testability.

```mermaid
graph TD
    Client((Client)) --> |HTTP Request| Router[HTTP Router / Middleware]
    
    subgraph Delivery Layer
        Router --> Handler[Handler Layer]
    end
    
    subgraph Business Layer
        Handler --> Service[Service / Use Case Layer]
    end
    
    subgraph Data Access Layer
        Service --> Repository[Repository Layer]
    end
    
    Repository --> DB[(PostgreSQL Database)]

    classDef default fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef storage fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px;
    class DB storage;
```

**How layers interact:**
1. **Router & Middleware:** Intercepts the request, enforces JWT authentication, role-based checks, and logs the request.
2. **Handler (Delivery):** Parses incoming JSON to DTOs (Data Transfer Objects), validates the data using the Go Playground Validator, and passes it to the Service layer.
3. **Service (Business Logic):** Contains the core business rules. It enforces domain logic (e.g., checking if a parking zone has capacity) and orchestrates data fetching/saving.
4. **Repository (Data Access):** Directly interacts with the PostgreSQL database using GORM. It abstracts SQL queries away from the business logic.

## 📋 Prerequisites

Before you begin, ensure you have met the following requirements:
- Go 1.26+ installed (if running natively; `go.mod` specifies `1.26.4`).
- Docker and Docker Compose installed (recommended).
- `make` installed (for running Makefile commands).

## 🚀 Getting Started (Setup Steps)

### 1. Clone the repository

```bash
git clone https://github.com/Al-mizan/spot-sync.git
cd spot-sync
```

### 2. Set up environment variables

Copy the example environment file and configure it:

```bash
cp .env.example .env
```

Ensure your `.env` looks like this:
```env
# Standalone local PostgreSQL (default port 5432):
DSN="host=localhost user=postgres password=postgres dbname=spotsync port=5432 sslmode=disable TimeZone=Asia/Dhaka"

# Native Go connecting to PostgreSQL started via docker-compose.dev.yaml (host port 5433):
# DSN="host=localhost user=postgres password=postgres dbname=spotsync port=5433 sslmode=disable TimeZone=Asia/Dhaka"

PORT=8080
JWT_SECRET=your_jwt_secret_key
ENVIRONMENT=development
```

> **PostgreSQL port note:** `docker-compose.dev.yaml` exposes PostgreSQL on host port **`5433`** (`"5433:5432"`), while the `api` container connects internally via `host=db port=5432`. Use `5433` when connecting from your host machine to the Compose database, and `5432` for a standalone local PostgreSQL instance.

### 3. Run the application

**Option A: Using Docker (Recommended)**
```bash
# Starts the Go API (with Air hot reload via .air.toml) and a local PostgreSQL instance
docker compose -f docker-compose.dev.yaml up -d
```

**Option B: Native Go**
Make sure you have a PostgreSQL instance running locally (or only the `db` service from Compose on port `5433`).
```bash
# Run the app locally
make run

# Run with hot reload (requires Air: github.com/air-verse/air)
air -c .air.toml

# Build the executable (outputs tmp/spotsync)
make build
```

**Database schema migrations:** On startup, the server automatically runs `GORM AutoMigrate` for `User`, `ParkingZone`, and `Reservation` across all environments (`internal/server/http.go`).

**Development & quality checks:**
```bash
# Run tests (no *_test.go files exist yet)
make test

# Run static checks
make vet

# Format Go source files
make fmt
```

## 🌐 API Endpoint List

**Base URL:** `https://spotsync-api-dq4j.onrender.com`

> Routes are registered without trailing slashes and no `RemoveTrailingSlash` middleware is configured. Send requests to the exact paths below (for example, `/api/v1/zones` rather than `/api/v1/zones/`).

### Health Check
| Method | Endpoint | Description | Body | Auth Required |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/health` | Check server health (returns `200 OK` plain text: `The app is healthy!`) | None | No |

### Authentication (`/api/v1/auth`)
| Method | Endpoint | Description | Body | Auth Required |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | Register a new user | `{"name": "...", "email": "...", "password": "...", "role": "driver"}` | No |
| `POST` | `/api/v1/auth/login` | Login and get JWT | `{"email": "...", "password": "..."}` | No |

### Parking Zones (`/api/v1/zones`)
| Method | Endpoint | Description | Body | Auth Required |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/zones` | List all parking zones | None | No |
| `GET` | `/api/v1/zones/:id` | Get zone by ID | None | No |
| `POST` | `/api/v1/zones` | Create a new zone | `{"name": "...", "type": "general", "total_capacity": 50, "price_per_hour": 15.5}` | Yes (Admin) |
| `PATCH` | `/api/v1/zones/:id` | Update a zone | `{"total_capacity": 60}` (all fields optional) | Yes (Admin) |
| `DELETE` | `/api/v1/zones/:id` | Soft delete a zone | None | Yes (Admin) |

### Reservations (`/api/v1/reservations`)
| Method | Endpoint | Description | Body | Auth Required |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/reservations` | Reserve a spot | `{"zone_id": 1, "license_plate": "ABC-1234"}` | Yes |
| `GET` | `/api/v1/reservations/my-reservations` | View your reservations | None | Yes |
| `DELETE` | `/api/v1/reservations/:id` | Cancel your reservation | None | Yes |
| `GET` | `/api/v1/reservations` | View all reservations | None | Yes (Admin) |

## 📁 Project Structure

```text
.
├── cmd/                # Main application entry point (main.go)
├── internal/           # Private application and library code
│   ├── apperror/       # Custom application error definitions
│   ├── auth/           # Authentication utilities (JWT, password hashing)
│   ├── config/         # Environment variables and configuration loading
│   ├── ctxkeys/        # Context keys for Echo middleware
│   ├── domain/         # Core business logic and entities (user, zone, reservation)
│   ├── httpresponse/   # Standardized HTTP response wrappers
│   ├── middlewares/    # Echo middlewares (auth, role checks)
│   └── server/         # Server initialization, AutoMigrate, and routing
├── .air.toml           # Air hot-reload configuration for development
├── .editorconfig       # Editor formatting rules
├── .env.example        # Example environment variables
├── .gitattributes      # Git line-ending and binary rules
├── CONTRIBUTING.md     # Contribution guidelines
├── Dockerfile.dev      # Dockerfile for local development
├── Dockerfile.prod     # Multi-stage Dockerfile for production
├── LICENSE             # MIT License
├── Makefile            # Build, run, test, vet, and fmt scripts
├── docker-compose.*    # Docker compose configurations
├── go.mod              # Go module dependencies
├── go.sum              # Go module checksums
└── project.md          # Assignment requirements specification
```

## 🔒 Security & Concurrency

SpotSync places a strong emphasis on data integrity and security:
- **Transaction Locks:** When a reservation is created, the system locks the specific parking zone row to verify capacity dynamically before inserting the reservation. This completely eliminates race conditions where multiple users try to book the last available spot simultaneously.
- **Data Protection:** Passwords are never logged or returned in API responses.

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for more details.
