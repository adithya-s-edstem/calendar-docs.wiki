# API Contracts

Base URL: `/api`

All dates use `YYYY-MM-DD` format. All times use `HH:MM` in 24-hour format. All responses use JSON.

---

## Models

### Event

```json
{
  "id": 1,
  "title": "Team Standup",
  "date": "2026-03-19",
  "start_time": "09:00",
  "end_time": "09:30",
  "is_recurring": true,
  "recurrence_pattern": "daily",
  "series_id": null,
  "created_at": "2026-03-01T10:00:00Z",
  "updated_at": "2026-03-01T10:00:00Z"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | integer | — | Auto-generated primary key |
| `title` | string | yes | Event title (1–100 chars) |
| `date` | string | yes | Date of the event (`YYYY-MM-DD`) |
| `start_time` | string | yes | Start time (`HH:MM`, 24h) |
| `end_time` | string | yes | End time (`HH:MM`, 24h). Must be after `start_time` |
| `is_recurring` | boolean | no | Whether the event recurs. Default: `false` |
| `recurrence_pattern` | string | no | One of: `daily`, `weekly`, `monthly`. Required if `is_recurring` is `true` |
| `series_id` | integer | no | If this event is an override of a recurring series, references the parent event's `id` |
| `created_at` | string | — | ISO 8601 timestamp |
| `updated_at` | string | — | ISO 8601 timestamp |

### Task

```json
{
  "id": 1,
  "title": "Buy vegetables",
  "date": "2026-03-19",
  "status": "pending",
  "is_recurring": true,
  "recurrence_pattern": "monthly",
  "series_id": null,
  "created_at": "2026-03-01T10:00:00Z",
  "updated_at": "2026-03-01T10:00:00Z"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | integer | — | Auto-generated primary key |
| `title` | string | yes | Task title (1–100 chars) |
| `date` | string | yes | Date the task is assigned to (`YYYY-MM-DD`) |
| `status` | string | — | One of: `pending`, `done`, `wont_do`. Default: `pending` |
| `is_recurring` | boolean | no | Whether the task recurs. Default: `false` |
| `recurrence_pattern` | string | no | One of: `daily`, `weekly`, `monthly`. Required if `is_recurring` is `true` |
| `series_id` | integer | no | If this task is an override of a recurring series, references the parent task's `id` |
| `created_at` | string | — | ISO 8601 timestamp |
| `updated_at` | string | — | ISO 8601 timestamp |

### Recurrence Model

Recurring events and tasks are stored as a single parent row with `is_recurring: true`. The backend expands occurrences on the fly when querying date ranges.

- **Skip** — Creates an exception record so the occurrence is hidden on that date.
- **Reschedule (single occurrence)** — Creates a non-recurring override row with `series_id` pointing to the parent, plus an exception on the original date.
- **Edit (single occurrence)** — Same as reschedule: creates an override row with `series_id`.
- **Edit (entire series)** — Updates the parent row directly.
- **Delete (single occurrence)** — Same as skip.
- **Delete (entire series)** — Deletes the parent row and all its overrides/exceptions.

### RecurrenceException

Internal model (not directly exposed via API). Tracks dates to skip for a recurring series.

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Auto-generated primary key |
| `event_id` | integer | References the parent recurring event (nullable) |
| `task_id` | integer | References the parent recurring task (nullable) |
| `date` | string | The date to skip (`YYYY-MM-DD`) |

---

## Error Format

All error responses follow this shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable error message",
    "details": {
      "title": ["Title is required"],
      "end_time": ["End time must be after start time"]
    }
  }
}
```

| HTTP Status | Code | When |
|-------------|------|------|
| 400 | `VALIDATION_ERROR` | Invalid or missing fields |
| 404 | `NOT_FOUND` | Resource does not exist |
| 500 | `INTERNAL_ERROR` | Unexpected server error |

---

## Endpoints

### Events

#### `GET /api/events?start_date={}&end_date={}`

Returns all events (including expanded recurring occurrences) within a date range.

**Query Parameters**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `start_date` | string | yes | Range start (`YYYY-MM-DD`) |
| `end_date` | string | yes | Range end, inclusive (`YYYY-MM-DD`) |

**Response** `200 OK`

```json
{
  "events": [
    {
      "id": 1,
      "title": "Team Standup",
      "date": "2026-03-19",
      "start_time": "09:00",
      "end_time": "09:30",
      "is_recurring": true,
      "recurrence_pattern": "daily",
      "series_id": null
    }
  ]
}
```

For recurring events, each expanded occurrence is returned with the parent's `id` and the occurrence's specific `date`. Override instances appear with their own `id` and `series_id` set.

---

#### `POST /api/events`

Creates a new event.

**Request Body**

```json
{
  "title": "Design Sync",
  "date": "2026-03-19",
  "start_time": "15:00",
  "end_time": "16:00",
  "is_recurring": false
}
```

**Response** `201 Created`

Returns the full Event object.

---

#### `GET /api/events/:id`

Returns a single event by ID.

**Response** `200 OK` — Full Event object.

**Response** `404 Not Found` — Event does not exist.

---

#### `PUT /api/events/:id`

Updates an event. For recurring events, use the `scope` query parameter.

**Query Parameters**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `scope` | string | no | `single` or `series`. Default: `single`. Only relevant for recurring events. |
| `date` | string | no | The specific occurrence date being edited (required when `scope=single` on a recurring event) |

**Request Body** — Partial update. Only include fields to change.

```json
{
  "title": "Updated Title",
  "start_time": "10:00",
  "end_time": "10:30"
}
```

**Response** `200 OK` — Updated Event object.

- `scope=single` on a recurring event: creates an override instance and a recurrence exception on the original date.
- `scope=series`: updates the parent recurring event directly.

---

#### `DELETE /api/events/:id`

Deletes an event.

**Query Parameters**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `scope` | string | no | `single` or `series`. Default: `single` |
| `date` | string | no | The specific occurrence date (required when `scope=single` on a recurring event) |

**Response** `204 No Content`

- `scope=single` on a recurring event: adds a recurrence exception (skip).
- `scope=series`: deletes the parent and all associated overrides/exceptions.

---

#### `POST /api/events/:id/skip`

Skips a single occurrence of a recurring event.

**Request Body**

```json
{
  "date": "2026-03-19"
}
```

**Response** `200 OK`

```json
{
  "message": "Occurrence skipped",
  "date": "2026-03-19"
}
```

---

#### `POST /api/events/:id/reschedule`

Reschedules an event (or a single occurrence of a recurring event) to a new date/time.

**Request Body**

```json
{
  "original_date": "2026-03-19",
  "new_date": "2026-03-20",
  "new_start_time": "14:00",
  "new_end_time": "15:00"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `original_date` | string | yes (recurring) | The occurrence date being rescheduled |
| `new_date` | string | yes | Target date |
| `new_start_time` | string | no | New start time. Defaults to original |
| `new_end_time` | string | no | New end time. Defaults to original |

**Response** `200 OK` — The rescheduled Event object (override instance for recurring, updated original for non-recurring).

---

### Tasks

#### `GET /api/tasks?start_date={}&end_date={}`

Returns all tasks (including expanded recurring occurrences) within a date range.

**Query Parameters**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `start_date` | string | yes | Range start (`YYYY-MM-DD`) |
| `end_date` | string | yes | Range end, inclusive (`YYYY-MM-DD`) |

**Response** `200 OK`

```json
{
  "tasks": [
    {
      "id": 1,
      "title": "Buy vegetables",
      "date": "2026-03-19",
      "status": "pending",
      "is_recurring": true,
      "recurrence_pattern": "monthly",
      "series_id": null
    }
  ]
}
```

---

#### `POST /api/tasks`

Creates a new task.

**Request Body**

```json
{
  "title": "Buy vegetables",
  "date": "2026-03-19",
  "is_recurring": true,
  "recurrence_pattern": "monthly"
}
```

**Response** `201 Created` — Full Task object.

---

#### `GET /api/tasks/:id`

Returns a single task by ID.

**Response** `200 OK` — Full Task object.

**Response** `404 Not Found`

---

#### `PUT /api/tasks/:id`

Updates a task. For recurring tasks, use the `scope` query parameter.

**Query Parameters**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `scope` | string | no | `single` or `series`. Default: `single` |
| `date` | string | no | The specific occurrence date (required when `scope=single` on a recurring task) |

**Request Body** — Partial update.

```json
{
  "title": "Updated task title"
}
```

**Response** `200 OK` — Updated Task object.

---

#### `DELETE /api/tasks/:id`

Deletes a task.

**Query Parameters**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `scope` | string | no | `single` or `series`. Default: `single` |
| `date` | string | no | The specific occurrence date (required when `scope=single` on a recurring task) |

**Response** `204 No Content`

---

#### `POST /api/tasks/:id/done`

Marks a task (or single occurrence) as done.

**Request Body**

```json
{
  "date": "2026-03-19"
}
```

**Response** `200 OK` — Updated Task object with `status: "done"`.

For recurring tasks: creates an override instance with `status: "done"` and `series_id` set.

---

#### `POST /api/tasks/:id/wont-do`

Marks a task (or single occurrence) as won't do.

**Request Body**

```json
{
  "date": "2026-03-19"
}
```

**Response** `200 OK` — Updated Task object with `status: "wont_do"`.

---

#### `POST /api/tasks/:id/reschedule`

Reschedules a task to a different date.

**Request Body**

```json
{
  "original_date": "2026-03-19",
  "new_date": "2026-03-21"
}
```

**Response** `200 OK` — Rescheduled Task object.

---

### Calendar View

#### `GET /api/calendar?month={}&year={}`

Returns a summary of events and tasks for each day in a month, optimized for rendering the monthly calendar grid.

**Query Parameters**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `month` | integer | yes | Month number (1–12) |
| `year` | integer | yes | Four-digit year |

**Response** `200 OK`

```json
{
  "month": 3,
  "year": 2026,
  "days": {
    "2026-03-02": {
      "events": [
        { "id": 1, "title": "Team Standup", "start_time": "09:00", "end_time": "09:30", "is_recurring": true }
      ],
      "tasks": [],
      "total_count": 1
    },
    "2026-03-19": {
      "events": [
        { "id": 1, "title": "Team Standup", "start_time": "09:00", "end_time": "09:30", "is_recurring": true },
        { "id": 5, "title": "1:1 with Manager", "start_time": "11:00", "end_time": "11:30", "is_recurring": false },
        { "id": 6, "title": "Design Sync", "start_time": "15:00", "end_time": "16:00", "is_recurring": false }
      ],
      "tasks": [
        { "id": 1, "title": "Buy vegetables", "status": "pending", "is_recurring": true },
        { "id": 7, "title": "Reply to email", "status": "pending", "is_recurring": false }
      ],
      "total_count": 5
    }
  }
}
```

Only days that have at least one event or task are included in the `days` object. `total_count` is the combined count of events and tasks for that day (used by the "+N more" overflow chip).

---

### Pending Counts

#### `GET /api/pending-counts?date={}`

Returns pending event and task counts for today and the current week. Used by the top bar count pills.

**Query Parameters**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `date` | string | yes | Reference date (`YYYY-MM-DD`), typically today |

**Response** `200 OK`

```json
{
  "today": {
    "events": 3,
    "tasks": 5
  },
  "week": {
    "events": 8,
    "tasks": 12
  }
}
```

The week runs Monday through Sunday containing the given `date`.

---

### Schedule View

#### `GET /api/schedule?start_date={}&limit={}`

Returns a chronological list of upcoming events and tasks, grouped by day. Used by the schedule view.

**Query Parameters**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `start_date` | string | yes | Start from this date (`YYYY-MM-DD`), typically today |
| `limit` | integer | no | Number of days to look ahead. Default: `14` |

**Response** `200 OK`

```json
{
  "days": [
    {
      "date": "2026-03-19",
      "label": "Today",
      "sub_label": "Thursday, March 19",
      "summary": "3 events \u00b7 2 tasks",
      "items": [
        {
          "type": "event",
          "id": 1,
          "title": "Team Standup",
          "start_time": "09:00",
          "end_time": "09:30",
          "is_recurring": true,
          "recurrence_pattern": "daily",
          "series_id": null
        },
        {
          "type": "event",
          "id": 5,
          "title": "1:1 with Manager",
          "start_time": "11:00",
          "end_time": "11:30",
          "is_recurring": false,
          "recurrence_pattern": null,
          "series_id": null
        },
        {
          "type": "task",
          "id": 1,
          "title": "Buy vegetables",
          "status": "pending",
          "is_recurring": true,
          "recurrence_pattern": "monthly",
          "series_id": null
        },
        {
          "type": "event",
          "id": 6,
          "title": "Design Sync",
          "start_time": "15:00",
          "end_time": "16:00",
          "is_recurring": false,
          "recurrence_pattern": null,
          "series_id": null
        },
        {
          "type": "task",
          "id": 7,
          "title": "Reply to email",
          "status": "pending",
          "is_recurring": false,
          "recurrence_pattern": null,
          "series_id": null
        }
      ]
    },
    {
      "date": "2026-03-20",
      "label": "Tomorrow",
      "sub_label": "Friday, March 20",
      "summary": "1 event",
      "items": [
        {
          "type": "event",
          "id": 1,
          "title": "Team Standup",
          "start_time": "09:00",
          "end_time": "09:30",
          "is_recurring": true,
          "recurrence_pattern": "daily",
          "series_id": null
        }
      ]
    }
  ]
}
```

Items within each day are sorted: events by `start_time` ascending, then tasks. Days with no items are omitted.

---

## Endpoint Summary

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/events?start_date&end_date` | List events in date range |
| `POST` | `/api/events` | Create event |
| `GET` | `/api/events/:id` | Get single event |
| `PUT` | `/api/events/:id` | Update event |
| `DELETE` | `/api/events/:id` | Delete event |
| `POST` | `/api/events/:id/skip` | Skip recurring occurrence |
| `POST` | `/api/events/:id/reschedule` | Reschedule event |
| `GET` | `/api/tasks?start_date&end_date` | List tasks in date range |
| `POST` | `/api/tasks` | Create task |
| `GET` | `/api/tasks/:id` | Get single task |
| `PUT` | `/api/tasks/:id` | Update task |
| `DELETE` | `/api/tasks/:id` | Delete task |
| `POST` | `/api/tasks/:id/done` | Mark task done |
| `POST` | `/api/tasks/:id/wont-do` | Mark task won't do |
| `POST` | `/api/tasks/:id/reschedule` | Reschedule task |
| `GET` | `/api/calendar?month&year` | Monthly calendar view data |
| `GET` | `/api/pending-counts?date` | Today/week pending counts |
| `GET` | `/api/schedule?start_date&limit` | Schedule view data |
