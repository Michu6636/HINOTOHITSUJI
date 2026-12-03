---
type: index
---

# Areas

Ongoing life domains — unlike projects, they have **no finish line**. One note
per area lives in this folder.

## Conventions

- One note per area, named the way you want it to appear in views (e.g.
  `Health.md`, `Work.md`).
- Attach an area to a task with the frontmatter property
  `area: "[[Areas/Health]]"`. To get it into the task creation modal and
  natural-language parsing, register `area` as a custom field under
  **Settings → TaskNotes → Task Properties**.
- Group any list or board by `area` — see the "By area" view in
  `TaskNotes/Views/habits-and-areas.base`.
- Each area note carries a review cadence (`review: weekly | monthly`) so
  nothing rots silently.

## Starter list

Rename, add, delete as yours take shape:

- Health
- Work
- Finances
- Home
- Learning
- Relationships
- Creative

## New area note — template

```markdown
---
type: area
review: monthly
---
# <Name>

**Why it matters:**

**Current focus:**

**Review notes:**
```