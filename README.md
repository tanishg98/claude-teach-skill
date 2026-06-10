# /teach — a personal tutor inside Claude Code

A Claude Code skill that turns the agent into a stateful personal tutor. Point it at anything (a sport, a programming language, enterprise data engineering) and it builds a learning workspace around you: a mission, one-concept HTML lessons, learning records, a glossary, and trusted resources.

Forked from [Matt Pocock's original teach skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md), with one significant upgrade: **spaced retrieval**.

## What's different from the original

The stock skill teaches but never re-tests. That produces exposure, not retention. This fork adds:

- **Session Loop** — every session opens with a 2-3 question recall warm-up drawn from your oldest untested learning records. If you forgot something, it re-teaches it before moving on and supersedes the stale record. Sessions end by writing learning records and noting the next-best lesson, so the following session starts with intent.
- **Recall sections in every lesson** — each HTML lesson ends with 2-4 retrieval questions (answers hidden behind `<details>`), which double as the question bank for future warm-ups.
- Light-theme, self-contained, printable lesson HTML by default.

## Install

```bash
git clone https://github.com/tanishg98/claude-teach-skill.git ~/.claude/skills/teach
```

Then in any directory you want to use as a learning workspace:

```
/teach <what you want to learn>
```

## How it works

| File | Purpose |
|---|---|
| `MISSION.md` | Why you're learning this. Every lesson grounds to it. |
| `lessons/*.html` | One-concept lessons in your zone of proximal development. |
| `learning-records/*.md` | ADRs for your brain: what you've actually demonstrated you know. |
| `GLOSSARY.md` | Terms you've earned, in tight definitions. |
| `RESOURCES.md` | High-trust sources, so the tutor never trusts its own parametric guesses. |
| `NOTES.md` | Your teaching preferences + the next lesson queued up. |

## Credit

Original skill by [Matt Pocock](https://github.com/mattpocock/skills) (MIT). Spaced-retrieval session loop and recall sections by [Tanish Girotra](https://github.com/tanishg98).
