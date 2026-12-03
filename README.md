# HINOTOHITSUJI

Personal vault for 2027 — task management (TaskNotes), notes and organisation hub.
Used on desktop and Android, synced through git via this repository.

## Vault structure

- `Inbox/` — quick capture; triage weekly (see its index note)
- `Projects/` — one note per project; tasks link via `+Project`
- `Areas/` — one note per life area; tasks reference it via the `area` property
- `Daily/` — daily notes (core plugin, template in `Templates/`)
- `TaskNotes/` — plugin-managed: `Tasks/` (task notes), `Views/` (Bases views),
  `Archive/` (auto-archive target)
- `Templates/` — note templates (daily note)
- `Attachments/` — images & files (created on first attachment; synced)

Conventions: every task carries the `#task` tag; habits are **recurring tasks
tagged `#habit`** with an `area: "[[Areas/…]]"` property (see the example in
`TaskNotes/Tasks/Read 30 minutes.md` and the views in
`TaskNotes/Views/habits-and-areas.base`). Details in `Areas/Areas.md`.

## Sync architecture

Full step-by-step for both devices (including authentication and
troubleshooting): see [SETUP.md](SETUP.md).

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
