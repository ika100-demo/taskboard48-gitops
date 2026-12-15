---
plan_id: 001-persistent-tasks-in-postgres-with-web-ui
spec: 001-persistent-tasks-in-postgres-with-web-ui
feature: Tasks stored in a Postgres database and listed and created in the web UI
gitops_app: ika100-demo/taskboard48-gitops
status: draft
repos:
  - id: taskboard48-gitops
    shape: gitops-app
    summary: Declare the Postgres resource, wire the Task API to it, run it twice in dev, and give the web UI the Task API address
    acs: [AC-001.1, AC-001.2, AC-001.5, AC-001.6]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard48-api}
      - {replicas: 2, component: taskboard48-api, instance: dev}
      - {env: {TASK_API_URL: 'http://taskboard48-api'}, component: taskboard48-web}
    arguments: |
      `resource: postgres` is what `/resource:add postgres` does: one in-cluster CloudNativePG database (spec A1), empty in
      every environment (A2). `uses` gives taskboard48-api DATABASE_URL and PGHOST/PGPORT/PGDATABASE/PGUSER/PGPASSWORD from
      the operator's app secret. Staging and prod get the same wiring when the components are promoted there (A3).
    depends_on: []
    done: false
  - id: taskboard48-api
    shape: service-python
    summary: Persistent tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.4]
    criteria:
      - "Given tasks were created with `POST /tasks` and the service is started again (new process, same database from `DATABASE_URL`), when a caller sends `GET /tasks`, then the response is 200 with every one of them, each with the same `id`, `title` and `due_date`, oldest first (system AC-001.1) (replaces AC-001.7)"
      - "Given the database holds no task, when a caller sends `GET /tasks`, then the response is 200 with `[]` (system AC-001.1) (replaces AC-001.4)"
      - "Given two instances of the service run against the same database, when a task is created with `POST /tasks` through one of them, then `GET /tasks` answered by either instance contains that task (system AC-001.2)"
      - "Given the database cannot be reached, when a caller sends `POST /tasks` or `GET /tasks`, then the response is 503 within 5 seconds with a JSON body `{\"detail\": \"<non-empty string>\"}`, `GET /ready` answers 503, and `GET /health` still answers 200 (system AC-001.3)"
      - "Given `POST /tasks` answered 503 because the database could not be reached, when the database is reachable again, then `GET /ready` answers 200 and `GET /tasks` contains no task from the failed request (system AC-001.3)"
      - "Given the database is reachable, when a caller sends `POST /tasks` and `GET /tasks`, then the bodies, the status codes 201 and 200, and the 422 answers for `title` (missing, not a string, empty or longer than 200 characters after trimming; `type` missing, string_type, string_too_short, string_too_long) and for `due_date` (not a `YYYY-MM-DD` calendar date) are those of spec 001 AC-001.1 to AC-001.6, and a rejected request stores no task (system AC-001.4)"
    arguments: |
      Connect with `DATABASE_URL` (set by the platform; tests use a throwaway Postgres). The service creates its own table on
      start if missing. `id` stays an opaque server-generated string; order by creation (a timestamp plus a sequence, so equal
      timestamps keep their order). The single-replica / single-worker note in docs/project-notes.md ends with this spec.
      Timeouts per `## Timeouts` of the plan.
    depends_on: []
    done: false
  - id: taskboard48-web
    shape: web-nextjs
    summary: Task list and create form on the start page
    acs: [AC-001.5, AC-001.6, AC-001.7, AC-001.8]
    criteria:
      - "Given the Task API's `GET /tasks` returns tasks, when a person opens `/`, then the page lists every task in the returned order (oldest first) with its title and its `due_date` as `YYYY-MM-DD`, or \"No due date\" when `due_date` is null; given it returns `[]`, the page shows \"No tasks yet\" (system AC-001.5)"
      - "Given a person is on `/`, when they enter a title, optionally pick a due date in a date input (past dates allowed) and submit, then the web server sends `POST /tasks` with `{\"title\", \"due_date\"}` (null when no date) to the Task API at `TASK_API_URL`, the returned task appears in the list without a page reload, and the form is cleared; the browser itself sends no request to the Task API (system AC-001.6)"
      - "Given a person is on `/`, when they submit with an empty or whitespace-only title, or a title longer than 200 characters after trimming, then an error message is shown next to the title field, their input stays in the form, and no `POST /tasks` is sent (system AC-001.7)"
      - "Given the Task API answers `POST /tasks` with 422 and a `detail` entry whose `loc` ends in `title` or `due_date`, when the person submits, then that entry's `msg` is shown next to that field, the input stays in the form, and the list is unchanged (system AC-001.7)"
      - "Given the Task API cannot be reached, does not answer within 5 seconds, or answers `GET /tasks` with anything other than 200 and a JSON array, when a person opens `/`, then the page still loads with status 200, shows \"Tasks could not be loaded\" and still shows the create form (system AC-001.8)"
      - "Given the Task API cannot be reached, does not answer within 5 seconds, or answers `POST /tasks` with anything other than 201 or 422, when a person submits the form, then \"Task could not be saved, please try again\" is shown, the entered title and due date stay in the form, and no task is added to the list (system AC-001.8)"
    arguments: |
      Read `TASK_API_URL` server-side only (never a `NEXT_PUBLIC_` variable); document it in docs/env-vars.md. The browser talks
      to the web's own server (server component plus a route handler or server action), which calls the Task API. English
      wording as in the system spec (A8). No authentication (A4).
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard48-api
    overlay: dev
    apply_after: taskboard48-api
    note: the Postgres-backed image replaces the in-memory one as soon as its PR merges; the database and DATABASE_URL already exist (gitops entry before merge)
  - service: taskboard48-web
    overlay: dev
    apply_after: taskboard48-web
    note: the web only needs the unchanged Task API contract and TASK_API_URL, both in place before it merges
