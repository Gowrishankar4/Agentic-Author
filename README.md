<p align="center"><img src="assets/logo.png" alt="Agentic Author" width="560"></p>

# Agentic Author

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Write a whole book with an AI agent — fiction or nonfiction — one piece at a time, with you approving every piece.**

```
click-to-answer interview → Book Brief → plan the book → write one piece → IN REVIEW → you approve → into the book
                                                              ↑                              │
                                                              └────────── changes ───────────┘
… end of chapter → editor's review → figures (optional) → next chapter
```

## Why use it — in plain words

- **You stay the author.** The agent drafts; nothing joins your book until you click approve.
- **Answering is just clicking.** Every question is multiple choice, always with "Other — type your own".
- **Works for any book.** Nonfiction, memoir or fiction: the skill asks which, then follows the right track.
- **No made-up facts.** Nonfiction figures are checked at the source, or left out.
- **No continuity slips.** Fiction keeps a story bible and a continuity log, checked before every scene.
- **Reads as human-written.** Varied sentences, concrete detail, no filler phrases — and original prose only.

## Install

**Claude Code**
```bash
/plugin marketplace add Gowrishankar4/agentic-author
/plugin install agentic-author@agentic-author
```

**Claude apps** — find **Agentic Author** in the Claude directory, or zip `plugins/agentic-author/skills/agentic-author` and upload it as a skill.

**Other agents with a skills folder** (Cursor, Codex, Gemini CLI…) — copy `plugins/agentic-author/skills/agentic-author` into the agent's skills folder.

## Use

Say *"help me write my book"*, *"start a novel"* or *"continue my book"*.

*The transcripts below are illustrative examples, not real data.*

### It starts with clickable questions

```text
┌ What kind of book is it?
│ ● Nonfiction — ideas, argument, how-to, history
│ ○ Fiction — a novel, novella or story collection
│ ○ Memoir — true story of your own life
│ ○ Other — type your own
└ > Fiction
┌ Genre?
│ ● Thriller (Recommended)  ○ Fantasy  ○ Literary  ○ Other — type your own
└ > Other: "cli-fi mystery set in Chennai"
┌ In one line, what's the premise?
└ > A flood-season hydrologist finds the city's new dam data was faked — by her own brother.
┌ Point of view?
│ ● Close third person (Recommended)  ○ First person  ○ Multiple  ○ Other
└ > First person
…
Book Brief — "The Water Ledger" · fiction · cli-fi mystery · ~80,000 words
first person, past tense · Indian English · approve each scene
Approve the Book Brief?   ● Approve (Recommended)   ○ Change something
```

### Fiction: plan, then scene by scene

```text
Story bible: Meera (hydrologist, 34), Arjun (her brother, dam contractor), Inspector Latha …
Outline: 3 acts · 22 chapters · 88 scenes
…
Scene 1.1 is in review (1,240 words).
Opens: Meera wading through a flooded underpass at 4 a.m., phone above her head.
Changes: she sees the reservoir gauge reading doesn't match the rain.
Unsure: the dam's name — I used "Kaveri Barrage"; it's in the story bible as a placeholder.
Add it and write the next scene?   ● Approve (Recommended)   ○ Approve, stop here   ○ Change something
```

After each approved scene the continuity log is updated: timeline, who knows what, injuries, objects, and promises to the reader that need a payoff.

### Nonfiction: sourced pieces and an editor's review

```text
Chapter 3, piece 2 is in review (1,080 words).
Opens: a Nairobi bus company that cut costs by 30% (KSh 12M, about US$93,000, in 2024) — then lost riders.
Point: cheaper per unit can mean more use overall (Jevons paradox).
Held back: a 2025 ridership figure I couldn't check at the source.
Add it and write the next piece?   ● Approve (Recommended)   ○ Approve, stop here   ○ Change something

Chapter 3 review: pass with 6 fixes — 2 factual, 4 reading.
Main ones: a repeated Toyota example from chapter 1; a 2019 figure the source updated in 2023.
Accept the fixes?   ● Accept all (Recommended)   ○ Let me choose   ○ Skip
```

## What's inside

| Path | What it is |
|---|---|
| `SKILL.md` | The flow: interview, Book Brief, plan, writing loop, chapter review, figures |
| `references/interview.md` | Every interview question with its clickable options |
| `references/nonfiction.md` | Thesis, outline, evidence pass, piece shape, sources, memoir notes |
| `references/fiction.md` | Premise, story bible, plot outline, scene shape, continuity, series |
| `references/editor-review.md` | Chapter-review checklists for each track |
| `references/voice.md` | Rules so the prose reads as human-written |
| `references/figures.md` | When and how to add figures, maps or timelines |
| `templates/` | Book Brief, story bible, continuity log, sources list |

## Where your book lives

You choose in the interview: a **living document** (a tab per chapter, plus *In review*, *Editor's review* and *Book Brief* tabs) when your agent can make one, or a **folder of files** in your project.

## Related

- [Agentic Prompt](https://github.com/Gowrishankar4/agentic-prompt) — a requirement interview that turns rough requests into approved specs.
- [Agentic Playbook](https://github.com/Gowrishankar4/agentic-playbook) — one central playbook per feature, shared by every agent.

## License

MIT — see [LICENSE](LICENSE). Contributions welcome: [CONTRIBUTING.md](CONTRIBUTING.md). Privacy: [PRIVACY.md](PRIVACY.md).
