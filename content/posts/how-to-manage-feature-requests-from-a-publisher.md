---
title: "Managing Publisher Feature Requests: Prioritize Without Burnout"
date: 2026-12-26T15:02:44.333007+00:00
draft: false
description: "Learn how to handle publisher feature requests effectively by prioritizing demands, communicating timelines, and protecting your team's capacity."
image: "/img/heroes/g-how-to-manage-feature-requests-from-a-publisher.jpg"
image_alt: ""
categories: ["publishing"]
tags: ["scope management", "burnout prevention", "publishing deals", "team management"]
author: "Stephen Brenish"
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "how-to-manage-feature-requests-from-a-publisher"
affiliate_disclosure: true
faqs:
  - q: "Should I ever say yes immediately to a publisher request?"
    a: "Only if it's trivial and you've confirmed it's trivial. Otherwise commit to a costed answer by a specific date, so a quick yes doesn't become a hidden cost."
  - q: "Who should approve a scope change?"
    a: "Whoever your contract names, in writing. If it's silent, agree on one named approver on each side and record decisions in the shared log."
  - q: "How do I handle a request from the publisher's executive that bypasses their producer?"
    a: "Acknowledge it politely, then route it through the official channel and copy the publisher's producer. Ask them to confirm priority so you aren't caught between two internal opinions."
  - q: "What if the publisher won't move the date or add budget?"
    a: "Then the only lever left is scope. Offer a swap or a reduced version, and be clear about which existing work gets cut and what risk that creates."
  - q: "How much buffer should I keep for requests?"
    a: "It depends on the publisher's history and your contract. Many teams hold a protected buffer in each milestone, and the Schedule & Milestone Planner can help you build one in explicitly."
---

A publisher feature request is never just a feature request. It's a scope change, a schedule question, and a relationship test, all arriving in one email. The way to handle it is to stop evaluating the feature and start evaluating the trade: what does this cost, what does it displace, and who signs off on that?

Most teams get this wrong in one of two directions. They say yes to everything to keep the publisher happy, then miss milestones and lose trust anyway. Or they say no reflexively, which burns goodwill on requests that were actually good ideas. Neither is a process. You need a repeatable way to receive, price, and answer requests, and it needs to exist before the first awkward email lands.

<div class="kt" style="margin:26px 0;padding:18px 22px;border:1px solid var(--border,#e7e5e4);border-left:4px solid var(--accent,#4338ca);border-radius:12px;background:var(--surface2,#f8fafc)"><div style="font-size:.72rem;font-weight:700;letter-spacing:.09em;text-transform:uppercase;color:var(--accent,#4338ca);margin-bottom:8px">Key takeaways</div><ul style="margin:0;padding-left:1.15em"><li style="margin:5px 0">Treat every request as a scope trade: cost, displaced work, and who approves it.</li><li style="margin:5px 0">Never answer yes or no in the meeting. Promise a costed response by a set date.</li><li style="margin:5px 0">Check the contract first: milestone definitions and change-approval clauses decide your leverage.</li><li style="margin:5px 0">Offer options (do it, swap it, defer it), not refusals.</li><li style="margin:5px 0">Log every request and decision in one place the publisher can see.</li></ul></div>

## Read the contract before the request

Your leverage comes from paperwork. Publishing agreements typically define milestone deliverables, acceptance criteria, and some process for changing them. Find the clauses covering scope changes, milestone approval, and what happens to payment when deliverables shift. If you don't know what they say, nobody on your side can negotiate honestly.

Two things matter most. First, whether a milestone is tied to a described deliverable or to "publisher satisfaction." The second is far weaker for you, and a vague acceptance clause turns every opinion into a potential payment hold. Second, whether a change needs written approval from both sides. If it does, your whole intake process rests on that sentence. Have your lawyer confirm, since this isn't something to guess at.

## One front door

Pick a single channel for requests and a single person on each side who owns it. Usually that's you and the publisher's producer or product owner. Requests that arrive via a Slack DM to your lead engineer, a comment on a build, and a call with an executive are three requests nobody is tracking.

