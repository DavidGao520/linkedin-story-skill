# LinkedIn Story Skill

A [Claude](https://claude.ai) skill for turning something real you built or
achieved into a LinkedIn post that people actually read, react to, and remember —
and for handling the whole lifecycle around it: drafting, timing, tagging,
posting mechanics, and replying to comments.

The guiding belief: **on LinkedIn, sincerity plus substance is the scarcest
thing.** Most posts use decoration and buzzwords to cover for having nothing to
say. When you have a real story and real proof, the job is to get out of the way
of it.

---

## What it does

When you ask Claude to help with a LinkedIn post, this skill makes it:

1. **Plan before writing.** It runs a short intake first — calibrates your voice,
   asks how deep to dig into the project, picks a tone (Casual /
   Semi-professional / Professional), and asks whether you want a styled look or
   plain text — instead of guessing and producing a generic post.
2. **Structure the story.** It shapes the post around a proven five-beat arc:
   hook → story → gratitude → substance → a question that invites replies.
3. **Protect your credibility.** It keeps numbers defensible, avoids overclaiming
   deals that aren't closed, frames your identity for the long term, and keeps
   private jokes out of a public post.
4. **Get the mechanics right.** Tag people in the composer (not as broken
   markdown links), put external links in the first comment, post on weekday
   mornings, pin your best post to Featured.
5. **Work the comments.** Reply fast and personally, congratulate people back,
   add hooks for connections worth building, and move real business to DMs.

It also handles one-off questions — "when should I post," "should I tag this
person," "is this detail safe to share," "how do I reply to this comment" —
without running the full intake.

## The five-beat structure

| Beat | Purpose |
| --- | --- |
| **Hook** | The first line. Grab attention before LinkedIn truncates to "…see more." |
| **Story** | The emotional core — usually the human/surprising moment, not the most technical fact. |
| **Gratitude** | Thank specific, named people (and tag them). |
| **Substance** | The proof / how it works. Earns respect, placed after the story hooks the reader. |
| **CTA** | An open question that invites comments. |

## Installation

This is a Claude Skill. To use it:

1. Download or clone this repository.
2. Package the skill folder into a `.skill` file (or zip the folder so it
   contains `SKILL.md` at the top level of a `linkedin-story-skill/` directory).
3. Install it in a Claude surface that supports skills (e.g. Claude Code or the
   Claude apps that support custom skills).

```bash
git clone https://github.com/DavidGao520/linkedin-story-skill.git
```

Once installed, just ask Claude something like *"help me write a LinkedIn post
about the project I just shipped"* and the skill takes over from there.

## Repository structure

```
linkedin-story-skill/
├── SKILL.md                      # The skill: intake flow, structure, voice, mechanics, reply strategy
└── references/
    └── worked-example.md         # An annotated real post + a styled-vs-overdone comparison
```

## What's inside `SKILL.md`

- **Intake & plan** — the questions to ask before drafting (voice, depth, tone,
  decoration).
- **The structure that works** — the five beats, with the reasoning behind each.
- **Voice & integrity** — defensible numbers, careful identity framing, not
  overclaiming, keeping the public post clean.
- **Decoration** — how to do a styled post *or* a plain one well, and the
  trade-offs of each, so the choice is informed.
- **Posting mechanics** — tagging, link placement, timing, Featured, spacing,
  hashtags.
- **Replying to comments** — the highest-leverage, most-overlooked phase.
- **Workflow** — bilingual drafting, paste-ready output, what to fix vs. leave
  alone.

## Why it exists

It started as a real collaboration: drafting and shipping one launch post the
right way, then noticing the method was reusable. The post it came from did its
job — it traveled, earned genuine endorsements, and opened doors. The skill is
that method, generalized so it works for any "I built / shipped / achieved
something" story, not just the original one.

## License

[MIT](./LICENSE) — free to use, modify, and share.

## Author

Built by **David Gao (Yuan Gao)** — Informatics + CS @ University of Washington.

- LinkedIn: [in/yuan520gao](https://www.linkedin.com/in/yuan520gao/)

Contributions and suggestions welcome — open an issue or a pull request.
