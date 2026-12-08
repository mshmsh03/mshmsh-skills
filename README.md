# mshmsh-skills

A Claude plugin marketplace for the mshmsh skills by [mshmsh03](https://github.com/mshmsh03). Each skill lives in its own repo; this repo only lists them, so the Claude app and Claude Code can install them and keep them up to date.

| Skill | What it does | Repo |
| --- | --- | --- |
| `mshmsh-code` | Builds, fixes and audits software like a senior engineer, with every big decision offered as options | [mshmsh03/mshmsh-code](https://github.com/mshmsh03/mshmsh-code) |
| `mshmsh-study` | Turns lectures, slides or notes into a study lab with quizzes, flashcards and a timed final | [mshmsh03/mshmsh-study](https://github.com/mshmsh03/mshmsh-study) |
| `mshmsh-video` | Plans, scripts and builds any video in code, with narration, captions and music | [mshmsh03/mshmsh-video](https://github.com/mshmsh03/mshmsh-video) |
| `mshmsh-visual-design` | Graphic design that asks before every change: logos, packaging, illustration, posters and print | [mshmsh03/mshmsh-visual-design](https://github.com/mshmsh03/mshmsh-visual-design) |

## Install

**Claude app (web or desktop):** Customize > Plugins > Add > Add marketplace, enter `mshmsh03/mshmsh-skills`, and turn on **Sync automatically**. Then install the skills you want from it. Every new version reaches your account by itself, with no zip to download or upload. If you uploaded the same skill by hand before, delete that copy so it doesn't load twice.

**Claude Code:**

```bash
claude plugin marketplace add mshmsh03/mshmsh-skills
claude plugin install mshmsh-study@mshmsh-skills   # or mshmsh-code, mshmsh-video, mshmsh-visual-design
```

Then turn on updates once: type `/plugin`, open the **Marketplaces** tab, pick **mshmsh-skills** and turn auto-update on. It is off by default for marketplaces outside Anthropic's. Without it, run `claude plugin update <skill>@mshmsh-skills` when you want the newest version.

Skills installed this way are named after their plugin, for example `/mshmsh-study:mshmsh-study`.

## How updates work

Each skill's repo is the source. When a change is merged into its `main` branch, that commit becomes the new version.

- **Claude app:** the app syncs this marketplace when this repo changes, not when a skill's repo does. So when a skill's `main` changes, that repo's `update-marketplace.yml` starts a job here (`.github/workflows/sync-versions.yml`) that records the four repos' latest commits in `versions.json`. That commit makes the app sync, and with Sync automatically on the new version arrives by itself. The job also runs every hour as a backup. To get a version right away, click **Check for updates** on this marketplace in Customize > Plugins.
- **The token behind it:** a skill repo can start that job only with its `MARKETPLACE_TOKEN` secret, a fine-grained GitHub token with Actions "Read and write" on this repo only. Without it, the skill repo skips the step. The token expires on the date chosen when it was made. Then make a new one and save it again in the four skill repos.
- **Claude Code, as a plugin:** auto-update (turned on once in `/plugin`) brings it at the next start, or run `claude plugin update <skill>@mshmsh-skills`.
- **Installed with `npx skills add`:** nothing tells you. Run the same install command again now and then, or install it as a plugin instead.

GitHub turns off a scheduled job after 60 days without activity in the repo. If no skill changes for that long, turn it back on in the Actions tab.

## Licence

MIT. Each skill has its own licence in its repo.
