# Maintenance

This page covers public build, test, and release work for contributors. The source of truth is the repository [README](https://github.com/withkeshav/humanise#readme), `config/humanise.json`, and `skills/humanise/`.

## Setup

Python 3.9 or newer. Public scripts, build tools, and tests use the standard library only.

## Test and rebuild

```bash
python -B scripts/build.py --check
python -B scripts/release_check.py
python -B -m unittest discover -s tests -v
python -B scripts/check_sizes.py
python -B scripts/install.py --gemini --zip
python -B scripts/build.py --write-manifest
```

`scripts/release_check.py` is the local gate before every push. It checks version agreement, size budgets, build freshness, hashes, tests, example after-texts, and package privacy for both ZIPs and the tar.gz asset. Add `--check-installed` to compare local installed copies with `skills/humanise/`.

## Generated files

Do not edit generated files by hand. Edit sources, then rebuild.

Generated paths include:

- `agents/humanise-*.md`
- `skills/humanise/agents/humanise_*.toml`
- `dist/gemini/humanise/SKILL.md`, `dist/gemini/humanise.zip`, `dist/humanise-prompt.md`
- `dist/core/SKILL.md`, `dist/packs/*.md`
- `dist/humanise.zip`, `dist/humanise.tar.gz`, `dist/humanise-plugin.zip`
- `platforms/gemini-web-app/SKILL.md`, `platforms/grok-web-app/SKILL.md`
- `platforms/claude-desktop/humanise-plugin.zip`, `platforms/hermes/plugin/`
- `config/release-manifest.json`

`python -B scripts/build.py --check` builds into a temporary directory and compares generated files and hashes without changing the workspace. `config/humanise.json` owns identity, version, specialist registry, platform targets, shared-rule markers, and size budgets.

## Root layout

The repository root keeps only entry points and required platform files:

- `README.md`, `LICENSE`, `CHANGELOG.md`, `CITATION.cff`
- `plugin.json`, `mcp.json`, `hooks.json`, `.mcp.json`
- `install.sh`, `install.ps1`
- `skills/`, `agents/`, `hooks/`, `mcp/`, `platforms/`, `scripts/`, `dist/`, `config/`, `docs/`, `schemas/`, `examples/`, `benchmark/`, `tests/`, `.github/`

Detailed guides live in `docs/`: `INSTALL.md`, `PLUGINS.md`, `AGENT-INSTALL.md`, `PLUGIN-AUTHORING.md`, `MARKETPLACE-SPEC.md`, `FEATURE-ROUTING.md`, `COMPARISON.md`, and `COMPLIANCE.md`.

## Versioning and releases

Public releases start at `0.1.0`. The current release is `0.1.7`. Stay in `0.x` until the skill is ready for `1.0.0`. Get maintainer approval for the exact version number before any bump, tag, release, or marketplace submission.

Update version fields together in `config/humanise.json`, `plugin.json`, `skills/humanise/SKILL.md`, `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `platforms/opencode/plugin/package.json`, `CITATION.cff`, and `CHANGELOG.md`.

## Release steps

1. Run the tests, linter, size check, build check, and `release_check.py --check-installed`.
2. Update changelog, docs, generated packages, and wiki. Lint every wiki page.
3. Commit on `main` and tag `vX.Y.Z`.
4. Push the commit and tag. The release workflow checks the tag against `config/humanise.json`, runs the release gate, writes `SHA256SUMS.txt`, and publishes the release assets.
5. Download the published assets, verify checksums, and run live shell and PowerShell installer checks.
6. Ask web users to upload the new `platforms/gemini-web-app/SKILL.md` or `platforms/grok-web-app/SKILL.md`. Manual Claude upload users replace `platforms/claude-desktop/humanise-plugin.zip`.

ZIPs use stored entries, fixed timestamps, fixed attributes, and sorted paths. The tar.gz uses deterministic gzip blocks. Rebuilds are byte-identical across systems.