---

## Decomposition

Three entries, no build dependency between them. The Task API's HTTP contract does not change (AC-001.4), so the web UI is
built against the contract below in parallel with the API's switch to Postgres. The gitops entry goes first (`before-merge`):
it declares the database, so that the new API image finds `DATABASE_URL` when it is pinned. No shared library is needed: the
only shared shape is the task JSON, which the contract states.

Levels: level 0 is `taskboard48-gitops` (applied before merge), then `taskboard48-api` and `taskboard48-web` in parallel.

## taskboard48-gitops — Declare the Postgres resource, wire the Task API to it, run it twice in dev, and give the web UI the Task API address

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.5, AC-001.6 · **Depends on:** []

- `resource: postgres` (the `/resource:add postgres` step): the in-cluster database that makes tasks survive restarts (AC-001.1).
- `uses: postgres` on taskboard48-api: the connection variables the API reads.
- `replicas: 2` for taskboard48-api in dev: the only instance today is dev; AC-001.2 is checked there on a real deployment
  and the single-replica limit ends. Staging and prod take their replica count at promotion.
- `TASK_API_URL=http://taskboard48-api` on taskboard48-web: the in-namespace Service address (port 80), so that the browser
  never needs to reach the API (AC-001.5, AC-001.6; spec notes).

## taskboard48-api — Persistent tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.4 · **Depends on:** []

Replaces the process-local `TaskStore` by a Postgres-backed store. It owns durability and sharing between instances
(AC-001.1, AC-001.2), the 503 and readiness behaviour during a database outage with no partial writes (AC-001.3), and keeps
the request/response format and validation unchanged (AC-001.4). Its spec 001 AC-001.7 (empty after restart) and AC-001.4
(empty since start) are contradicted by persistence and are replaced by the first two criteria. It provides the shared rules.

## taskboard48-web — Task list and create form on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

The start page `/` gets the task list and the create form (A5). It owns listing (AC-001.5), creating without reload
(AC-001.6), the title check before sending plus showing the API's 422 `msg` at the field (AC-001.7, A6), and the two failure
messages when the API is down or answers an error (AC-001.8). It consumes the shared rules.

