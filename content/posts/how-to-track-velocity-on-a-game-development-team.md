---
title: "Track Game Dev Velocity: Measure Team Progress Effectively"
date: 2026-12-23T15:55:16.566913+00:00
draft: false
description: "Learn practical methods to measure and track velocity on your game development team, from sprint metrics to production benchmarks."
image: "/img/heroes/g-how-to-track-velocity-on-a-game-development-team.jpg"
image_alt: ""
categories: ["project management"]
tags: ["production planning", "task estimation"]
author: "Stephen Brenish"
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "how-to-track-velocity-on-a-game-development-team"
affiliate_disclosure: true
faqs:
  - q: "How many sprints do I need before velocity is reliable?"
    a: "Three at minimum, five is better. Use the range, not just the average, and discard sprints distorted by something unusual like a team-wide outage."
  - q: "Should bugs count toward velocity?"
    a: "Count them if they're planned, sized work in the sprint. Track unplanned bug-fixing separately so you can see how much capacity it consumes."
  - q: "Can I compare velocity across teams?"
    a: "Points are local to each team's calibration, so comparing them rewards inflation and tells you nothing about output."
  - q: "What if my velocity is wildly inconsistent?"
    a: "Look for oversized stories, unclear definition of done, or heavy mid-sprint interruptions. Slice work smaller and log added scope, and the variance usually narrows."
  - q: "Do I need story points at all?"
    a: "No. Counting items of roughly similar size gives comparable forecasts with less estimating effort, and it's a reasonable default for many game teams."
---

Velocity is the amount of work a team finishes per sprint, measured in the same unit every time, averaged over the last three to five sprints. That's it. It's a forecasting tool, not a performance score, and the moment you use it as the second thing, it stops working as the first.

Game teams have a harder time with it than most. Art, design, engineering, audio and QA all feed the same build, work arrives in lumps, and "done" is slippery when a feature works but doesn't feel good yet. So the mechanics matter more than they would on a SaaS team.

<div class="kt" style="margin:26px 0;padding:18px 22px;border:1px solid var(--border,#e7e5e4);border-left:4px solid var(--accent,#4338ca);border-radius:12px;background:var(--surface2,#f8fafc)"><div style="font-size:.72rem;font-weight:700;letter-spacing:.09em;text-transform:uppercase;color:var(--accent,#4338ca);margin-bottom:8px">Key takeaways</div><ul style="margin:0;padding-left:1.15em"><li style="margin:5px 0">Average the last 3 to 5 sprints; one sprint tells you almost nothing.</li><li style="margin:5px 0">Count only work that meets your definition of done, with zero partial credit.</li><li style="margin:5px 0">Track velocity per discipline when art or QA lag code, not just one team number.</li><li style="margin:5px 0">Commit to roughly the low end of your recent range, not the average.</li><li style="margin:5px 0">Never compare velocity between teams or use it in performance reviews.</li></ul></div>

## Pick one unit and keep it

Story points, ideal days, or plain task counts all work. Pick one. Teams that switch units mid-project wreck their own history.

If your team hates point debates, count items instead. It works fine when tasks are sliced to a similar size, say all under three days. Many experienced teams end up here because the estimating overhead of points buys little extra accuracy once stories are small and consistent.

If you do use points, calibrate against a reference task the whole team remembers, like "that one enemy with a basic patrol and two attacks is a 5." Relative sizing against a known thing beats abstract debate.

## Define done before you count anything

This is where game teams quietly lie to themselves. A mechanic that's coded but unplayable in a build isn't done. An asset that's modeled but not rigged, imported and lit isn't done. Either it meets the definition or it scores zero this sprint and full points the sprint it ships.

A workable game definition of done usually includes: merged to main, running in the shared build, passing your smoke test, and reviewed by whoever owns the feel (design or art direction). Add platform or performance budgets once you're past prototype.

Partial credit inflates velocity, then punishes you at the end of the project when the unfinished 80% turns out to be the expensive half.

## Tracking it step by step

{{< ib "steps" >}}
1. **Freeze the commitment at sprint start.** Record the points or items you committed to. Mid-sprint additions get logged separately as scope added.
2. **Close the sprint honestly.** Only items meeting done count. Carry the rest over, and don't re-estimate them downward to flatter the number.
3. **Log three numbers:** committed, completed, and added mid-sprint. The gap between committed and completed is a planning-accuracy signal. The added number tells you how much unplanned work (bugs, hotfixes, "can you just look at this") is eating the team.
4. **Compute a rolling average** of the last three to five sprints. Also note the min and max.
5. **Plan from the range.** Commit near the low end, treat the average as the target, and the high end as upside you don't promise anyone.
{{< /ib >}}

Jira, Linear, Azure DevOps, Codecks and Perforce's Hansoft (now called Helix Plan) will chart this for you. A spreadsheet works equally well for a team under about 15 people. The tool matters far less than consistency.

**Example:** A team's last five sprints completed 34, 28, 41, 30 and 32 points. The average is 33. The low end is 28. Capacity is similar next sprint, so commit to about 28 to 30 and treat anything above as a bonus. If a producer promises 41 because it happened once, they've planned around the best sprint instead of the typical one.

## Split by discipline when one number lies

A single team velocity hides bottlenecks. Code may finish 40 points while animation finishes 15, and the combined 55 says nothing about when characters ship. Track velocity per discipline, or at least per pipeline stage, whenever work crosses departments.

| Situation | What to track |
| --- | --- |
| Small team, mixed skills, cross-functional stories | One team velocity |
| Art pipeline runs separately from code | Velocity per discipline |
| QA is a downstream bottleneck | Bugs found vs. bugs closed per sprint, plus team velocity |
| Live game with constant incoming issues | Throughput (items closed per week) and cycle time |

Live-ops and post-launch teams often do better with throughput and cycle time than sprint velocity, because the work is interrupt-driven and sprint commitments mean little.

## When velocity drops

A single low sprint is noise. Crunch recovery, a milestone build, a holiday week or an engine upgrade will all do it. Three sprints trending down is a signal, and the question to ask is what changed: team size, tech debt, unclear requirements, too many in-flight items, or build times creeping up.

Raising velocity by asking for it is how you get inflated estimates. Fix the cause instead. Reducing work in progress and shortening feedback loops does more than any pressure will.

Pre-production is the other trap. Velocity is meaningless while the team is still discovering what the game is. Expect it to stabilize only once the core loop is settled and stories are mostly known work. Before then, use time-boxed experiments and milestone goals.

To turn the number into a commitment, the [Sprint Capacity Calculator](/sprint-capacity-calculator/) adjusts for time off and meetings and gives a safe commitment based on your velocity.

{{< ib "decide" />}}

## Who shouldn't bother

A team of two or three people, or a solo dev, usually gains little from formal velocity. A kanban board and a weekly check of what actually shipped does the job. Velocity needs enough sprints and enough people for the averages to mean something.

## Sources

- [Scrum Guide (Schwaber and Sutherland)](https://scrumguides.org): the official definition of sprints, the Definition of Done and the Sprint Backlog.
- [Atlassian Agile Coach: Velocity and burndown guidance](https://www.atlassian.com/agile): explanations of velocity charts and sprint reporting in Jira.
- [Mike Cohn, *Agile Estimating and Planning*](https://www.mountaingoatsoftware.com): the standard book on story points and velocity-based planning.
- [Daniel Vacanti, *Actionable Agile Metrics for Predictability*](https://actionableagile.com): the case for throughput and cycle time as alternatives.

