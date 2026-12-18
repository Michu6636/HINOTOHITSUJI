# HINOTOHITSUJI

Personal vault for 2027 — task management (TaskNotes), notes and organisation hub.
Used on desktop and Android, synced through git via this repository.

## Vault structure

Title Case top-level folders; plugin-owned `TaskNotes/` keeps its name.

- `Inbox/` — stray-catcher; strays graduate to Areas / Projects / Reference
- `Journal/` — daily free-form notes (core Daily notes plugin; starts
  2027-01-01; template in `Templates/`)
- `Areas/` — one **folder** per life domain: index note (`#area` tag) + that
  area's documents inside. Areas double as project notes (`+Health`)
- `Projects/` — finite efforts; `UNMdP 2027/` holds subject folders with
  `NN - Unit Title` material folders (PDFs + markdown transcripts)
- `Reference/` — destination for evergreen documents (porting happens last)
- `TaskNotes/` — plugin-managed: `Tasks/` (the single home for every task),
  `Views/` (Bases views), `Archive/` (auto-archive target)
- `Templates/` — note templates (daily note)
- `Attachments/` — stray images/files (created on first attachment; synced)

Conventions: every task carries the `#task` tag; habits are **recurring tasks
tagged `#habit`**; a `cancelled` status (with auto-archive) joins the built-in
statuses with the settings patch. Start habit-note bodies from
`Templates/Habit task.md`, then edit each one for its actual routine. Details in
`Areas/Areas.md`, `Projects/UNMdP 2027/UNMdP 2027.md`, and each folder's index
note.

## Sync architecture

- **Desktop:** the [Obsidian Git](https://github.com/Vinzent03/obsidian-git) plugin
  auto-commits and pushes on a timer, and auto-pulls on startup.
- **Android:** the [GitSync](https://github.com/ViscousPot/GitSync) app clones/pushes
  this repo into a phone folder; Obsidian for Android just opens that folder as a vault.

## Golden rules

1. **Never enable the Obsidian Git plugin on mobile.** GitSync owns syncing there;
   two git actors on one repo will fight each other.
2. Let sync finish on one device before editing on the other (GitSync: sync when
   Obsidian opens/closes; desktop plugin: pull on startup + periodic auto-sync).
3. Don't edit the same note on two devices simultaneously — that's how merge
   conflicts happen.
4. Device-local files are gitignored on purpose: `.obsidian/workspace*.json`,
   `.obsidian/community-plugins.json`, `.trash/`, and the Git plugin's `data.json`
   (it contains your GitHub token). Each device enables its own plugins once.
