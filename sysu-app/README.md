# SYSU App

SYSU App is the web dashboard, kiosk, and API for SYSU fleet operations. It supports shipment dispatch, driver queues, assignment workflows, and fleet tracking. The companion Android driver application and its API are maintained in [SYSU Go](../sysu-go/).

The web application is the operations view for staff. The App and Go backends share the `sysu_fleet_app` MySQL database. The React/Vite browser app reads App and Go data over HTTP polling; SYSU Go's Android client continues to use its Socket.IO service for mobile realtime updates. SAP OData remains an external source for shipment data.

## Features

- Fleet dashboard with shipment, queue, assignment, and driver status views.
- Interactive map and live driver updates through authenticated HTTP polling.
- SAP OData shipment and dispatch-detail integration.
- MySQL-backed authentication, queue, assignment, driver, POD, and operational data workflows.
- Administrative system diagnostics and operational error reporting.

## Technology

- **Frontend:** React, Vite, Tailwind CSS, and Leaflet. The browser uses HTTP polling; SYSU Go Android still uses Socket.IO.
- **Active API backend:** PHP 8.1+ with PDO MySQL, cURL, and `ext-scrypt`.
- **Frontend tooling:** Node.js 24/npm is needed on a development or CI machine to test or build React/Vite assets. Nginx serves the static build without Node on the RHEL host.
- **Backend source:** This checkout contains the PHP API; it does not include a Node API runtime.

## Requirements

- PHP 8.1 or newer with PDO MySQL, cURL, and `ext-scrypt` to run the PHP API.
- MySQL 8 for local development.
- Network access to the configured SAP OData service for SAP-backed shipment data.
- Node.js 24.x and npm only when testing, developing, or building the React/Vite frontend. They are not required to serve an existing static frontend build or run the PHP API.

## Installation and local setup

The commands below use Windows PowerShell and assume the current directory is the `sysu-app` repository root. Start MySQL before running database-backed workflows. Install Node.js 24.x and npm only if you need to test or build the frontend from source.

For frontend source development and tests, install the frontend tooling dependencies:

```powershell
npm ci
npm ci --prefix frontend
```

Create the local environment files from the checked-in examples:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
if (-not (Test-Path frontend/.env)) { Copy-Item frontend/.env.example frontend/.env }
```

Configure `.env` with PHP's local MySQL connection, SAP OData URL, and allowed frontend origin. Configure `frontend/.env` with App and SYSU Go HTTP origins.

| Setting                                                   | Purpose                                                                          | Where to configure           |
| --------------------------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------- |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | App backend connection to MySQL; local examples use `sysu_fleet_app`             | `.env`               |
| `SAP_URL`                                                 | SAP OData shipment source                                                        | `.env`               |
| `ALLOWED_ORIGINS`                                         | Exact browser origins allowed to call the App API                                | `.env`               |
| `VITE_API_URL`                                            | App API origin for local development; production uses `/sysu-app` on the current host | `frontend/.env`          |
| `VITE_DRIVER_TRACKING_URL`, `VITE_SYSU_GO_API_URL`        | Browser origins for Go tracking and Go API access                                | `frontend/.env`              |
| `VITE_RELEASE_TARGET`                                     | `local`, `staging`, or `production` build target                                 | `frontend/.env`              |

The values above are names, not a complete configuration template. Read [.env.example](.env.example) and [frontend/.env.example](frontend/.env.example) for safe placeholders. Set the Go backend's MySQL configuration to the same database before using driver workflows.

Do not place database credentials or other server secrets in `frontend/.env`; Vite variables are included in browser assets. For production, provide backend secrets through the host's secret-management mechanism and use public HTTPS origins.

## Run locally

For the built local web app and PHP API in one terminal, run:

```powershell
Set-Location .\sysu-app
.\start-local.ps1
```

Open `http://localhost:3000/`. The launcher checks the required PHP extensions, serves `frontend/e2e-dist`, and routes API requests through the PHP entry point. Stop it with `Ctrl+C`. If the built frontend is missing or stale, run `npm run build:e2e --prefix frontend` first. Go-backed screens still require the SYSU Go API.

