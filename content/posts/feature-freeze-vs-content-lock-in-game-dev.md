---
title: "Feature Freeze vs Content Lock: When to Lock Your Game"
date: 2026-12-19T14:29:05.367935+00:00
draft: false
description: "Understand the key differences between feature freeze and content lock in game development, and when to use each approach for successful launches."
image: "/img/heroes/7414008.jpg"
categories: ["milestones"]
tags: ["production planning", "milestones", "scope management"]
author: "Stephen Brenish"
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "feature-freeze-vs-content-lock-in-game-dev"
affiliate_disclosure: true
faqs:
  - q: "Is feature freeze the same as code freeze?"
    a: "No. Feature freeze stops new functionality but still allows code changes for bugs and polish. Code freeze is stricter and typically comes later, near release candidate, allowing only ship-blocking fixes."
  - q: "Which comes first, feature freeze or content lock?"
    a: "Feature freeze. Content gets authored against stable systems, so locking content before systems settle forces rework."
  - q: "How long before launch should content lock happen?"
    a: "It depends on cert time, localization scope, and platform count. Work backward from submission and leave room for at least one failed cert round."
  - q: "Can you add content after content lock?"
    a: "Only through an exception process, and only for ship-blocking problems. Day-one patches are a separate path, but they still need their own testing and cert."
  - q: "Do small indie teams need both gates?"
    a: "Often one combined gate is enough if the game is content-light. If you have authored levels, narrative, or localization, separate gates still pay off."
---

Feature freeze means no new functionality goes into the build. Content lock means no new or changed assets, levels, text, or data go in. They're different gates, they usually happen at different times, and teams that treat them as one event get burned by the gap between them.

The simple version: feature freeze comes first, content lock follows, and after both you're only fixing bugs. Where teams go wrong is assuming "frozen" means "stable." It doesn't. A frozen feature set with a flood of content changes can destabilize a build just as badly as a late feature.

<div class="kt" style="margin:26px 0;padding:18px 22px;border:1px solid var(--border,#e7e5e4);border-left:4px solid var(--accent,#4338ca);border-radius:12px;background:var(--surface2,#f8fafc)"><div style="font-size:.72rem;font-weight:700;letter-spacing:.09em;text-transform:uppercase;color:var(--accent,#4338ca);margin-bottom:8px">Key takeaways</div><ul style="margin:0;padding-left:1.15em"><li style="margin:5px 0">Feature freeze stops new code-driven functionality; content lock stops new or changed assets, text, and data.</li><li style="margin:5px 0">Freeze features before content lock, since content can't be finalized against systems that still move.</li><li style="margin:5px 0">Localization needs a text lock earlier than the general content lock, or you'll pay for rework.</li><li style="margin:5px 0">After both gates, the bar for any change should be: does it fix a ship-blocking bug?</li><li style="margin:5px 0">Publish a written exception process before the freeze, not during the crunch after it.</li></ul></div>

## What each gate actually covers

A feature is anything that changes what the game can do: a new mechanic, a new UI flow, a new system, a new platform integration. Feature freeze says that list is closed. Existing features can still be polished and fixed. Nothing new gets built.

Content is what the game does it with: levels, quests, art, audio, VO, dialogue, item tables, balance numbers, store text. Content lock says that material is final. Not "mostly done." Final.

The gray area is data. Is a balance spreadsheet a feature or content? Is a new enemy that reuses existing AI content or a feature? Decide this in writing before the freeze. Most arguments in the last third of a project are really arguments about definitions nobody agreed on.

## Why the order matters

Content is built against systems. If the combat system is still changing, every encounter designed against it is a guess. Freeze features first so content authors have a stable target, then let content finish, then lock it.

The gap between the two is where most of your production value gets made. It's also where scope creep hides, because "it's just content" feels harmless. A new boss is content until it needs a new attack type, at which point it's a feature request wearing a costume.

Some teams run a single combined gate, usually small teams on short projects. That can work if the game is mostly systemic and content-light. If you ship hours of authored content, a single gate forces you to either freeze features too late or lock content too early.

## The typical sequence

Names and exact timing vary by studio, but the shape is common.

| Gate | What stops | Typical position | What continues |
| --- | --- | --- | --- |
| Feature freeze | New systems and mechanics | End of production, entering alpha | Content, polish, bug fixes |
| Text lock | Changes to player-facing strings | Before localization handoff | Art, audio, balance |
| Content lock | New or changed assets, levels, data | Around beta | Bug fixes, cert fixes |
| Code freeze / release candidate | Non-blocking code changes | Before cert or submission | Ship-blockers only |

Alpha and beta definitions differ by studio, so treat the middle column as a pattern, not a standard. What matters is that your team shares one definition, written down.

## Text lock is the one people forget

Every language you localize multiplies the cost of a late string change. A changed line means retranslation, re-review, possibly re-recorded VO, and a UI check for text overflow in languages that run long. German and Russian commonly expand beyond English length, so a button that fit in English may not.

So text lock should land before the general content lock, with enough runway for localization and linguistic QA. If you can't afford that, cut localized languages rather than shipping with half-checked ones.

## Running the gates

Here's a workable order of operations.

{{< ib "steps" >}}
1. Define the terms in a one-page doc: what counts as a feature, what counts as content, what counts as data.
2. Set dates backward from your submission or launch date, leaving room for cert. The [Schedule & Milestone Planner](/game-development-schedule-planner/) will turn a launch date into phase dates with a protected buffer.
3. Announce each gate a few weeks ahead. People rush their last additions, which is useful, but only if they know the date.
4. Triage the backlog at the gate: everything unfinished is cut, deferred, or explicitly approved as an exception.
5. Move to a change-approval process: every post-gate change needs a ticket, an owner, and a reason.
{{< /ib >}}

What goes wrong at each step: vague definitions (step 1), dates that ignore cert turnaround (step 2), no cut list so everything stays "in progress" (step 4), and an approval process that's one person who can't say no (step 5).

## Exceptions without chaos

You will need exceptions. A freeze with zero exceptions is a fantasy, and teams that pretend otherwise just hide changes from the schedule.

A usable rule: after the gate, a change is allowed only if it fixes a crash, data loss, a progression blocker, or a platform requirement failure. "It'd be much cooler" isn't on the list. Require sign-off from at least two disciplines, typically production and QA or engineering, so the risk gets weighed by someone who'll test it.

**Example:** Say a build has 40 open bugs and a team of 12 wants to add a late tutorial popup. Assume each change costs roughly half a day of dev time, a day of QA regression, and a new build. That's about 1.5 person-days plus a build cycle spent on a nice-to-have while 40 real bugs wait. The arithmetic is simple, but it makes the tradeoff concrete in the approval meeting.

If you're tracking risk around these gates, the [Risk Register Builder](/game-production-risk-register/) is a reasonable place to score "late content churn" against everything else.

## When not to freeze hard

Live-service games and early access titles live on continuous content. A hard content lock makes little sense there. Use per-release locks instead: each content drop gets its own feature freeze and content lock inside a repeating cycle. The discipline is the same, scoped to a patch rather than a project.

{{< ib "decide" />}}

## Sources

- [Game Developers Conference (GDC Vault)](https://gdcvault.com): searchable talks and postmortems on production milestones and crunch.
- [Game Developer (formerly Gamasutra)](https://www.gamedeveloper.com): published project postmortems covering scope and late-stage changes.
- [Scrum Guide (scrumguides.org)](https://scrumguides.org): the official definition of Scrum, including the Definition of Done.

