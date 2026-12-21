---
title: "Capacity Planning for Game Development Teams: A Practical Guide"
date: 2026-05-28T22:07:45.713676+00:00
draft: false
description: "Plan game dev team capacity effectively with proven strategies. Learn to balance workloads, allocate resources, and hit deadlines without burning out your team."
image: "/img/heroes/29901199.jpg"
categories: ["pm frameworks"]
tags: ["production planning", "team management", "task estimation"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "capacity-planning-for-game-development-teams"
affiliate_disclosure: true
faqs:
 - q: "How do I convince stakeholders that a 70% capacity model isn't sandbagging?"
   a: "Show them the data from previous sprints. If your team consistently planned at 100% and delivered 65%, the argument makes itself. If you don't have that data yet, start collecting it now. Three sprints of evidence is more persuasive than any theoretical argument."
 - q: "Should I use hours or story points for capacity planning?"
   a: "The research here is genuinely mixed. Story points reduce the illusion of false precision and work well for teams with stable velocity. Hours work better when team composition changes frequently or when you need to communicate timelines to non-developers. I've seen both work. Pick one and be consistent for at least six sprints before deciding it isn't working."
 - q: "How do I handle capacity planning for a team with a lot of contractors?"
   a: "Contractors often have split attention across multiple clients. Treat their stated weekly availability at 50 to 60% of what they quote unless you have direct evidence otherwise. Also factor in ramp-up time for any new contractor: the first two weeks are rarely full-productivity weeks."
 - q: "What's the biggest capacity planning mistake new producers make?"
   a: "Counting people, not work. New producers often start by listing who's on the team. The better starting point is listing the work that needs to happen, estimating it honestly, and then figuring out whether the team can do it. That order change forces a confrontation with reality earlier."
 - q: "How often should I revisit capacity models during a long production cycle?"
   a: "At minimum, every milestone. In practice, I'd recommend a light recalibration every four to six sprints, especially if team composition has changed, scope has shifted, or your velocity data is drifting significantly from your estimates. Capacity models are not set-and-forget."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-21T19:00:00Z
---
You planned for 8 weeks of feature work. Your team delivered 4 weeks worth. The postmortem reveals no single catastrophic failure, just a slow bleed: a programmer pulled into an unplanned engine upgrade, an artist out sick for two weeks, three "quick" feedback rounds that each took a week, and a lead who spent 40% of her time in meetings instead of making things. Sound familiar? This is capacity planning failure, and it is a common reason game projects ship late or get cancelled.

## Why Game Studios Get Capacity Planning Wrong

Most studios treat capacity planning like a math problem. They count seats, assume eight hours of productive work per person per day, and call it done. What they're actually calculating is *availability*, not *capacity*.

Real capacity is what your team can actually deliver, after accounting for meetings, context switching, bug triage, integration work, sick days, and the cognitive load of creative problem-solving. As a rough planning assumption, three to five hours of deep focused work per day is closer to the realistic ceiling for most people. For game developers doing complex, iterative creative-technical work, it can be even lower some weeks.

Most studios track the gap between planned and actual capacity poorly. They know they missed dates. They don't always know *why* at a granular level. And without that data, every sprint plan is basically informed guessing. To fix it, compare planned and actual hours each sprint and note the cause of every gap.

## The Capacity Planning Model That Actually Works

Here's an approach that holds up across indie and mid-size teams.

**Step 1: Establish your baseline velocity first.** Don't plan capacity for a new sprint until you have at least three sprints of actual throughput data. Use whatever unit fits your workflow: story points, task count, hours completed. The unit matters less than consistency.

**Step 2: Apply a capacity multiplier.** Take your team's total available hours and, as a rule of thumb, multiply by 0.6 to 0.7, then adjust using your own velocity data. This accounts for overhead you can't eliminate: standups, reviews, one-on-ones, ad hoc Slack questions. If you're in crunch or pushing toward a critical milestone, resist the temptation to use 0.8 or 0.9. You'll just be lying to yourself and your stakeholders.

**Step 3: Reserve a buffer for unplanned work.** As a starting point, set aside 15 to 20% of your team's actual output for things that weren't on the board two weeks ago. Plan for this explicitly. An empty buffer at the end of a sprint is a success, not waste.

**Step 4: Track individual availability, not just team averages.** One senior engineer going to GDC for a week can collapse an entire sprint if that person is the only one who owns a critical system.

**Step 5: Run a weekly capacity check-in.** Not a status meeting. Five minutes where anyone flags known disruptions to their week before they become surprises.

## Discipline-Specific Capacity Is Different

A common planning mistake is treating all team members as interchangeable capacity units. A character artist and a technical artist aren't the same resource. A gameplay programmer and a graphics programmer aren't the same resource. When you plan at the discipline level, scheduling conflicts and bottlenecks become visible before they become emergencies.

Build a simple capacity map broken down by discipline. Spreadsheet, Notion table, or a dedicated tool like **Jira** with proper team configurations or **Hacknplan** all work. [Jira Plans](https://www.atlassian.com/software/jira/guides/advanced-roadmaps/overview) (formerly Advanced Roadmaps) is available in Jira Premium and Enterprise and tracks capacity in story points, days, or hours for Scrum teams. [HacknPlan](https://hacknplan.com/best-project-management-tools-for-game-developers) describes itself as a platform designed specifically for game development, with discipline categories and milestone planning. The point is seeing, at a glance, where your art pipeline is under-resourced relative to what's scheduled in the next milestone.

## Comparing Capacity Planning Tools for Game Teams

| Tool | Best For | Capacity Planning Features | Game Dev Fit |
|---|---|---|---|
| **Hacknplan** | Small to mid-size game teams | Built-in task estimation, milestone tracking | Excellent |
| **Jira + Advanced Roadmaps** | Larger studios with complex backlogs | Capacity by sprint, team availability | Good with setup overhead |
| **Notion + custom templates** | Indie teams who want flexibility | Manual, lightweight | Good for simple structures |
| **Flow Production Tracking (formerly ShotGrid, Autodesk)** | Asset-heavy production pipelines | [Resource planning views](https://www.autodesk.com/hk/products/flow-production-tracking/features) for capacity and workload, [bids](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/When-bulk-importing-bids-Flow-Production-Tracking-overwrites-existing-bids.html) | Strong for art-heavy teams |
| **Trello** | Very small teams | None natively | Limited for real capacity work |

**"[The Game Production Handbook](https://www.amazon.com/s?k=the+game+production+handbook+heather+maxwell+chandler&tag=contentportfo-20)" by Heather Maxwell Chandler** includes a section on [resource allocation](https://www.oreilly.com/library/view/the-game-production/9781449688097/) in its production techniques chapter, which makes it a useful companion to the process above. Coursera and LinkedIn Learning both offer project management courses that cover capacity fundamentals, though you'll need to adapt frameworks from general software to game dev realities.

## The Invisible Capacity Drain: Lead Time

One thing that rarely shows up in capacity models is lead time for decisions. If an art director needs to approve an asset before a junior artist can proceed, and that approval takes two days, you've lost two days of capacity that never gets counted anywhere. Multiply this across a team over six months of production.

Map your decision dependencies the same way you map task dependencies. Know who the bottlenecks are before the sprint starts, not after.

---

Capacity planning isn't glamorous work. It doesn't show up in game design post-mortems or GDC talks about creative vision. But poor resource planning is a common reason projects slip. Get this right and everything else gets more predictable: your sprints, your milestones, your team's morale. And in game development, predictability is a competitive advantage most studios are leaving on the table.

## Sources

- [Introduction to Jira Advanced Planning (Jira Plans overview)](https://www.atlassian.com/software/jira/guides/advanced-roadmaps/overview): Jira Plans availability and capacity tracking units for Scrum and Kanban teams.
- [Autodesk Flow Production Tracking (Formerly ShotGrid) Features](https://www.autodesk.com/hk/products/flow-production-tracking/features): Resource planning views for capacity and workload; ShotGrid rename.
- [Flow Production Tracking overwrites existing bids when bulk importing bids](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/When-bulk-importing-bids-Flow-Production-Tracking-overwrites-existing-bids.html): Shows bids exist in Flow Production Tracking, formerly ShotGrid.
- [Best Project Management Tools for Game Developers (HacknPlan)](https://hacknplan.com/best-project-management-tools-for-game-developers): HacknPlan's game-focused structure, discipline categories and milestone planning.
- [The Game Production Handbook, 3rd Edition (O'Reilly)](https://www.oreilly.com/library/view/the-game-production/9781449688097/): Table of contents lists a Resource Allocation section.
