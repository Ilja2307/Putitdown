# SETUP.md — One-Time Setup Before Bootstrap

> What you do **once**, on your Windows machine, before invoking Claude Code for the first time.
>
> Pure Windows workflow — no WSL needed. Git Bash handles shell scripts.

---

## 1. Prerequisites Checklist

You need on Windows:

- Node.js 20+ (you already have this)
- Claude Code in VS Code (you already have this)
- JDK 17
- Git for Windows (provides Git Bash for shell scripts)

Optional but recommended (only needed at Task 14):

- Android Studio (for emulator + signed APK building)
- Android SDK Platform Tools (for `adb.exe`)

---

## 2. Install Dependencies

### 2.1 JDK 17

Download **Eclipse Temurin JDK 17** from https://adoptium.net/temurin/releases/?version=17

- Choose: **Windows x64 .msi installer**
- During install: check "Set JAVA_HOME variable" and "Add to PATH"

After install, open a new PowerShell window:

```powershell
java -version
```

Should print `openjdk version "17.0.x"`.

If not, manually set `JAVA_HOME` to your install path (typically `C:\Program Files\Eclipse Adoptium\jdk-17.0.x-hotspot`):

```powershell
[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Eclipse Adoptium\jdk-17.0.x-hotspot", "User")
```

Restart PowerShell, verify `java -version` again.

### 2.2 Git for Windows

Download from https://git-scm.com/download/win

During install, accept defaults. Important options:
- ✅ "Git Bash Here" — context menu integration
- ✅ "Use Git from the Windows Command Prompt"
- ✅ "Use bundled OpenSSH"
- For line endings: choose "Checkout as-is, commit Unix-style line endings" (Android tooling expects LF)

After install, verify in PowerShell:

```powershell
git --version            # should print 2.x or higher
bash --version           # should print Git Bash version
```

Configure git globally:

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 2.3 Verify Node.js + Claude Code

You said you have these. Quick verify in PowerShell:

```powershell
node --version           # → v20.x or higher
claude --version         # → 1.x
```

If `claude` isn't recognized in PowerShell: it's possibly only registered in the VS Code Claude Code extension and not on your PATH. That's fine — you'll invoke it through VS Code, not through PowerShell.

---

## 3. Project Folder

Create the project folder anywhere on `C:` (or wherever you keep code):

```powershell
mkdir C:\projects\putitdown
cd C:\projects\putitdown
git init
```

Open this folder in VS Code:

```powershell
code .
```

VS Code opens with the project as the workspace. The Claude Code extension's sidebar shows the project.

---

## 4. Place the Documentation Files

Copy the documentation package (the files I delivered) into the project folder. The final layout should be:

```
C:\projects\putitdown\
├── README.md
├── SETUP.md
├── BOOTSTRAP_PROMPT.md
├── CLAUDE.md
├── CONCEPT.md
├── PROJECT_PLAN.md
└── docs\
    ├── ARCHITECTURE.md
    ├── DATE_HANDLING.md
    ├── PERMISSIONS.md
    ├── OVERLAY_AND_RELIABILITY.md
    ├── QUOTES_AND_MASCOT.md
    ├── STREAK_AND_FORGIVE.md
    ├── PERFORMANCE_BUDGET.md
    ├── ACCESSIBILITY.md
    └── PLAY_STORE_RISKS.md
```

Verify in VS Code's file explorer or PowerShell:

```powershell
dir
dir docs
```

You should see all 11 markdown files.

---

## 5. Configure Claude Code

Claude Code splits settings across two files:

- `.claude/settings.json` — **committed** to git, shared project defaults
- `.claude/settings.local.json` — **gitignored**, personal overrides

The reasoning: project-wide settings (model, JAVA_HOME) belong to the project. Personal settings (bypassing permission prompts) are individual choices that shouldn't be forced on anyone else who might work on the repo.

### 5.1 Project settings (`.claude/settings.json`)

