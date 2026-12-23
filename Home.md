# Fauxpoint

Fauxpoint is an API-first HTTP mocking platform. You authenticate, create API
keys, organize mock endpoints into workspaces, and expose configured HTTP
responses through runtime URLs.

```text
GET https://api.fauxpoint.dev/m/my-workspace/users/123
```

*   **Management API** (`/api/v1/*`) — workspaces, mock endpoints, and request
    logs. Authenticated with an API key.
*   **Runtime API** (`/m/*`) — workspace-scoped mock URLs; public workspaces are
    open, private workspaces require a runtime credential.
*   **Auth API** (`/api/auth/*`) — sign-up, sign-in, and API-key management,
    provided by Better Auth.

Backend-only MVP — no frontend, dashboard, or CLI.

## Current limitations

*   Mock responses are static JSON only — no templating, scenarios, conditional
    rules, or proxying (see [Mocks](Mocks)).
*   Workspaces are single-user; there is no team collaboration.
*   Runtime rate limiting is per server instance (in-memory) — it is not shared
    across replicas.
*   Request logs have no automatic retention/expiry — they live until the
    workspace is deleted (see [Logs](Logs)).
*   Test coverage is unit/integration via `bun test`; there are no browser
    end-to-end tests. k6 load tests live in `tests/k6/` — see
    [Self-Hosting](Self-Hosting#performance-tests-k6).

## Get started

*   [Quickstart](Quickstart) — install, run, and make your first authenticated request.
*   [Authentication](Authentication) — sessions, API keys, and runtime credentials.
*   [Mocks](Mocks) — configuring static mock responses.
*   [Runtime](Runtime) — calling mock URLs and access modes.
*   [Logs](Logs) — inspecting runtime request history.
*   [API Reference](API-Reference) — OpenAPI spec and endpoint conventions.
*   [Errors](Errors) — error codes and response shapes.
*   [Self-Hosting](Self-Hosting) — configuration and deployment notes.

Stack: Bun · TypeScript · Elysia · PostgreSQL · Drizzle ORM · Better Auth ·
Bun Test.
