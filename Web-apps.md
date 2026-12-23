# Web apps

On web apps that do not read local skill folders, upload the exact file from the matching `platforms/` folder or paste the prompt once.

## Gemini web app

Gemini does not import a GitHub URL. Upload `platforms/gemini-web-app/SKILL.md`.

1. Go to [gemini.google.com](https://gemini.google.com) and sign in.
2. Open **Customise > Skills** (Google's docs use **Customize**). If it is hidden, open **More** first.
3. Choose **Create > Upload** and select `platforms/gemini-web-app/SKILL.md`.
4. Review the skill, choose **Upload**, then **Create**.
5. To update, open **humanise**, choose **More > Replace skill**, select the new file, and save.
6. In chat, type `/` or `@` and choose **humanise**, or say "Use the Humanise skill to ...".

The file stays named `SKILL.md`. For a smaller upload, use `dist/core/SKILL.md`; it has no scripts or external files.

## Grok web app

1. Download `platforms/grok-web-app/SKILL.md`.
2. On [grok.com](https://grok.com) or in the Grok app, open **Skills** under **Settings** or **Customise**.
3. Choose **Upload** and select the file. If only **New Skill** is shown, create a skill named `humanise`, paste the description from the frontmatter, and paste the body after the frontmatter.
4. In chat, ask for Humanise by name.

Grok web has no documented GitHub sync for personal skills. Update by editing or replacing the file. For the smaller option, use `dist/core/SKILL.md`.

## Claude Desktop, claude.ai, Cowork, and Claude Duet

Recommended route:

1. Open **Plugins**, or go to [claude.ai/plugins](https://claude.ai/plugins).
2. Choose **Add > Add marketplace** and enter `withkeshav/humanise`.
3. Install **Humanise**. Turn on **Sync automatically** if offered, or use **Check for updates**.
4. Use `/humanise:humanise` in Claude Code plugin sessions, or ask for Humanise in chat.

Claude Duet uses the same account, so the skill and plugin carry over. The eleven specialist subagents load in Cowork and Claude Code; chat uses the skill playbooks.

Manual plugin upload: use `platforms/claude-desktop/humanise-plugin.zip` under **Plugins > Add > Upload plugin** or [claude.ai/customize/plugins/yours](https://claude.ai/customize/plugins/yours). Uploaded copies have no GitHub source link, so remove the old copy and upload the new ZIP to update.

Skill-only fallback: upload `dist/humanise.zip` under **Plugins > Add > Upload from your computer** or at [claude.ai/customize/skills/yours](https://claude.ai/customize/skills/yours). Claude Desktop converts it into a minimal My Uploads plugin with no root subagents, version metadata, repository link, or automatic updates. Use the authored plugin ZIP when you need the full plugin.

## ChatGPT

On the web, open **Plugins > Skills**, choose **Add > Upload from your computer**, and select `dist/humanise.zip` or `platforms/gemini-web-app/SKILL.md`. Skills are available on eligible workspaces, subject to settings and rollout. Type `@` in chat to select the skill. Uploaded skills are scanned before they become available.

## Any chat without skill support

Use `dist/humanise-prompt.md`, the single-file instructions without YAML frontmatter. Paste it into custom instructions or attach it to a conversation.

## Portable Agent Plugins clients

The repository root is an Agent Plugins 1.1.0 package with `plugin.json`, `mcp.json`, and `hooks.json`. Load the repository folder directly, or use `dist/humanise-plugin.zip`. The ZIP has one top-level `humanise/` folder with both the portable and Claude manifests.
