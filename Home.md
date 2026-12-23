# Humanise

Humanise is a writing-voice and integrity skill by Keshav Maheshwari. It edits notes, writer drafts, or AI drafts into clear prose in the writer's own writing voice. It also checks claims, quotes, and citations against supplied sources and records AI use for honest disclosure.

**Voice means writing voice and language voice**: rhythm, vocabulary, stance, and emphasis on the page. It does not mean audio, speech, or voice cloning.

Humanise never invents facts, names, numbers, or citations. It does not disguise AI-written text, promise a detector score, or strip provenance and disclosure records.

Current release: `0.1.6`.

## Start here

- [Installation](Installation): install routes for every supported app.
- [Commands](Commands): slash commands, CLI tools, and plugins.
- [Web apps](Web-apps): upload paths for Gemini, Grok, Claude, and ChatGPT.
- [Maintenance](Maintenance): build, test, and release steps for contributors.
- [FAQ](FAQ): voice, privacy, updates, licence, and limits.

## Fast install

For Claude Desktop, claude.ai, Claude Duet, and Cowork, open **Plugins**, choose **Add > Add marketplace**, enter `withkeshav/humanise`, install **Humanise**, and turn on **Sync automatically** if offered.

For Gemini web app, upload `platforms/gemini-web-app/SKILL.md`. For Grok web app, upload `platforms/grok-web-app/SKILL.md`.

macOS or Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/withkeshav/humanise/main/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/withkeshav/humanise/main/install.ps1 | iex
```

## What it does

1. Gives the draft the writer's writing voice: rhythm, emphasis, vocabulary, and specific detail.
2. Checks claims, quotes, and citations against the sources supplied and marks what it cannot verify.
3. Adds an AI-use log covering draft origin, sources used, changes, human revision, and an adaptable disclosure sentence.

## Full documentation

- [README](https://github.com/withkeshav/humanise#readme)
- [Install guide](https://github.com/withkeshav/humanise/blob/main/docs/INSTALL.md)
- [AI agent install guide](https://github.com/withkeshav/humanise/blob/main/docs/AGENT-INSTALL.md)
- [Platform files](https://github.com/withkeshav/humanise/blob/main/platforms/README.md)
- [Plugins](https://github.com/withkeshav/humanise/blob/main/docs/PLUGINS.md)

## Author and licence

Keshav Maheshwari is a cyber security and crypto investigation lawyer in Pune, India, who writes about using AI well.

- Website: https://www.withkeshav.com
- X: https://x.com/withkeshav
- GitHub: https://github.com/withkeshav

MIT. See the repository [LICENSE](https://github.com/withkeshav/humanise/blob/main/LICENSE).
