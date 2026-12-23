# Installation

Humanise is a writing and language voice skill. See [Home](Home) for what it does and what it refuses to do.

Every supported app has a folder under `platforms/` with a short README and the exact file to copy or upload. Local installs use the canonical skill folder `skills/humanise/`. Start at `platforms/README.md` in the repository.

## For AI agents installing from this repo

If a user gives you this repository and asks you to install Humanise, read `AGENT-INSTALL.md` first. It asks which app the user has, chooses the route, confirms scope before writing outside the project, and verifies the install.

1. Read `platforms/README.md` and choose the route for the user's app.
2. For a local agent with shell and file access, clone the repository and run `python scripts/install.py` for user-wide folders, or `python scripts/install.py --project` for project folders. Without Python, run `sh install.sh --source . --project` on macOS or Linux, or `powershell -ExecutionPolicy Bypass -File .\install.ps1 -Source . -Project` on Windows. Add `--uninstall` or `-Uninstall` to remove installed copies. The Python installer links other local roots to `.agents/skills/humanise` where supported and falls back to copies; add `--copy` for real copies in every target.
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

The script downloads the latest published release asset from GitHub Releases (`humanise.tar.gz` for shell, `humanise.zip` for PowerShell), verifies its SHA-256 against the release `SHA256SUMS.txt`, and installs it for the current user. It creates the shared folders at `~/.agents/skills/humanise`, `~/.claude/skills/humanise`, and `$HERMES_HOME/skills/humanise` (or `~/.hermes/skills/humanise` on POSIX and `$HOME\AppData\Local\hermes\skills\humanise` on Windows when unset), then adds native folders for tools already present: `~/.config/opencode/skills`, `~/.gemini/config/skills`, `~/.cursor/skills`, and `~/.grok/skills`. When Codex is detected, it also copies the eleven `humanise_*.toml` custom agents to `~/.codex/agents/`. Run the same line again or use `--update` / `-Update` to refresh detected copies. No admin rights, Python, Node, or git are needed. On Windows, `~` means `%USERPROFILE%` in Explorer and `$HOME` in PowerShell.

Cross-agent alternatives:

```bash
npx skills add withkeshav/humanise
gh skill install withkeshav/humanise humanise --agent codex --scope user
```

`gh skill install` also supports `claude-code`, `cursor`, `grok`, `opencode`, and `antigravity`. Use `--scope project` for a project copy.

## Installer behaviour and trust

- **Version pinning:** `install.sh` accepts `--ref REF`; `install.ps1` accepts `-Ref REF`. Both also read `HUMANISE_REF`. The default is `latest`, which downloads the latest published release asset. Pass a release tag such as `v0.1.6` to pin a release, or `main`, a branch, or a commit hash to use the source archive.
- **Checksum verification:** release downloads verify against the release `SHA256SUMS.txt` by default before extraction. Pass `--sha256 HASH` to `install.sh`, `-Sha256 HASH` to `install.ps1`, or set `HUMANISE_SHA256` to verify a specific digest instead. Shell installs use `sha256sum`, `shasum`, or `openssl`; Windows uses `Get-FileHash`. A mismatch stops the install before extraction. Source archives from branches or commits verify only when a SHA-256 digest is supplied. Release asset download failures fail closed. For an old release without installer assets, pass `--allow-source-fallback` or `-AllowSourceFallback`, or set `HUMANISE_ALLOW_SOURCE_FALLBACK=1`, to opt in explicitly to the unverified source archive.
- **Limits:** there is no GPG signature, signed release attestation, or pinned TLS certificate check. `SHA256SUMS.txt` comes from the same GitHub release, so it catches corrupted or mismatched downloads but does not add an independent trust anchor beyond GitHub TLS. Branch archives and the `main` fallback can change between runs. Local `--source` installs skip downloads and checksums. The Python installer works from a local checkout and downloads nothing.
- **Updates and local edits:** each run replaces the installed `humanise` folder in every selected target and replaces matching `humanise_*.toml` Codex agents. Local edits inside an installed copy are overwritten and not merged; keep custom changes in a fork or source checkout. Add `--backup` to `install.sh`, `-Backup` to `install.ps1`, or `--backup` to `scripts/install.py` to copy the previous installed folder to `HUMANISE_BACKUP_DIR` or `~/.humanise/backups/` before replacing it.
- **Uninstall:** `install.sh --uninstall` (or `curl ... | sh -s -- --uninstall`), `install.ps1 -Uninstall`, or `python scripts/install.py --uninstall` removes `humanise` from the same target roots the installer uses and removes only files named `humanise_*.toml` from selected Codex agent folders. Combine with `--all`, `--project`, `--target DIR`, or `--dry-run`. Uninstall leaves `VOICE.md`, other agents, and backup folders alone.
- **Dry run:** `--dry-run` or `-DryRun` prints the target folders without copying, removing, or downloading anything.

