# Installation

Humanise is a writing and language voice skill. See [Home](Home) for what it does and what it refuses to do.

## One-line install

macOS or Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/withkeshav/humanise/main/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/withkeshav/humanise/main/install.ps1 | iex
```

The script installs Humanise for the current user. It creates the shared folders at `~/.agents/skills/humanise`, `~/.claude/skills/humanise`, and `~/.hermes/skills/humanise`, then adds native folders for tools already present: `~/.config/opencode/skills`, `~/.gemini/config/skills`, `~/.gemini/skills`, `~/.cursor/skills`, `~/.copilot/skills`, and `~/.grok/skills`. Run the same line again to update. No admin rights, Python, Node, or git are needed.

Restart or reload your tool if Humanise does not appear.

## Python installer

```bash
python scripts/install.py           # universal folders plus detected native tool folders
python scripts/install.py --all     # every known user-wide agent folder
python scripts/install.py --project # .agents/skills and .claude/skills in the current folder
python scripts/install.py --target DIR
```

Python 3.9 or newer is the only requirement. The installer and linter use the standard library only. `--target` installs into `DIR/humanise` and can be repeated.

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
