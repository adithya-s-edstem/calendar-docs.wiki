# Wireframes and Design

## Screens

### 1. Monthly Calendar View (`/calendar`)

The default view. Full-width calendar grid showing the current month with event and task chips on each day. Top bar includes navigation, pending counts, view toggle, and create button.

![Monthly Calendar View](wireframes/01-monthly-calendar.png)

### 2. Calendar with Day Agenda Sidebar (`/calendar/:date`)

When a date is clicked, a right sidebar slides in showing all events and tasks for that day. Each item shows inline action buttons. The selected date cell is highlighted with an orange outline.

![Calendar with Day Agenda Sidebar](wireframes/02-calendar-with-sidebar.png)

### 3. Event Creation Modal

Modal overlay triggered by the "+ New" button or sidebar "+ Add Event". Includes Event/Task toggle tabs, title, date, start/end time fields, and a recurring toggle with repeat frequency selector.

![Event Creation Modal](wireframes/03-event-creation-modal.png)

### 4. Task Creation Modal

Same modal with the Task tab selected. Simpler form — no time fields. Shows the recurring toggle in the enabled state with a repeat frequency dropdown.

![Task Creation Modal](wireframes/04-task-creation-modal.png)

### 5. Schedule View (`/schedule`)

Chronological list of upcoming events and tasks grouped by day. Each item shows time, title, type badge, and action buttons. Today's section is highlighted with an orange accent.

![Schedule View](wireframes/05-schedule-view.png)

### 6. Loading State

Skeleton shimmer loading state for the calendar grid. Preserves the layout structure while data is being fetched.

![Loading State](wireframes/06-loading-state.png)

### 7. Error State

Shown when the API fails to load calendar data. Includes error icon, message, retry/home buttons, and a technical error detail strip.

![Error State](wireframes/07-error-state.png)

### 8. 404 Not Found (`*`)

Minimal page shown for unmatched routes. Large 404 code, short message, and a single CTA to return to the calendar.

![404 Not Found](wireframes/08-404-not-found.png)

---

## Design System

### Colors

| Token | Hex | Usage |
|-------|-----|-------|
| Background | `#F8F9FB` | Page background |
| Surface | `#FFFFFF` | Cards, cells, modals, top bar |
| Primary | `#1A1A2E` | Headings, logo, primary text |
| Accent | `#E67E22` | CTAs, highlights, today indicator, task chips |
| Blue | `#3B82F6` | Event chips, event sidebar accents |
| Text Secondary | `#8B92A5` | Labels, meta text, day headers |
| Text Tertiary | `#5A6072` | Button text, form labels |
| Border | `#E2E5EB` | Dividers, cell gaps, input borders |
| Hover Border | `#D5D9E0` | Button borders, interactive borders |
| Muted Background | `#F1F3F6` | Toggle backgrounds, pills, skeleton base |
| Error | `#DC2626` | Error icon, error detail text |
| Error Background | `#FEF2F2` | Error icon circle, error detail strip |
| Event Chip BG | `#E8F0FE` | Event chip background |
| Event Chip Text | `#1D4ED8` | Event chip text |
| Task Chip BG | `#FEF3E2` | Task chip background |
| Task Chip Text | `#B45309` | Task chip text |

### Typography

| Element | Size | Weight | Color |
|---------|------|--------|-------|
| Logo | 26px | 800 | Primary |
| Page Title (Month) | 24px | 800 | Primary |
| Sidebar Day Name | 20px | 800 | Primary |
| Section Headers | 12-13px | 700 | Secondary, uppercase |
| Body Text | 14-16px | 600-700 | Primary |
| Meta / Time | 13px | 500 | Secondary |
| Chips | 12px | 600 | Chip-specific |
| Buttons | 13-15px | 600-700 | Varies |

Font stack: `'Segoe UI', system-ui, sans-serif` (wireframe default — to be replaced with a custom font during implementation).

### Spacing & Radius

- **Border radius**: 8px (buttons, inputs), 10px (toggles, pills, modals), 14px (calendar grid, cards)
- **Page padding**: 36px horizontal
- **Card padding**: 12-14px internal
- **Grid gap**: 1-2px (calendar cells)

### UX Patterns

- **Modal overlay** — Used for event/task creation and editing. Dims background with `rgba(26,26,46,0.45)`.
- **Right sidebar** — Slides in on date click for day agenda. Closeable via X button.
- **View toggle** — Pill-style toggle in top bar to switch between Month and Schedule views.
- **Pending count pills** — Always visible in top bar showing today's and this week's event/task counts.
- **Skeleton loading** — Shimmer animation on placeholder shapes matching the calendar grid layout.
- **Inline actions** — Edit, Delete, Skip, Reschedule, Done, Won't Do shown as small buttons directly on each item.
- **Event/Task toggle** — Tabs at top of creation modal to switch between Event and Task forms.
- **Recurring toggle** — Switch control that reveals/enables the repeat frequency selector.
