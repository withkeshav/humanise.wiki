# Web apps

Humanise is a writing and language voice skill, not an audio or speech tool. On web apps that do not read local skill folders, upload the file or paste the prompt once.

## Gemini Apps (web and Mac app)

Gemini Apps loads only `SKILL.md` reliably. Humanise therefore ships a single-file web edition with every reference and specialist playbook inlined. The single file intentionally includes the full catalogue and all eleven specialist playbooks; a lite edition would drop material Gemini and Grok cannot load from separate reference files, so there is one complete web edition instead of a reduced copy.

1. Download `dist/gemini/humanise/SKILL.md`.
2. Open [gemini.google.com](https://gemini.google.com), go to **Customize > Skills**, then click **Create > Upload**.
3. Choose `dist/gemini/humanise/SKILL.md`. If your picker only accepts a folder or ZIP, choose the `dist/gemini/humanise/` folder or `dist/gemini/humanise.zip`.
4. Review the name and description, then click **Create**.
5. In any chat, type `/` (or `@`) and pick **humanise**, or say "Use the Humanise skill to ...".

## Grok (web, iOS, Android)

1. Download `dist/gemini/humanise/SKILL.md`.
2. On [grok.com](https://grok.com), open **Plugins**, select the **Skills** tab, then choose **New Skill** and upload the file.
3. In a chat, ask for the skill by name: "Use the Humanise skill to edit this draft in my writing voice and audit its citations."

Grok Build reads the local skill folder, so the one-line installer covers it.

## claude.ai, Claude Desktop, and Claude Duet

Upload `dist/humanise.zip` at [claude.ai/customize/skills/yours](https://claude.ai/customize/skills/yours) or, in the desktop app, under **Customize > Skills > Add > Upload skill**. The archive's top level is the `humanise/` folder with `SKILL.md`, `LICENSE`, `references/`, `assets/`, `scripts/`, and `agents/` inside.

Claude Duet uses the skills on your Claude account, so a skill added on claude.ai is available there too. Turn the skill on after upload.

## ChatGPT

On the web, open **Plugins > Skills**, select **Add > Upload from your computer**, and choose `dist/humanise.zip` or `dist/gemini/humanise/SKILL.md`. Skills are available on eligible ChatGPT Business, Enterprise, Healthcare, and Edu workspaces, subject to workspace settings and rollout. Type `@` in a chat to select the skill.

## Any chat without skill support

Use `dist/humanise-prompt.md`, the single-file instructions without YAML frontmatter. Paste it into the custom instructions of a custom GPT, Claude Project, Gemini Gem, or another assistant that accepts long instructions. Or attach it to a conversation and say: "Follow the Humanise instructions in this file for this draft."
