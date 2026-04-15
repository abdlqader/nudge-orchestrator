# Nudge Monorepo — Workspace Instructions

This workspace contains three tightly coupled projects that share a common task data contract. Every feature change must be propagated across all three.

## Project Map

| Folder | Tech | Port | Role |
|---|---|---|---|
| `nudge/` | Go 1.21, Gin, GORM, SQLite/Turso | `8080` | REST API backend |
| `nudge-ai/` | Python 3, FastAPI, Pipenv | `8000` | AI agent + LLM proxy |
| `nudge-app/` | Flutter (Dart) | — | Mobile frontend |

## Cross-Project Data Contract (CRITICAL)

The **Task model** and **RecurringTask model** are the shared contracts. All three projects must stay in sync:

### Task Fields
```
id               UUID
user_id          UUID  (FK → User)
recurring_task_id UUID? (FK → RecurringTask — set when created from a ghost occurrence)
name             string
task_category    ANCHOR | TRANSIT | ACTION
status           CREATED | COMPLETED | FAILED | DEFERRED
expected_duration int? (minutes, 1–1440)
expected_units   int? (1–1000)
actual_duration  int? (minutes)
actual_units     int? (0–expected_units)
category         string? (user-defined tag)
notes            string?
deadline         datetime?
start_at         datetime?
created_at       datetime
updated_at       datetime
completed_at     datetime?
```

### RecurringTask Fields (template — never duplicated)
```
id                    UUID
user_id               UUID  (FK → User)
name                  string
task_category         ANCHOR | TRANSIT | ACTION
recurrence_type       DAILY | WEEKLY | MONTHLY_DATE | MONTHLY_PATTERN
recurrence_interval   int?  (DAILY: every N days, default 1)
recurrence_days       int[]? (WEEKLY: [1=Mon..7=Sun], stored as JSON string in DB)
recurrence_day_of_month int? (MONTHLY_DATE: 1–31)
recurrence_pattern    string? (MONTHLY_PATTERN: "first_monday", "last_friday", etc.)
expected_duration     int?  (minutes)
expected_units        int?
category              string?
notes                 string?
start_at              int?  (minutes from midnight, 0–1439)
is_active             bool  (false = paused, hides future ghosts)
created_at            datetime
updated_at            datetime
```

### Recurring Task Design
- Templates are stored once; **occurrences are projected client-side** in Flutter via `RecurringTask.occursOnDate(date)`
- A **ghost occurrence** appears in the day timeline when a template fires on that date but no Task with `recurring_task_id` matching that template exists for that date
- When a user taps a ghost → `CreateTaskScreen` opens pre-filled from the template; on save → a real `Task` is created with `recurring_task_id` set
- **Editing a template** only affects future ghosts — past `Task` records are untouched

### Auth Flow
- Backend issues JWT on `POST /auth/login` (returns `{ token }`)
- All task routes require `Authorization: Bearer <token>`
- `nudge-ai/` proxies auth and stores the token in `ContextVar` (`tools/nudge_api.py`)
- `nudge-app/` stores token via `AuthService` and injects it in every HTTP call

## API Surface (nudge/ backend)

```
POST   /auth/register
POST   /auth/login
GET    /health

# Protected — requires JWT
POST   /tasks
GET    /tasks          ?status= &task_category= &category= &search=
GET    /tasks/:id
PUT    /tasks/:id
DELETE /tasks/:id

POST   /recurring-tasks
GET    /recurring-tasks
GET    /recurring-tasks/:id
PUT    /recurring-tasks/:id
DELETE /recurring-tasks/:id
```

## Key File Locations

**nudge/ (Go backend)**
- Models: `nudge/internal/models/task.go`, `user.go`, `models.go`, `recurring_task.go`
- Handlers: `nudge/internal/handlers/task.go`, `auth.go`, `recurring_task.go`
- Routes: `nudge/internal/routes/routes.go`
- DB/migrations: `nudge/internal/database/`
- Docs: `nudge/docs/` (01–05 modules)

**nudge-ai/ (Python AI service)**
- FastAPI app: `nudge-ai/api.py`
- Agent: `nudge-ai/ai_agent/agent.py`
- Nudge API tools: `nudge-ai/tools/nudge_api.py` (task + recurring task tools)
- Tool registry: `nudge-ai/tools/registry.py`
- Config: `nudge-ai/config.py`

**nudge-app/ (Flutter)**
- Entry: `nudge-app/lib/main.dart`
- Task model: `nudge-app/lib/models/task.dart`
- RecurringTask model: `nudge-app/lib/models/recurring_task.dart`
- Task service: `nudge-app/lib/services/task_service.dart`
- RecurringTask service: `nudge-app/lib/services/recurring_task_service.dart`
- Auth service: `nudge-app/lib/services/auth_service.dart`
- Screens: `nudge-app/lib/screens/`
- API config: `nudge-app/lib/config/api_config.dart`

## Propagation Rule

When any of the following change, update **all three projects**:
1. Task fields (model, handler, service, UI)
2. Enum values for `task_category` or `status`
3. New API endpoints
4. Auth mechanism changes

## Build Commands

```bash
# nudge/ backend
cd nudge && go run main.go

# nudge-ai/
cd nudge-ai && pipenv run python api.py

# nudge-app/
cd nudge-app && flutter run
```

## Invoke the Orchestrator

Use `@nudge-orchestrator` for any cross-project feature change. It will coordinate all three specialist agents automatically.
