# Installation

Humanise is a writing and language voice skill. See [Home](Home) for what it does and what it refuses to do.

## For AI agents installing from this repo

If a user gives you this repository and asks you to install Humanise:

1. In a local agent with shell and file access, clone the repo and run `python scripts/install.py` (or `python scripts/install.py --all` for every known user-wide folder). Without Python, run `sh install.sh --source .` on macOS or Linux, or `powershell -ExecutionPolicy Bypass -File .\install.ps1 -Source .` on Windows. Add `--uninstall` or `-Uninstall` to remove the installed copies.
2. In Claude Code, `/plugin marketplace add withkeshav/humanise` then install **Humanise** from `/plugin`, or run `/plugin install humanise --marketplace withkeshav/humanise` in one step on Claude Code 2.1.275 or later.
3. In claude.ai, Claude Desktop, and Claude Duet, add the repository as a plugin marketplace: open **Plugins** (or **Customize > Plugins**), select **Add > Add marketplace**, enter `withkeshav/humanise` or `https://github.com/withkeshav/humanise`, install **Humanise**, and turn on **Sync automatically** if offered. Do not ask Claude in a chat to install the repo URL or upload the skill ZIP if automatic updates are wanted; that path can become a converted My Uploads skill plugin.
4. For a manual Claude upload, use `dist/humanise-plugin.zip` with **Plugins > Add > Upload plugin**. For ChatGPT web, Gemini Apps, and Grok web, upload `dist/humanise.zip` or `dist/gemini/humanise/SKILL.md` under Skills. Hosted apps that cannot run local commands need an uploaded package.
5. After install, read `skills/humanise/SKILL.md` or the installed skill before doing the task, then use `/humanise`, `$humanise`, or ask for the Humanise skill.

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

- **Version pinning:** `install.sh` accepts `--ref REF`; `install.ps1` accepts `-Ref REF`. Both also read `HUMANISE_REF`. The default is `main`; pin a release tag such as `v0.1.2` for repeatable installs.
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
/plugin install humanise --marketplace withkeshav/humanise
```

Then open `/plugin` if you still need to install **Humanise**, and use the skill. Plugin skills are namespaced, so the plugin command is `/humanise:humanise`. For the plain `/humanise` command, use the one-line installer or the skills CLI.

Marketplace auto-update is off by default for most third-party marketplaces in Claude Code. Turn it on for `humanise` under `/plugin` > **Marketplaces**, or install the plugin on your claude.ai account and let Claude Code sync it at the next session start. Run `/reload-plugins` or start a new session after an update.

## Which upload file do I need?

| Where you use it | File or folder |
|---|---|
| Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot, Antigravity, Hermes, Grok Build, ChatGPT desktop | `skills/humanise/` or the installed `humanise` folder |
| Gemini Apps and Grok web | `dist/gemini/humanise/SKILL.md` |
| claude.ai, Claude Desktop, and Claude Duet | Repository marketplace `withkeshav/humanise` (recommended), `dist/humanise-plugin.zip` (manual plugin upload), or `dist/humanise.zip` (skill-only fallback) |
| ChatGPT web where Skills is enabled | `dist/humanise.zip` or `dist/gemini/humanise/SKILL.md` |
| Any chat without skill support | `dist/humanise-prompt.md` |

See [Web apps](Web-apps) for upload and update steps.
