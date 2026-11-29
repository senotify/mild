---
title: "How to Write a Design Doc Engineers Will Actually Read"
subtitle: "A short, opinionated structure for design docs: lead with the decision, write down the alternatives you killed, and stop at the point where review gets useful."
tags: [career, engineering, communication, system-design]
---

I have written design docs that nobody read, and I have been asked to review ones that I couldn't finish. Both are a bit of a tragedy, because writing a design doc is real work and the whole point is to save everyone time later. So here's how I try to write a design doc people will actually read, and what I've learned from the ones that flopped.

Quick disclaimer: this is just my opinion from working on billing and integration systems. Your team may have a template that is sacred. Fine. Most of this still applies inside it.

## The doc nobody finishes

You know the one. It opens with "Background", which is four paragraphs of history the reviewer already knows. Then "Goals", "Non-goals", "Glossary", a diagram of the current system drawn at the resolution of a postage stamp, and then, on page six, a sentence that says "we propose to add a queue."

The reviewer's eyes glaze over somewhere around the glossary. They skim, leave a "LGTM, looks good" comment so the ticket stops pinging them, and the real objections show up two weeks into the implementation. That's the most expensive possible time for an objection. Lowkey the worst outcome of a design doc is a polite approval.

So the first rule: the doc is not a record of how smart you are. It's a tool to get a decision made.

## Put the decision in the first paragraph

Before any background, write what you're asking for. Something like:

> I want to move invoice generation off the nightly cron and onto a Kafka consumer, so invoices are produced within minutes of a billing event instead of the next morning. I need a decision on whether we accept at-least-once delivery and handle duplicates in the consumer, or pay for exactly-once. My recommendation is the first.

Three sentences. A reviewer now knows what the change is, what's contentious, and where you stand. They can decide whether they're the right person to review it before they've spent any attention budget.

If you can't write that paragraph, you're not ready to write the doc. That's useful information too. I've abandoned a few drafts at exactly this point, because trying to state the decision showed me I didn't have one yet, just a vague feeling and a diagram.

## The alternatives section is the whole doc

If I could only keep one section, it would be "Alternatives considered". Not because it's fun to write. Because it's where the reviewer checks whether you thought about the problem or just picked the first thing that came to mind.

And it protects you. Every design review has the person who says "have you thought about just using X?" If X is already in your alternatives section with a reason it lost, that conversation takes ten seconds. If it isn't, it takes forty minutes and you end up redoing a comparison you did on Tuesday.

Be honest here. Write down why the alternative is actually good, and then why you still didn't pick it. "We considered Postgres LISTEN/NOTIFY. It's simple and we already run Postgres, but it doesn't persist messages if no one is listening, and we can't afford a dropped billing event." That's a real trade-off. "We considered RabbitMQ but Kafka is better" is not.

I'd also say: include the boring option. Doing nothing, or doing the smallest possible change, is always an alternative. Sometimes it wins. (Not often enough, in my experience, because "we added a cron job and a column" doesn't make for an exciting quarterly review.)

## Show the failure modes before someone asks

Most design docs describe the happy path in detail and wave at failure with a single bullet that says "error handling TBD". But the happy path is the part that already works in your head. The interesting part is what happens at 3am when the downstream API returns 502s for an hour.

I like a short section that just walks through failures in plain prose. What if the consumer crashes mid-batch? What if the same event arrives twice? What if the schema changes and old messages are still in the topic? You don't need perfect answers. "We don't know yet, here's how we'd find out" is a perfectly good answer, and a better one than silence.

Here's a small thing that helps: for each failure, state what the user or the on-call person would see. Not "the consumer retries," but "invoices are delayed up to N minutes and an alert fires when the lag crosses a threshold." That forces you to confirm the alert exists, and it turns out sometimes it doesn't.

```text
Failure: consumer crashes after producing invoice, before committing offset
Effect:  event is redelivered, invoice generation runs twice
Defense: unique constraint on (account_id, billing_period)
Visible: duplicate-key log line at WARN, no customer impact
```

I'm fond of this four-line format. It's boring and it catches things.

## Diagrams: one, and make it readable

One diagram. Maybe two if you have a before and after. Boxes, arrows, labels on the arrows that say what travels along them (a "message" arrow tells me nothing, "InvoiceRequested event, JSON" tells me plenty).

Most diagrams I see in docs are either too abstract to disagree with or so detailed that nobody can find the point. If a reviewer can't explain the diagram back to you in one breath, redraw it. Also, ASCII or a plain drawing tool is fine. Nobody has ever approved a design because the gradients were nice.

## Length and the "can I review this in 15 minutes" test

My rough target is something a reviewer can read in 10 to 15 minutes. That's about two to four pages for most changes. If you're way past that, either the change is too big for one doc (split it) or you've included material that belongs in an appendix, like benchmark tables, full API schemas or the migration script.

Appendices are underrated. Put the detail someone might want at the bottom, and keep the main body for the argument. People who care will scroll down. People who don't won't be punished.

And a small confession: I used to think a longer doc signalled more rigor. It signals that I didn't edit. Cutting a page is almost always the better use of an afternoon than adding one.

## Ask for specific feedback

"Please review" is a weak request. People don't know where to look, so they look at whatever's easiest, which is usually naming and formatting.

Instead, say which parts you're unsure about. "I'm least confident about the migration plan in section 5 and the retention assumption in section 3. Everything else I'd consider fairly settled." Now you've pointed people at the soft spots, and you've also signalled that you're open to being wrong, which makes people more willing to push back.

Set a deadline too. "Comments by Thursday, then I'll proceed with the current plan" is not rude. It's how you avoid a doc that sits half-reviewed for a month and then quietly dies.

## After the review

Update the doc when the decision changes. I know, I know. But a design doc that says one thing while the system does another is worse than no doc, because it's confidently wrong. A line at the top like "Status: implemented with changes, see section 4" costs nothing and saves the next engineer an hour of confusion.

Also, link the doc from the code or the repo README. In six months, "why on earth is it built this way" will be asked by someone who can't find the doc, and that someone might be you.

I still haven't found a clean answer for how much process a small change deserves. A one-day fix doesn't need a doc, and a quarter-long migration obviously does, but the middle is fuzzy and I mostly go by feel (and by whether I can't explain the plan out loud in two minutes).

Try this on your next doc: write the first paragraph, the decision and your recommendation, before anything else. If it takes more than a few sentences, that's the thing to fix first.
