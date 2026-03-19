# Product Requirements Document (PRD) - Todo App Due Dates, Priorities, and Filters

## 1. Overview

We are upgrading the current Todo app, which today only supports a task title and completed status, to make it more practical without making it overly complex. The goal is to deliver a simple, teachable MVP that helps users understand urgency and organize work more effectively, while keeping the app local-only and avoiding backend changes. Users should be able to assign optional due dates, set task priority, and switch quickly between all tasks, tasks due today, and overdue tasks.

---

## 2. MVP Scope

- Add an optional `dueDate` field to each task.
- Store `dueDate` using ISO `YYYY-MM-DD` format.
- Treat invalid `dueDate` values as absent rather than blocking the task.
- Add a `priority` field with allowed values `P1`, `P2`, and `P3`.
- Default `priority` to `P3` when no priority is selected.
- Keep `title` as a required field for every task.
- Add filter views for `All`, `Today`, and `Overdue`.
- In the `All` view, show both completed and incomplete tasks.
- In the `Today` and `Overdue` views, show only incomplete tasks.
- Display priority visually using color-coded badges: `P1` red, `P2` orange, `P3` gray.
- Keep storage local only, with no backend or external storage changes.

---

## 3. Post-MVP Scope

- Visually highlight overdue tasks so they stand out more clearly.
- Add sorting in the following order: overdue tasks first, then priority from `P1` to `P3`, then due date in ascending order, with tasks that have no due date listed last.

---

## 4. Out of Scope

- Notifications.
- Recurring tasks.
- Multi-user support.
- Keyboard navigation enhancements.
- External storage or backend persistence changes.
