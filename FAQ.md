# FAQ

## What does "voice" mean here?

Writing voice and language voice: how a writer shapes sentences, rhythm, vocabulary, stance, and emphasis on the page. It does not mean audio, speech, or voice cloning.

## Does Humanise humanise AI-written text or help bypass detectors?

No. Humanise gives a draft the writer's own writing voice and checks claims, quotes, and citations against supplied sources. It does not promise a detector score, does not help disguise AI involvement, and does not strip provenance or disclosure records.

## Why is it called Humanise if it is a voice skill?

The name is the brand. The work is giving a draft the writer's own voice, not disguising AI output. The skill keeps the name and the writing voice focus separate in its instructions and docs.

## Does it invent facts, quotes, or citations?

No. Missing facts or sources are marked with placeholders such as `[CITATION NEEDED: what is missing]` or `[UNVERIFIED: check DOI or URL]`, never filled from guesswork.

## What licence does it use?

MIT for the whole repository, including skill text, references, docs, scripts, tests, and manifest files. See `LICENSE`.

## Does it collect data?

The skill has no credentials, analytics, or telemetry. The Python installer, linter, and build scripts use the standard library only. Uploaded skills run inside third-party AI tools, so their privacy terms apply.

## Do Claude Desktop and claude.ai update Humanise automatically?

Yes when you install it from the repository marketplace. Add `withkeshav/humanise` with **Add > Add marketplace**, install **Humanise**, and turn on **Sync automatically** if offered. After a new release syncs from GitHub, the plugin updates on your account without another acceptance step. With automatic sync off, use **Check for updates**.

Uploaded copies do not update automatically. A plugin uploaded from a file or skill converted under **My Uploads** has no GitHub source link, so remove the old copy and upload the new file to update. Claude Desktop converts a skill-only ZIP into a minimal My Uploads plugin; use `platforms/claude-desktop/humanise-plugin.zip` for a manual upload that keeps the authored metadata and eleven subagents.

## How do I install in Gemini web app or Grok web app?

Gemini and Grok do not import a GitHub link. Open `platforms/README.md` in the repository, go to `platforms/gemini-web-app/` or `platforms/grok-web-app/`, and upload that folder's exact `SKILL.md`. In Gemini, update an existing skill through **More > Replace skill**.

## Why is the web edition one file?

Gemini Apps loads only `SKILL.md` reliably. The single-file edition inlines every reference and specialist playbook so the web app has everything it needs without separate files or scripts. There is no lite variant: dropping material would remove guidance these apps cannot load from separate files.

## Does the installer verify downloads and support removal?

Yes. By default the shell and PowerShell installers download the latest published release asset and verify its SHA-256 against the release `SHA256SUMS.txt` before extraction. Release asset download failures fail closed; pass `--allow-source-fallback` or `-AllowSourceFallback` only if you explicitly need an unverified source archive for an old release. Pass `--ref REF` or `-Ref REF` to pin a release tag, or `--sha256` or `-Sha256` or `HUMANISE_SHA256` to supply a specific digest. Updates replace installed copies; use `--backup` or `-Backup` to save the previous copy under `~/.humanise/backups/`. Use `--uninstall` or `-Uninstall` to remove installed copies. See Installation for details.

## Can another tool load the repository as a plugin?

The repository root has a portable Agent Plugins 1.1.0 `plugin.json` with `skills/humanise/` in the standard discovery folder. Claude continues to use `.claude-plugin/plugin.json`. The authored `dist/humanise-plugin.zip` includes both manifests. Check your client's plugin documentation for how it loads a local folder or archive.

## Where is the original protocol PDF?

The repository keeps the original protocol as `human-writing-and-integrity-protocol.pdf`. The live source of truth for the skill is `skills/humanise/`; if the two differ, the skill files and README govern.

## Who made it?

Keshav Maheshwari, a cyber security and crypto investigation lawyer in Pune, India, who writes about using AI well.

- Website: https://www.withkeshav.com
- X: https://x.com/withkeshav
- GitHub: https://github.com/withkeshav

## What version is this?

The launch version was `0.1.0`; the current release is `0.1.6`. Releases move through `0.x` sub-versions until the skill is good enough that someone is ready to pay, which is the `1.0.0` milestone.
