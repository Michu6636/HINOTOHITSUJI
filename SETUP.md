# Vault Setup & Sync Guide

How to get this vault running on desktop and Android. The sync backbone is this
GitHub repo (private), branch `main`.

- **Desktop:** the Obsidian **Git** plugin. Version 2.44.0 drives your *real
  system git* on desktop, so it reuses your normal GitHub sign-in
  (credential manager) — in most cases you never touch a token.
- **Android:** the **GitSync** app clones/pushes the repo into a phone folder.
  Obsidian for Android only opens that folder as a vault — the Git *plugin* is
  never enabled on the phone.

## 0. Prerequisites (desktop)

1. **Git installed.** The plugin launches your system git; without it you get a
   "Git is not ready" state and nothing syncs. Check in a terminal:
   `git --version`.
   - Windows: [git-scm.com](https://git-scm.com) (Git for Windows bundles Git
     Credential Manager → browser-based GitHub sign-in). The plugin also
     auto-tries `C:\Program Files\Git\cmd\git.exe`.
   - macOS: `xcode-select --install`
   - Linux: your package manager (`apt install git`, etc.)
   - If git lives somewhere unusual, Settings → Git → Advanced has a field for
     the git binary path (plus extra PATH entries / env vars).
2. **Git author identity** (commits fail without it — "Please tell me who you
   are"):
   ```
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
   …or set **Repository author name / email** under Settings → Git → Identity.

## 1. Desktop

### 1.1 Clone & open
- Command palette (`Ctrl/Cmd+P`) → **"Git: Clone an existing remote repo"** →
  `https://github.com/Michu6636/HINOTOHITSUJI.git`
  *(or clone in a terminal and use Obsidian → "Open folder as vault")*

### 1.2 First authentication (one time)
The repo is private, so the first push/pull must identify you. Expect one of:
1. **Windows:** a browser window from Git Credential Manager → "Sign in with
   your browser" → authorize GitHub. Done — no token copying, ever.
2. **macOS:** a keychain dialog asking for GitHub username + password (or a
   PAT). One time; stored in the keychain afterwards.
3. **No helper available:** the plugin shows its **own in-Obsidian dialog**
   asking for username/password → username = your GitHub username, password =
   a personal access token (how to create one: below).

**Creating a PAT (only if something actually asks for a password):**
github.com → Settings → Developer settings → Personal access tokens →
**Fine-grained tokens** → Generate new token → set an expiry → Repository
access: *Only select repositories* → `HINOTOHITSUJI` → Permissions →
**Contents: Read and write**. (A classic token with `repo` scope also works.)
Revoke or rotate it any time on the same page.

### 1.3 Enable plugins (one time, per device)
Settings → Community plugins → enable community plugins → turn on **Git** and
**TaskNotes**. Confirm the **Bases** core plugin is enabled (TaskNotes needs
it). The enabled-plugins list is deliberately *not* synced (see `.gitignore`),
so this step happens once per device.

### 1.4 Configure the Git plugin (Settings → Git)
Defaults are conservative — nothing automatic runs until you set these:

| Page | Setting | Value |
|---|---|---|
| Automatic | Auto commit-and-sync interval (minutes) | **5** |
| Automatic | Auto commit-and-sync after stopping file edits | **on** |
| Automatic | Auto pull interval (minutes) | **5** |
| (repository section) | Pull on startup | **on** |
| (repository section) | Push on commit-and-sync | **on** (default) |
| (repository section) | Pull on commit-and-sync | **on** (default) |
| Identity | Repository author name / email | your details |

Everything else (remote `origin`, branch `main`, commit message
`vault backup: {{date}}`) is auto-detected or a sensible default.

### 1.5 Test
1. Create a note (e.g. `sync-test.md`).
2. Wait ≤5 minutes, or `Ctrl/Cmd+P` → **"Git: Commit-and-sync"**.
3. The commit should appear on GitHub.

## 2. Android (GitSync)

1. Install **GitSync** (Play Store / F-Droid / GitHub releases). The free tier
   covers one repository — all this vault needs.
2. **Auth:** "Sign in with GitHub" (OAuth) — **no token needed**.
   (Alternative: HTTPS + username + PAT.)
3. **Clone** the repo → **Nested Clone** → pick a shared-storage folder, e.g.
   `Documents/GitSync/HINOTOHITSUJI`. Grant "All files access" when asked.
4. Obsidian → **Open folder as vault** → select that folder.
5. Enable **TaskNotes** in community plugins. **Never enable the Git plugin on
   the phone** — GitSync owns syncing there; two git actors on one repo fight.
6. GitSync settings: link **Obsidian** as the app → sync when Obsidian
   **opens/closes**. Optional: schedule every 15–30 min, Wi-Fi only. Whitelist
   GitSync from battery optimization so background syncs survive.
7. **Test:** edit a note on the phone → confirm GitSync synced → see it on
   desktop.

## 3. Daily rules

- Let one device finish syncing before editing on the other.
- Never edit the same note on two devices simultaneously — that's how merge
  conflicts are born. GitSync resolves/backs up conflicts; on desktop the
  plugin surfaces them → fix the file, then Commit-and-sync.
- Device-local files are gitignored on purpose: `.obsidian/workspace*.json`,
  `.obsidian/community-plugins.json`, `.trash/`, and the Git plugin's
  `data.json` (per-device settings).
- Bonus: git history is a time machine — any note can be restored to any day.

## 4. Troubleshooting

| Symptom | Fix |
|---|---|
| "Git is not ready" in plugin settings | Git not installed / not on PATH → install it, or set the git binary path under Settings → Git → Advanced |
| Authentication failed / 401 | Stale credentials. Windows: Credential Manager → remove GitHub entries → retry (browser sign-in reappears). macOS: Keychain Access. Or paste a fresh PAT when prompted |
| Commits fail: "please tell me who you are" | Set author name/email (step 0.2 or the Identity page) |
| Plugins look disabled after a pull | Expected, once — the enabled list is per-device. Re-enable Git + TaskNotes |
| Phone changes missing on desktop | Desktop pulls on startup and every 5 min; or `Ctrl/Cmd+P` → "Git: Pull" |
| Desktop changes missing on phone | Open GitSync or Obsidian (sync-on-open), or use the manual sync / Quick Settings tile |