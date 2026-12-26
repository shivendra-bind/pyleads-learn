# PyLeads: learn by building

Learn software engineering by designing and building a real product: a lead management tool used by several companies at once. You make the decisions and write the code. An AI tutor teaches, plays your client and reviews your work.

## Who it's for

Beginners who know a little Python and SQL. If you know more, you can skip the starter sessions once you show the tutor you don't need them.

## What you need

- [Claude Code](https://claude.com/claude-code), which runs the tutor
- Git
- A computer you can install software on
- Later on, a small server to deploy to, which usually costs money

## Getting started

1. Open this folder in Claude Code.
2. Say "teach me". The first session asks about you.
3. Read [BRIEF.md](BRIEF.md), then start asking the client questions.

## How it works

- The brief is short on purpose. Finding out what the client needs is part of the work.
- Each session is a short lesson followed by building.
- Hints come in steps, so you get the chance to solve things yourself.
- Your progress is saved in `learn/`, so you can stop and come back.

Please don't read `.claude/skills/teach/SKILL.md`. It holds the client's answers and the review questions, and reading it spoils the exercise.

## What you'll build

A web app with Flask, PostgreSQL and TanStack Start, running on your own server.

The [syllabus](learn/SYLLABUS.md) goes through starter skills, design, foundations, data, the web and production. It takes months at a few hours a week.

## Folders

| Path | What's in it |
| --- | --- |
| `BRIEF.md` | The client's request |
| `docs/` | Your requirements, screens and design, created as you go |
| `learn/` | Syllabus, lessons and your progress |
| `.claude/skills/teach/` | The tutor |

Put your code wherever your design says it should go.

## License

[MIT](LICENSE). You can use, change and share this, as long as you keep the copyright notice.
