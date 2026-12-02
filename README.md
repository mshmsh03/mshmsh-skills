# mshmsh-skills

A Claude plugin marketplace for the mshmsh skills by [mshmsh03](https://github.com/mshmsh03). Each skill lives in its own repo; this repo only lists them, so the Claude app and Claude Code can install them and keep them up to date.

| Skill | What it does | Repo |
| --- | --- | --- |
| `mshmsh-study` | Turns lectures, slides or notes into a study lab with quizzes, flashcards and a timed final | [mshmsh03/mshmsh-study](https://github.com/mshmsh03/mshmsh-study) |

## Install

**Claude app (web or desktop):** Customize > Plugins > Add > Add marketplace, enter `mshmsh03/mshmsh-skills`, and turn on **Sync automatically**. Then install the skills you want from it. Every new version reaches your account by itself, with no zip to download or upload. If you uploaded the same skill by hand before, delete that copy so it doesn't load twice.

**Claude Code:**

```bash
claude plugin marketplace add mshmsh03/mshmsh-skills
claude plugin install mshmsh-study@mshmsh-skills
```

Skills installed this way are named after their plugin, for example `/mshmsh-study:mshmsh-study`.

## Licence

MIT. Each skill has its own licence in its repo.
