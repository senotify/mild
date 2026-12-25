---
title: "How to Write a Design Doc People Actually Read"
subtitle: "A practical structure for design docs that get real feedback before you write code, instead of a silent thumbs-up and a surprise in code review."
tags: [career, engineering, system-design, communication]
---

Every team has a design doc graveyard. Twelve pages, a beautiful architecture diagram, three comments (two of them "LGTM"), and then the code review reveals that nobody read past the title. I've written some of those graveyard residents myself, so this is a self-own as much as advice.

A design doc has one job: get the right objections out of people's heads before you've spent two weeks building the wrong thing. If it doesn't do that, it's a diary entry with headings.

## Start with the problem, and keep it short

The most common failure I see is a doc that opens with the solution. "We will introduce a Redis-backed queue with a dead letter topic." Cool, for what? The reader has to reverse-engineer the problem from your answer, and half of them will quietly disagree with the problem itself without telling you.

So the first section is two or three paragraphs, max. What's broken, who feels it, and how you know. If you have real numbers from your own system, use them. If you don't, say "I haven't measured this yet" instead of inventing a vibe-based statistic. Reviewers can smell a made-up percentage from across the room.

A test I like: could someone who's never seen the codebase read only this section and say "yeah, that sounds annoying"? If yes, move on.

## Say what you're not doing

Non-goals are the most underrated section in the whole doc. Lowkey, they do more work than the design itself.

Without them, every reviewer brings their own scope. One person asks about multi-region failover. Another wants to know why you aren't migrating the legacy billing module while you're in there. A third asks about GDPR. All fair questions, and none of them are the thing you're trying to ship this quarter.

```markdown
## Non-goals

- Multi-region. We run in one region today and this doesn't change that.
- Replacing the existing scheduler. We only add a new consumer.
- Exactly-once delivery. At-least-once with idempotent handlers is fine here.
```

Three lines like that save you an hour of comment-thread archaeology. Also it's a polite way to say "good question, no" without sounding defensive.

## Give the reader a decision to make

Here's where most docs go soft. The author presents one design as if it fell from the sky, and the reviewers' only options are agree or be annoying.

Better: list the real alternatives, including the boring one. Especially the boring one. "Do nothing" and "use the thing we already have" are legitimate options, and if your design can't beat them on paper, you should find that out now.

For each option, write what it costs and what it risks, not just what it gives you. I'd keep it to a small table or a few short paragraphs:

```markdown
| Option | Good | Bad |
| --- | --- | --- |
| Poll the table on a cron | No new infra, easy to debug | Latency up to the poll interval, wasted queries |
| Postgres LISTEN/NOTIFY | Near-instant, no new infra | Lost notifications if the listener is down |
| Add a message broker | Proper fan-out and replay | One more thing to run and get paged for |
```

Then say which one you pick and why. Be honest about the tradeoff you're accepting. "I'm picking the cron because we have two consumers and a broker is overkill, and I'm fine revisiting if we hit ten" is a great sentence. It tells reviewers exactly what would change your mind, which is the most useful thing you can hand them.

## Put the scary parts first

Every design has a part you're nervous about. The migration with no clean rollback. The race condition you think is handled but haven't proven. The dependency owned by a team that hasn't replied to your Slack message since October.

Don't bury these on page nine under "Open Questions." Put a section near the top called "Risks and things I'm unsure about" and be specific. This feels vulnerable, and ngl it is, but it changes how people review. Instead of skimming for typos, they go straight to the hard parts, which is where you wanted their brain in the first place.

I've found that a doc with a clear "I'm not sure about this bit" gets about ten times more useful feedback than a doc that sounds confident everywhere. (I can't back that number up, it's just my experience, so treat it accordingly.)

## Draw one diagram, and mean it

One diagram. Maybe two if there's a genuinely separate flow. The goal is that someone can see where the new thing sits relative to the old things, and which arrows are new.

A sequence diagram is usually better than a boxes-and-arrows picture when the problem is about ordering, like retries, callbacks, or "what happens if step three fails." Boxes-and-arrows is better when the question is "what talks to what."

Whatever you pick, mark what's new versus existing. A diagram where everything looks equally important tells the reader nothing. And please keep the source in text (Mermaid, PlantUML, whatever) so the next person can update it without recreating it in a drawing tool from 2016.

## Make it easy to comment on

Length matters less than you'd think, but shape matters a lot. People read docs in the gaps between other work. A fifteen-minute doc gets read. A forty-minute doc gets "I'll look at it tomorrow" and then tomorrow is a sprint planning day.

Some things that help:

- A summary at the very top, three sentences. What, why, and what you need from the reader.
- A clear ask. "Please review the failure handling section by Thursday" beats "feedback welcome."
- Named reviewers, with a reason. "Dana, you own the payments consumer, so I'd like your eyes on the idempotency part" is hard to ignore.
- Section headings that read like claims, not labels. "Retries are capped at five attempts" tells me more than "Retry Strategy."

And a note on the ask itself: if you need a decision, say who decides. A doc with no decider turns into a very polite argument that lasts three weeks.

## Walk through it out loud

Sometimes the best review is not written. For anything with real blast radius, I'd book twenty minutes, share the doc, and just talk through it with two or three people. You'll find the holes in your own explanation within five minutes, because you'll hear yourself skip a step. It's rubber-duck debugging, except the duck can say "wait, that's not how our queue works."

Then write the objections back into the doc. This part gets skipped constantly, and it's the part future-you will be grateful for. Six months from now, when someone asks why you didn't use the broker, the answer is sitting right there in a section called "Alternatives considered," instead of living in one person's memory and a Slack thread that got auto-archived.

## What to do with the doc afterward

Docs rot. The implementation drifts, the plan changes, and soon the doc describes a system that never existed. I don't have a clean answer to this one. What I do is add a short "Status" line at the top (proposed, accepted, superseded) and, if the final design differs a lot, a few lines saying what changed and why. Not a rewrite. Just enough that nobody builds on a stale assumption.

Some teams link the doc from the repo README or keep them next to the code. That works better than a wiki nobody opens, though your mileage may vary depending on how your team actually behaves.

## The short version

Next time you start a design doc, write these five things before anything else: the problem in two paragraphs, the non-goals, the alternatives with their costs, the part you're least sure about, and who needs to decide by when. If you can fill those in, the rest of the doc is mostly details. If you can't, you probably weren't ready to write the doc, and that's useful to know too.
