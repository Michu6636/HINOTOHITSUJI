---
id: 3f9d2b7c-5a41-4e88-9c6d-1b2f3a4e5d6c
status: open
priority: normal
scheduled: 2026-12-04
recurrence: RRULE:FREQ=DAILY
recurrence_anchor: completion
area: "[[Areas/Health]]"
tags:
  - task
  - habit
timeEstimate: 30
dateCreated: 2026-12-03T22:00:00
---

# Read 30 minutes

> Example habit — recurring task, the native TaskNotes way of modelling habits.
> Rename, reschedule or delete freely.

- **Rhythm:** every day; the next occurrence is anchored to the day you
  complete it (`recurrence_anchor: completion`), so a missed day shifts the
  streak instead of piling up overdue instances.
- **Streak / log:** complete the instance when done; start/stop the timer or a
  Pomodoro session on the task to record actual time (`timeEntries` in
  frontmatter). `complete_instances` in the frontmatter is your completion
  history.
- Tagged `#habit` so the "Habits" view in
  `TaskNotes/Views/habits-and-areas.base` picks it up.