# PHP Backend Migration Plan

## Goal

Replace the SYSU App and SYSU Go Node.js APIs with PHP services that run under the target LAMP/RHEL environment. Keep the existing APIs available during migration and preserve their HTTP, authentication, database, and realtime contracts until each replacement is verified.

The React/Vite frontend and Android application are not part of the initial backend rewrite. The frontend can be built into static assets and served by Apache; Node.js/npm would then be a build-time requirement only, not a production API runtime requirement. Replacing the frontend with PHP-rendered pages is a separate decision and is not required to remove Node.js from backend runtime.

## Verified architecture constraints

- SYSU App and SYSU Go have separate Node.js APIs and Socket.IO servers.
- Both services use the shared `sysu_fleet_app` MySQL database.
- Both readiness endpoints check `app_api_idempotency` and `app_system_error_logs`.
- SYSU App exposes `/health/live` and `/health/ready`.
- SYSU Go exposes `/api/health` and `/api/health/ready`.
- SYSU Go's Socket.IO server handles authenticated driver presence, status, location, and driver-action synchronization. Replacing HTTP routes alone does not complete the Go backend migration.
- The Go Android client and App frontend have retry, idempotency, offline queue, and reconnect behavior that must remain compatible.

## Current API surface map

| Service | Route groups found in the current source | Main compatibility concerns |
| --- | --- | --- |
| SYSU App | Auth/session, admin, drivers, QR/queue, SAP, SAP assignments, users, diagnostics, health | Role checks, QR lifecycle, assignment writes, diagnostics recovery, idempotency and CORS |
| SYSU Go | MySQL auth/session, users, dispatch, driver status/profile, QR, SAP, trips, POD, warehouse, diagnostics, readiness | Android API contracts, authenticated writes, outbox acknowledgements and duplicate-action behavior |
| SYSU Go realtime | Socket.IO connection auth, driver status/location, subscriptions, POD notifications, heartbeat/presence, driver-action audit | Rooms/events, acknowledgements, reconnect semantics, ordering, presence expiry and authorization |

These are module-level groups, not yet a complete endpoint-by-endpoint contract. Before porting each group, inventory its exact methods, request/response shapes, auth requirements and status codes from its route/controller tests.

## Migration phases

### 0. Establish the PHP runtime and contract baseline

- Select the supported PHP version and deployment model for the target RHEL release.
- Make PHP CLI and the required extensions available in a development/CI environment before adding runnable PHP code.
- Capture request/response, status-code, authentication, idempotency, and error behavior for the existing APIs.
- Identify a PHP-compatible realtime transport and define its Android and browser contracts before replacing Socket.IO.
- Record exact endpoint contracts by route group; do not treat route names alone as parity evidence.

### 1. Add a parallel PHP health/readiness slice

- Implement the existing App and Go health routes in PHP without redirecting production traffic.
- Read runtime configuration from environment variables; never commit `.env` secrets.
- Probe MySQL through PDO with bounded connection/query timeouts and verify the two required shared tables.
- Match each service's current response schema and readiness status codes.
- Add PHP tests for healthy, database-unavailable, timeout, and response-schema cases.

### 2. Migrate read-only routes

- Port low-risk profile and settings reads first.
- Contract-test response fields, authorization, not-found behavior, and database errors against the Node APIs.

### 3. Migrate authenticated writes and workflows

- Port authentication/session behavior, assignments, QR, trip, proof-of-delivery, diagnostics, and administration in bounded route groups.
- Preserve role checks, validation, idempotency replay/in-progress/5xx handling, and transaction boundaries.
- Run existing client and backend regressions for every migrated route group.

### 4. Replace realtime behavior

- Implement the selected PHP-compatible transport for authenticated live updates, driver presence, acknowledgements, reconnects, and offline outbox sync.
- Update Android and web clients only after the transport contract and failure semantics are tested.
- Exercise disconnect/reconnect, duplicate delivery, delayed acknowledgement, stale session, and unauthorized connection cases.

### 5. Cut over and remove Node runtime

- Cut over one service/route group at a time after contract and regression checks pass.
- Keep rollback to the existing Node service until production verification is accepted.
- Remove Node runtime services and backend npm dependencies only after no API or realtime path depends on them.

## Exit criteria

- All existing HTTP routes have equivalent PHP contract tests.
- Authentication and authorization behavior is unchanged.
- Write routes preserve idempotency and transaction behavior under retries and lost connections.
- Android offline queue and web/Android realtime reconnect tests pass against PHP services.
- MySQL migrations, readiness, backups, and rollback are verified on a non-production RHEL environment.
- Production cutover and Node removal are separately approved.

## Current status

Planning baseline and module-level API map added. No PHP CLI, Composer, Docker or Podman is available in the current Windows workspace, so no PHP implementation or syntax/runtime verification has been performed yet. The first runnable slice requires a PHP CLI with PDO MySQL in a development/CI environment. No existing Node services or client routes have been changed.

## Day-to-day setup during migration

Until a PHP route has passed its contract checks, use the existing Node services as the working system and baseline. From the monorepo root, open separate terminals:

```powershell
Set-Location .\sysu-app\backend
npm run dev
```

```powershell
Set-Location .\sysu-app\frontend
npm run dev
```

```powershell
Set-Location .\sysu-go
npm run dev
```

For the PHP port, add a parallel PHP service and give it a separate local port while it is being developed. Configure PHP CLI with PDO MySQL and pass the same local database settings through environment variables. Compare its responses against the current Node endpoint before sending either client to PHP. The PHP entry point and exact start command will be documented once that slice exists and runs in this workspace.

The React/Vite frontend can remain during backend migration. `npm run dev` is only for local frontend development; production can serve the built `frontend/hosting-dist/` files from Apache. In that arrangement, Node/npm is still needed wherever the frontend build runs, but not to serve the production API or static files. If the requirement is to have no Node.js/npm anywhere, the React/Vite frontend must also be replaced or built externally and delivered as a static artifact.

## Production setup after migration

- Apache serves the static frontend build and forwards HTTP API requests to the PHP services.
- PHP-FPM runs normal PHP API requests.
- The realtime replacement is a separate decision and may need a supervised PHP worker behind Apache; Apache/PHP-FPM alone does not preserve the current bidirectional Socket.IO protocol.
- Keep the existing Node services available for rollback until the migrated API and realtime behavior pass contract, authorization, idempotency, Android outbox, and reconnect checks.

Do not point the Android app or production browser at a PHP service until its route contracts and authentication behavior pass the migration checks. Do not remove Node scripts or dependencies during the parallel migration stage.
