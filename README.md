# Claude Desktop Multi-Instance (Windows)

Run **multiple Claude Desktop instances side by side on Windows**, each with its
own account, settings and color — even though Claude ships as a single-instance MSIX app.

## The app: Multi Instance Pro

This repo started as the manual script (kept below for reference). The same
approach now ships as a Windows app that does it for you: **Multi Instance Pro**,
on the Microsoft Store.

**[Multi Instance Pro → Microsoft Store](https://apps.microsoft.com/detail/9n3x1fsclmwk?cid=github-readme-pro)**

- **One instance per account, side by side.** Each instance has its own sign-in,
  session, profile and color, and opens from its own desktop shortcut. No signing
  out to switch.
- **Keeps working across Claude updates.** A background guardian keeps every
  instance and shortcut working when Claude Desktop updates itself.
- **Your existing install is never modified.** Instances run as isolated copies
  alongside your normal Claude Desktop.
- **A different AI engine per instance (optional).** Use your own key with Z.AI,
  Moonshot, DeepSeek, OpenRouter, OpenAI or a local Ollama server, or keep your
  Claude account.
- **Sandboxes, chat finder and backup.** Keep each project's files, chats and
  settings separate, search every Claude Code chat on the PC, and back up a
  sandbox to a private GitHub repo to restore it on another computer.

One-time purchase. Not affiliated with Anthropic.

Product page with screenshots of it running: **[sypnose.cloud/multi-instance](https://sypnose.cloud/multi-instance)**

---

## The manual script in this repo (as-is)

`INSTALL.cmd` and `scripts/install.ps1` are the original do-it-yourself version:
they copy Claude Desktop to a folder outside `WindowsApps` and create one shortcut
per profile. The script was last updated in May 2026 and is not maintained. Claude
Desktop has changed since then, and it has known problems with current builds (see
the open issues: package detection [#3], Claude Code's config folder [#1], the
installer hanging [#2] and file writes in connected folders [#4]).

It is kept for reference. If you just want it to work, use the app above.

---

## Why this is needed

Claude Desktop for Windows installs as an **MSIX package** under
`C:\Program Files\WindowsApps`. That causes two problems if you want a second
instance:

1. **Windows blocks launching the `.exe` directly** from `WindowsApps`
   (`"Windows cannot access the specified device, path, or file"`). So shortcuts
   pointing straight at the packaged exe fail.
2. The package is built to run **one instance**. Even with Electron's
   `--user-data-dir` flag, you can't reach the exe to pass it.

**The fix:** copy Claude to a normal folder *outside* `WindowsApps`
(`C:\ClaudePortable`), where Windows allows direct launch, then create one
shortcut per instance — each with its own `--user-data-dir`. Each instance gets
a fully isolated profile: separate account, separate MCP servers, separate
Cowork/settings.

> This is the part most guides miss: on Windows the MSIX exe can't be launched
> in place, so you have to run a portable copy. That's exactly what `install.ps1`
> does, and re-running it picks up Claude's latest auto-update.

---

## Quick start

1. **Download** this repo (green `Code` button → `Download ZIP`, then extract).
   Or `git clone https://github.com/sypnose-cloud/claude-desktop-multi`.
2. Double-click **`INSTALL.cmd`**. It asks for Administrator (needed once, to
   read the protected `WindowsApps` folder) and sets up **2 extra instances**.
3. On your Desktop you'll now have **`Claude 2`** and **`Claude 3`** shortcuts.

Want a different number? Run from an **admin** PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Instances 3
```

---

## Logging into different accounts (important!)

The first login of each new instance must be done **one at a time, with the
other Claude windows closed**.

Why: Claude's login opens your browser and returns to the app via a `claude://`
link. That link goes to whichever instance is currently open — so if several are
open, the login lands on the wrong one and they all end up on the same account.

**Do this:**

1. Close **all** Claude Desktop windows (check the system tray ▲ near the clock).
2. Open **only `Claude 2`** → log in (Google sign-in, or email + code — any
   method works) → finish the login.
3. Open **`Claude 3`** → log in with a different account.
4. Open your normal Claude (Start menu) → it keeps your main account.

After the first login, each session persists. You can then run all of them at
once, in any order.

---

## Updating

When Claude Desktop auto-updates, the portable copy stays on the old version.
To refresh it, just **run `INSTALL.cmd` again** (or `scripts\install.ps1`).
It detects the new version, recopies, and your existing Desktop shortcuts keep
working — no need to recreate them.

---

## Uninstall

```powershell
powershell -ExecutionPolicy Bypass -File scripts\uninstall.ps1
```

Removes the portable copy, the `Claude N` shortcuts, and the isolated profiles.
Your normal Claude install is left untouched. Add `-KeepProfiles` to keep your
logged-in instance data.

---

## What gets created

| Path | What |
|------|------|
| `C:\ClaudePortable\` | Portable copy of Claude (launchable, outside WindowsApps) |
| `%APPDATA%\Claude-Instance2`, `...3`, ... | Isolated profile per instance (account, MCP, settings) |
| `Desktop\Claude 2.lnk`, `Claude 3.lnk` | Shortcuts that launch each instance |

Your normal install and its data (`%APPDATA%\Claude`) are never modified.

---

## How it works (technical)

- `Get-AppxPackage *Claude*` finds the current MSIX install location (robust
  across version bumps).
- `robocopy /MIR` mirrors `…\app` into `C:\ClaudePortable`.
- Each shortcut runs `C:\ClaudePortable\Claude.exe --user-data-dir="%APPDATA%\Claude-InstanceN"`.
- Electron stores the per-instance state (auth tokens included) under that data
  dir, so each instance's sign-in, chats and settings are independent.
- Claude Code's own config folder (`%USERPROFILE%\.claude`) is **not** redirected:
  instances created by the script share it (see #1).

---

## Notes & limitations

- **Windows only.** On macOS use `open -n -a "Claude.app" --args --user-data-dir=...`;
  on Linux invoke the AppImage/binary with the same flag — no portable copy needed
  there.
- Re-run after each Claude update to keep the portable copy current.
- RAM: each instance is a full Electron app. Don't open more than you need.
- **Package detection looks for an older package name.** If Claude Desktop came
  from the Microsoft Store as `AnthropicPBC.Claude`, `install.ps1` may not find the
  right package (see #3).
- **Some features may behave differently in the portable copy.** Anything that
  relies on the app's MSIX package identity can fail outside `WindowsApps`; one
  report is `device_commit_files` failing in connected-folder subfolders (see #4).
- Not affiliated with Anthropic. Use at your own discretion.

---

## License

MIT — do whatever you want. PRs welcome.
