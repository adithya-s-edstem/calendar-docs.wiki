# Frontend Routes

## Routes

| Route | Purpose |
|-------|---------|
| `/` | Redirects to `/calendar` |
| `/calendar` | Monthly calendar view. Day agenda sidebar opens inline on date click. |
| `/calendar/:date` | Monthly view with a specific date selected and its agenda sidebar open |
| `/schedule` | Schedule view — chronological list of upcoming events and tasks |
| `*` | 404 Not Found |

## Notes

- Event and task creation/editing are handled via modals, not separate routes — keeps workflows fast and avoids navigating away from the calendar.
- `/calendar/:date` captures the selected date in the URL for shareability and bookmarkability.
