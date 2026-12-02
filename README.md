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

Each skill's repo is the source. When a change is merged into its `main` branch, that commit becomes the new version: the Claude app picks it up by itself when Sync automatically is on, and Claude Code picks it up on its next update.

## Licence

MIT. Each skill has its own licence in its repo.
