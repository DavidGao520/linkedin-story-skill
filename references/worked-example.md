# Worked Example

This shows the method applied end to end: a real post, annotated beat by beat,
followed by the same post wrecked with decoration so the contrast is visible.

The example is a project-launch / demo-day story for a builder who shipped an
autonomous trading agent. The same structure transfers to any "I built/shipped/
achieved something" post — a new job, a hackathon win, a side project, a personal
milestone. Swap the content; keep the arc.

---

## The post (what to aim for)

> In February, I hit $14,000 in profit and a #958 world ranking trading tennis
> markets on Kalshi — all by hand.
>
> It worked. But every single trade was manual, and it didn't scale. So with AI
> agents finally good enough to reason in real time, I asked myself one question:
> could I turn my entire strategy into an autonomous agent?
>
> That became BreakPoint — a trading agent for Kalshi tennis markets.
>
> After a month of developing, one morning I woke up to a Kalshi notification.
> I'd left it running overnight without meaning to. While I slept, BreakPoint had
> placed four trades. All four won. One was a market the world had priced at just
> 25% — BreakPoint saw the edge, took it anyway, and it returned nearly 4x.
>
> That was the moment it stopped being a script I run and became an agent that
> earns on its own.
>
> None of this happens without [cseed]. Six weeks of building next to people who
> actually ship, capped by a Demo Day I won't forget. Thank you to everyone who
> came up after, asked the hard questions, and pushed me to think bigger —
> especially [Hawa] and [Akshat].
>
> BreakPoint's pipeline:
> → A logistic regression over 78,762 matches sets a probability anchor
> → Gemini runs grounded research to surface the alpha factors that actually move
> a match — computing real EV instead of trusting the market price
> → A 7-stage rejection gate filters everything down to genuine edge
> → Kelly-sized orders execute live, with a decision log behind every call
>
> Multi-LLM consensus, reinforcement learning on settled trades, push
> notifications — still plenty left to build this summer.
>
> If you could turn your own intuition into an agent, what would it be?
>
> #AIAgents #MachineLearning #QuantitativeFinance

---

## Why it works, beat by beat

- **Hook** (line 1): a number + "all by hand" creates instant tension and lands
  above the fold. Note the framing — "trading markets," not "gambling." Same
  proof, builder-safe positioning.

- **Story** (the overnight-trades paragraph): this is the heart, and it's
  deliberately *not* the most technical fact. "I left it running and woke up to
  find it had won four trades" is something anyone can feel. The kept detail
  "without meaning to" is what makes it human — serendipity, not a staged demo.
  The closing line ("stopped being a script I run / became an agent that earns on
  its own") is the thesis of the whole post, placed where it lands hardest.

- **Gratitude**: names specific people and the program. In the real composer each
  bracketed name is an `@` mention selected from the dropdown — not a pasted link.

- **Substance** (the pipeline block): tight, arrow-bulleted, technical enough to
  earn respect from people who know the space — but it comes *after* the story
  has already hooked the reader. One plain-bold mini-header ("BreakPoint's
  pipeline:") is the only formatting flourish, and that's the ceiling.

- **CTA**: an open, on-theme question that's easy and inviting to answer.

- **Hashtags**: three precise ones aimed at the actual target communities, not
  `#AI`.

- **Mechanics** (not visible in the text): the GitHub link goes in the author's
  first comment, not the body. Posted on a weekday morning. Pinned to Featured
  afterward so it stays the profile's front door.

---

## On decoration: tasteful vs. overdone

Decoration is a choice the user makes during intake — both styled and plain are
valid. What's *not* valid is decoration with no restraint. The failure mode
isn't "used formatting," it's "used all of it, everywhere." Here's the same post
drowned in it:

> In February, I hit **$𝟭𝟰,𝟬𝟬𝟬 in profit** and a **#𝟵𝟱𝟴 world ranking** 🚀🚀🔥
>
> ━━━━━━━━━━━━━━━━━━━━━━
>
> 𝘛𝘩𝘢𝘵 𝘸𝘢𝘴 𝘵𝘩𝘦 𝘮𝘰𝘮𝘦𝘯𝘵 𝘪𝘵 𝘴𝘵𝘰𝘱𝘱𝘦𝘥 𝘣𝘦𝘪𝘯𝘨 𝘢 𝘴𝘤𝘳𝘪𝘱𝘵...
>
> ◈ A logistic regression over 78,762 matches
> ◈ Gemini grounded research
> ◈ A 7-stage rejection gate
>
> ━━━━━━━━━━━━━━━━━━━━━━
>
> 𝗜𝗳 𝘆𝗼𝘂 𝗰𝗼𝘂𝗹𝗱 𝘁𝘂𝗿𝗻 𝘆𝗼𝘂𝗿 𝗶𝗻𝘁𝘂𝗶𝘁𝗶𝗼𝗻 𝗶𝗻𝘁𝗼 𝗮𝗻 𝗮𝗴𝗲𝗻𝘁...
>
> #AI #AIAgents #MachineLearning #LLM #Trading

Why this version is worse — and how a *tasteful* styled version differs:

- **Whole sentences in Unicode** are hard to read on mobile, unsearchable, and
  read as gibberish by screen readers. Tasteful version: bold only the key
  number and the project name, leave sentences in normal text.
- **A separator rail between every block** signals "marketing funnel." Tasteful
  version: at most one divider, marking the real shift from story to technical
  pipeline.
- **Five hashtags including the saturated `#AI`** dilute. Tasteful version: three
  precise tags.
- **Stacked rocket/fire emoji** read as hype. Tasteful version: an emoji only
  where it adds warmth, not as punctuation.

So the contrast isn't "decoration bad, plain good" — it's **restraint vs.
excess.** A styled post with one bold number, one divider, and clean `→` bullets
can look sharp. The plain-text original above is also excellent. Both beat the
over-decorated version. Match the user's stated preference, and in either
direction, keep emphasis meaningful and keep critical keywords in real text.
