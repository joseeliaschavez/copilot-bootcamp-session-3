# Epics and Stories - Todo App Due Dates, Priorities, and Filters

## MVP Requirements

### Epics

- Epic: Task Date Management
- Epic: Task Priority Management
- Epic: Task Filter Views
- Epic: Task Visual Indicators
- Epic: Local Data Handling

### Stories

- Epic: Task Date Management
  - Story: Add optional due date to tasks
  - Story: Store due dates in YYYY-MM-DD format
  - Story: Treat invalid due dates as no due date

- Epic: Task Priority Management
  - Story: Add priority field to tasks
  - Story: Limit priority options to P1, P2, and P3
  - Story: Default task priority to P3
  - Story: Keep task title required

- Epic: Task Filter Views
  - Story: Add All tasks view
  - Story: Add Today tasks view
  - Story: Add Overdue tasks view
  - Story: Show completed and incomplete tasks in All view
  - Story: Show only incomplete tasks in Today view
  - Story: Show only incomplete tasks in Overdue view

- Epic: Task Visual Indicators
  - Story: Show priority badges on tasks
  - Story: Display P1 badges in red
  - Story: Display P2 badges in orange
  - Story: Display P3 badges in gray

- Epic: Local Data Handling
  - Story: Keep task changes stored locally
  - Story: Avoid backend storage changes

### Acceptance Criteria

- Story: Add optional due date to tasks
  - A task can be created without a due date.
  - A task can be updated to add, change, or remove a due date.

- Story: Store due dates in YYYY-MM-DD format
  - Any saved due date is stored in `YYYY-MM-DD` format.
  - Due dates are stored without a time component.

- Story: Treat invalid due dates as no due date
  - Entering an invalid due date does not block task creation or task updates.
  - An invalid due date is treated as absent on the saved task.

- Story: Add priority field to tasks
  - Each task includes a priority value.
  - A priority can be set when creating or updating a task.

- Story: Limit priority options to P1, P2, and P3
  - The only valid priority values are `P1`, `P2`, and `P3`.
  - No other priority values are accepted for a task.

- Story: Default task priority to P3
  - If no priority is selected, the task is saved with priority `P3`.
  - Tasks without an explicitly chosen priority are displayed as `P3`.

- Story: Keep task title required
  - A task cannot be created without a title.
  - A task cannot be updated to have an empty title.

- Story: Add All tasks view
  - The app provides an `All` filter view.
  - Selecting `All` shows the complete task list.

- Story: Add Today tasks view
  - The app provides a `Today` filter view.
  - Selecting `Today` shows tasks due on the current date.

- Story: Add Overdue tasks view
  - The app provides an `Overdue` filter view.
  - Selecting `Overdue` shows tasks with a due date earlier than the current date.

- Story: Show completed and incomplete tasks in All view
  - The `All` view includes completed tasks.
  - The `All` view includes incomplete tasks.

- Story: Show only incomplete tasks in Today view
  - The `Today` view excludes completed tasks.
  - The `Today` view includes only incomplete tasks due on the current date.

- Story: Show only incomplete tasks in Overdue view
  - The `Overdue` view excludes completed tasks.
  - The `Overdue` view includes only incomplete tasks with due dates earlier than the current date.

- Story: Show priority badges on tasks
  - Each task displays its priority as a badge.
  - The badge reflects the task's current priority value.

- Story: Display P1 badges in red
  - Tasks with priority `P1` show a red priority badge.

- Story: Display P2 badges in orange
  - Tasks with priority `P2` show an orange priority badge.

- Story: Display P3 badges in gray
  - Tasks with priority `P3` show a gray priority badge.

- Story: Keep task changes stored locally
  - Due dates and priorities are stored locally with the task data.
  - Filter behavior works using locally stored task data.

- Story: Avoid backend storage changes
  - No backend persistence changes are required for due dates, priorities, or filters.
  - No external storage integration is introduced for this scope.

### Technical Requirements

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

## Post-MVP Requirements

### Epics

- Epic: Overdue Task Emphasis
- Epic: Task Sorting

### Stories

- Epic: Overdue Task Emphasis
  - Story: Highlight overdue tasks visually

- Epic: Task Sorting
  - Story: Sort overdue tasks first
  - Story: Sort tasks by priority from P1 to P3
  - Story: Sort tasks by due date in ascending order
  - Story: Place tasks without due dates last

### Acceptance Criteria

- Story: Highlight overdue tasks visually
  - Overdue tasks are visually distinguished from non-overdue tasks.
  - The visual highlight makes overdue tasks stand out more clearly in the task list.

- Story: Sort overdue tasks first
  - Tasks are ordered with overdue tasks before non-overdue tasks.

- Story: Sort tasks by priority from P1 to P3
  - Within the sort order, higher priority tasks appear before lower priority tasks.
  - `P1` tasks appear before `P2`, and `P2` tasks appear before `P3`.

- Story: Sort tasks by due date in ascending order
  - When comparing tasks with due dates in the same higher-level grouping, earlier due dates appear before later due dates.

- Story: Place tasks without due dates last
  - Tasks without a due date appear after tasks that have a due date.

### Technical Requirements

- Visually highlight overdue tasks so they stand out more clearly.
- Add sorting in the following order: overdue tasks first, then priority from `P1` to `P3`, then due date in ascending order, with tasks that have no due date listed last.