When something comes in sideways, don't refuse it. Thank them, restate it in the official channel, and ask the publisher's owner to confirm it's a real request and not a passing thought. Plenty of "requests" evaporate at this step.

Keep a simple log: date, who asked, what was asked, the underlying goal, your estimate, the decision, and who approved. A spreadsheet is fine. Share it. A visible log quietly ends arguments about what was agreed.

## Find the goal behind the feature

Publishers rarely care about the feature itself. They care about a retention number, a store page screenshot, a platform holder meeting, or a comparison to a competitor's game. Ask: "What problem are we trying to solve?" and "What would success look like?"

This often turns a large request into a small one. "Add a battle pass" might really mean "we need a reason for players to return in week two." You may have three cheaper ways to serve that. You can only offer them if you asked.

## Price it fast, honestly

Within a few working days, return a costed answer. Not a guess, a range. Include the people involved, the dependencies, the test burden (often the part everyone forgets), and the risk of breaking existing systems. The [Task Estimate Calculator](/task-estimate-calculator/) turns three-point estimates into totals at different confidence levels, which helps you quote a range you can defend instead of one hopeful number.

Then check whether the team has room. Capacity is finite, and the [Sprint Capacity Calculator](/sprint-capacity-calculator/) shows real focus hours after meetings and time off, so you're not pretending the team has slack that doesn't exist.

**Example:** Suppose a publisher asks for a photo mode. Assume your estimate is 15 to 25 developer days, plus 5 QA days, so 20 to 30 total. Assume the team has 8 uncommitted days before the next milestone. The gap is 12 to 22 days. Now the conversation is concrete: either something worth about that much leaves the milestone, the date moves, or budget is added.

## Answer with options

Don't say no. Say what it takes. A good response has three parts: the cost, what gets displaced, and a recommendation.

| Option | What it means | When it fits |
| --- | --- | --- |
| Swap | Remove equal-sized work from the current milestone | Request is valuable, date is fixed |
| Move | Slide the milestone or the feature to a later one | Request isn't tied to a hard external date |
| Fund | Publisher adds budget or time for added scope | Request is large and clearly outside the original deal |
| Shrink | Deliver a reduced version that hits the stated goal | The underlying goal is cheaper than the feature |
| Decline | Explain the risk and recommend against | Request threatens stability or cert, and you can show why |

Decline sparingly, and bring evidence. "This risks our certification window" lands better than "we don't want to." The [Console Cert Checklist](/console-certification-checklist/) helps you point at specific areas a late feature could put at risk.

{{< ib "decide" />}}

## Protect the plan itself

Every accepted request should update the schedule and the risk list the same day. If it doesn't, the change is real but invisible, and that's how teams end up "behind" on a plan nobody remembers revising. Log new exposure in a [risk register](/game-production-risk-register/) and rerun your dates. Show the publisher the revised plan, not just the new feature.

Watch for patterns too. If requests spike right before milestone reviews, someone upstream is reacting to something. Ask what changed on their side.

## When the relationship is strained

Some publishers push constantly. Some teams over-promise constantly. Either way, the fix is the same: slower yeses, written decisions, and a regular cadence (a short weekly call works) where open requests are reviewed together. Surprises are what break trust, not hard answers.

If a request keeps returning after a clear decision, don't re-litigate it verbally. Point to the log entry, restate the trade, and ask whether circumstances changed.

## Sources

- [Game Developers Conference (GDC Vault)](https://www.gdcvault.com): Talks and postmortems on publisher relationships, milestones, and scope management.
- [Scrum Guide (scrumguides.org)](https://scrumguides.org): Official definition of backlog ownership and change handling, useful for structuring intake.
- [Project Management Institute: PMBOK Guide](https://www.pmi.org): Reference for formal change control and scope management processes.
- [Game Developer (gamedeveloper.com)](https://www.gamedeveloper.com): Published postmortems covering scope creep and publisher-driven changes.

