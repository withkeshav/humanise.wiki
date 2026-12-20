# Installation

Humanise is a writing and language voice skill. See [Home](Home) for what it does and what it refuses to do.

Every supported app has a folder under `platforms/` with the exact file or folder to copy or upload and a short README. Start at `platforms/README.md` in the repository.

## For AI agents installing from this repo

If a user gives you this repository and asks you to install Humanise:

1. Read `platforms/README.md` and choose the folder for the user's app.
2. For a local agent with shell and file access, clone the repo and run `python scripts/install.py` (or `python scripts/install.py --all` for every known user-wide folder). Without Python, run `sh install.sh --source .` on macOS or Linux, or `powershell -ExecutionPolicy Bypass -File .\install.ps1 -Source .` on Windows. Add `--uninstall` or `-Uninstall` to remove the installed copies. `--project` installs `.agents/skills`, `.claude/skills`, and `.grok/skills` in the current folder.
3. In Claude Code, `/plugin marketplace add withkeshav/humanise` then install **Humanise** from `/plugin`, or run `/plugin install humanise --marketplace withkeshav/humanise` in one step on Claude Code 2.1.275 or later.
4. In claude.ai, Claude Desktop, Claude Duet, or Cowork, open **Plugins** (or **Customize > Plugins**), select **Add > Add marketplace**, enter `withkeshav/humanise` or `https://github.com/withkeshav/humanise`, install **Humanise**, and turn on **Sync automatically** if offered. Do not ask Claude in a chat to install the repo URL or upload the skill ZIP if automatic updates are wanted.
5. Manual Claude upload: `platforms/claude-desktop/humanise-plugin.zip` under **Plugins > Add > Upload plugin**. Gemini web app: upload `platforms/gemini-web-app/SKILL.md` under **Customise > Skills**. Grok web app: upload `platforms/grok-web-app/SKILL.md`. Use exact file names; Gemini and Grok do not accept a repository URL import.
6. After install, read `skills/humanise/SKILL.md` or the installed skill before doing the task, then use `/humanise`, `$humanise`, or ask for the Humanise skill.

## Windows, macOS, and Linux

macOS, Linux, WSL, or Git Bash:

```bash
curl -fsSL https://raw.githubusercontent.com/withkeshav/humanise/main/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/withkeshav/humanise/main/install.ps1 | iex
```

The script downloads Humanise from GitHub (`main` by default) and installs it for the current user. It creates the shared folders at `~/.agents/skills/humanise`, `~/.claude/skills/humanise`, and `~/.hermes/skills/humanise`, then adds native folders for tools already present: `~/.config/opencode/skills`, `~/.gemini/config/skills`, `~/.cursor/skills`, and `~/.grok/skills`. Run the same line again to update. No admin rights, Python, Node, or git are needed. On Windows, `~` means `%USERPROFILE%` in Explorer and `$HOME` in PowerShell.

Cross-agent alternatives:

```bash
npx skills add withkeshav/humanise
gh skill install withkeshav/humanise --agent codex --scope user
```

`gh skill install` also supports `claude-code`, `cursor`, `grok`, `opencode`, and `antigravity`. Use `--scope project` for a project copy.

## Installer behaviour and trust

- **Version pinning:** `install.sh` accepts `--ref REF`; `install.ps1` accepts `-Ref REF`. Both also read `HUMANISE_REF`. The default is `main`; pin a release tag such as `v0.1.3` for repeatable installs.
- **Checksum verification:** pass `--sha256 HASH` to `install.sh`, `-Sha256 HASH` to `install.ps1`, or set `HUMANISE_SHA256` to verify the downloaded archive before extraction. Shell installs use `sha256sum`, `shasum`, or `openssl`; Windows uses `Get-FileHash`. A mismatch stops the install. The Python installer works from a local checkout and downloads nothing.
- **Updates and local edits:** each run replaces the installed `humanise` folder in every selected target. Local edits inside an installed copy are overwritten and not merged; keep custom changes in a fork or source checkout. Add `--backup` to `install.sh`, `-Backup` to `install.ps1`, or `--backup` to `scripts/install.py` to copy the previous installed folder to `HUMANISE_BACKUP_DIR` or `~/.humanise/backups/` before replacing it.
- **Uninstall:** `install.sh --uninstall` (or `curl ... | sh -s -- --uninstall`), `install.ps1 -Uninstall`, or `python scripts/install.py --uninstall` removes `humanise` from the same target roots the installer uses. Combine with `--all`, `--project`, `--target DIR`, or `--dry-run`. Uninstall leaves `VOICE.md` and backup folders alone.
- **Dry run:** `--dry-run` or `-DryRun` prints the target folders without copying or removing anything.

## Python installer

```bash
python scripts/install.py           # universal folders plus detected native tool folders
python scripts/install.py --all     # every known user-wide agent folder
python scripts/install.py --project # .agents/skills, .claude/skills, and .grok/skills in the current folder
python scripts/install.py --target DIR
python scripts/install.py --target DIR --backup
python scripts/install.py --target DIR --uninstall
```

Python 3.9 or newer is the only requirement. The installer, linter, and package generator use the standard library only. The installed folder is the full portable skill: `SKILL.md`, `LICENSE`, `references/`, `assets/`, `scripts/`, and `agents/`.

## Claude Code plugin marketplace

```text
/plugin marketplace add withkeshav/humanise
/plugin install humanise --marketplace withkeshav/humanise
```

Then open `/plugin` if you still need to install **Humanise**, and use the skill. Plugin skills are namespaced, so the plugin command is `/humanise:humanise`. For the plain `/humanise` command, use the one-line installer, copy `platforms/claude-code/.claude/skills/humanise`, or use the skills CLI.

Marketplace auto-update is off by default for most third-party marketplaces in Claude Code. Turn it on for `humanise` under `/plugin` > **Marketplaces**, or install the plugin on your claude.ai account and let Claude Code sync it at the next session start. Run `/reload-plugins` or start a new session after an update.

## Which upload file do I need?

| Where you use it | File or folder |
|---|---|
| Claude Code | `platforms/claude-code/.claude/skills/humanise/` |
| Codex, Cursor, and Grok Build Agents Window | `platforms/codex/.agents/skills/humanise/` or `platforms/cursor/.cursor/skills/humanise/` |
| Grok CLI | `platforms/grok-cli/.grok/skills/humanise/` |
| OpenCode | `platforms/opencode/.opencode/skills/humanise/` |
| Hermes Agent | `platforms/hermes/.hermes/skills/humanise/` |
| Antigravity | `platforms/antigravity/.agents/skills/humanise/` |
| Gemini web app | `platforms/gemini-web-app/SKILL.md` |
| Grok web app | `platforms/grok-web-app/SKILL.md` |
| Claude Desktop, claude.ai, Cowork, and Claude Duet | Repository marketplace `withkeshav/humanise` (recommended), `platforms/claude-desktop/humanise-plugin.zip` (manual plugin upload), or `dist/humanise.zip` (skill-only fallback) |
| ChatGPT web where Skills is enabled | `dist/humanise.zip` or `platforms/gemini-web-app/SKILL.md` |
| Any chat without skill support | `dist/humanise-prompt.md` |

See [Web apps](Web-apps) for upload and update steps.
