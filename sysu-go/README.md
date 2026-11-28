# SYSU Go

**Android driver app and API for SYSU fleet operations.** SYSU Go supports driver authentication, queue admission, trip workflows, proof of delivery, and live location updates. The SYSU App web dashboard and shared MySQL schema are maintained in the sibling `sysu-app` project.

## Features

- Username and password registration and sign-in through the MySQL-backed API.
- QR-based queue admission and driver trip workflows.
- Proof-of-delivery capture and progress updates.
- Live driver location and authorized realtime updates over Socket.IO.
- QR scanning with CameraX and local ZXing decoding.

## Technology

- Android client: Kotlin, Android SDK, CameraX, ZXing, Google Play location services, and Socket.IO client.
- API: Node.js, Express, MySQL, and Socket.IO.
- Android build: Gradle Kotlin DSL.

## Prerequisites

- Node.js 24.x and npm.
- MySQL 8 with the shared `sysu_fleet_app` schema initialized by `sysu-app`.
- Android Studio and a JDK compatible with the checked-in Gradle wrapper.
- For physical-device local testing, a workstation and phone on the same Wi-Fi network.

## Install and configure the backend

SYSU App and SYSU Go share a local MySQL schema. The App HTTP API is PHP in `sysu-app/`; React/Vite remains the browser UI. SYSU Go has a PHP API preview in `backend-php/`; its Node API and Android Socket.IO remain available during migration checks. The legacy Node schema setup helper is in the sibling `backend-node-rollback/` directory.

### Windows (PowerShell)

From the folder containing `sysu-app`, `sysu-go`, and `backend-node-rollback`, configure the PHP App environment and the Node schema-setup environment:

```powershell
Set-Location .\sysu-app
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
Set-Location ..\backend-node-rollback
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
npm ci
```

Set the local `DB_ADMIN_*` values only in `backend-node-rollback/.env`. The legacy Go Node `predev` hook still refers to the former `sysu-app/backend-node-rollback` location, so that path needs correction before `npm run dev` can provision the local database from this checkout. For the PHP API preview, use the setup below.

```powershell
Set-Location ..\sysu-go\backend
npm ci
Set-Location ..
npm run dev
```

Run the App PHP API separately, if needed:

```powershell
Set-Location ..\sysu-app
.\serve-local.ps1 -Check
.\serve-local.ps1
```

### macOS or Linux

From the folder containing both repositories:

```sh
cd sysu-app
[ -f .env ] || cp .env.example .env
${EDITOR:-vi} .env
cd ../backend-node-rollback
[ -f .env ] || cp .env.example .env
${EDITOR:-vi} .env
npm ci
cd ../sysu-go/backend
npm ci
npm run dev
```

The App PHP API is served from `sysu-app/` with Nginx/PHP-FPM in deployment. On Windows, use its `serve-local.ps1` runner. Node/npm remains needed for the SYSU Go legacy Node API, local schema helper, and React/Vite build tooling. Never commit runtime credentials.

### SYSU Go PHP API preview (Windows PowerShell)

May PHP implementation na para sa kasalukuyang active HTTP route groups. Preview pa rin ito, hindi pa cutover-ready: kailangan pang ma-verify ang authenticated MySQL writes, RHEL/PHP extensions, at aktuwal na Android realtime delivery. Panatilihing available ang Go Node backend hanggang pumasa ang mga gate. Para patakbuhin ang PHP API nang walang `npm run dev`, buksan ang PowerShell sa `sysu-go` repository root:

```powershell
if (-not (Test-Path backend/.env)) { Copy-Item backend/.env.example backend/.env }
.\backend-php\serve-local.ps1 -Check
.\backend-php\serve-local.ps1
```

Gagamitin ng script ang `backend/.env`, ilo-load ang bundled `pdo_mysql`, `sockets`, at `mbstring` extensions kung kailangan, at makikinig sa port `3001` bilang default. Iche-check ng `-Check` ang mga ito at ang PHP-compatible `ext-scrypt` para sa password login at registration. Kung wala sa `php.ini` ang extension sa Windows, itakda ang `SYSU_SCRYPT_EXTENSION` sa `backend/.env` sa absolute path ng DLL na tugma sa PHP build. Huwag umasa sa DLL sa temporary folder para sa permanenteng setup. Para sa Apache/PHP-FPM API at hiwalay na Workerman Socket.IO gateway sa RHEL, tingnan ang [SYSU Go PHP deployment guide](backend-php/deploy/README.md). Hindi pa na-verify ang mga template sa aktuwal na RHEL server.

## Run the local system

