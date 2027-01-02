---
title: "Ship Your Game on Time: The Milestone Planning Guide"
date: 2026-05-31T11:09:17.889188+00:00
draft: false
description: "Set game milestones around deliverables, not dates, using historical data and risk reviews at each one, and brief stakeholders and publishers."
image: "/img/heroes/7947841.jpg"
categories: ["milestones"]
tags: ["milestones", "risk management", "production planning"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "how-to-set-realistic-game-dev-milestones"
affiliate_disclosure: true
faqs:
 - q: "How many milestones should a typical indie game have?"
   a: "For a game with an 18 to 24 month development cycle, somewhere between eight and fourteen formal milestones is reasonable. Too few and you lose visibility into whether you're on track between major phases. Too many and milestone prep work eats into actual production time. A good rhythm is roughly one milestone review every four to six weeks during active production, with longer gaps in pre-production when experimentation needs room to breathe."
 - q: "Should every team member be involved in setting milestones?"
   a: "Yes, at the task-estimation level. The people doing the work are the only ones who can honestly estimate it. What you don't want is estimation by committee at the milestone definition level. Define the deliverables with your leads and producer, then bring individual contributors in to estimate the tasks underneath those deliverables. This keeps the milestone definition clear while making sure estimates are grounded in reality."
 - q: "What's the difference between a milestone and a sprint goal?"
   a: "A sprint goal is internal: it's what the team commits to delivering in a two-week (or one-week, or three-week, depending on your cadence) sprint. A milestone is a checkpoint that often has external visibility and corresponds to a meaningful state of the game. Multiple sprints feed into a milestone. Think of sprints as the steps and milestones as the landings on the staircase."
 - q: "How do I handle scope creep in relation to milestones?"
   a: "Scope creep is a milestone problem disguised as a feature problem. The best defense is a change control process, even a simple one. Any new feature or change request that affects a milestone's definition goes through a quick written assessment: what does this add, what does it cost in time, and what do we cut or delay to accommodate it? The answer might be 'nothing, we have the budget.' But the question must always be asked and answered explicitly, not absorbed silently into the schedule."
 - q: "What online resources help with game dev production skills?"
   a: "A few I regularly recommend: the Game Developers Conference (GDC) Vault has years of production talks available for free or cheap, and the project management content there is specifically game-industry-applicable. Coursera and LinkedIn Learning both have project management courses covering agile and scrum fundamentals that translate well to game dev."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-21T19:00:00Z
---
You sat down on a Sunday with a fresh cup of coffee, opened a spreadsheet, and built out what looked like a perfectly reasonable development schedule. Six months to alpha. Three more to beta. Ship by the holidays. It felt good. Organized. Achievable. Then two months in, you're already three weeks behind, your lead programmer just told you the save system is "more complex than expected," and that holiday launch date is starting to feel like a joke you told at your own expense. If that sounds familiar, you're not alone. The problem almost never starts with laziness or incompetence. It starts with how the milestones were set in the first place. Realistic game dev milestones are defined by concrete deliverables with clear acceptance criteria, estimated from your team's own historical data, padded with a buffer at the milestone level, and reviewed for risk at the start of each one.

## Why Most Game Dev Milestones Are Wrong Before Work Even Starts

Most teams build schedules around how long they *want* things to take, not how long they actually will. There's a psychological pull toward optimism in creative work, and games are especially vulnerable to it because so much of the work is novel. You've never built *this* combat system before. You've never tuned *this* economy before. Every game is, in some meaningful sense, a prototype of itself.

The research backs this up. Research on the [planning fallacy](https://spsp.org/news-center/character-context-blog/planning-fallacy-inside-view), a bias named by Kahneman and Tversky in 1979, describes people underestimating how long a task will take even though they know similar tasks took much longer in the past. In software development, the "90% done" trap is infamous. The [ninety-ninety rule](https://en.wikipedia.org/wiki/Ninety%E2%80%93ninety_rule), attributed to Tom Cargill of Bell Labs, jokes that the remaining 10 percent of the code accounts for another 90 percent of the development time. Games have their own version of this. Polish, bug fixing, platform certification, and localization are common places for estimates to blow out, so as a rough planning assumption they deserve extra margin.

You might wonder: is the answer just to pad everything? Add 50% to every estimate and call it done? Not quite. Padding without structure just delays the reckoning. You need a different foundation.

## Build Milestones Around Deliverables, Not Dates

A milestone is only real if you can define in concrete terms what "done" looks like. Not "combat system implemented." Something like: "Player can attack, block, and dodge against three enemy types in a single test room with no critical bugs." That's evaluable. The first version is just hope.

This acceptance criteria-driven approach comes from agile practice but fits game dev beautifully. Every milestone should answer three questions:

1. **What can a player or tester actually do or see?** If you can't describe it from an external perspective, the milestone is too internal.
2. **What does "not done" look like?** Define the failure state explicitly so there's no ambiguity on review day.
3. **Who signs off?** Milestones without an owner drift forever.

For indie teams, write milestone definitions in a shared doc (Notion and Confluence both work) and have every team member read them before work starts. Disagreements about what "done" means almost always surface during that review, not after weeks of misaligned work.

{{< cta-row "/task-estimate-calculator/" "Estimate a task with buffer" >}}

## Use Historical Data, Even If You Don't Have Much

| Estimation Multiplier (rough planning assumption) | When To Use | Applied To |
| --- | --- | --- |
| 1.5x | Work your team has done before | Familiar task estimates |
| 2.5x | Genuinely new work | Novel or first-time tasks |
| +15-20% | Buffer at milestone level | Overall milestone timeline |

Your best predictor of how long something takes is how long similar things took you before. [This overview of the planning fallacy](https://arxiv.org/pdf/2202.00125) describes Kahneman and Tversky's point that people focus on the specifics of the current problem instead of the distribution of outcomes in similar cases. The problem is most indie teams don't track this. When it's time to estimate, they're guessing from nothing.

Start now, even mid-project. Jira, Shortcut (formerly Clubhouse), or a simple Airtable base can capture how long tasks actually take versus your estimates. After two or three sprints of honest tracking, you'll see your team's velocity. You'll also spot where you consistently underestimate, and it's almost always the same: audio implementation, UI polish, anything involving third-party APIs or platform SDKs.

If you're starting fresh with no data, try this heuristic. As a rule of thumb, take your first instinct on a task, multiply it by 1.5 for work your team has done before, and by 2.5 for genuinely new work. Then add a 15 to 20 percent buffer at the milestone level, not the task level. Replace these numbers with your own tracked data as soon as you have it. This sounds aggressive, but it may still prove optimistic for novel work.

*Ship It* by Jared Richardson and William Gwaltney and *The Art of Agile Development* by James Shore are solid for velocity-based estimation. For games specifically, *Game Development Essentials: Game Project Management* by John Hight and Jeannie Novak translates these concepts to our industry directly.

## Build in Explicit Risk Reviews at Each Milestone

Most schedules treat risk as something that happens *to* you. Something breaks, something changes, and suddenly you're scrambling. Better is to treat risk as a first-class part of every milestone.

Here's a framework that works:

**Step 1: Identify the top three risks for the next milestone.** These are things most likely to blow the timeline. Be specific. "Multiplayer netcode might be harder than expected" is not a risk. "Implementing client-side prediction for the dodge mechanic could add two to four weeks based on initial tests" is a risk.

**Step 2: Assign probability and impact.** Simple scale: probability as low/medium/high, impact as small/medium/large. You're forcing a conversation, not building a spreadsheet model.

**Step 3: Create a mitigation plan for anything rated medium or higher on both axes.** This might mean scoping down a feature, front-loading a technical spike, or scheduling a design review before full implementation.

**Step 4: Review the risk list at the start of each milestone, not just at kick-off.** New risks emerge. Old ones resolve. A static risk document is theater.

**Step 5: When a risk materializes, update the milestone definition immediately.** Don't pretend the timeline is still valid. Adjust visibly, communicate the change, explain the reasoning. Stakeholders handle schedule changes far better than silence followed by a missed date.

As a starting point, this takes about two hours per milestone cycle, which is small next to the schedule slips it can help catch early. Teams that skip it tend to spend those weeks in panic mode, which costs far more than two hours ever would.

## The Milestone Types That Actually Work for Game Dev

Different phases need different structures, and using the wrong type in the wrong phase kills schedules.

| Milestone Type | Best Used During | What It Proves |
|---|---|---|
| Prototype Milestone | Pre-production | Core mechanic is fun and technically feasible |
| Vertical Slice Milestone | Early production | One complete, polished slice of gameplay exists |
| Alpha Milestone | Mid production | All features exist in playable form, no critical blockers |
| Content Lock | Late production | No new content added, only bug fixes and polish |
| Beta Milestone | Late production | Feature-complete, externally testable build |
| Gold / Ship Candidate | Pre-launch | Passes all platform cert requirements, zero critical bugs |

The vertical slice is the one most indie teams skip, and it's the one that saves them. Completing one fully polished level before full production forces you to confront every system integration issue, every tool pipeline problem, and every art style question while you still have room to change course. Teams that skip it often find in beta that their systems don't talk to each other correctly.

For tracking these, Jira's roadmap view works for larger teams. For indie teams of one to five people, Linear or a Trello board with clearly defined columns is often enough. The tool matters less than discipline. Hacknplan is worth looking at because it was built for game development workflows and handles task dependencies better than generic tools.

## Communicating Milestones to Stakeholders and Publishers

This is for anyone with external stakeholders. If you're fully self-funded and solo, skim it. But if you have a publisher, investors, a platform partner, or an active community, how you communicate milestones matters almost as much as setting them.

Publishers expect milestone deliverables to match contractual definitions agreed at deal signing. If your internal milestones don't match those contract definitions, you have two different schedules running, and that's a problem. Align them early.

Here's the advice for producers with publisher relationships: under-promise on the milestone and over-deliver on what's inside it. Don't give your publisher a date you're 60% confident in. Give them a date you're 85% confident in, then spend the extra margin making the build better. Publishers talk to each other. Developers who hit milestones get better deals. Developers who miss them get put on tighter reporting cycles and shorter leashes, which makes everything harder.

For community communication, apply the same principle. "We're targeting Q3" is almost always better than "we're launching June 14th" until you're inside 60 days and very confident. Specific dates create specific expectations. Specific missed expectations create specific frustration.

---

Setting realistic milestones isn't about being pessimistic or lowering your ambitions. It's about building the kind of schedule that actually gets you to ship, with your team intact and your players getting the game they were promised. The goal was never the milestone. The goal was always the game. Get the milestones right, and you give the game a real chance.

## Sources

- [The Planning Fallacy: An Inside View (SPSP)](https://spsp.org/news-center/character-context-blog/planning-fallacy-inside-view): Planning fallacy named by Kahneman and Tversky in 1979; underestimation persists.
- [Top Ten Behavioral Biases in Project Management: An Overview](https://arxiv.org/pdf/2202.00125): Inside view versus distribution of outcomes in similar cases.
- [Ninety-ninety rule](https://en.wikipedia.org/wiki/Ninety%E2%80%93ninety_rule): Cargill's aphorism on the last 10 percent taking 90 percent of time.
