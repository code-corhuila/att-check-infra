# Attendance Control — Implementation Manual | Cut 3

This document is intended for a first-time evaluator setting up the complete project from a clean clone on **Windows PowerShell**. It is the authoritative startup guide for the backend and mobile application.

## 1. Prerequisites and Versions

- **Git 2.x** — verify with `git --version`.
- **Docker Desktop** with Docker Engine and Docker Compose V2 — verify with `docker version` and `docker compose version`. Start Docker Desktop before running Compose.
- **Node.js/npm** compatible with Expo 58; the development team uses Node.js 24.x/npm 11.x. Verify with `node -v` and `npm -v`.
- **Java 17**, required to run Maven backend tests outside Docker. The backend Dockerfile builds with Java 17 internally. Verify with `java -version`.
- A modern web browser; Android and a compatible Expo Go development environment for native camera testing. Android Studio is optional.
- Available ports **8080** (API) and **8081** (Expo web), unless intentionally reconfigured.

The initial Docker build downloads a Maven image and dependencies, so startup duration varies with connectivity and the computer. Wait until the API logs show successful startup rather than relying on a fixed number of seconds.

## 2. Clone the Four Repositories

Run these commands in an empty parent directory:

```powershell
mkdir attendance-control-c3
cd attendance-control-c3
git clone https://github.com/code-corhuila/att-check-docs.git
git clone https://github.com/code-corhuila/att-check-app.git
git clone https://github.com/code-corhuila/att-check-api.git
git clone https://github.com/code-corhuila/att-check-infra.git
```

All four repositories must be siblings, because `att-check-infra/docker-compose.yml` builds the API from `../att-check-api`. Access to private repositories requires an authorized GitHub account.

For a final released version, check out the published tag in each code repository **only if it exists**:

```powershell
cd att-check-app; git checkout v1.0.0; cd ..
cd att-check-api; git checkout v1.0.0; cd ..
cd att-check-infra; git checkout v1.0.0; cd ..
```

A missing tag is a delivery blocker; do not silently substitute a different revision.

## 3. Environment Configuration

```powershell
cd att-check-infra
Copy-Item .env.example .env
notepad .env
```

Replace `DB_PASSWORD`, `JWT_SECRET`, and `PROFESSOR_SEED_PASSWORD` with unique local values. The JWT secret must be at least **32 bytes** and the professor password at least **12 characters**. Set `APP_SEED_PROFESSOR_ENABLED=true` to provision an idempotent professor test account. The Spring property `app.seed.professor.enabled` is bound through that environment variable. Leave `APP_SEED_ADMIN_ENABLED=false` for the documented two-role evaluation.

The example `.env` contains the PostgreSQL database/user names, API port, JWT lifetime, QR lifetime, professor seed identity, and explicit `CORS_ALLOWED_ORIGINS`. The Compose file supplies the database and security settings to the API. Never commit the real `.env` file.

In a separate PowerShell terminal, configure the mobile client:

```powershell
cd attendance-control-c3\att-check-app
Copy-Item .env.example .env.local
notepad .env.local
```

For Expo Web on the same computer, use:

```dotenv
EXPO_PUBLIC_API_URL=http://localhost:8080
```

Do not expose PostgreSQL passwords, JWT signing keys, or other backend secrets in any `EXPO_PUBLIC_` variable. If `API_PORT` is changed, update the client URL accordingly.

## 4. Start PostgreSQL and the API

In `att-check-infra`:

```powershell
docker compose config
docker compose up --build -d
docker compose ps
docker compose logs --tail 100 api
```

The Compose file starts PostgreSQL, waits for its health check, builds the Spring Boot application, and starts the API. Spring Boot Flyway migrations initialize the schema; infrastructure does not contain database DDL.

Verify the protected API route:

```powershell
curl.exe -i http://localhost:8080/api/users/me
```

**Expected response:** HTTP `401 Unauthorized` without a JWT. This confirms the endpoint and authorization layer are accessible; it does not by itself prove login or CRUD behavior. For successful startup, the API logs must also show Spring Boot initialization without database/migration errors.

## 5. Start the Mobile Application

In another terminal, from `att-check-app`:

```powershell
npm ci
npm run web -- --port 8081
```

Open the actual URL shown by Expo, typically **http://localhost:8081**. Confirm that the login screen loads and that the app can authenticate against the API.

If Expo chooses another port, add its exact origin to `CORS_ALLOWED_ORIGINS` in the infrastructure `.env`, then restart the API:

```powershell
docker compose up -d --force-recreate api
```