For workflows using the PHP migration preview, start the Go PHP API on port `3001` as well as the App API and frontend. Driver Action requests in SYSU App use this Go API. Keep the Node backend as a rollback path while PHP cutover checks remain open.

```powershell
Set-Location .\sysu-app
.\serve-local.ps1
```

```powershell
Set-Location .\sysu-app
npm run dev --prefix frontend
```

```powershell
Set-Location .\sysu-go
.\backend-php\serve-local.ps1 -Check
.\backend-php\serve-local.ps1
```

The PHP runner reads `sysu-go/backend/.env` and requires the extensions listed in the [PHP preview setup](#sysu-go-php-api-preview-windows-powershell). `/api/health/ready` checks the database-backed HTTP API only; it does not check Redis or the legacy Socket.IO publisher. The SYSU App browser uses HTTP polling. The Go Android client still uses Socket.IO and its event delivery remains a separate, unfinished migration.

For the PHP migration preview, keep the Go PHP runner above running on port `3001`; SYSU App's Driver Action panel cannot fetch sessions or deletion requests when that process is stopped. On macOS or Linux, use the App deployment guide for PHP-FPM configuration and the Go RHEL deployment guide for its required extensions and realtime configuration.
## Build the Android app

The standard `debug` variant, used by Android Studio's **Run app** action, targets the local Go API on port `3001` using the workstation's private Wi-Fi IPv4 address. Supply that address with `-PsysuDebugHost`, `SYSU_GO_DEBUG_HOST`, or `sysu-go/.env`; the build has no default debug host. From the `sysu-go` repository root in Windows PowerShell, build the APK with:

```powershell
.\gradlew.bat :app:assembleDebug '-PsysuDebugHost=192.168.100.25'
```

Replace the example address with the workstation's actual private IPv4 address. The phone must be on the same Wi-Fi, and Windows Firewall must allow inbound connections on port `3001`. The default debug build output is `app/build/outputs/apk/debug/app-debug.apk`. The same Gradle task works on macOS and Linux through `./gradlew` with the same `-PsysuDebugHost` option.

The `emulator` build variant uses `10.0.2.2:3001` to reach the workstation's local API from an Android emulator. Build it from PowerShell with:

```powershell
.\gradlew.bat :app:assembleEmulator
```

On macOS or Linux, use `./gradlew :app:assembleEmulator` instead.

The optional `phoneLocal` variant is available when a private address is supplied with `-PsysuPhoneLocalHost=<private IPv4>`. The `release` variant targets the hosted Go service over HTTPS. Local builds and tests do not establish production readiness or physical-device behavior.

For a release build against the PHP deployment, provide its stable HTTPS origin at build time. The API and Socket.IO client use the same origin; it must not include a path, query, or credentials. If unset, release builds keep the current Render origin for rollback compatibility.

```powershell
$env:SYSU_GO_RELEASE_URL = 'https://go.example.com'
.\gradlew.bat :app:assembleRelease
Remove-Item Env:SYSU_GO_RELEASE_URL
```

You can also use `-PsysuGoReleaseUrl=https://go.example.com`. On macOS or Linux, use `SYSU_GO_RELEASE_URL=https://go.example.com ./gradlew :app:assembleRelease`.

## Checks

Backend unit tests:

```sh
cd backend
npm test
```

Android emulator Kotlin compilation and unit tests on Windows PowerShell:

```powershell
.\gradlew.bat :app:compileEmulatorKotlin :app:testEmulatorUnitTest
```

On macOS or Linux, use `./gradlew :app:compileEmulatorKotlin :app:testEmulatorUnitTest`.

## Project structure

```text
sysu-go/
├── app/       Kotlin Android application
├── backend/   Express, MySQL, and Socket.IO API
├── docs/      Setup, API, migration, and project status guides
└── gradle/    Shared Gradle configuration and wrapper files
```

## Troubleshooting

- **The API cannot reach MySQL:** Confirm MySQL is running and the ignored backend environment file has the correct loopback host, port, database, and runtime credentials.
- **A physical phone cannot reach the local API:** Confirm both devices are on the same Wi-Fi, the API is listening on port `3001`, the firewall permits the connection, and the debug host address matches the workstation's current private IPv4 address.
- **An emulator cannot reach the API:** Use the `emulator` variant and verify the Go API is running on the workstation at port `3001`.
- **Registration or sign-in fails:** Check that the shared MySQL schema and required migrations are available. The backend owns authentication and role checks.

## Further documentation

- [Android app guide](docs/android-app-guide.md)
- [Backend API and Socket.IO guide](docs/backend-api-guide.md)
- [MySQL migration status](docs/mysql-migration-status.md)
- [Documentation index](docs/README.md)
