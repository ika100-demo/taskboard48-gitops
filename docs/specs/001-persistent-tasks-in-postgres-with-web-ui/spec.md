---
spec_id: 001-persistent-tasks-in-postgres-with-web-ui
title: Persistent tasks in Postgres with web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres with web UI

## Problem

The Task API of taskboard48 keeps tasks in memory: every restart or redeploy loses all tasks, and the API can run as a single replica only, because each process would hold its own list. People also have no way to use the system without calling the API by hand, since the web site has no features yet. This feature keeps tasks in a Postgres database, so that they survive restarts and are shared by every API instance, and lets people see and create tasks in the web UI.

## Stories

As a user of taskboard48, I want the tasks I created to still be there after the system was restarted or redeployed, so that I can rely on it as my task list.
**Repos:** taskboard48-api, taskboard48-gitops

As a person using the web UI, I want to see all tasks with their due dates, so that I know what is still to do.
**Repos:** taskboard48-web, taskboard48-api, taskboard48-gitops

As a person using the web UI, I want to create a task with a title and an optional due date, so that I can record a task without calling the API.
**Repos:** taskboard48-web, taskboard48-api

## Acceptance criteria

- **AC-001.1** Given tasks were created with `POST /tasks`, when the Task API restarts or is redeployed, then `GET /tasks` still returns every one of them with the same `id`, `title` and `due_date`, oldest first.
- **AC-001.2** Given the Task API runs as 2 instances, when a task is created through one instance, then a `GET /tasks` answered by either instance contains that task.
- **AC-001.3** Given the database cannot be reached, when a caller sends `POST /tasks` or `GET /tasks`, then the response is 503 with a JSON `detail` message, the readiness probe `/ready` answers 503, and once the database is reachable again no task from the failed requests appears in `GET /tasks`.
- **AC-001.4** Given the Task API is running, when a caller sends `POST /tasks` and `GET /tasks`, then the request and response format, status codes (201, 200) and the 422 validation of `title` (1 to 200 characters after trimming) and `due_date` (`YYYY-MM-DD`) are unchanged from the in-memory version. (guard)
- **AC-001.5** Given tasks exist, when a person opens the web UI's start page, then it lists every task with its title and its due date as `YYYY-MM-DD` (or "No due date" when it has none), oldest first; given no task exists, the page shows "No tasks yet".
- **AC-001.6** Given a person is on the web UI's start page, when they enter a title (and optionally pick a due date) and submit the form, then the new task appears in the list without a manual page reload, the form is cleared, and the task is returned by `GET /tasks` of the Task API.
- **AC-001.7** Given a person is on the web UI's start page, when they submit the form with an empty or whitespace-only title, or a title longer than 200 characters, then an error message is shown next to the title field, their input stays in the form, and no task is created.
- **AC-001.8** Given the Task API cannot be reached or answers with an error, when a person opens the start page or submits the form, then the page still loads and shows "Tasks could not be loaded" (listing) or "Task could not be saved, please try again" (creating), and the entered input stays in the form.

## Non-goals

- Editing, completing or deleting tasks, in the API or in the web UI.
- Filtering, sorting options, search or pagination of the list.
- Users, login or ownership of tasks.
- Moving tasks from the running in-memory API into the database: whatever is in memory at the switch is lost, as on any restart today.
- Backup and restore schedules for the database (a later spec).

## Assumptions

- **A1** The system gets one Postgres database resource, run in-cluster by the platform's database operator (no paid service), used only by taskboard48-api; the web UI never talks to the database directly, only to the Task API (other option: a managed cloud database; affects AC-001.1, AC-001.2, AC-001.3).
- **A2** The database starts empty in every environment; nothing is migrated from the in-memory store (other option: none possible, memory is not exported; affects AC-001.1).
- **A3** The feature reaches every environment the components run in (today dev; staging and prod follow by promotion), no environment limit (other option: dev only; affects all).
- **A4** No authentication, matching the Task API's current decision (taskboard48-api spec 001, A8): anyone who can reach the web UI may see and create tasks (other option: a login in front of the web UI; affects AC-001.5, AC-001.6).
- **A5** The task list and the create form are both on the web UI's start page `/` (other option: separate list and "new task" pages; affects AC-001.5 to AC-001.8).
- **A6** The web UI applies the same title rule as the API (1 to 200 characters after trimming) before sending, and also shows the API's 422 message if one comes back; the due date is picked with a date input and may be in the past (other option: validation only in the API; affects AC-001.7).
- **A7** A database outage answers 503 with a JSON `detail` and makes `/ready` fail, so the instance is taken out of rotation until the database is back (other option: 500, or readiness ignoring the database; affects AC-001.3).
- **A8** The UI wording is English: "No tasks yet", "No due date", "Tasks could not be loaded", "Task could not be saved, please try again" (other option: other wording or language; affects AC-001.5, AC-001.8).

## Notes for the architect

- taskboard48-api spec 001 AC-001.7 ("after a restart `GET /tasks` returns `[]`") is contradicted by AC-001.1 here; the api's component spec derived from this plan should supersede it (`replaces AC-001.7`), and the single-replica limit in that repo's project notes ends.
- The web UI reaches the Task API by its in-namespace service name, wired as system configuration, so that the browser needs no direct access to the API.

## Open questions

None.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-15 created
- 2026-12-15 priority P1 proposed: P1: normal bug or feature
- 2026-12-15 approved
- 2026-12-15 building
- 2026-12-15 done