For separate-process development, run the PHP API and static frontend in separate terminals. Run the following commands from the folder containing `sysu-app` and `sysu-go`.

### Terminal 1: Start the PHP API

Create `.env` from the example if it does not exist, review its local database and SAP settings, then start the API:

```powershell
Set-Location .\sysu-app
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
.\serve-local.ps1 -Check
.\serve-local.ps1
```

The runner reads `.env`, checks for PDO MySQL, cURL, and `ext-scrypt`, and listens on port `3000` by default. If PHP does not load `ext-scrypt` globally, set `SYSU_SCRYPT_EXTENSION` to the full path of a compatible local extension before running the check. Keep this terminal open while using the app.

To run the QR token cleanup once against the same local database, use a separate terminal:

```powershell
Set-Location .\sysu-app
.\serve-local.ps1 -CleanupQrTokens
```

On RHEL, the supplied systemd timer runs this cleanup every five minutes; see the [PHP deployment guide](deploy/README.md) for setup.

### Terminal 2: Serve the static frontend with PHP

The PHP built-in server serves files; it does not compile React/Vite source. If `frontend/e2e-dist` does not exist or the frontend source has changed, build the local E2E bundle once on a computer with Node.js 24.x and npm:

```powershell
Set-Location .\sysu-app
npm run build:e2e --prefix frontend
```

Kailangan lang ang build step na ito sa build workstation. Hindi ito kailangan sa Nginx/RHEL host kapag nakopya na roon ang built static files. Simulan ang static server sa pangalawang terminal:

```powershell
Set-Location .\sysu-app
php -S localhost:5173 -t frontend\e2e-dist
```

Open `http://localhost:5173` in a browser on the same computer. The E2E build embeds the service origins from `frontend/.env` at build time; rebuild it after changing those values. The App API must be available on port `3000`. Go-backed screens also require the SYSU Go API on port `3001`. `localhost` refers to the device making the request, so this command is for same-computer testing, not phone access or production hosting. `frontend/e2e-dist` is for local testing and must not be used as a production release.

### Optional: Vite development server

Use Vite when editing frontend source and hot reload is needed. Start the PHP API as shown above, then run this command in a separate terminal:

```powershell
npm run dev --prefix frontend
```

The default local addresses are:

- Static/E2E frontend: `http://localhost:5173`
- SYSU App API: `http://localhost:3000`
- SYSU Go API and Android Socket.IO service: `http://localhost:3001`

If Vite selects a different port, add that exact origin to the backend `ALLOWED_ORIGINS` setting and restart the API.

### Go-backed features

For Driver Action, driver tracking, and other Go-backed requests, start the PHP Go API in a third PowerShell terminal. From the `sysu-app` repository root, switch to the sibling `sysu-go` directory:

```powershell
Set-Location ..\sysu-go
.\backend-php\serve-local.ps1 -Check
.\backend-php\serve-local.ps1
```

