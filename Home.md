# Humanise

Humanise is a writing and language voice skill by Keshav Maheshwari. It edits notes, writer drafts, or AI drafts into clear prose in the writer's own writing voice, checks claims, quotes, and citations against supplied sources, and records AI use for honest disclosure. It never invents facts, names, numbers, or citations.

**Voice means writing voice and language voice**: how a writer shapes sentences, rhythm, vocabulary, stance, and emphasis. It does not mean audio, speech, or voice cloning.

Humanise gives a draft the writer's own voice. It does not disguise AI-written text, promise a detector score, or act as a humanising service for AI output.

Current release: `0.1.6`. See the repository [README](https://github.com/withkeshav/humanise#readme) for worked examples, [PLUGINS.md](https://github.com/withkeshav/humanise/blob/main/PLUGINS.md) for declarative packs and extension composition, [platforms/README.md](https://github.com/withkeshav/humanise/blob/main/platforms/README.md) for the exact folder or upload file for each app, and [INSTALL.md](https://github.com/withkeshav/humanise/blob/main/INSTALL.md) for full install, trust, backup, and uninstall details.

## Quick start

- [Installation](Installation)
- [Commands](Commands)
- [Web apps](Web-apps)
- [Maintenance](Maintenance)
- [FAQ](FAQ)

## One-line install

For claude.ai, Claude Desktop, and Claude Duet, open **Plugins** (or **Customize > Plugins**), select **Add > Add marketplace**, enter `withkeshav/humanise`, install **Humanise**, and turn on **Sync automatically** if offered. For Gemini web app, upload `platforms/gemini-web-app/SKILL.md`; Gemini does not accept a repository link. See [Installation](Installation) for manual plugin uploads and other platforms.

macOS or Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/withkeshav/humanise/main/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/withkeshav/humanise/main/install.ps1 | iex
```

The one-line installers download the latest published release package and verify its SHA-256 against the release `SHA256SUMS.txt` by default.

## What it does

1. Gives the draft the writer's writing voice: rhythm, emphasis, vocabulary, and specific detail.
2. Checks claims, quotes, and citations against the sources you supply and marks what it cannot verify.
3. Adds an AI-use log covering draft origin, sources used, changes, human revision, and an adaptable disclosure sentence.

## What it refuses to do

Humanise does not take AI-written text and disguise it as human, does not promise a detector score, does not invent facts or citations, and does not strip provenance or disclosure records.

## Author

Keshav Maheshwari is a cyber security and crypto investigation lawyer in Pune, India, who writes about using AI well.

- Website: https://www.withkeshav.com
- X: https://x.com/withkeshav
- GitHub: https://github.com/withkeshav

## Licence

MIT. See the repository LICENSE file.
