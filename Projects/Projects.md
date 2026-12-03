---
type: index
---

# Projects

One note per project. In TaskNotes a "project" is simply **any note that tasks
link to** through their `projects` field — type `+Name` in the task creation
modal, or use the **Add Project** button.

## Conventions

- Create the note here *before* (or while) assigning tasks. The note's name is
  exactly what you type after `+`.
- Suggested frontmatter:
  ```yaml
  ---
  status: active   # active | paused | done
  area: "[[Areas/…]]"
  review: 2027-01-15   # next check-in, optional
  ---
  ```
- Group any task list or Kanban by `projects` (the built-in Kanban view does
  this) to see everything in flight for a project.
- A task that itself has subtasks is a project — TaskNotes shows an indicator
  on its card; use **Create subtask** from its context menu.
- Finished project: set `status: done`, and move the note to `Projects/Archive/`
  whenever convenient.