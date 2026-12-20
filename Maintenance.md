# Maintenance

This page covers public build, test, and release work for contributors. Source of truth is the repository `README.md` and the files in `skills/humanise/`.

## Requirements

Python 3.9 or newer. The installer, linter, and tests use the standard library only.

## Test and rebuild

```bash
python -B -m unittest discover -s tests -v
python -B scripts/install.py --gemini --zip
python skills/humanise/scripts/lint.py README.md INSTALL.md CHANGELOG.md CONTRIBUTING.md SECURITY.md platforms/README.md platforms/*/README.md
```

The single-file web edition, paste-ready prompt, Claude specialist agents, Codex specialist agents, `dist/` packages, and `platforms/` skill copies and upload files are generated. Edit the source in `skills/humanise/`, `scripts/install.py`, `install.sh`, `install.ps1`, or `LICENSE`, then rebuild. Platform README files are hand-written instructions and stay in place.

Generated paths:

- `agents/humanise-*.md`
- `skills/humanise/agents/humanise_*.toml`
- `dist/gemini/humanise/SKILL.md`, `dist/gemini/humanise.zip`, `dist/humanise-prompt.md`
- `dist/humanise.zip`, `dist/humanise-plugin.zip`
- `platforms/<app>/<native-dir>/humanise/` skill copies
- `platforms/gemini-web-app/SKILL.md`, `platforms/grok-web-app/SKILL.md`
- `platforms/claude-desktop/humanise-plugin.zip`

`python -B scripts/install.py --gemini --zip` builds all `dist/` packages and syncs the `platforms/` bundles; `--platforms` syncs them alone and `--plugin-zip` builds the authored plugin ZIP alone. The plugin ZIP contains only `.claude-plugin/plugin.json`, `.claude-plugin/icon.png`, `skills/humanise/`, the eleven root `agents/*.md` subagents, `README.md`, and `LICENSE` under a single `humanise/` top-level folder. The icon is a square 1024 px PNG under 2 MB; `claude plugin validate .` checks the plugin and icon. CI runs tests and generated-file checks on Windows, macOS, and Linux.

## Linter verifier

The optional linter reports countable writing patterns and never produces an AI-detector score. It also supports two verifier flags:

```bash
python skills/humanise/scripts/lint.py draft.revised.md --locked-diff draft.md
python skills/humanise/scripts/lint.py draft.md --allow-term robust --allow-term leverage
```

`--locked-diff BEFORE` compares numbers, dates, units, citations, quotes, URLs, and code spans from the before file to the target file and reports added or removed tokens. `--allow-term WORD` ignores a literal stock word or phrase for that run. With `--fail-on-findings`, a changed locked token exits with code 1. Rhythm findings are review cues, not a quota: keep clear parallel, methods, or procedural runs rather than chopping prose or forcing fragments to break them.

## Versioning

Public releases start at `0.1.0`; the current release is `0.1.3`. Stay in `0.x` while the skill is tested and improved. Reserve `1.0.0` for the paid-ready milestone, when the skill is good enough that someone is ready to pay. Get maintainer approval for the exact version number before any bump, tag, release, or marketplace submission.

Bump the version in `skills/humanise/SKILL.md`, `.claude-plugin/plugin.json`, `CITATION.cff`, and `CHANGELOG.md` together. Record every public change under `[Unreleased]` in `CHANGELOG.md` in the same commit, then move it to a dated heading on release. Keep the portable `SKILL.md` body at or under 23,500 bytes and under 500 lines, leaving a 500-byte margin below Antigravity's 24,000-byte preload limit. Keep the `SKILL.md` description at 500 characters or fewer so Claude Desktop converted uploads do not truncate it, and keep plugin and marketplace descriptions under 500 characters with the author credit and no-detector-evasion stance. Raise `version` in `.claude-plugin/plugin.json` on every release so marketplace and Claude Code updates register.

## Release

Before every commit or push, check that the changelog, README, INSTALL.md, skill references and playbooks, generated packages, tests, and wiki are current with no stale documentation.

1. Run tests, rebuild `dist/` and `platforms/`, and run the linter on public docs, platform READMEs, and wiki pages.
2. Update `CHANGELOG.md`, docs, generated packages, platform READMEs, and wiki pages; review `git status` to confirm only public files are staged.
3. Commit the changes and tag `vX.Y.Z`.
4. Push the commit and tag to `withkeshav/humanise`.
5. Create the GitHub release and attach the current packages.
6. Tell Gemini web app and Grok web app users to upload the new `platforms/gemini-web-app/SKILL.md` or `platforms/grok-web-app/SKILL.md`, and manual Claude upload users to replace the old uploaded plugin with the new `platforms/claude-desktop/humanise-plugin.zip`. Claude marketplace users with Sync automatically turned on receive the update after the marketplace syncs.

ZIP files are stored with fixed timestamps, fixed attributes, and POSIX-sorted paths so rebuilds are byte-identical across systems.