## Contract

Provider: `taskboard48-api`, reached in-cluster at `http://taskboard48-api` (`TASK_API_URL` of the web). Consumer:
`taskboard48-web` (server side only). JSON, UTF-8, no authentication.

**Task object**

| field | type | notes |
|---|---|---|
| `id` | string | non-empty, opaque, server-generated, unique, stable across restarts |
| `title` | string | trimmed, 1 to 200 characters |
| `due_date` | string or null | calendar date `YYYY-MM-DD`, or `null` |

**`GET /tasks`** — 200 with a JSON array of every task object, oldest first (creation order); `[]` when there is none.
503 `{"detail": "<string>"}` when the database cannot be reached.

**`POST /tasks`** — request `{"title": string, "due_date": string | null}`; `due_date` may be omitted (same as null);
unknown extra fields are ignored. 201 with the created task object. 422 on invalid input (see Errors). 503
`{"detail": "<string>"}` when the database cannot be reached; the task is then not stored.

**`GET /ready`** — 200 when the database answers a check query, else 503. **`GET /health`** — 200 while the process runs,
independent of the database.

No events.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard48-api
    consumers: [taskboard48-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard48-api
    consumers: [taskboard48-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard48-api
    consumers: [taskboard48-web]
```

Prose rules: the title length is counted after trimming surrounding whitespace, so a whitespace-only title fails `title-min`.
`title` must be a JSON string (else 422, `type` string_type). `due_date` is optional; when present and not null it must be a
real calendar date in exactly `YYYY-MM-DD` form (else 422 with `loc` ending in `due_date`, `type` value_error); past dates are
accepted. The web UI checks the title rules before sending; it sends the date from a date input, so it does not check the date.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "Task could not be saved, please try again"}
  shown: {taskboard48-web: provider}
```

A 422 body is FastAPI's native form: `{"detail": [{"loc": ["body", "title"], "type": "string_too_long", "msg": "..."}]}`.
The web maps an entry by the last part of `loc` and shows its `msg` next to that field, keeping the input.

503 (database down) has `{"detail": "<string>"}`. The web treats a 503, any other status the contract does not list for the
call, a body that is not the stated JSON, a timeout or an unreachable API alike: listing shows "Tasks could not be loaded",
creating shows "Task could not be saved, please try again" and keeps the input. It never retries a `POST /tasks` by itself.

### Timeouts

- Web to Task API, `GET /tasks` and `POST /tasks`: 5 seconds per request (connect and response together), no automatic retry.
  On timeout or connection error the web behaves as for an unlisted response (above); the page itself still renders.
- Task API to Postgres: connect timeout 3 seconds, statement timeout 3 seconds; when either is hit, or no connection can be
  obtained, the request answers 503 within 5 seconds and a write is rolled back (no partial task).
- `GET /ready`: its database check uses a 1 second timeout and answers 503 on failure, so Kubernetes takes the instance out of
  rotation until the database is back (A7).
- A slow or down database therefore never makes the web wait longer than its own 5 seconds.

## gitops-app PR

1. Before the component PRs merge, the gitops entry applies the four operations in order (resource, uses, replicas, env),
   renders and opens its PR; after Argo reconciles dev, verify the CNPG cluster `postgres` is healthy and the
   taskboard48-api pods have `DATABASE_URL`, two API pods run, and taskboard48-web has `TASK_API_URL=http://taskboard48-api`.
   Until the API pin lands, the two dev pods still run the in-memory image and may show different lists (dev only, short).
2. When taskboard48-api merges, pin its new image in dev; verify `/ready` is 200 on both pods, create a task, restart the
   deployment, and check `GET /tasks` still holds it (AC-001.1, AC-001.2).
3. When taskboard48-web merges, pin it in dev; verify `/` lists the tasks and a task created there appears in the API's
   `GET /tasks` (AC-001.5, AC-001.6). Staging follows by promotion after the green dev smoke (`after-dev-smoke`); prod by
   `/instance:promote`, which also brings the database there.
