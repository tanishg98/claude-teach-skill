# /teach: a personal tutor inside Claude Code

A Claude Code skill that turns the agent into a stateful personal tutor. Point it at anything (padel, Rust, enterprise data engineering) and it builds a learning workspace around you: a mission, one-concept HTML lessons, learning records, a glossary, and a curated list of trusted resources. Then it keeps testing you, session after session, until the material actually sticks.

Forked from [Matt Pocock's original teach skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md) (MIT), with one significant upgrade: **spaced retrieval**.

## Why this fork exists

The original skill teaches brilliantly but never tests you again. That is the failure mode of most AI tutoring: it produces exposure, not retention. Learning science is unambiguous here. Being made to recall something right as you are about to forget it is the single highest-leverage act in learning.

This fork closes the loop with three additions:

1. **Session Loop.** Every session opens with a 2-3 question recall warm-up drawn from your past learning records. If you forgot something, it re-teaches that before anything new and supersedes the stale record. Every session ends by writing new learning records and queuing the next-best lesson, so the following session starts with intent instead of deliberation.
2. **Recall sections in every lesson.** Each HTML lesson ends with 2-4 retrieval questions, answers hidden behind `<details>` elements. These double as the question bank for future warm-ups.
3. **Retention tracking.** Every warm-up stamps the tested records with the date, the result (`recalled` or `forgotten`), and a streak count. The next warm-up uses this to pick what to quiz: forgotten records first, never-tested records next, then the longest-untested. Records on a streak of 2+ earn a longer gap, Leitner-box style. No app, no database: it is plain YAML frontmatter on markdown files.

Lessons also default to light-theme, self-contained, printable HTML.

## Install

```bash
git clone https://github.com/tanishg98/claude-teach-skill.git ~/.claude/skills/teach
```

## Use

Make a directory for the topic (one workspace per mission), start Claude Code in it, and run:

```
/teach <what you want to learn>
```

**Your first session** starts with an interview, not a lecture. The skill digs into WHY you want to learn this and writes it to `MISSION.md`. Every future lesson grounds to that mission, which is what keeps the teaching concrete instead of textbook-abstract.

**Every session after that** opens with a quick recall quiz on what you learned before, re-teaches anything you lost, then moves you to the next lesson in your zone of proximal development: challenged just enough, never drowned.

## What ends up in your workspace

| File | Purpose |
|---|---|
| `MISSION.md` | Why you are learning this. Every lesson grounds to it. |
| `lessons/*.html` | One-concept, self-contained HTML lessons, each ending in a Recall quiz. |
| `learning-records/*.md` | ADRs for your brain: what you have actually demonstrated you know, with retention stamps. |
| `GLOSSARY.md` | Terms you have earned, in tight opinionated definitions. |
| `RESOURCES.md` | High-trust sources, so the tutor cites real material instead of trusting its own parametric guesses. |
| `NOTES.md` | Your teaching preferences plus the next lesson queued up. |

## Design notes

- **Knowledge, skills, wisdom.** Knowledge comes from high-trust resources, skills from interactive lessons with tight feedback loops, and wisdom from real communities of practitioners. The skill actively finds you all three.
- **Evidence over coverage.** A learning record is only written when you demonstrate understanding. Material that was merely covered does not count.
- **Plain markdown all the way down.** The skill, the formats, and your learning state are all readable files. Disagree with how it teaches? Edit the markdown. That is how this fork happened.

## Credit

Original skill by [Matt Pocock](https://github.com/mattpocock/skills). Spaced-retrieval session loop, recall sections, and retention tracking by [Tanish Girotra](https://github.com/tanishg98).

## License

MIT. See [LICENSE](./LICENSE).
