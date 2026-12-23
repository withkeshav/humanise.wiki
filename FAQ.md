# FAQ

## What does "voice" mean here?

Writing voice and language voice: how a writer shapes sentences, rhythm, vocabulary, stance, and emphasis on the page. It does not mean audio, speech, or voice cloning.

## Does Humanise disguise AI-written text or help bypass detectors?

No. Humanise gives a draft the writer's own writing voice and checks claims, quotes, and citations against supplied sources. It does not promise a detector score, help disguise AI involvement, or strip provenance and disclosure records.

## Why is it called Humanise if it is a voice skill?

The name is the brand. The work is giving a draft the writer's own voice, not disguising AI output. The skill keeps the name separate from the writing-voice focus.

## Does it invent facts, quotes, or citations?

No. Missing facts or sources are marked with placeholders such as `[CITATION NEEDED: what is missing]` or `[UNVERIFIED: check DOI or URL]`. They are never filled from guesswork.

## What licence does it use?

MIT for the whole repository, including skill text, references, docs, scripts, tests, and manifest files. See `LICENSE`.

## Does it collect data?

The skill has no credentials, analytics, or telemetry. Public scripts use the standard library only and make no network requests. Uploaded skills run inside third-party AI tools, so their privacy terms apply.

## Do Claude Desktop and claude.ai update automatically?

Yes when installed from the repository marketplace. Add `withkeshav/humanise`, install **Humanise**, and turn on **Sync automatically** if offered. With automatic sync off, use **Check for updates**. Uploaded copies and My Uploads plugins do not update automatically.

## How do I install in Gemini web app or Grok web app?

Gemini and Grok do not import a GitHub link. Open the [platform files](https://github.com/withkeshav/humanise/blob/main/platforms/README.md), go to the matching folder, and upload that folder's exact `SKILL.md`. On Gemini, update through **More > Replace skill**.

## Why is the web edition one file?

Gemini Apps loads only `SKILL.md` reliably. The single-file edition inlines the references and specialist playbooks so the web app has everything without separate files or scripts. `dist/core/SKILL.md` is the smaller option.

## Does the installer verify downloads and support removal?

Yes. The shell and PowerShell installers download the latest release asset and verify its SHA-256 against `SHA256SUMS.txt` before extraction. Release asset download failures fail closed. Use `--ref` or `-Ref` to pin a release, and `--sha256`, `-Sha256`, or `HUMANISE_SHA256` for a specific digest. Use `--backup` or `-Backup` before replacing an existing copy, and `--uninstall` or `-Uninstall` to remove installed copies. See [Installation](Installation) and the [full install guide](https://github.com/withkeshav/humanise/blob/main/docs/INSTALL.md).

## Can another tool load the repository as a plugin?

The repository root is an Agent Plugins 1.1.0 package with `plugin.json`, `mcp.json`, and `hooks.json`. Claude uses `.claude-plugin/plugin.json`. The authored `dist/humanise-plugin.zip` includes both manifests. Check your client's plugin documentation for how it loads a folder or archive.

## Where is the original protocol PDF?

It lives in the repository at `docs/human-writing-and-integrity-protocol.pdf`. The live source of truth is `skills/humanise/`; if the two differ, the skill files and documentation govern.

## Who made it?

Keshav Maheshwari, a cyber security and crypto investigation lawyer in Pune, India, who writes about using AI well.

- Website: https://www.withkeshav.com
- X: https://x.com/withkeshav
- GitHub: https://github.com/withkeshav

## What version is this?

The launch version was `0.1.0`. The current release is `0.1.6`. Releases stay in `0.x` until the skill is good enough for a paid `1.0.0` milestone.