## 6. Test Accounts

- **PROFESSOR:** email and password are configured locally with `PROFESSOR_SEED_EMAIL` and `PROFESSOR_SEED_PASSWORD`. The API creates the account via an idempotent BCrypt-hashed seed when enabled.
- **STUDENT:** register a new test account on the mobile application's `Register` screen, then sign in. Public registration creates a student account only. This deployment package does not assume a pre-existing student seed.

Use disposable credentials and share them securely with the evaluator. Do not publish actual local secrets or real personal identification numbers.

## 7. Native Camera and SQLite Verification

Sign in as a professor, create a course and a session, and display its generated QR code. Sign in as a student on a physical Android device, grant camera permission, scan that QR code, and confirm the API reports successful registration. Scan again and verify duplicate prevention. Open student history online to download the latest records, then disconnect the phone and inspect the cached **read-only** history and last-sync time. Attendance creation and modification require connectivity.

For a phone on the same trusted LAN, `EXPO_PUBLIC_API_URL` must use the computer's actual LAN IPv4 address. The supplied Compose file deliberately binds API port 8080 to `127.0.0.1` for desktop-only access. To test a phone, temporarily change the API `ports` mapping to `${API_PORT:-8080}:8080`, allow access through the local firewall only from the trusted network, then recreate the API container. Revert the exposure after testing. Never expose the API publicly for a demonstration.

Start the mobile development server with:

```powershell
npm start
```

If a native plugin does not work in Expo Web, demonstrate it on Android and supply a debug APK when required by the course instructions.

## 8. Run Automated and Manual Tests

```powershell
# Backend tests (requires Java 17 locally):
cd attendance-control-c3\att-check-api
.\mvnw.cmd clean test

# Frontend tests and static type checking:
cd ..\att-check-app
npm ci
npm test -- --watch=false
npx tsc --noEmit
```

Import the Postman collection at `att-check-api/postman/Attendance-Control-HU03-QA.postman_collection.json` and its environment template. Set `baseUrl`, local test credentials, and the token variables. Run login and complete CRUD checks; verify role-based `401`/`403`, duplicate attendance `409`, and an invalid/expired QR response. Record actual results; do not reuse historical Cut 1 test results as Cut 3 evidence.

## 9. Stop and Reset the Environment

In `att-check-infra`:

```powershell
# Stop application containers while retaining PostgreSQL data.
docker compose down

# Permanently delete the local PostgreSQL volume and all stored records.
docker compose down -v
```

**Warning:** `docker compose down -v` destroys local accounts, courses, sessions, QR codes, and attendance records. Use it only when a fresh database is intended.

## 10. Frequently Encountered Problems

1. **Browser CORS errors:** Expo Web and the API use different origins. Confirm the actual Expo URL is listed in `CORS_ALLOWED_ORIGINS`, and recreate the API container after edits. The backend includes explicit CORS configuration.
2. **PostgreSQL authentication/migration errors:** Check database name, user, password, and container logs. Changing `DB_PASSWORD` does not reset a password already stored in a persistent volume. `docker compose down -v` resets the volume but irreversibly deletes all local data.
3. **Port 8080 already in use:** Inspect processes with `netstat -ano | findstr :8080`, stop the conflicting process, or change `API_PORT` and `EXPO_PUBLIC_API_URL` together.
4. **HTTP 401/403:** A missing token should produce 401; an authenticated user with the wrong role should produce 403. Confirm the account type and JWT before assuming a server failure.
5. **Camera or SQLite not working in the browser:** Verify Expo/native package support and camera permissions. Perform native feature verification on a physical Android device if browser support is insufficient.
6. **Professor account not created:** Verify `APP_SEED_PROFESSOR_ENABLED=true`, a unique `PROFESSOR_SEED_EMAIL`, a password of at least 12 characters, and Spring Boot API logs.

## Security, Source Separation, and Release

Only example environment files are committed. PostgreSQL is not published to the host, and the API port defaults to the local loopback interface. Authoritative database migrations reside in `att-check-api`, not in this repository. Never commit `.env`, `.env.local`, passwords, tokens, student IDs, or the institutional FO form.

Before tagging the final version, verify a clean clone, successful login for both roles, a full CRUD flow, native QR scanning, offline history, automated tests, and all required evidence. Release tags must be `v1.0.0` on `main` in `att-check-app`, `att-check-api`, and `att-check-infra`. This manual specifies the reproducible setup but does not claim that the setup has passed on the evaluator's machine without actual execution logs.
