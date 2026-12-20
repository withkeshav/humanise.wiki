# Commands

Use a command where your platform supports arguments, or say the same words in plain language anywhere else. Codex uses `$humanise` instead of `/humanise`.

| Command | What it does |
|---|---|
| `/humanise full` | Full protocol: rhythm plan, revised text, integrity audit table, source manifest, rhythm report, questions, AI use log entry. Default for drafts with sources, academic work, citations, or an integrity audit. |
| `/humanise quick` | Quick edit for a short unsourced text. Revised text first, then only notes you must act on. |
| `/humanise audit` | Audit only: integrity audit table, source manifest, questions. No rewrite. |
| `/humanise review` | Review only: findings on passages, without rewriting or editing files. |
| `/humanise voice` | Builds a reusable writing and language voice profile from a writing sample using the Voice profile template. |
| `/humanise init` | Builds the writing voice profile and saves it as `VOICE.md` in the project root when file tools are available. |
| `/humanise checklist` | Marks the submission checklist from the evidence in the draft and flags what only the writer can confirm. |

## Your writing voice file

Writing voice setup is optional and can wait. Try Humanise on a draft first; it works from the draft's existing register with no setup. When you want Humanise to learn your writing voice, run `/humanise init` with two or three paragraphs you wrote, or fill `skills/humanise/assets/voice-profile-template.md` yourself, and save the result as `VOICE.md` in a project root. `VOICE.md` is a writing and language voice profile, not an audio sample. It may contain personal samples; add `VOICE.md` to your project `.gitignore` and do not commit it unless you mean to share it.

Later runs read `VOICE.md` first and use it as the writing sample. On the web, `/humanise voice` returns the completed profile so you can paste it into a message or a project instruction.

## Examples

- **Full protocol:** "Use Humanise on this section. Here are my notes and the source PDFs. Use APA 7th. My writing sample is below."
- **Quick edit:** "Use Humanise quick on this email so it sounds less stiff. Keep it under 150 words."
- **Audit only:** "Use Humanise audit on this literature review for patchwriting and missing citations. Don't rewrite it."
- **Contract or finance review:** "Use Humanise review on this clause for clarity. Do not change its legal effect. Flag anything ambiguous."
- **Writing voice setup:** "Use Humanise init on the three paragraphs below and save it as VOICE.md."
- **Writing voice only:** "Use Humanise voice on this sample. Don't rewrite anything yet."
- **Checklist:** "Use Humanise checklist on this chapter before I submit it."

The skill asks for little before starting. If sources or a writing sample are missing, it makes a usable first pass and marks what it needs with `[CITATION NEEDED: what is missing]` or `[UNVERIFIED: check DOI or URL]`.

## Routing and meaning lock

Humanise triages each job before editing and routes it among eleven specialists in three roles:

- **Genre:** academic-writing, social-media, copywriting, blog-website, email-workplace, fiction-narrative, technical-docs. Pick one primary genre for the document's main job.
- **Overlay:** voice-rhythm and source-integrity attach to any genre when a sample or `VOICE.md` matters, or when claims, quotes, or citations are present. They also run alone for voice setup and audit-only work.
- **Lock specialist:** legal-writing and finance-writing carry a scoped Level 3 meaning lock when a passage has legal or financial meaning.

A hybrid keeps the primary genre and adds what the other job needs. A law review article is academic-writing plus a legal-writing lock; a LinkedIn ad is social-media plus copywriting; a newsletter sent by email is blog-website plus email-workplace; a grant proposal is academic-writing plus copywriting with budget figures at Level 3. Higher stakes govern on conflict, without erasing the lower-stakes work elsewhere.

The four-line routing note records primary genre, secondary genre if any, overlays, and lock level with scope. The meaning lock never changes the soul of the writing.
