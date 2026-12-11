---
title: "How to Write a Blameless Postmortem That Changes Something"
subtitle: "A practical template for incident postmortems that find real causes, produce real action items, and don't turn into a trial."
tags: [career, engineering, incident-response, reliability]
---

Every team has a postmortem folder that nobody opens. It's full of documents with titles like "Incident 2023-04 Review" and a single action item that says "be more careful." That's not a postmortem, that's a diary entry with a ticket number.

I want to write about how to make one that actually changes something. Not a heavyweight process, just the stuff I've seen separate a useful postmortem from a ritual.

## First, what is it for?

A postmortem has one job: make the next incident less likely, or less painful. That's it. It's not for assigning fault, not for impressing management, and not for proving that the on-call engineer was awake at 3am (they were, and they'd like to forget it).

If you keep that job in mind, most of the format questions answer themselves. Anything that doesn't help prevent or soften the next incident is decoration.

## "Blameless" doesn't mean "nobody did anything"

People get weird about this word. Blameless doesn't mean pretending a human never ran the wrong command. Someone did run it. The question is why the system let a reasonable person do something that took production down.

Compare two sentences:

- "Dave deployed without checking the migration."
- "The deploy pipeline had no step that flagged a migration locking a large table, and the migration looked identical to every safe one we'd run before."

The first one ends the investigation. You found a person, you can stop. The second one gives you something to fix. And honestly, if one person can break prod with one normal-looking action, you don't have a Dave problem, you have a guardrail problem.

A trick I like: if your root cause is a human making a mistake, keep asking "why was that mistake easy to make?" until the answer is about a system, a tool or a missing check.

## The timeline comes first

Before any analysis, write the timeline. Plain, boring, timestamped. What happened, when, and who noticed.

```text
14:02  Deploy of billing-worker v2.14 starts
14:09  Queue depth alert fires (threshold: 5,000)
14:11  On-call acknowledges, assumes it's the usual batch spike
14:31  Queue depth still climbing, on-call starts reading logs
14:48  Worker pods found restarting every ~40 seconds
14:55  Rollback started
15:03  Queue draining, alert resolves
```

That's a made-up example, but the shape matters. Notice what the timeline already shows: the gap between 14:09 and 14:48 is where the real time was lost. Nobody wrote "we were slow to react" in a blame-y way, the timestamps just say it. And then you can ask a useful question: what would have made the on-call look at pod restarts in the first five minutes instead of the last twenty?

Pull timestamps from logs, chat history and the deploy tool, not from memory. Memory lies, especially after a bad night. Everyone remembers the incident being both much shorter and much longer than it was.

## Separate the trigger from the cause

This one is lowkey the most useful distinction I know. The trigger is what set it off. The cause is why that trigger was able to hurt you.

A config change is a trigger. The fact that config changes ship straight to production with no validation, no canary and no easy rollback is the cause (or at least a contributing factor). If you only fix the trigger, you'll get a different trigger next month. Same hole, different thing falling in.

Real incidents rarely have one root cause anyway. There's usually a pile: a missing alert, a slow rollback, a doc that was out of date, a threshold that was set once and forgotten. I'd rather see "contributing factors" with four honest entries than a single "root cause" that was picked because it fit on one line.

## Ask what went right

Seriously, include a short section for this. Maybe the rollback script worked on the first try. Maybe someone had dashboard access because of a permissions cleanup done months ago. Maybe the alert fired fast.

This isn't about being nice (although it is nice). It tells you what to protect. If a runbook saved you twenty minutes, you want to know that before somebody deletes it during a docs tidy-up.

## Action items: the part everyone botches

Here's the failure mode I see most. The postmortem lists seven action items, none has an owner, none has a date, and three of them say "improve" something. Six weeks later nothing happened and the same incident returns wearing a fake mustache.

A decent action item has:

- A specific change ("add an alert on pod restart count above 3 in 10 minutes", not "improve monitoring")
- One named owner (a team is not an owner, a person is)
- A rough due date
- A ticket in the same tracker where the rest of the work lives

And please limit them. Three action items that ship beat twelve that rot. I'd usually rank them by "how much would this have shortened or prevented the incident" and cut the bottom half. Cutting is fine. A postmortem isn't a wishlist, and a backlog of ignored items teaches the team that postmortems are theater.

Also, mix the types. Some items should make the failure less likely (validation, tests), some should make it faster to detect (alerts), and some should make it cheaper to recover (rollback, runbooks). If all your items are "prevent," you're betting you can predict every failure. Good luck with that.

## Running the meeting

Keep the review short, thirty to sixty minutes, and send the draft beforehand so people aren't reading it live. The facilitator shouldn't be the person who was on call. That person already has enough feelings.

A few rules that help:

1. Start from the timeline, not from conclusions.
2. If someone says "the reason is human error," ask the "why was that easy" question out loud.
3. Park debates about big redesigns. Write them down as a separate proposal instead of letting a postmortem become a three-hour architecture fight.

And if you're the senior person in the room, speak last. Nothing kills honesty faster than the staff engineer opening with their theory.

## Then publish it

Put it somewhere searchable. Not a private chat, not a slide deck, a document with a stable link. Future you will search for the error message at 2am, find the old postmortem, and have a fighting chance.

I've also found that sharing postmortems widely, including the boring ones, makes people more willing to flag problems early. Hiding them does the opposite. People figure out fast whether admitting a mistake gets you a fix or a reputation.

## The short version

If you only take one thing: end every postmortem by asking "if this exact thing happened again next week, what would be different?" If the honest answer is "nothing," the document isn't done. Go back and find the one change that makes the answer different, give it an owner, and put it in the sprint.

I still don't have a clean answer for how to handle incidents where the real cause is "we're understaffed." You can write it down, but the action item isn't something an engineer can ship on Thursday. If you've found a decent way to handle that, I'd like to hear it.
