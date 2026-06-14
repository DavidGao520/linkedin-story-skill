---
name: linkedin-story-skill
description: >-
  Turn a real achievement, launch, project, or milestone into a high-performing
  LinkedIn post — and handle the whole lifecycle around it (drafting, timing,
  tagging, posting mechanics, and replying to comments). When invoked for a new
  post, run a short intake first (calibrate the user's voice, ask how deep to dig
  into the project, pick a tone — Casual / Semi-professional / Professional — and
  ask whether they want visual decoration or plain text) before drafting. Use
  this skill whenever the user wants to write, draft, polish, or strategize a
  LinkedIn post about something they built, shipped, achieved, demoed, or
  experienced — including project launches, demo days, hackathons, new jobs, side
  projects, or personal milestones. Also use it when they ask how to reply to
  comments, when to post, whether to tag someone, how to format a post, or
  whether some detail is safe to share publicly. Trigger this even when the user
  only says "help me post about X on LinkedIn" or pastes a rough draft and asks
  to make it better — the skill covers both the writing and the surrounding
  strategy.
---

# LinkedIn Story Skill

A skill for turning something real the user did into a LinkedIn post that people
actually read, react to, and remember — without it reading like generic
"thought leadership." It covers the full lifecycle: draft → polish → post →
reply.

The guiding belief: **on LinkedIn, sincerity plus substance is the scarcest
thing.** Most posts use decoration and buzzwords to cover for having nothing to
say. When the user has a real story and real proof, the job is to get out of the
way of it — not to dress it up.

---

## Start here: intake and plan

**When this skill is invoked for a fresh post, do not draft immediately.** Run a
short intake first so the post fits the user's voice and goals. This is a
plan-before-write step — it consistently produces a better post than guessing.

Two exceptions where you skip straight ahead:

- **The user pastes a rough draft** and wants it polished → go to line-level
  polishing (see *What to fix vs. leave alone*). You can still confirm tone if
  it's unclear.
