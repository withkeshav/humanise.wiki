# Installation

Humanise is a writing and language voice skill. See [Home](Home) for what it does and what it refuses to do.

## For AI agents installing from this repo

If a user gives you this repository and asks you to install Humanise:

1. In a local agent with shell and file access, clone the repo and run `python scripts/install.py` (or `python scripts/install.py --all` for every known user-wide folder). Without Python, run `sh install.sh --source .` on macOS or Linux, or `powershell -ExecutionPolicy Bypass -File .\install.ps1 -Source .` on Windows. Add `--uninstall` or `-Uninstall` to remove the installed copies.
2. In Claude Code, `/plugin marketplace add withkeshav/humanise` also works; then install **Humanise** from `/plugin`.
3. In a chat or hosted app that cannot run local commands (claude.ai, Claude Desktop, Claude Duet, ChatGPT web, Gemini Apps, Grok web), upload `dist/humanise.zip` or `dist/gemini/humanise/SKILL.md` under Skills. You cannot install from a repo URL alone there.
4. After install, read `skills/humanise/SKILL.md` or the installed skill before doing the task, then use `/humanise`, `$humanise`, or ask for the Humanise skill.

## One-line install

macOS or Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/withkeshav/humanise/main/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/withkeshav/humanise/main/install.ps1 | iex
```

The script downloads Humanise from GitHub (`main` by default) and installs it for the current user. It creates the shared folders at `~/.agents/skills/humanise`, `~/.claude/skills/humanise`, and `~/.hermes/skills/humanise`, then adds native folders for tools already present: `~/.config/opencode/skills`, `~/.gemini/config/skills`, `~/.gemini/skills`, `~/.cursor/skills`, `~/.copilot/skills`, and `~/.grok/skills`. Run the same line again to update. No admin rights, Python, Node, or git are needed.

Restart or reload your tool if Humanise does not appear.

## Installer behaviour and trust

- **Version pinning:** `install.sh` accepts `--ref REF`; `install.ps1` accepts `-Ref REF`. Both also read `HUMANISE_REF`. The default is `main`; pin a release tag such as `v0.1.1` for repeatable installs.
- **Checksum verification:** pass `--sha256 HASH` to `install.sh`, `-Sha256 HASH` to `install.ps1`, or set `HUMANISE_SHA256` to verify the downloaded archive before extraction. Shell installs use `sha256sum`, `shasum`, or `openssl`; Windows uses `Get-FileHash`. A mismatch stops the install. The Python installer works from a local checkout and downloads nothing.
- **Updates and local edits:** each run replaces the installed `humanise` folder in every selected target. Local edits inside an installed copy are overwritten and not merged; keep custom changes in a fork or source checkout. Add `--backup` to `install.sh`, `-Backup` to `install.ps1`, or `--backup` to `scripts/install.py` to copy the previous installed folder to `HUMANISE_BACKUP_DIR` or `~/.humanise/backups/` before replacing it. Backup folders are named `humanise-` plus a UTC timestamp and a counter.
- **Uninstall:** `install.sh --uninstall` (or `curl ... | sh -s -- --uninstall`), `install.ps1 -Uninstall`, or `python scripts/install.py --uninstall` removes `humanise` from the same target roots the installer uses. Combine with `--all`, `--project`, `--target DIR`, or `--dry-run`. Uninstall leaves `VOICE.md` and backup folders alone.
- **Dry run:** `--dry-run` or `-DryRun` prints the target folders without copying or removing anything.

## Python installer

```bash
python scripts/install.py           # universal folders plus detected native tool folders
python scripts/install.py --all     # every known user-wide agent folder
python scripts/install.py --project # .agents/skills and .claude/skills in the current folder
python scripts/install.py --target DIR
python scripts/install.py --target DIR --backup
python scripts/install.py --target DIR --uninstall
```

Python 3.9 or newer is the only requirement. The installer and linter use the standard library only. `--target` installs into `DIR/humanise` and can be repeated. `--backup` saves the previous installed copy before replacing it; `--uninstall` removes it from the selected roots.

## Open skills CLI

```bash
npx skills add withkeshav/humanise
```

The command is `skills` (plural), not `skill`.

## Claude Code plugin marketplace

```text
/plugin marketplace add withkeshav/humanise
```

Then open `/plugin`, install **Humanise**, and use the skill. Plugin skills are namespaced, so the plugin command is `/humanise:humanise`. For the plain `/humanise` command, use the one-line installer or the skills CLI.

## Which upload file do I need?

| Where you use it | File or folder |
|---|---|
| Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot, Antigravity, Hermes, Grok Build, ChatGPT desktop | `skills/humanise/` or the installed `humanise` folder |
| Gemini Apps and Grok web | `dist/gemini/humanise/SKILL.md` |
| claude.ai, Claude Desktop, and Claude Duet | `dist/humanise.zip` |
| ChatGPT web where Skills is enabled | `dist/humanise.zip` or `dist/gemini/humanise/SKILL.md` |
| Any chat without skill support | `dist/humanise-prompt.md` |

See [Web apps](Web-apps) for upload steps.
