# Commands

Use a command where your platform supports arguments, or say the same words in plain language anywhere else. Codex uses `$humanise` instead of `/humanise`.

## Slash commands

| Command | What it does |
|---|---|
| `/humanise full` | Full protocol: revised text, integrity audit, source manifest, rhythm report, questions, and AI-use log entry. Default for sourced, academic, or citation-heavy drafts. |
| `/humanise quick` | Short edit for an unsourced text. Revised text first, then only notes you must act on. |
| `/humanise audit` | Audit only: integrity audit table, source manifest, and questions. No rewrite. |
| `/humanise review` | Review only: findings on passages without rewriting or editing files. |
| `/humanise voice` | Builds a reusable writing and language voice profile from a writing sample. |
| `/humanise init` | Builds the writing voice profile and saves it as `VOICE.md` in the project root when file tools are available. |
| `/humanise checklist` | Marks the submission checklist from the evidence in the draft and flags what only the writer can confirm. |

## Voice file

Voice setup is optional. Try Humanise on a draft first. To save your writing voice, run `/humanise init` with two or three paragraphs you wrote, or fill `skills/humanise/assets/voice-profile-template.md` and save it as `VOICE.md` in a project root. On the web, `/humanise voice` returns the profile to paste.

`VOICE.md` is writing and language voice data, not an audio sample. It may contain personal samples. Add it to `.gitignore` and do not commit it unless you mean to share it.

## Deterministic tools

The repository also ships a local CLI that needs no AI host:

```bash
python skills/humanise/scripts/humanise.py doctor
python skills/humanise/scripts/humanise.py lint draft.md
python skills/humanise/scripts/humanise.py diff --before before.md --after after.md --level 2
python skills/humanise/scripts/humanise.py audit --draft draft.md --source source.md
python skills/humanise/scripts/humanise.py disclose --origin ai-draft --changes "edited section 3"
python skills/humanise/scripts/humanise.py redline --original in.docx --revised revised.md --out redlined.docx
python skills/humanise/scripts/humanise.py hygiene draft.md --report-only
python skills/humanise/scripts/humanise.py metadata paper.docx --json
python skills/humanise/scripts/humanise.py similarity query-pack --draft draft.md
```

Python 3.9 or newer is required. Public scripts use the standard library only and make no network requests.

## Plugins

Declarative packs add glossaries, protected terms, house style, phrase or regex rules, named page modes, and specialist overlays without running code.

```bash
python skills/humanise/scripts/humanise.py plugin init my-house-style --template glossary
python skills/humanise/scripts/humanise.py plugin verify my-house-style --json
python skills/humanise/scripts/humanise.py plugin list --json
python skills/humanise/scripts/humanise.py plugin profile copywriting-website-audit:landing-hero
```

Set `HUMANISE_PLUGIN_DIR` to load a pack folder. Use `--no-plugins` for deterministic runs. See [Plugins](https://github.com/withkeshav/humanise/blob/main/docs/PLUGINS.md) and [Plugin authoring](https://github.com/withkeshav/humanise/blob/main/docs/PLUGIN-AUTHORING.md).

## Examples

- **Full protocol:** "Use Humanise on this section. Here are my notes and the source PDFs. Use APA 7th. My writing sample is below."
- **Quick edit:** "Use Humanise quick on this email so it sounds less stiff. Keep it under 150 words."
- **Audit only:** "Use Humanise audit on this literature review for patchwriting and missing citations. Don't rewrite it."
- **Contract or finance review:** "Use Humanise review on this clause for clarity. Do not change its legal effect. Flag anything ambiguous."
- **Writing voice setup:** "Use Humanise init on the three paragraphs below and save it as VOICE.md."

Missing sources or samples are marked with `[CITATION NEEDED: what is missing]` or `[UNVERIFIED: check DOI or URL]`.

## Routing and meaning lock

Humanise checks the genre, audience, sources, and stakes first and routes work among eleven specialists:

- **Genre:** academic-writing, social-media, copywriting, blog-website, email-workplace, fiction-narrative, or technical-docs.
- **Overlay:** voice-rhythm and source-integrity when voice or claims matter.
- **Lock:** legal-writing and finance-writing carry a Level 3 meaning lock.

The meaning lock never changes the facts or legal effect of the writing. Contracts, legal terms, policies, finance reports, and safety or regulatory text get minimal edits, with ambiguity flagged for review.
