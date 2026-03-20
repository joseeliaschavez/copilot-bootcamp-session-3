# Epics and Stories - Todo App Due Dates, Priorities, and Filters

## MVP Requirements

- Epic: Task Date Management
  - Story: Add optional due date to tasks
    - Acceptance Criteria:
      - A task can be created without a due date.
      - A task can be updated to add, change, or remove a due date.
  - Story: Store due dates in YYYY-MM-DD format
    - Acceptance Criteria:
      - Any saved due date is stored in `YYYY-MM-DD` format.
      - Due dates are stored without a time component.
  - Story: Treat invalid due dates as no due date
    - Acceptance Criteria:
      - Entering an invalid due date does not block task creation or task updates.
      - An invalid due date is treated as absent on the saved task.

- Epic: Task Priority Management
  - Story: Add priority field to tasks
    - Acceptance Criteria:
      - Each task includes a priority value.
      - A priority can be set when creating or updating a task.
  - Story: Limit priority options to P1, P2, and P3
    - Acceptance Criteria:
      - The only valid priority values are `P1`, `P2`, and `P3`.
      - No other priority values are accepted for a task.
  - Story: Default task priority to P3
    - Acceptance Criteria:
      - If no priority is selected, the task is saved with priority `P3`.
      - Tasks without an explicitly chosen priority are displayed as `P3`.
  - Story: Keep task title required
    - Acceptance Criteria:
      - A task cannot be created without a title.
      - A task cannot be updated to have an empty title.

- Epic: Task Filter Views
  - Story: Add All tasks view
    - Acceptance Criteria:
      - The app provides an `All` filter view.
      - Selecting `All` shows the complete task list.
  - Story: Add Today tasks view
    - Acceptance Criteria:
      - The app provides a `Today` filter view.
      - Selecting `Today` shows tasks due on the current date.
  - Story: Add Overdue tasks view
    - Acceptance Criteria:
      - The app provides an `Overdue` filter view.
      - Selecting `Overdue` shows tasks with a due date earlier than the current date.
  - Story: Show completed and incomplete tasks in All view
    - Acceptance Criteria:
      - The `All` view includes completed tasks.
      - The `All` view includes incomplete tasks.
  - Story: Show only incomplete tasks in Today view
    - Acceptance Criteria:
      - The `Today` view excludes completed tasks.
      - The `Today` view includes only incomplete tasks due on the current date.
  - Story: Show only incomplete tasks in Overdue view
    - Acceptance Criteria:
      - The `Overdue` view excludes completed tasks.
      - The `Overdue` view includes only incomplete tasks with due dates earlier than the current date.

- Epic: Task Visual Indicators
  - Story: Show priority badges on tasks
    - Acceptance Criteria:
      - Each task displays its priority as a badge.
      - The badge reflects the task's current priority value.
  - Story: Display P1 badges in red
    - Acceptance Criteria:
      - Tasks with priority `P1` show a red priority badge.
  - Story: Display P2 badges in orange
    - Acceptance Criteria:
      - Tasks with priority `P2` show an orange priority badge.
  - Story: Display P3 badges in gray
    - Acceptance Criteria:
      - Tasks with priority `P3` show a gray priority badge.

- Epic: Local Data Handling
  - Story: Keep task changes stored locally
    - Acceptance Criteria:
      - Due dates and priorities are stored locally with the task data.
      - Filter behavior works using locally stored task data.
  - Story: Avoid backend storage changes
    - Acceptance Criteria:
      - No backend persistence changes are required for due dates, priorities, or filters.
      - No external storage integration is introduced for this scope.

## Post-MVP Requirements

- Epic: Overdue Task Emphasis
  - Story: Highlight overdue tasks visually
    - Acceptance Criteria:
      - Overdue tasks are visually distinguished from non-overdue tasks.
      - The visual highlight makes overdue tasks stand out more clearly in the task list.

- Epic: Task Sorting
  - Story: Sort overdue tasks first
    - Acceptance Criteria:
      - Tasks are ordered with overdue tasks before non-overdue tasks.
  - Story: Sort tasks by priority from P1 to P3
    - Acceptance Criteria:
      - Within the sort order, higher priority tasks appear before lower priority tasks.
      - `P1` tasks appear before `P2`, and `P2` tasks appear before `P3`.
  - Story: Sort tasks by due date in ascending order
    - Acceptance Criteria:
      - When comparing tasks with due dates in the same higher-level grouping, earlier due dates appear before later due dates.
  - Story: Place tasks without due dates last
    - Acceptance Criteria:
      - Tasks without a due date appear after tasks that have a due date.
