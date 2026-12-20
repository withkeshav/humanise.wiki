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

The recommended route installs the authored plugin and enables automatic updates from GitHub:

1. Open **Plugins** in the sidebar, or go to [claude.ai/plugins](https://claude.ai/plugins). If the sidebar still shows **Customize**, open **Customize > Plugins**.
2. Select **Add > Add marketplace** and enter `withkeshav/humanise` or `https://github.com/withkeshav/humanise`.
3. Install **Humanise** from the marketplace. Open the plugin page to confirm it lists the `humanise` skill. The eleven specialist subagents load in Cowork and Claude Code; chat uses the skill playbooks.
4. Turn on **Sync automatically** for the marketplace if the option appears, or select **Check for updates** to pull the latest release. Automatic sync on GitHub uses a webhook and may ask for the Claude GitHub App and admin access to the repository; the repository owner can grant it.

Claude Duet uses the same Claude account, so the account plugin and its skills carry over without another upload. Claude Code signed in to the same account syncs the plugin at the next session start.

Updates work this way: after a new release is pushed to GitHub with a higher version in `.claude-plugin/plugin.json`, a synced marketplace picks it up and the plugin updates on your account without another acceptance step. A marketplace with automatic sync off updates when you select **Check for updates**. If the plugin does not appear or an update stalls, remove the marketplace and add it again, and check that an older My Uploads copy with the same name is not installed.

For a manual plugin upload, use `dist/humanise-plugin.zip` under **Plugins > Add > Upload plugin** (or [claude.ai/customize/plugins/yours](https://claude.ai/customize/plugins/yours) in the older UI). The archive has a single top-level `humanise/` folder containing `.claude-plugin/plugin.json`, `.claude-plugin/icon.png`, `skills/humanise/`, the eleven root `agents/*.md` subagents, `README.md`, and `LICENSE`. Uploaded copies have no GitHub source link, so remove the old copy and upload the rebuilt ZIP to update.

For a skill-only upload, use `dist/humanise.zip` at [claude.ai/customize/skills/yours](https://claude.ai/customize/skills/yours) or under **Plugins > Add > Upload plugin** (previously **Customize > Skills > Add > Upload skill**). Claude Desktop converts that upload into a plugin under **My Uploads**: the skill lands at `skills/humanise/SKILL.md`, while Claude Desktop creates a minimal `.claude-plugin/plugin.json` with only a name and description. The `SKILL.md` description is kept at 500 characters or fewer so the wrapper does not truncate it. The wrapper still lacks root subagents, version metadata, and a repository link, and it does not update automatically. Use it only as a fallback, and upload the new ZIP again to update.

## ChatGPT

On the web, open **Plugins > Skills**, select **Add > Upload from your computer**, and choose `dist/humanise.zip` or `dist/gemini/humanise/SKILL.md`. Skills are available on eligible ChatGPT Business, Enterprise, Healthcare, and Edu workspaces, subject to workspace settings and rollout. Type `@` in a chat to select the skill.

## Any chat without skill support

Use `dist/humanise-prompt.md`, the single-file instructions without YAML frontmatter. Paste it into the custom instructions of a custom GPT, Claude Project, Gemini Gem, or another assistant that accepts long instructions. Or attach it to a conversation and say: "Follow the Humanise instructions in this file for this draft."
