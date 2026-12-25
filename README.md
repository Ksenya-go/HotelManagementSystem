# HotelManagementSystem

A hotel administration platform for small hotels: room inventory, guest and reservation management with built-in booking rules, and an occupancy analytics page. ASP.NET Core Web API backend with a React + TypeScript single-page client.

## Table of Contents
1. [Project Goal](#project-goal)
2. [Features](#features)
3. [Roles and Access](#roles-and-access)
4. [Business Rules](#business-rules)
5. [Architecture](#architecture)
6. [API Overview](#api-overview)
7. [Tech Stack](#tech-stack)
8. [Getting Started](#getting-started)
9. [Configuration](#configuration)
10. [Testing](#testing)
11. [Repository Structure](#repository-structure)

## Project Goal
Build a realistic back-office system for a hotel, with a focus on correct reservation logic and secure role-based access:
- manage rooms, room types and their operational status;
- prevent double bookings and enforce room capacity;
- separate what an Employee and an Admin are allowed to do;
- give managers a report on occupancy and cancellations for any period;
- protect the critical rules with automated tests.

## Features
- **Reservations:** create, edit, filter and paginate reservations; status workflow Pending → Confirmed → CheckedIn → CheckedOut, plus Cancelled; dedicated check-in, check-out and cancel actions.
- **Rooms:** create (including several rooms at once), edit and delete rooms; filter by floor, room type and price range; room status for a chosen period (`period-status`); a booking view for picking a free room.
- **Guests:** guest records with unique e-mail validation.
- **Reports:** occupancy rate, cancellation rate, average stay length, occupied and available room-days, and reservation counts for a selected period.
- **Administration (Admin only):** user management (create, edit, lock or unlock, change role) and system settings (hotel name, currency, check-in and check-out time).
- **Authentication:** JWT stored in an HttpOnly cookie; the login endpoint answers with a generic message for wrong credentials and a separate message for locked accounts.
- **Demo data:** optional seed with room types (Standard, Semi-luxe, Luxe), rooms, guests and sample reservations.

## Roles and Access

| Action | Employee | Admin |
|---|---|---|
| View and create rooms, reservations, reports | ✅ | ✅ |
| Edit rooms and reservations, change reservation status | ✅ | ✅ |
| Delete rooms | ❌ | ✅ |
| Delete reservations | ❌ | ✅ |
| Manage users and system settings | ❌ | ✅ |

## Business Rules
The rules below are enforced on the server and covered by tests.

- **No double booking.** A new or edited reservation is rejected if the room already has a Pending, Confirmed or CheckedIn reservation whose dates overlap. Two stays may touch on the same day (one check-out date equals the next check-in date).
- **Valid dates.** The check-out date must be later than the check-in date.
- **Capacity.** The guest count must be at least 1 and cannot exceed the room capacity.
- **Room must be bookable.** Only rooms with the operational status `Clean` can be reserved. Rooms under cleaning or maintenance are rejected.
- **Check-in** is allowed only for non-cancelled, non-completed reservations and only when the room is `Clean`.
- **Check-out** is allowed only for a CheckedIn reservation and moves the room to `Cleaning`.
- **Cancelling** a reservation frees the room (status `Clean`).
- **Unique guest e-mail.** A second guest with the same e-mail is rejected.
- **Report period.** If the end date is not later than the start date, the report covers one day.

## Architecture
The solution is split into layers with dependencies pointing inwards:

- `HotelManagementSystem.Domain` — entities and invariants (`Room`, `RoomType`, `Guest`, `Reservation`, `SystemSetting`).
- `HotelManagementSystem` (Application) — commands, queries, handlers (Mediator + `Result<T>` from FluentResults), FluentValidation validators, DTOs and service interfaces.
- `HotelManagementSystem.Persistence.EfCore` — EF Core `DbContext`, ASP.NET Core Identity, migrations and service implementations (availability, reservations, reporting).
- `HotelManagementSystem.Web` — REST controllers, JWT authentication, seeding, security headers and CORS.
- `hotel-management-client` — React SPA that talks to the API.
- `HotelManagementSystem.Web.Tests` — xUnit unit and functional tests.

Migrations are applied and the admin account, roles and system settings are seeded automatically on startup.

## API Overview
All endpoints require authentication. Unless noted, both roles can call them.

| Area | Endpoints |
|---|---|
| Account | `POST /api/account/login`, `POST /api/account/logout`, `GET /api/account/me` |
| Rooms | `GET /api/rooms` (filters: `floor`, `roomType`, `minPrice`, `maxPrice`, `pageNumber`, `pageSize`), `GET /api/rooms/period-status`, `GET/PUT /api/rooms/{id}`, `POST /api/rooms`, `DELETE /api/rooms/{id}` (Admin) |
| Reservations | `GET /api/reservations`, `GET/PUT /api/reservations/{id}`, `POST /api/reservations`, `PATCH /api/reservations/{id}/status`, `DELETE /api/reservations/{id}` (Admin) |
| Reports | `GET /api/reports?from=YYYY-MM-DD&to=YYYY-MM-DD` |
| Users (Admin) | `GET/POST /api/admin/users`, `GET/PUT /api/admin/users/{id}`, `POST /api/admin/users/{id}/toggle-lockout`, `POST /api/admin/users/{id}/change-role` |
| Settings (Admin) | `GET /api/admin/settings`, `PUT /api/admin/settings/{id}` |

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | C#, ASP.NET Core Web API (.NET 10), Entity Framework Core, ASP.NET Core Identity, JWT bearer authentication, FluentValidation, FluentResults, Mediator |
| Database | PostgreSQL 17 (SQLite in-memory for tests) |
| Frontend | React 19, TypeScript, Vite, React Router, React Hook Form + Zod, Axios, Bootstrap 5 |
| Testing | xUnit, `WebApplicationFactory`, Postman |
| DevOps | Docker, Docker Compose |

## Getting Started

### Option 1: Docker Compose (API + database)
1. Copy `.env.example` to `.env` and set the passwords and `JWT_KEY`.
2. Start the stack:
   ```bash
   docker compose up --build
   ```
3. The API is available at `http://localhost:8080`. The database is created, migrated and seeded on the first start.
4. Start the client (see below).

### Option 2: Local development
Prerequisites: .NET 10 SDK, Node.js 20+, Docker (for PostgreSQL).

1. Start only the database:
   ```bash
   docker compose up postgres
   ```
2. Configure the API (user secrets keep keys out of Git):
   ```bash
   cd HotelManagementSystem.Web
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=hotel_management;Username=hotel_app;Password=<DB_PASSWORD>"
   dotnet user-secrets set "Jwt:Key" "<long random string, 32+ chars>"
   dotnet user-secrets set "Jwt:Issuer" "HotelManagementSystem"
   dotnet user-secrets set "Jwt:Audience" "HotelManagementSystem.Client"
   dotnet user-secrets set "SeedAdmin:Email" "admin@example.com"
   dotnet user-secrets set "SeedAdmin:Password" "<strong password>"
   dotnet user-secrets set "SeedAdmin:FullName" "Admin"
   ```
3. Run the API on the port the client proxy expects:
   ```bash
   dotnet run --urls http://localhost:5144
   ```
4. Run the client:
   ```bash
   cd hotel-management-client
   npm install
   npm run dev
   ```
5. Open `http://localhost:5173` and sign in with the seeded admin account.

The Vite dev server proxies `/api` to `http://localhost:5144`, and the API allows CORS from `http://localhost:5173`.

## Configuration

| Setting | Environment variable | Description |
|---|---|---|
| `ConnectionStrings:DefaultConnection` | `ConnectionStrings__DefaultConnection` | PostgreSQL connection string |
| `Jwt:Key` | `Jwt__Key` | **Required.** Secret used to sign tokens (32+ characters) |
| `Jwt:Issuer` / `Jwt:Audience` | `Jwt__Issuer` / `Jwt__Audience` | Token issuer and audience |
| `SeedAdmin:Email`, `Password`, `FullName` | `SeedAdmin__*` | Admin account created on first start |
| `Seed:IncludeDemoData` | `Seed__IncludeDemoData` | `true` to load demo rooms, guests and reservations into an empty database |
| `DB_PASSWORD` | `DB_PASSWORD` | PostgreSQL password used by Docker Compose |

Tokens are valid for 8 hours and are sent in an HttpOnly, SameSite=Strict cookie (`hms_auth`). Never commit real secrets; `appsettings.Development.json` and `.env` are git-ignored.

## Testing
The test project runs against an in-memory SQLite database through `WebApplicationFactory`, so no PostgreSQL is needed:

```bash
dotnet test
```

It contains 130+ unit and functional tests grouped by area:

| Area | What is checked |
|---|---|
| Reservations | double-booking and date-range conflicts, capacity limits, status transitions, check-in and check-out rules |
| Rooms | creation, editing, filtering, deletion rules |
| Authentication and authorization | login, locked accounts, access by role (401 and 403 cases) for rooms, reservations, settings and admin endpoints |
| Admin users and settings | role change, lock and unlock, validation, settings updates |
| Edge cases | invalid input and boundary values, at service level and over HTTP |

## Repository Structure

```
├── HotelManagementSystem/                    # Application layer (commands, queries, DTOs)
├── HotelManagementSystem.Domain/             # Entities and domain rules
├── HotelManagementSystem.Persistence.EfCore/ # DbContext, Identity, migrations, services
├── HotelManagementSystem.Web/                # API controllers, auth, seeding
├── HotelManagementSystem.Web.Tests/          # xUnit tests
├── hotel-management-client/                  # React + TypeScript client
├── docker-compose.yml
├── .env.example
└── README.md
```
