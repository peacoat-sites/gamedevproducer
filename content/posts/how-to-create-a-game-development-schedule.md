---
title: "How to Create a Game Development Schedule: A 7-Step Process"
date: 2026-06-01T15:35:05.536548+00:00
draft: false
description: "Learn how to create a game development schedule in 7 steps: size features, set milestone gates, add buffer, and track actuals so your timeline holds up."
image: "/img/heroes/273153.jpg"
categories: ["planning"]
tags: ["production planning", "milestones", "task estimation"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "how-to-create-a-game-development-schedule"
affiliate_disclosure: true
faqs:
 - q: "How detailed should the schedule be during pre-production?"
   a: "Keep it loose by design. Pre-production is when the team works out what the game is, so a detailed task-level schedule is mostly theater. Set a firm end date for pre-production, such as when the vertical slice will be ready, and plan in detail only for the phase currently underway."
 - q: "How do you schedule a game with a part-time or volunteer team?"
   a: "Treat availability as a hard constraint. Work out the real hours each person can give per week, not the hoped-for hours, and use those numbers in capacity planning and sprint planning. Part-time teams need tight scope and very clear milestones to stay on track."
 - q: "How long should a game development schedule actually be for an indie game?"
   a: "Depends heavily on scope and team size, but here's a rough framework. Solo developer making a small arcade-style game: 6-12 months. 2-4 person team making a mid-scope narrative or platformer: 18-30 months. Team of 6-10 making something with substantial content (RPG, open world lite, etc.): 2-4 years. If your timeline is shorter than these, check your scope assumptions carefully. If it's longer, check your team structure."
 - q: "What's the difference between a milestone schedule and a sprint schedule?"
   a: "A milestone schedule defines the major project gates: what the game looks like at pre-production complete, vertical slice, alpha, beta, and gold. These are typically monthly or quarterly checkpoints. A sprint schedule operates inside those milestones, usually in 2-week cycles, and defines exactly which tasks the team is working on right now. You need both. The milestone schedule tells you if you're on track for the big picture. The sprint schedule tells you what to do on Tuesday."
 - q: "Should I use story points or hours for game dev estimates?"
   a: "Honestly, the research here is mixed. Story points have the advantage of decoupling estimation from calendar time, which reduces the anchoring bias that comes when you say 'this will take 8 hours' and then feel obligated to finish in 8 hours regardless. Hours have the advantage of being immediately readable by non-technical stakeholders (producers, leads, publishers). For most game teams, I recommend starting with hours but converting to a velocity-based tracking system once you have 4-6 weeks of actual data."
 - q: "How do you handle schedule dependencies, like when art blocks programming or vice versa?"
   a: "Map your critical path explicitly. The critical path is the sequence of dependent tasks where any delay directly delays the milestone. In game dev, this is often: design spec locks, then art starts, then programming integrates, then QA validates. If art is waiting on design, that's a critical path block. Dependencies need to be visible in your schedule tool, not just in someone's head. I keep a separate 'dependency register' (even if it's just a short table) that lists every cross-discipline hand-off point, who owns it, and when it needs to land."
 - q: "What do I do when my team consistently underestimates tasks?"
   a: "Stop trying to fix the estimates. Start tracking actuals and calculate your team's estimation ratio. If estimates are consistently 60% of actuals, apply a 1.7x multiplier to all future estimates automatically. This is called a velocity adjustment and it's much more reliable than trying to get people to estimate better through willpower. Over time, as you build a history of similar tasks, your estimates will naturally improve because they'll be anchored to real data rather than optimism."
 - q: "What should a game development timeline include?"
   a: "A game development timeline should show your phase gates (pre-production, production, alpha, beta, gold), the milestones inside each phase, the features assigned to each milestone, and explicit buffer before major gates. It should also include fixed external dates like platform certification and marketing asset delivery. Treat it as a living document and update it as actuals come in."
 - q: "How do you plan and budget a large-scale game project?"
   a: "Start top-down: set your ship date or funding runway, benchmark scope against similar games from teams of similar size, and define phase gates. Then size features, convert them to time ranges, and map them to people to see what your team can actually deliver. Your time estimate and team size together drive the budget, so a vertical slice is useful for checking both before you commit to the full production plan."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-21T19:00:00Z
---
Most game development schedules are wrong the moment you finish writing them. Not slightly off: games routinely ship well past their original internal estimates, at good studios as well as bad ones. It is easy to mistake this for a discipline problem, a planning problem, or a "we just need better tools" problem. The underlying problem is a fundamental misunderstanding of what a game development schedule is supposed to do. To create one that holds up, start with the big shape of the project (ship date, scope benchmarks, phase gates), break work into features, size them as time ranges, plot them against milestones, and build buffer in at each gate. The sections below walk through each step.

## Why Your Mental Model of "The Schedule" Is Probably Broken

Most people come into [game production](/game-production-guide/) thinking a schedule is a prediction. You list all the tasks, estimate the hours, stack them against your team's capacity, and land on a ship date. That's project management 101, and it works great for building a bridge or rolling out a software update with well-defined requirements.

Games don't have well-defined requirements. You're discovering the game as you make it. A mechanic that looked solid on paper spends three months in engine before your lead designer admits it isn't fun. An artist knocks out a character in two days and then spends three weeks on the next one because the reference was ambiguous. Your milestone date was based on the version of the game you imagined in month one, not the one you're actually building in month six.

What a game development schedule actually does: it's a communication tool. It tells your team where they're supposed to focus right now. It tells your publisher or leadership what you've committed to. It's a forcing function that creates accountability. The schedule being "wrong" isn't failure, it's information. What matters is how fast you respond to that information.

Treating schedules as living documents that you expect to change shifts the whole approach to building them.

{{< take >}}
I plan roughly 20 to 30% for known types of work, and more for new technology or a first-time platform. Where you put it matters more than the percentage. I put buffer in front of hard external gates like cert submission, content lock and launch, rather than spreading it across every task, where it gets quietly used up. The buffer should be visible, the producer should own it and the team should track how fast it's being used. If you're halfway through the project and most of it is gone, that's your early warning.
{{< /take >}}

{{< cta-row "/game-development-schedule-planner/" "Plan your schedule" >}}

## Start With the Big Shape Before You Touch a Spreadsheet

Before you open Jira or Hansoft or whatever tool you're using, you need to rough out the shape of your project at a high level. This is sometimes called top-down scheduling, and it's the step most first-time producers skip because it feels too vague. That's exactly why you need it.

Start with three anchor points:

**Your ship date (or funding runway).** Work backward from this. If you have 18 months of runway, you do not have 18 months to develop the game. As a rough planning assumption, set aside 2-3 months of buffer for submission, certification, marketing asset delivery, and the inevitable crunch that happens when you think you're done but aren't.

**Your genre and scope benchmarks.** Look at games similar to yours made by teams of similar size. How long did they actually take, not their announced schedule, but the real timeline? As rough planning assumptions, a polished single-mechanic mobile game from a 2-4 person indie team might take 8-12 months, and a narrative RPG with 6 hours of content from a team of 10 might take 2-3 years. If your internal estimate is half the industry benchmark for your scope, someone is lying to themselves.

**Your phase gates.** Broadly: pre-production, production, alpha, beta, gold. These mean different things at different studios, so define them explicitly for your project. "Alpha" can mean "all features in but rough" at one studio and "content complete" at another. Write it down. Make everyone agree.

Only after this top-down sketch does detailed task-level scheduling make sense. Otherwise you're stacking bricks without knowing how tall the building is supposed to be.

The [game development schedule planner](/game-development-schedule-planner/) does this top-down pass for you: enter a launch or start date, scope and platforms, and it lays out phases, milestone gates, buffer and platform deadlines you can refine.

## Building the Detailed Schedule: A Step-by-Step Approach

Here's a process that holds up across projects:

**Step 1: Break work into features, not tasks.**
Start at the feature level: "Enemy AI patrol behavior," "main menu and settings flow," "procedural dungeon generation." Don't go to individual tasks yet. This is your feature list, and it should map directly to what makes your game the game.

**Step 2: Assign a t-shirt size to each feature.**
S, M, L, XL. This is fast, low-friction estimation. Get your leads in a room (or a call) and size each feature together. Disagreements here are gold, they surface misaligned assumptions early.

**Step 3: Convert sizes to time ranges, not point values.**
As a rule of thumb, an S item might be 1-3 days, M 3-8 days, L 1-3 weeks and XL 3-6 weeks. Adjust the ranges to your own team. If something is bigger than XL, break it down further. You don't have enough clarity on it yet to schedule it.

**Step 4: Add a complexity multiplier.**
For anything involving new tech, untested design concepts, or external dependencies (voice recording, outsource partners, platform certification), multiply your estimate by 1.5-2x as a starting point. This isn't pessimism. It's pattern recognition.

**Step 5: Plot features against milestones, not calendar dates.**
Assign features to milestones (pre-production complete, vertical slice, alpha) before you assign them to weeks. This way, if a milestone slips, you can see what moves with it rather than just watching dates cascade.

**Step 6: Load-balance against your actual team.**
Map features to people and check for overloads. One artist can't simultaneously own environment art, UI, and VFX for the same milestone. This sounds obvious. You'd be amazed how often it happens.

**Step 7: Build in explicit buffer at the milestone level.**
As a rough guide, hold 15-20% buffer time before each major milestone. Not padding every individual task, that creates slack that gets filled with scope creep. Buffer at the gate level, where you can protect and manage it deliberately.

## Build a Feature Budget for Each Phase, Not One Buffer at the End

A common planning pattern is to list every feature, add up the estimates, cut a few items when the total looks scary, and then tack a single "buffer month" onto the end. That buffer rarely survives. It gets used up early in production, and the team spends the rest of the project unsure whether the ship date is real.

A sturdier approach is a feature budget for each phase between milestones.

### How to build one

1. List every feature, system and piece of content needed to reach the next milestone.
2. Estimate the time for each item.
3. Total the person-weeks the team has for that phase.
4. Reduce that total to a realistic capacity figure. Not every person-week goes to planned features. Bugs, iteration, meetings, sick days and the general friction of creative technical work all take a share.
5. Compare the feature list to the reduced capacity.

If the list does not fit, the problem is scope, not estimation. Cutting before the work starts is far cheaper than cutting after everything is half-built.

This also keeps buffer where it belongs: inside each phase and in front of each gate, rather than as one rescue fund at the end of the project.

A shared, living document the whole team can see works better than a private spreadsheet, because visible budgets create accountability. Small teams can run this from a few well-structured tabs in a spreadsheet. The habit of updating it matters more than the tool.

## The Tools That Actually Help (and What They're Not Good For)

Let's talk tools, because producers always want to know what to use.

| Tool | Best For | Watch Out For |
|---|---|---|
| **Jira** | Sprint-level task tracking, bug tracking, large teams | Setup overhead, can become a reporting theater exercise |
| **Hansoft** | AAA-scale milestone tracking, gantt-style views | Expensive, steep learning curve, overkill for indie |
| **HacknPlan** | Game-specific task management, indie/mid-size | Smaller community, fewer integrations |
| **Notion** | Feature documentation, lightweight schedule wikis | Not a real project management tool, limits at scale |
| **Trello** | Very small teams, early pre-production | Falls apart fast above 4-5 people or complex schedules |
| **Spreadsheets (Sheets/Excel)** | Fast top-level milestone planning, reporting to execs | Doesn't scale, version control nightmare |

My honest take: for teams under 8 people, a well-maintained spreadsheet combined with Trello or Notion gets you most of the way there. For teams above 15, you need something like Jira or Hansoft because the coordination cost of informal systems starts eating everyone's time.

If you want to go deeper on production methodology, a book worth starting with is *Game Production Toolbox* by Heather Maxwell Chandler. It's dense and practical, not theoretical. Clinton Keith's *[Agile Game Development](https://www.amazon.com/s?k=agile+game+development+clinton+keith&tag=contentportfo-20)* is also worth reading if you want to understand how to actually adapt Scrum and Kanban to game teams, which is different from adapting it to software teams in ways that matter.

For talks, the GDC Vault has production-focused sessions and postmortems worth searching, many of them candid about how schedules went wrong.

## Tracking Actuals and Adjusting Without Losing Your Mind

Building the schedule is the easy part. Maintaining it is where most producers burn out or give up and let the schedule become a fiction everyone ignores.

Weekly actuals tracking makes the biggest difference. Every week, each feature lead reports what was completed, what's in progress, and what's blocked. Don't ask what percentage done something is, because percentage complete is a lie people tell themselves. Ask one question: is this feature shippable right now? If yes, it's done. If no, it's not done. Binary.

As a rough trigger, when actuals diverge from plan by more than 10-15% two weeks running, don't wait. You have three choices: cut scope, add time, or add resources (which often adds time, as [Brooks's Law](https://en.wikipedia.org/wiki/Brooks's_law) points out). There is no fourth option where you "make up the time." Game teams rarely make up significant time. They almost always make it up with crunch, which costs you quality, team health, and future velocity.

The evidence on crunch points the same way. Evan Robinson's widely cited 2005 [IGDA paper, "Why Crunch Mode Doesn't Work: Six Lessons"](https://igda.org/resources-archive/why-crunch-mode-doesnt-work-six-lessons-2005/), notes that crunch can raise output over the short term but, used long-term, slows development and creates more bugs than 40-hour weeks. The IGDA's [summary of the paper](https://igda.org/news-archive/igda-statement-on-cdpr-mandatory-overtime/) says productivity drops as soon as overtime starts, and at approximately eight 60-hour weeks the total work done equals eight 40-hour weeks. The human cost is real. Sustainable pace isn't a soft concept. It's a schedule integrity concept.

Reschedule early and visibly. The studios that handle this best have a culture where re-estimating is normal and expected, not a sign of failure. The studios with the worst crunch cultures tend to be the ones where acknowledging schedule risk feels career-threatening.

## A 20-Minute Weekly Timeline Review

Tracking actuals works best when it sits inside a fixed weekly ritual. Twenty minutes is enough if it happens every week without exception.

### What to check each week

- **Phase budget:** Is the team ahead or behind on the current phase's feature budget?
- **Blocked work:** Are any dependencies stuck?
- **Scope changes:** Has anything been added since last week? Feature creep usually comes from enthusiasm, which makes it hard to refuse.
- **Capacity:** What is the team's real availability next week compared with what the plan assumed?

Teams that ship on time or close to it tend to have some version of this routine. Teams without one tend to drift, and the drift only shows up at a milestone, when it is expensive to fix.

### Solo developers

A solo developer has no one else to catch scope creep or optimism bias. Both compound quickly when left unexamined for even a couple of months, so the weekly review matters more, not less, on a one-person project.

## The Catch-Up Trap: Do Not Quietly Compress Later Phases

When a project falls behind, the tempting fix is to squeeze the remaining phases to make up the lost time. It feels rational, like catching up. In practice it borrows time from phases that will likely run long themselves. Eventually the team is far behind with nothing left to compress and a ship date that cannot move.

If the plan has slipped, make the slip visible and choose an actual response: cut scope, move the milestone, add people or accept a short burst of extra hours.

### Notes on each option

- **Cutting scope** is usually the right call and the one people resist most. A game with a tighter, more polished feature set beats one that never ships. Content can be added after launch, but a missed launch window cannot be recovered.
- **Moving a milestone** is legitimate, especially early when the schedule is still soft. It gets much harder once a ship date is committed.
- **Adding people** costs onboarding time and is often slower in the short term. It only pays off for discrete work that can be done in parallel.
- **Working more hours** can be justified for short bursts, but chronic crunch damages quality and people alike. If it is the default answer every time, the timeline has a structural problem that more hours will not fix.

In most cases, cut scope and adjust the milestone, then find out why the team fell behind so the same slip does not recur in a few weeks.

## Pre-Production Is Where the Schedule Is Actually Won or Lost

Here's the thing most new producers don't realize: the time you invest in pre-production directly determines how accurate your production schedule can be. You can't schedule what you don't understand. If your core loop isn't locked, if you haven't prototyped your riskiest systems, if your art style isn't defined enough to estimate asset counts, you're not scheduling production, you're scheduling hope.

A good vertical slice solves this. Not a vertical slice as a demo for investors (though it can serve that purpose), but a vertical slice as a production reality check. One level, fully representative of all your art, design, and tech systems. Time how long it actually took. Use that data to extrapolate your full production schedule. This is one of the most accurate scheduling methods for games, because it's based on real measured velocity rather than theoretical estimates.

It is common for a vertical slice to show that the original production estimate was off by far more than the team expected. Better to know that at month 3 than month 12.

Getting a game development schedule right isn't about finding the perfect template or the best tool. It's about building a system where you learn fast, communicate clearly, and make scope and timeline decisions based on what's actually happening rather than what you hoped would happen. The schedule is never going to be perfectly accurate. The goal is for it to be useful.

## Sources

- [Why Crunch Mode Doesn't Work: Six Lessons (2005)](https://igda.org/resources-archive/why-crunch-mode-doesnt-work-six-lessons-2005/): Robinson paper: long-term crunch slows development and adds bugs versus 40-hour weeks.
- [IGDA Statement on CDPR Mandatory Overtime](https://igda.org/news-archive/igda-statement-on-cdpr-mandatory-overtime/): IGDA summary: eight 60-hour weeks equal eight 40-hour weeks in total output.
- [Crunch, Unsustainable Work, and Management Abuse Definitions and Standards](https://igda.org/resourcelibrary/crunch-unsustainable-work-and-management-abuse-definitions-and-standards/): IGDA: output maximized near a 40-hour week; overwork reduces decision making.
- [Brooks's law](https://en.wikipedia.org/wiki/Brooks's_law): Adding manpower to a late software project makes it later.