The Go PHP runner reads `sysu-go/backend/.env` and listens on port `3001`. See the [SYSU Go PHP setup](../sysu-go/README.md#sysu-go-php-api-preview-windows-powershell) for its local extension requirements. The App page can load without the Go API, but Go-backed features will be unavailable.

### macOS and Linux

The included `serve-local.ps1` runner is for Windows PowerShell. On Linux, configure backend environment variables through the host's environment or PHP-FPM configuration; PHP does not load `.env` automatically. For production RHEL setup, use the [PHP deployment guide](deploy/README.md).

Build the local E2E frontend on a workstation with Node.js/npm:

```sh
test -f frontend/.env || cp frontend/.env.example frontend/.env
npm run build:e2e --prefix frontend
```

To preview the generated static files, run:

```sh
php -S 127.0.0.1:5173 -t frontend/e2e-dist
```

Hindi sinisimulan ng static preview ang PHP API. Para lang sa local testing ang PHP built-in server; gamitin ang Nginx/PHP-FPM configuration para sa RHEL hosting.

## Tests and builds

On Windows PowerShell, run the configured checks from the repository root:

```powershell
npm run lint
npm test --prefix frontend
npm run build:e2e --prefix frontend
Get-ChildItem delmgt,public,tests -Recurse -Filter *.php | ForEach-Object { php -l $_.FullName }
```

The `npm` commands require Node.js and are intended for a development or build workstation. PHP syntax checks run with PHP CLI and do not require Node.js.

The frontend production build writes static files to `frontend/hosting-dist/`:

```sh
npm run build --prefix frontend
```

Sa production build, `VITE_API_URL=/sysu-app` ang gamit para sa App API sa kasalukuyang host. Kailangan pa rin ng public HTTPS origins para sa hiwalay na SYSU Go services. Inilalagay ng release workflow ang bagong built static assets sa root ng `sysu-app-nginx-php.zip`. I-extract ang `sysu-app/` sa ilalim ng umiiral na Nginx site root at buksan ang `/sysu-app/`; ang Nginx snippet ang nagruruta ng API requests sa PHP-FPM. Kailangan ng host ang MySQL at mga PHP extension na nakasaad sa [Nginx deployment guide](deploy/nginx-deployment.md). Sa build machine lang kailangan ang Node/npm. Huwag mag-deploy ng lumang `hosting-dist` dahil maaaring may local o placeholder URLs ito. Para lang sa local testing ang E2E build.

Ang test commands ay para sa local code behavior. Hindi nila pinatutunayang gumagana sa deployed host ang SAP, live GPS, Android camera/POD, company MySQL, o Go Android Socket.IO. Sundin ang [Nginx deployment guide](deploy/nginx-deployment.md) at ang staging checks nito bago gamitin ang release.

## Project structure

```text
public/                 Single HTTP entry point
delmgt/
  api/v1/                API grouped by admin, auth, dispatch, health, middleware, provider, and system
  config/                Shared database connection
deploy/                  Nginx, PHP-FPM, and scheduled cleanup configuration
scripts/                 Operational scripts and release workflow checks
tests/                   PHP contract and database integration checks
database/migrations/mysql/ Forward-only shared-schema migrations
frontend/
  src/                     Dashboard, kiosk, API clients, components, and tests
  static/                  Assets copied into the Vite build
docs/                      Setup, API, migration, deployment, and project guidance
```

The PHP API modules live under `delmgt/api/v1/`, grouped by business area. Keep the HTTP entry point, deploy configuration, operational scripts, and tests in their separate folders so the release package can include only what each runtime needs. The production server serves the built frontend and PHP API; it does not need Node.js or the frontend source tree.

Nasa root ng `sysu-app/` sa Nginx ZIP ang built HTML, JS, CSS, at `api-router.php`. Nananatili ang PHP front controller sa `public/` at ang API modules sa `delmgt/`. Ang Nginx snippet ang humaharang sa direktang web access sa mga internal file; walang `.htaccess` sa Nginx release.

## Troubleshooting

- **API does not start:** Confirm PHP extensions are available, MySQL is running, required migrations are applied, and `.env` is valid. Keep database-administration credentials out of the PHP-FPM runtime configuration.
- **Browser requests are blocked:** Confirm the exact frontend origin is included in backend `ALLOWED_ORIGINS`, then restart the backend.
- **SAP shipment data is unavailable:** Check the configured `SAP_URL` and access to the SAP OData service.
- **Production build rejects endpoints:** Use `VITE_RELEASE_TARGET=production` with public HTTPS service origins; local HTTP origins are restricted to local development.
- **Historical data is missing:** Historical records from the previous storage system are not automatically imported into the local MySQL database. See the [MySQL migration runbook](docs/MIGRATION_RUNBOOK.md).
- **Live tracking is stale:** Check the Go API and Android Socket.IO connection, then confirm that a fresh location is returned to the browser by polling.
- **QR generation or scanning fails:** Confirm the App and Go APIs use the same MySQL database and that the QR token has not expired or been used. See the [backend API guide](docs/backend-api-guide.md) for the queue endpoints.

## Documentation

- [Documentation index](docs/README.md)
- [Frontend guide](docs/frontend-guide.md)
- [Backend API guide](docs/backend-api-guide.md)
- [System diagnostics](docs/system-diagnostics.md)
- [Retired container deployment status](docs/container-deployment.md)
- [MySQL migration runbook](docs/MIGRATION_RUNBOOK.md)
- [Project status and acceptance notes](docs/project-status-summary.md)