## Python installer

```bash
python scripts/install.py           # universal folders plus detected native tool folders
python scripts/install.py --all     # every known user-wide agent folder
python scripts/install.py --update  # refresh detected copies and Codex agents
python scripts/install.py --project # .agents/skills, .claude/skills, .grok/skills, and .codex/agents in the current folder
python scripts/install.py --project --copy # real copies instead of links to .agents/skills
python scripts/install.py --skip-git-repos # skip covered tool folders inside git repositories
python scripts/install.py --clean-legacy # remove only legacy Gemini/Antigravity humanise copies
python scripts/install.py --target DIR
python scripts/install.py --target DIR --backup
python scripts/install.py --target DIR --uninstall
python scripts/install.py --dry-run
python scripts/install.py --doctor --json
python scripts/install.py --print-mcp-config opencode
```

Python 3.9 or newer is the only requirement. The installer, linter, and package generator use the standard library only. The installed folder is the full portable skill: `SKILL.md`, `LICENSE`, `references/`, `assets/`, `scripts/`, and `agents/`.

## Claude Code plugin marketplace

```text
/plugin marketplace add withkeshav/humanise
/plugin install humanise --marketplace withkeshav/humanise
```

Then open `/plugin` if you still need to install **Humanise**, and use the skill. Plugin skills are namespaced, so the plugin command is `/humanise:humanise`. For the plain `/humanise` command, use the one-line installer, copy `skills/humanise/` to `~/.claude/skills/humanise/`, or use the skills CLI.

Marketplace auto-update is off by default for most third-party marketplaces in Claude Code. Turn it on for `humanise` under `/plugin` > **Marketplaces**, or install the plugin on your claude.ai account and let Claude Code sync it at the next session start. Run `/reload-plugins` or start a new session after an update.

## Which file do I need?

| Where you use it | File or folder |
|---|---|
| Claude Code | Plugin marketplace, or copy `skills/humanise/` to `.claude/skills/humanise/` |
| Codex | Copy `skills/humanise/` to `.agents/skills/humanise/`; installers also copy TOML agents to `~/.codex/agents/` or `.codex/agents/` |
| Cursor and Grok Build Agents Window | Copy `skills/humanise/` to `.cursor/skills/humanise/` |
| Grok CLI | Copy `skills/humanise/` to `.grok/skills/humanise/` |
| OpenCode | Copy `skills/humanise/` to `.opencode/skills/humanise/` |
| Hermes Agent | Copy `skills/humanise/` to `.hermes/skills/humanise/` |
| Antigravity | Copy `skills/humanise/` to `.agents/skills/humanise/` in a project, or `~/.gemini/config/skills/humanise/` user-wide |
| Gemini web app | `platforms/gemini-web-app/SKILL.md` |
| Grok web app | `platforms/grok-web-app/SKILL.md` |
| Claude Desktop, claude.ai, Cowork, and Claude Duet | Repository marketplace `withkeshav/humanise` (recommended), `platforms/claude-desktop/humanise-plugin.zip` (manual plugin upload), or `dist/humanise.zip` (skill-only fallback) |
| Portable Agent Plugins 1.1.0 clients | Repository root (`plugin.json` and `skills/humanise/`), or `dist/humanise-plugin.zip` |
| ChatGPT web where Skills is enabled | `dist/humanise.zip` or `platforms/gemini-web-app/SKILL.md` |
| Any chat without skill support | `dist/humanise-prompt.md` |

See [Web apps](Web-apps) for upload and update steps.
