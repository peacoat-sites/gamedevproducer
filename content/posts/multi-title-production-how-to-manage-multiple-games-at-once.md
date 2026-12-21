---
title: "Multi-Title Production: How to Manage Multiple Games at Once"
date: 2026-05-22T01:01:27.003348+00:00
draft: false
description: "Manage multiple games at once with a portfolio dashboard, written resource allocation, separate sprint rhythms and a P1 to P4 triage table."
image: "/img/heroes/3977908.jpg"
categories: ["industry intel"]
tags: ["production planning", "team management"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "multi-title-production-how-to-manage-multiple-games-at-once"
affiliate_disclosure: true
faqs:
 - q: "How many games can one producer realistically manage at once?"
   a: "Most experienced producers max out at three titles in active development before quality of oversight starts dropping. Two is sustainable. Three requires excellent delegation and very healthy teams. Four is usually a studio org problem masquerading as a producer capacity problem."
 - q: "Should I use the same project management tool across all titles?"
   a: "Yes, with customized templates per title. Consistency in tooling reduces context-switching cost. Using Jira for one game and Trello for another forces you to mentally shift systems every time you switch contexts. Pick one platform and customize it."
 - q: "How do I handle a crisis on one title without abandoning the others?"
   a: "Appoint a deputy. Every title should have someone who can run the day-to-day for 48 to 72 hours without you. If that person doesn't exist, building them is your next priority, before the crisis happens."
 - q: "My teams are competing for my attention. How do I stay fair?"
   a: "Block calendar time for each project every week, and protect it. If Game A always gets the Monday morning slot and Game B gets Wednesday afternoon, your teams see consistency. It also forces you to batch decisions rather than context-switching constantly."
 - q: "What's the most common thing that tanks multi-title productions?"
   a: "Unclear ownership. When two projects share a producer and something goes wrong, both teams assume the other project got the attention. Document your ownership model explicitly. Who owns what decision, on which project, and what requires your escalation. Ambiguity at the producer level spreads into every team below it."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-21T19:00:00Z
---
You're staring at three different project boards, each one representing a game in active development. Team A needs a sprint review. Team B's lead just flagged a critical blocker. Team C is two weeks from a publisher milestone and someone just quit. This is multi-title production, and if nobody warned you it would feel like this, you're not alone.

Managing multiple games simultaneously is one of the hardest skill jumps in game development. Single-title production is hard enough. Multi-title adds a whole different layer of cognitive load, people management complexity, and strategic decision-making that most producers learn by surviving it rather than studying it.

Here's what actually helps.

## Build a Portfolio View Before You Need One

The biggest mistake is managing each title in isolation, then zooming out only when something breaks. By then you're reactive, constantly putting out fires instead of seeing them coming.

You need a portfolio layer sitting above your individual project boards. Your command center. It doesn't track every task. It tracks health.

Your portfolio view should show you, at a glance:

- Current milestone and days to deadline for each title
- Red/yellow/green status for scope, budget, and team morale
- Shared dependencies or shared team members across projects
- Upcoming risk flags (playtests, platform submissions, key personnel travel)

**Notion** works well for lightweight portfolio dashboards. **Confluence** paired with **Jira** if you need tighter integration. Or honestly, a well-structured **Google Sheet** if you're keeping it lean. The tool matters less than updating it every single week without fail.

## Protect Shared Resources Like They're Irreplaceable (Because They Are)

Shared team members are the single biggest source of multi-title chaos. The audio lead who's supposed to be 50% on Game A and 50% on Game B is, in practice, often 80% on whichever project is yelling loudest that week.

The fix isn't a perfect org chart. It's explicit allocation agreements with clear escalation rules.

Write it down. "Alex is available to Game B for no more than 12 hours per week during Q3." When Game A needs Alex for more than that, it goes through you, not through a Slack at 11pm. Track allocation in real time. **Float** is built for this. **Teamwork** handles resource scheduling well too. When someone is consistently over-allocated across projects, that's not a people problem. It's a planning problem you own.

## Run Separate Rhythms, Share One Cadence

Each game gets its own sprint cycle, its own standups, its own retrospectives. Don't collapse these. A Game A problem discussed in a Game B standup wastes everyone's time.

But you also need one shared cadence at the producer level. A weekly portfolio sync works well: 30 minutes, just with leads. Review the dashboard, surface cross-project issues, and make resource tradeoff decisions in that room instead of in hallway conversations.

This keeps each team feeling like their project matters while giving you the visibility to manage tradeoffs fairly.

## Decision Triage: How to Prioritize When Everything Feels Urgent

Not every urgent thing is important, and not every important thing feels urgent.

Use this framework for cross-title decisions:

| Priority | Criteria | Response Time |
|---|---|---|
| P1 | Blocks a milestone, submission, or launch | Same day |
| P2 | Impacts team velocity or morale within the next sprint | Within 48 hours |
| P3 | Important but can be scheduled | Next weekly sync |
| P4 | Nice to have, no current deadline pressure | Backlog review |

When you get a Slack saying "we need to talk about the combat system," that's not automatically P1. Train your leads to label requests before they hit you. It saves enormous mental bandwidth.

## What to Read and Learn Right Now

If you want to go deeper on the systems side:

- **"[The Art of Game Design](https://www.amazon.com/s?k=the+art+of+game+design+jesse+schell+book&tag=contentportfo-20)" by Jesse Schell** won't teach you production directly, but it builds the design literacy that makes you a better partner across titles.
- **"[Agile Game Development](https://www.amazon.com/s?k=agile+game+development+clinton+keith+book&tag=contentportfo-20)" by Clinton Keith** is the closest thing to a textbook for this environment. Practical and honest. The second edition adds [a section on large-scale Agile and live games](https://www.pearson.com/en-us/subject-catalog/p/Keith-Agile-Game-Development-Build-Play-Repeat-2nd-Edition/P200000000362?view=educator).
- **Project Management Professional (PMP) certification** or, more specifically for agile game teams, **the [PMI-ACP](https://www.pmi.org/certifications/agile-acp)** track. PMI says it covers methodologies including Scrum, Lean and Kanban, which transfer well to game production.
- **MasterClass on Game Design by Will Wright** gives you design context that helps you ask smarter scope questions.
- **GDC Vault** hosts [thousands of recorded GDC sessions, with some free and others limited to subscribers](https://gdconf.com/article/head-to-gdc-vault-to-watch-thousands-of-gdc-sessions/). Search by topic to find talks on production at scale.

---

Multi-title production doesn't have to be controlled chaos. It's a learnable discipline built on systems, clear communication, and the willingness to say "that's not a P1" out loud, even when people wish it were. Start with the portfolio view. Protect your shared resources. Build the deputy relationships before you need them. The teams depending on you deserve a producer who can see the whole board, not just the loudest square on it.

## Sources

- [Head to GDC Vault to Watch Thousands of GDC Sessions](https://gdconf.com/article/head-to-gdc-vault-to-watch-thousands-of-gdc-sessions/): GDC Vault has thousands of sessions, some free, others subscriber-only.
- [Agile Certified Practitioner (PMI-ACP) Certification](https://www.pmi.org/certifications/agile-acp): PMI-ACP covers Scrum, Lean, Kanban and other agile methodologies.
- [Agile Game Development: Build, Play, Repeat, 2nd edition (Pearson)](https://www.pearson.com/en-us/subject-catalog/p/Keith-Agile-Game-Development-Build-Play-Repeat-2nd-Edition/P200000000362?view=educator): Second edition adds large-scale Agile and live games coverage.
