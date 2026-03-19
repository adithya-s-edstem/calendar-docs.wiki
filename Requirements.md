# Requirements

A calendar application for tracking events and tasks.

## Domain Concepts

**Events** — Time-bound items that occupy a specific slot (e.g., "Team standup 11am–12pm"). Events end when their time slot passes. Can be recurring.
Actions: edit, skip, reschedule, delete.

**Tasks** — Actionable checklist items with no fixed time slot (e.g., "Buy vegetables"). Tasks persist until the user acts on them. Can be recurring.
Actions: edit, mark done, reschedule, mark as won't do, delete.

## Views

- **Monthly calendar view** — Grid displaying the full month with event/task indicators per day.
- **Schedule view** — Chronological list of upcoming events and tasks.
- **Day agenda sidebar** — Shown on date click; displays all events and tasks for that day.

## Interactions

- **Date click** — Clicking a date in the monthly view opens the day agenda sidebar and provides an option to create an event or task.
- **Event creation** — User selects a date, chooses "Event", sets a title, start time, end time, and optionally sets recurrence.
- **Task creation** — User selects a date, chooses "Task", sets a title, and optionally sets recurrence.
- **Event actions** — User can edit, skip (for recurring), reschedule to another date/time, or delete an event.
- **Task actions** — User can edit, mark as done, reschedule to another date, mark as won't do, or delete a task.
- **Pending counts** — Daily and weekly counts of pending tasks and events are always visible in the calendar view.
- **View switching** — User can toggle between monthly calendar view and schedule view.

## Design Goals

- Modern, sleek UI. Not crowded, no wasted space.
- Optimized for fast workflows.