In VS Code, create `.claude/settings.json` (the file may already exist if Claude Code created `.claude/` for its own tracking — in that case, edit the existing file).

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "model": "claude-opus-4-7",
  "env": {
    "JAVA_HOME": "C:\\Users\\iljat\\AppData\\Local\\Programs\\Eclipse Adoptium\\jdk-17.0.19.10-hotspot"
  }
}
```

**Adjust the `JAVA_HOME` path** to match your actual install. After installing JDK per §2.1, find your path:

```powershell
echo $env:JAVA_HOME
```

If the variable is empty (Adoptium installer didn't set it), look manually under `C:\Program Files\Eclipse Adoptium\`. The folder name contains the exact version (e.g., `jdk-17.0.13+11-hotspot`).

**Forward-slashes** in the path are intentional — they're valid JSON without escape (`\\`), and Windows + Java handle them correctly. Avoids the backslash-escape trap.

### 5.2 Personal overrides (`.claude/settings.local.json`)

Claude Code may have already created this file with some local settings. Check first:

```powershell
cat .claude/settings.local.json
```

If it exists, edit it. If not, create it. Add the permissions bypass:

```json
{
  "permissions": {
    "defaultMode": "bypassPermissions"
  }
}
```

This grants Claude Code autonomy to read/write/run anything in this project without asking you per-action. Reasoning is in `CLAUDE.md` §1 — Claude Code is configured to ask **when intent is ambiguous**, not per file edit.

If this concerns you, leave `defaultMode` out and you'll be prompted per file operation. The project will still work; you'll just have many more confirmation clicks.

### 5.3 Verify `.gitignore` covers `settings.local.json`

Claude Code's default `.gitignore` entry includes `.claude/settings.local.json` automatically. Verify in PowerShell:

```powershell
git check-ignore .claude/settings.local.json
```

If output shows the path, it's properly ignored. If output is empty, add to `.gitignore`:

```
.claude/settings.local.json
```

---

## 6. Initial Commit

In VS Code's integrated terminal (or PowerShell):

```powershell
cd C:\projects\putitdown
git add .
git commit -m "Initial documentation package"
```

This is the "Documentation v0" baseline.

---

## 7. Parallel User Tasks

These can happen while Claude Code is bootstrapping. Some take real-world time.

### 7.1 Domain & email (status: open)

- Register `putitdown.app` at your preferred registrar (Cloudflare, Namecheap, Porkbun).
- Set up `hello@putitdown.app` as an alias forwarding to your personal inbox (most registrars offer this for free).

### 7.2 Google Play Developer Account ✓ (you have this)

Already set up. You confirmed.

### 7.3 (Optional, before Task 14) Android Studio

- Download from https://developer.android.com/studio
- Install Android SDK Platform 35 and Build Tools
- Create an API-26 emulator profile (Pixel 4a is a good baseline)
- Add Android SDK Platform Tools to your PATH for `adb.exe` access

Only needed at Task 14 (Final QA). Can wait.

---

## 8. Configure VS Code Terminal for Bash

Claude Code in VS Code uses the integrated terminal to run commands like `./scripts/validate.sh`. On Windows you need this terminal to be Bash, not PowerShell.

In VS Code:
- Open terminal: `Ctrl+\``
- Click the `v` dropdown next to the `+` button → "Select Default Profile" → "Git Bash"
- Close existing terminal, open new one — it's now Git Bash

Verify:

```bash
echo $SHELL    # → /usr/bin/bash (or similar)
pwd            # → /c/projects/putitdown
```

Git Bash uses Unix-style paths (`/c/projects/...` instead of `C:\projects\...`). Claude Code handles this automatically.

---

## 9. Pre-Flight Check

In VS Code's Git Bash terminal (or any Git Bash window cd'd to the project):

```bash
# 1. Node.js
node --version            # → v20.x or higher

# 2. JDK
java -version             # → openjdk 17

# 3. Git
git --version             # → 2.x

# 4. Bash works
bash --version            # → 5.x

# 5. Files present
ls README.md CLAUDE.md CONCEPT.md PROJECT_PLAN.md BOOTSTRAP_PROMPT.md SETUP.md
ls docs/ARCHITECTURE.md docs/DATE_HANDLING.md docs/PERMISSIONS.md \
   docs/OVERLAY_AND_RELIABILITY.md docs/QUOTES_AND_MASCOT.md \
   docs/STREAK_AND_FORGIVE.md docs/PERFORMANCE_BUDGET.md \
   docs/ACCESSIBILITY.md docs/PLAY_STORE_RISKS.md

# 6. Settings
cat .claude/settings.json | grep "claude-opus-4-7"               # → present in settings.json
cat .claude/settings.local.json | grep "bypassPermissions"       # → present in settings.local.json

# 7. Git status
git log --oneline   # → at least one commit ("Initial documentation package")
```

If all of these pass: you're ready.

---

## 10. Next Step

Open `BOOTSTRAP_PROMPT.md`. Copy the prompt from §2.

In VS Code, open the Claude Code panel (the Claude icon in the sidebar, or the Command Palette `Ctrl+Shift+P` → "Claude Code: Open Panel").

Paste the bootstrap prompt. Send.

Claude Code starts Task 0 and runs autonomously through Task 13.

---

## 11. If Something Goes Wrong

- **`claude` says "not authenticated"** → in VS Code, click the Claude Code icon in the sidebar, then "Sign in".
- **Gradle is slow on first build** → normal, first build downloads ~500 MB of Android dependencies. Subsequent builds are fast (<30s).
- **JDK version mismatch** → verify `java -version` is exactly 17. AGP 8.x rejects 11 and 21.
- **`bash: command not found`** when Claude Code runs a shell script → VS Code terminal isn't Git Bash. Fix per §8.
- **Claude Code can't find Java** → `JAVA_HOME` in `.claude/settings.json` doesn't match your install path. Fix per §5.

For anything else: that's exactly the kind of thing Claude Code can troubleshoot — describe what happened in the chat.