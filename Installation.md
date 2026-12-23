# Installation

Humanise is a writing and language voice skill. See [Home](Home) for what it does and what it refuses to do.

Start with the [repository platform picker](https://github.com/withkeshav/humanise/blob/main/platforms/README.md). Every local app and most web apps have a folder under `platforms/` with a short README and the exact file to copy or upload. The canonical local skill folder is `skills/humanise/`.

## Pick a route

| You use | Recommended route |
|---|---|
| Claude Desktop, claude.ai, Claude Duet, Cowork | Add the repository marketplace `withkeshav/humanise`, install **Humanise**, then use **Sync automatically** or **Check for updates**. For manual upload use `platforms/claude-desktop/humanise-plugin.zip`. |
| Claude Code | Add the repository marketplace, or copy `skills/humanise/` to `.claude/skills/humanise/`. Use `/humanise:humanise` for the plugin skill. |
| Codex | Copy `skills/humanise/` to `.agents/skills/humanise/`, or use the installer. The installer also copies the eleven Codex agent TOML files to `~/.codex/agents/` or `.codex/agents/`. |
| Cursor, Grok Build Agents Window, Grok CLI, OpenCode, Hermes, Antigravity | Copy `skills/humanise/` to that tool's skills folder, or use the installer. Exact paths are in the platform picker. |
| Gemini web app | Upload `platforms/gemini-web-app/SKILL.md`. Gemini does not import a repository URL. |
| Grok web app | Upload `platforms/grok-web-app/SKILL.md`. |
| ChatGPT web where Skills is enabled | Upload `dist/humanise.zip` or `platforms/gemini-web-app/SKILL.md`. |
| Any chat without skill support | Paste `dist/humanise-prompt.md` or attach `dist/core/SKILL.md`. |
| Portable Agent Plugins 1.1.0 clients | Load the repository root, which keeps `plugin.json`, `mcp.json`, and `hooks.json`. |

## One-line installers

macOS, Linux, WSL, or Git Bash:

```bash
curl -fsSL https://raw.githubusercontent.com/withkeshav/humanise/main/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/withkeshav/humanise/main/install.ps1 | iex
```

The installers download the latest published release asset from GitHub Releases, verify its SHA-256 against `SHA256SUMS.txt`, and install it for the current user. They need no Python, Node, or git.

If you use an AI agent to install Humanise, ask it to read the [AI agent install guide](https://github.com/withkeshav/humanise/blob/main/docs/AGENT-INSTALL.md). It confirms scope before writing outside your project.

## Other installers

```bash
npx skills add withkeshav/humanise
gh skill install withkeshav/humanise humanise --agent codex --scope project
python scripts/install.py --project --copy
```

The Python installer supports `--all`, `--update`, `--project`, `--copy`, `--target DIR`, `--backup`, `--dry-run`, `--uninstall`, `--doctor`, and `--print-mcp-config`. See the [full install guide](https://github.com/withkeshav/humanise/blob/main/docs/INSTALL.md) for every flag, checksum limit, backup, uninstall step, and platform claim.

## Trust and updates

- Release downloads verify against `SHA256SUMS.txt` by default.
- A checksum mismatch stops installation before extraction.
- Release asset download failures fail closed. For an old release without installer assets, pass `--allow-source-fallback` or `-AllowSourceFallback` only if you explicitly accept an unverified source archive.
- There is no GPG signature or independent trust anchor beyond GitHub TLS.
- `--dry-run` or `-DryRun` prints targets without copying, removing, or downloading anything.
- Copied folders do not update automatically. Rerun the installer with `--update` or `-Update`, or rerun `npx skills add withkeshav/humanise`.
- Local edits inside an installed copy are replaced on update. Keep custom changes in a fork or use `--backup`.