- **A pure logistics question** ("when should I post / should I tag / how do I
  reply to this comment") → jump to the relevant section; no intake needed.

### The intake (ask in this order)

**1. Calibrate the user's voice.** You cannot fetch a LinkedIn profile —
LinkedIn blocks profile pages from being read. So instead, ask the user to
**paste one or two of their past LinkedIn posts**, or to describe how they
usually come across (formal? playful? technical? story-driven?). Use that to
match their existing voice rather than imposing a generic one. If they have no
past posts, ask a couple of quick questions about how they want to sound.

**2. Decide how deep to dig — let the user choose.** Ask up front: *"Want me to
keep the questions light, or really dig into the project first?"*
   - **Light** — a couple of questions (the one surprising moment, the names to
     thank) and then draft.
   - **Deep dig** — get to the bottom of what this project / experience /
     milestone actually *is*: what they built and how, the specific moment it
     clicked, the real numbers (and whether each is defensible), who deserves
     credit, what's genuinely novel, what they're proud of and why. The deeper
     the material, the sharper the post — but only go here if the user opts in.

**3. Pin down the tone.** Offer three and let them pick:
   - **Casual** — loose, conversational, emoji-friendly, first-person and warm.
   - **Semi-professional** — polished but human; the default for most builders.
   - **Professional** — measured, formal, restrained.
   The tone choice flows through everything: word choice, emoji, how much the
   story leans personal vs. buttoned-up.

**4. Ask about decoration — let the user choose.** Some people want the post to
*look* styled (Unicode bold for emphasis, separator lines between sections,
diamond/arrow bullets); others want clean plain text. Both are valid — it's a
taste and audience call, not a rule. Ask: *"Do you want some visual formatting —
bold highlights, section dividers, styled bullets — or keep it plain text?"*
Then apply the choice. See *Decoration* below for how to do each one well and
the trade-offs to mention so they choose with eyes open.

Once you have voice, depth, tone, and decoration preference, draft. Default to
giving **paste-ready text** the user can drop in and adapt, not abstract advice.
Flag risks directly without burying them in hedges.

---

## The structure that works

A strong story post moves through five beats. They don't need labels or
separators — the reader should feel the arc, not see the scaffolding.

1. **Hook** — the first line. It has to grab before LinkedIn truncates to
   "...see more" (roughly the first 210 characters / 2–3 lines). A vivid
   contrast or a surprising claim beats a throat-clearing intro. "In February I
   hit $14,000 in profit — all by hand" works because the number and the "by
   hand" create immediate tension.

2. **Story** — the emotional core. This is usually **not** the most technically
   impressive fact. The most compelling moment is human: the surprise, the
   serendipity, the moment it clicked. "I woke up to find it had traded
   overnight and won" beats any architecture diagram, because anyone can feel it
   without understanding the tech. Find that moment and let it breathe.

3. **Gratitude** — thank specific, named people (and @ tag them — see mechanics).
   This is genuine *and* it recruits early engagement: tagged people get
   notified and often like/comment/repost, which the algorithm rewards.

4. **Substance** — the "how it works" / the proof. This earns respect from the
   people who matter. Keep it tight; bullets with `→` arrows read cleanly. This
   beat is where credibility lives, but it comes *after* the story has already
   hooked the reader emotionally.

5. **CTA question** — end on an open question that invites replies. LinkedIn
   feeds on comment density, and a real question ("If you could turn your own
   intuition into an agent, what would it be?") pulls far more than "thanks for
   reading."

Then **3 precise hashtags** (not 5 watered-down ones — see *Hashtags*).

---

## Voice and integrity (the part that matters most)

### Sincerity is the credibility (regardless of formatting)

The deepest principle is independent of how the post is styled: **what carries a
post is a real story and real substance, not decoration.** Whether the user
chooses plain text or a styled look (asked during intake), the writing still has
to earn its place — the formatting is the wrapper, not the gift.

### Decoration — apply the user's choice, well

Decoration means Unicode bold (`𝗯𝗼𝗹𝗱`) for emphasis, separator lines (`━━━━`)
between sections, and styled bullets (`◈`, `→`, `▸`). This is a **taste and
audience call the user makes** — both styled and plain are valid. Your job is to
execute their choice cleanly and to make sure they choose with the trade-offs in
view.

**If the user wants decoration**, do it with restraint and intent:
- Use Unicode bold for the few phrases that genuinely deserve the eye — the key
  number, the project name, the punchline — not whole sentences. Bold everything
  and nothing stands out.
- Use a separator line to mark a real section change (story → technical block),
  not between every paragraph.
- Pick one bullet style and use it consistently. `→` reads cleaner for sequences
  (pipelines, steps); `◈`/`▸` read more decorative.
- Mention the trade-offs once so the choice is informed: Unicode-math characters
  are read as gibberish by screen readers, aren't searchable, and don't always
  copy cleanly — so keep critical keywords (the ones you'd want found in search)
  in normal text even within a styled post. Heavy styling can also read as
  "marketing funnel" to some technical/senior audiences. None of this is
  disqualifying; it's just worth knowing.

**If the user wants plain text**, lean into it confidently. Plain prose with
generous whitespace isn't "under-designed" — it signals that the substance can
stand on its own. At most one plain-bold mini-header to separate a technical
block from the narrative. This is often the stronger choice for a sincere
personal story aimed at a technical or senior audience — but it's the user's
call, and a well-executed styled post is perfectly good too.

Either way: short paragraphs, real whitespace, and emphasis that means something.

### Frame the identity carefully

A story can have a risky framing and a safe framing that are both true. Pick the
one that serves the user long-term without gutting the story. "I was a gambler"
is a killer line spoken aloud at a demo — but on a permanent, public,
recruiter-searchable profile, "trading prediction markets" carries the same
substance (the numbers still hit) while positioning the user as a builder, not a
risk-taker. **Keep the tension and the proof; lose the framing that a cautious
employer would flinch at.** If you find yourself reaching for the edgier word,
ask whether the number alone already does the work.

### Numbers must be defensible

Never write a figure the user can't explain if a knowledgeable commenter asks.
A vague "1900% ROI" invites a question that has no good answer and can unravel
the whole post's credibility. Prefer a concrete, checkable number ("returned
nearly 4x," "13 trades, 7–6") or an honest range. If the user offers a number
that doesn't reconcile with figures they gave earlier, **stop and ask what it
means** before it goes in.

### Don't overclaim what isn't closed

A deal in conversation is not a deal done. "A startup wanted to allocate $100k
for me to trade" or "in talks with…" is honest; "sold my strategy for $100k" is
not, and it's embarrassing if it falls through and permanent if it's public.
Keep unsettled things in the unsettled tense, and generally **don't publicize a
pending deal at all** — the other party may not want it public, and you lose
nothing by waiting until it's real.

### Keep group-chat jokes out of the public post

A joke that lands perfectly in a private group ("once we deploy this to our
betting group chat 😂") reads, to strangers who don't know the context, like
something it isn't — here, like running a tipster/gambling operation. Public
LinkedIn is a different register than the user's friend group. When in doubt,
the test isn't "will my friend get it" but "how does someone who doesn't know us
read this line." Save the inside jokes for inside.

---

## Posting mechanics

These are small and easy to get wrong, and each one has a real cost.

- **@ tag people in the composer, never as markdown links.** LinkedIn doesn't
  render `[Name](url)` — it shows the raw brackets, which looks broken. And a
  pasted profile URL is just a dead link, not a tag (no notification to the
  person). The user must type `@`, then the name, then **select the person from
  the dropdown** so it becomes a real blue mention. If you hand them a draft
  with names in it, give them the **plain-text version** and remind them to
  re-tag each name in the composer.

- **Put external links (GitHub, demo, site) in the first comment, not the body.**
  LinkedIn's algorithm suppresses reach on posts with outbound links in the body.
  The standard move is a clean body + the link as the author's own first comment.

- **Timing: weekday mornings, ~8–10am in the audience's timezone.** That's the
  commute/coffee/first-feed-check window. Noon is a dead zone (lunch, off-screen),
  and weekends are weak for professional content. Watch for holidays — a holiday
  Monday is better than a Sunday but worse than a normal weekday. If the post has
  a time-sensitive hook (an event, a launch), let that anchor the date and still
  aim for the morning slot.

- **Pin the best post to Featured.** The Featured section sits at the top of the
  profile regardless of post age, so a new visitor's first impression can be the
  post the user *chooses*, not just the most recent one. This resolves the
  tension between "post my most important thing first to catch the moment" and
  "I want it to be the front door" — post it when it's timely, then pin it.

- **Short paragraphs (1–3 sentences) with whitespace.** Walls of text get
  skipped. Each beat of the story can be its own short block.

### Hashtags

Three precise tags beat five generic ones. Drop the ultra-broad ones (`#AI` is
so saturated it does nothing) in favor of the specific community you want to
reach (`#AIAgents`, `#LLM`, `#AlgorithmicTrading`, `#QuantitativeFinance`).
Pick the tags for the *audience the post should find* — if it's a technical
story, technical tags; if you're courting a different field, theirs.

---

## Replying to comments (the engagement phase)

Replies aren't an afterthought — early reply density (especially the first hour)
is one of the highest-leverage things the user can do for reach. Treat it as
part of the launch.

**Core moves:**

- **Reply to every comment, fast.** Even a short, warm reply counts.
- **Personalize — never send identical "Thank you!"s.** Ten copies of the same
  reply read like a mailmerge. Spend ten seconds per comment: a glance at the
  commenter's headline usually gives you something to **congratulate them back
  on** ("congrats on the Google offer!"). That tiny bit of "I actually looked at
  who you are" does more than any generic thanks.
- **Add a hook for valuable connections; keep it short for casual ones.** For
  someone with a real shared interest or a relationship worth building, end with
  a question or a soft invite ("would love to swap notes — coffee sometime?").
  For pure congratulations, a warm one-liner is correct; don't force a hook onto
  everyone.
- **Move substance to DMs.** Investment, collaboration, anything with real stakes
  → acknowledge briefly in public, then "just sent you a DM." Don't negotiate or
  reveal details in a public thread.
- **Never delete or argue with a skeptic.** A fair-but-critical comment ("isn't
  this just gambling / won't this lose money long-term?") is best answered
  calmly, without defensiveness, conceding what's fair ("honest answer: it's
  early, small sample so far"). Onlookers judge the handling more than the
  challenge — composure reads as maturity.
- **Don't repeat the GitHub link in every reply.** Once, in the pinned first
  comment, is enough; repeating it looks spammy.

**A reply-style note:** very uniform, polished replies can themselves start to
read as "is this AI?" It's fine — good, even — to let some replies be short,
loose, or a little informal. The point is that the *content* is genuine and
specific to that person.

---

## Workflow with the user

- **Bilingual is fine and often ideal.** Many users think and strategize in one
  language and want the final post in another (e.g., strategize in Chinese,
  publish in English). Draft the post in the target language; discuss strategy in
  whatever language the user is using.
- **Give paste-ready drafts**, then iterate line by line. Respect the user's
  edits — when they rewrite a line, usually their version is more *them* and
  therefore better; don't revert it for a "smoother" version that isn't their
  voice.
- **One question at a time when you must ask**, and try to answer the obvious
  parts before asking. For a story post, the things you usually need: who the
  audience is, what the single most surprising/human moment was, which names to
  thank, and whether any number or claim needs a sanity-check.

### What to fix vs. leave alone

When polishing a user's draft, **fix**: real grammar errors, spelling (a typo in
a public post costs more than it should), undefensible numbers, name mix-ups
(replying "Thanks Joy!" to a comment by Junyi is a real, avoidable embarrassment
— always check the name against the screenshot), markdown-link tags, and framing
that creates public risk.

**Leave alone**: the user's word choices, rhythm, and small stylistic quirks
that are simply *their voice* rather than errors. The goal is their best post,
not your favorite phrasing of it. When something is a matter of taste, say so and
let them choose.

---

## A worked example

For a fully annotated example — a real post built with this method, plus a
side-by-side of the same post drowned in decoration so you can see why plain
text wins — read `references/worked-example.md`.
