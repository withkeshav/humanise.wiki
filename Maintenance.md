# Maintenance

This page covers public build, test, and release work for contributors. Source of truth is the repository `README.md` and the files in `skills/humanise/`.

## Requirements

Python 3.9 or newer. The installer, linter, and tests use the standard library only.

## Test and rebuild

```bash
python -B -m unittest discover -s tests -v
python -B scripts/install.py --gemini --zip
python skills/humanise/scripts/lint.py README.md CHANGELOG.md CONTRIBUTING.md SECURITY.md
```

The single-file web edition, paste-ready prompt, Claude specialist agents, and Codex specialist agents are generated. Edit the source in `skills/humanise/`, `scripts/install.py`, `install.sh`, `install.ps1`, or `LICENSE`, then rebuild.

Generated paths:

- `agents/humanise-*.md`
- `skills/humanise/agents/humanise_*.toml`
- `dist/gemini/humanise/SKILL.md`, `dist/gemini/humanise.zip`, `dist/humanise-prompt.md`
- `dist/humanise.zip`

## Versioning

Public releases start at `0.1.0`. Stay in `0.x` while the skill is tested and improved. Reserve `1.0.0` for the paid-ready milestone, when the skill is good enough that someone is ready to pay.

Bump the version in `skills/humanise/SKILL.md`, `.claude-plugin/plugin.json`, `CITATION.cff`, and `CHANGELOG.md` together. Record every public change under `[Unreleased]` in `CHANGELOG.md` in the same commit.

## Release

1. Run tests, rebuild `dist/`, and run the linter on public docs.
2. Commit the changes and tag `vX.Y.Z`.
3. Push the commit and tag to `withkeshav/humanise`.
4. Create the GitHub release and attach the current packages.
5. Update the wiki when commands, installation steps, or supported platforms change.
6. Tell Gemini Apps and Grok users to upload the new single file.

ZIP files are stored with fixed timestamps, fixed attributes, and POSIX-sorted paths so rebuilds are byte-identical across systems.
