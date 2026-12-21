# Web apps

Humanise is a writing and language voice skill, not an audio or speech tool. On web apps that do not read local skill folders, upload the exact file from the matching `platforms/` folder or paste the prompt once.

## Gemini web app

Gemini does not import a GitHub URL or other link. Upload `platforms/gemini-web-app/SKILL.md` from the repository. The single file inlines every reference and all eleven specialist playbooks, with no scripts or external files.

1. Go to [gemini.google.com](https://gemini.google.com) and sign in.
2. Open **Customise > Skills**. If Customise is hidden, open **More** first.
3. For a new skill, click **Create > Upload** and choose `platforms/gemini-web-app/SKILL.md`. If the picker accepts a folder or ZIP instead, choose the `platforms/gemini-web-app/` folder or a ZIP with `SKILL.md` at its root.
4. Review the skill, click **Upload**, then click **Create**.
5. To update an existing skill, open **humanise**, click **More > Replace skill**, choose the new `platforms/gemini-web-app/SKILL.md`, and click **Save**.
6. In a chat, type `/` (or `@`) and pick **humanise**, or say "Use the Humanise skill to ...".

The file must stay named `SKILL.md`. Gemini's limits are 100 MB total, 100 files, and a `SKILL.md` under 10 MB; this file is far below all three. The description is under 1,024 characters and the name is kebab-case.

## Grok web app

1. Download `platforms/grok-web-app/SKILL.md` from the repository.
2. On [grok.com](https://grok.com) or in the Grok app, open Skills under Settings or Customise.
3. Choose **Upload** and select `platforms/grok-web-app/SKILL.md`.
4. If your build shows only **New Skill**, create a skill named `humanise`, copy the description from the YAML frontmatter into the description field, and paste the body after the frontmatter into the instructions field. Save it.
5. In a chat, ask for the skill by name: "Use the Humanise skill to edit this draft in my writing voice and audit its citations."

Grok web has no documented GitHub sync for personal skills. Update by editing or replacing the skill with the new `SKILL.md`. Grok CLI uses the local `.grok/skills/humanise/` folder described in [Installation](Installation).

## Claude Desktop, claude.ai, Cowork, and Claude Duet

The recommended route installs the authored plugin and enables automatic updates from GitHub:

1. Open **Plugins** in the sidebar, or go to [claude.ai/plugins](https://claude.ai/plugins). If the sidebar still shows **Customize**, open **Customize > Plugins**.
2. Select **Add > Add marketplace** and enter `withkeshav/humanise` or `https://github.com/withkeshav/humanise`.
3. Install **Humanise** from the marketplace. Open the plugin page to confirm it lists the `humanise` skill, the icon, and the current version. The eleven specialist subagents load in Cowork and Claude Code; chat uses the skill playbooks.
4. Turn on **Sync automatically** for the marketplace if the option appears, or select **Check for updates** to pull the latest release. Automatic sync on GitHub uses a webhook and may ask for the Claude GitHub App and admin access to the repository; the repository owner can grant it.

Claude Duet uses the same Claude account, so the account plugin and its skills carry over without another upload. Claude Code signed in to the same account syncs the plugin at the next session start.

Updates work this way: after a new release is pushed to GitHub with a higher version in `.claude-plugin/plugin.json`, a synced marketplace picks it up and the plugin updates on your account without another acceptance step. A marketplace with automatic sync off updates when you select **Check for updates**. If the plugin does not appear or an update stalls, remove the marketplace and add it again, and check that an older My Uploads copy with the same name is not installed.

For a manual plugin upload, use `platforms/claude-desktop/humanise-plugin.zip` under **Plugins > Add > Upload plugin** (or [claude.ai/customize/plugins/yours](https://claude.ai/customize/plugins/yours) in the older UI). The archive has a single top-level `humanise/` folder containing `.claude-plugin/plugin.json`, `.claude-plugin/icon.png`, the portable Agent Plugins `plugin.json`, `skills/humanise/`, the eleven root `agents/*.md` subagents, `README.md`, and `LICENSE`. Uploaded copies have no GitHub source link, so remove the old copy and upload the rebuilt ZIP to update.

For a skill-only upload, use `dist/humanise.zip` at [claude.ai/customize/skills/yours](https://claude.ai/customize/skills/yours) or under **Plugins > Add > Upload plugin** (previously **Customize > Skills > Add > Upload skill**). Claude Desktop converts that upload into a plugin under **My Uploads**: the skill lands at `skills/humanise/SKILL.md`, while Claude Desktop creates a minimal `.claude-plugin/plugin.json` with only a name and description. The `SKILL.md` description is kept at 500 characters or fewer so the wrapper does not truncate it. The wrapper still lacks root subagents, version metadata, and a repository link, and it does not update automatically. Use it only as a fallback, and upload the new ZIP again to update.

## Portable Agent Plugins clients

The repository root is a portable Agent Plugins 1.1.0 plugin: `plugin.json` declares the official schema and `skills/humanise/` holds the skill. Compatible clients can load the repository folder directly. For a packaged copy, use `dist/humanise-plugin.zip`; it has one top-level `humanise/` folder with the portable `plugin.json`, the Claude manifest, and the skill. Follow your client's plugin documentation for how to load the folder or archive.

## ChatGPT

On the web, open **Plugins > Skills**, select **Add > Upload from your computer**, and choose `dist/humanise.zip` (the full package) or `platforms/gemini-web-app/SKILL.md` (the single file). Skills are available on eligible ChatGPT Business, Enterprise, Healthcare, and Edu workspaces, subject to workspace settings and rollout. Type `@` in a chat to select the skill. Uploaded skills are scanned before they become available and may be marked for review.

## Any chat without skill support

Use `dist/humanise-prompt.md`, the single-file instructions without YAML frontmatter. Paste it into the custom instructions of a custom GPT, Claude Project, Gemini Gem, or another assistant that accepts long instructions. Or attach it to a conversation and say: "Follow the Humanise instructions in this file for this draft."
