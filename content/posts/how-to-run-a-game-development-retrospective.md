---
title: "Run Better Game Retrospectives: A Dev Team's Guide"
date: 2026-05-26T15:52:35.566788+00:00
draft: false
description: "Learn how to run a game development retrospective that boosts team performance, uncovers key lessons, and helps your studio ship better games faster."
image: "/img/heroes/13907429.jpg"
categories: ["pm frameworks"]
tags: ["postmortems", "agile methods"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "how-to-run-a-game-development-retrospective"
affiliate_disclosure: true
faqs:
 - q: "How often should game dev teams run retrospectives?"
   a: "Every sprint, which is typically every one to two weeks. If you're not running sprints, run a retro at the end of every major milestone: alpha, beta, content complete, ship. Don't wait until the full project post-mortem. By then the details have faded and the lessons are too late to apply."
 - q: "What if my team doesn't want to participate or stays silent?"
   a: "Silent retros almost always signal a safety problem, not a format problem. Try running an anonymous version first using a tool like EasyRetro where cards are posted without names. This often surfaces issues that people were afraid to raise publicly. If anonymity doesn't help, you need a direct conversation with the team outside the retro context to understand what's blocking honesty."
 - q: "Should the project lead or director attend the retrospective?"
   a: "This is genuinely tricky. Senior presence can suppress honest feedback. I've found a useful middle path: the direct lead attends but explicitly participates as a team member, not an evaluator. More senior directors generally shouldn't attend sprint retros. They can review summarized outputs afterward. The team needs a space to talk about process without feeling watched."
 - q: "How do you handle retros for crunch periods or post-crunch?"
   a: "Run them, but adjust. Post-crunch retros need more time, maybe 90 minutes, and the Mad/Sad/Glad format works better than a process-focused one. People need to process the emotional reality before they can think clearly about systemic fixes. Acknowledge the crunch directly and specifically before jumping into what to change next time."
 - q: "How long should a project post-mortem take vs a sprint retro?"
   a: "Sprint retro: 60 minutes max. Milestone retro: 90 minutes to 2 hours. Full project post-mortem: this can take a half day done properly, especially for projects over a year long. For post-mortems I recommend a timeline exercise where the team reconstructs major events from memory before analysis. It surfaces things that no one person remembered alone and builds a shared understanding of what actually happened."
 - q: "What is a game development retrospective?"
   a: "A game development retrospective is a structured team meeting held at the end of a sprint, milestone, or project to review what worked, what didn't, and what to change. It ends with a small number of action items that each have an owner and a deadline. The goal is continuous improvement in how the team builds the game, not blame."
 - q: "What is the difference between a retrospective and a post-mortem in game development?"
   a: "A retrospective is a recurring meeting, usually at the end of each sprint or milestone, focused on adjusting how the team works going forward. A post-mortem looks back at a whole project or release to document what went right and wrong. Both use similar techniques, but retros drive short-term process changes while post-mortems capture lessons for future projects."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-21T19:00:00Z
---
A game development retrospective is a time-boxed meeting where the team reviews how it worked during a sprint, milestone, or project, picks a few specific problems, and commits to owned action items. To run one well, build psychological safety first, keep it to 60 to 90 minutes, use a format like 4Ls, and track every action item in your project management tool. Too many retros end up as group therapy sessions where the team vents, someone fills a board with [sticky notes](https://www.amazon.com/s?k=sticky+notes+pack&tag=contentportfo-20), and nothing actually changes. The problem usually isn't the format. It's that producers treat retros as a ceremony to complete rather than a tool to use. A good retro can be the single most valuable hour of your sprint, and a bad one actively damages trust. Here's how to run one that does real work.

## Why Most Game Dev Retros Fail Before They Start

The research on retrospective effectiveness is genuinely mixed. Some [agile literature](/posts/agile-game-development-what-actually-works-in-practice/) swears by them, while post-mortems from shipped games often reveal that teams held regular retros and still walked into the same walls.

When retros fail, the cause is almost always psychological safety, not format. If your team believes that naming a problem will embarrass someone senior, they'll say nothing meaningful. Say the lead designer is in the room and everyone knows she hates feedback on the pipeline. The retro becomes theater.

The GDC post-mortem tradition actually exposed this pattern decades ago. Studios would publish "what went wrong" lists that were suspiciously vague, full of phrases like "communication issues" and "[scope creep](/posts/scope-creep-prevention-in-game-development/)" without naming the decisions that caused them. The same happens inside teams that don't feel safe being honest.

Before you choose a format or book a room, ask yourself honestly: does your team trust that raising a real problem won't get them labeled as a complainer? If the answer is no, fix that first.

## The Setup That Actually Matters

The [Scrum Guide](https://scrumguides.org/scrum-guide.html) sets the sprint retrospective timebox at a maximum of three hours for a one-month sprint, so keep yours time-boxed at 60 minutes for a two-week sprint. 90 minutes if you're closing out a full milestone. More than that and attention collapses. Schedule it within 48 hours of the sprint ending, not a week later when context has faded.

Get the right people in the room. For a small indie team that's everyone. For a larger project, run discipline-specific retros (design, engineering, art) and then a leads retro. Mixing 20 people into one session produces a handful of brave voices and a lot of nodding.

Use a dedicated tool. **EasyRetro** and **Parabol** both work well for remote teams. Both let people add items asynchronously before the meeting so quieter team members aren't steamrolled by faster talkers. For in-person sessions, a physical board with color-coded sticky notes still works well if your team is 10 or fewer.

## Choosing a Format That Fits Your Team's Current Needs

| Format | Best For | Watch Out |
|---|---|---|
| Start / Stop / Continue | New teams, first 3-4 retros | Gets repetitive; low specificity |
| 4Ls (Liked, Learned, Lacked, Longed For) | Mid-project reflection, mid-size teams | "Longed For" can turn into wishlist complaints |
| Mad / Sad / Glad | Teams processing a rough sprint | Can get emotional; needs a skilled facilitator |
| Timeline Retro | End of milestone or full project | Time-intensive; great for root cause analysis |
| Sailboat / Speedboat | Quarterly or quarterly goals retro | Works beautifully for strategic reflection |

The classic Start/Stop/Continue is fine for teams new to retros. But it gets stale fast, and "continue doing good stuff" is rarely actionable.

Here are common formats and when they work:

| Format | Best For | Watch Out |
|---|---|---|
| Start / Stop / Continue | New teams, first 3-4 retros | Gets repetitive; low specificity |
| 4Ls (Liked, Learned, Lacked, Longed For) | Mid-project reflection, mid-size teams | "Longed For" can turn into wishlist complaints |
| Mad / Sad / Glad | Teams processing a rough sprint | Can get emotional; needs a skilled facilitator |
| Timeline Retro | End of milestone or full project | Time-intensive; great for root cause analysis |
| Sailboat / Speedboat | Quarterly or quarterly goals retro | Works beautifully for strategic reflection |

For most sprint-level game dev retros, **4Ls** is a good default. It forces more nuance than Start/Stop/Continue and the "Learned" column is especially valuable for game teams dealing with constant technical unknowns.

{{< ib "decide" />}}

## Running the Session Step by Step

{{< ib "steps" >}}
1. **Open with the Prime Directive (2 minutes).** Read the Prime Directive written by Norm Kerth aloud: "Regardless of what we discover, we understand and truly believe that everyone did the best job they could, given what they knew at the time, their skills and abilities, the resources available, and the situation at hand." This isn't fluff. It sets tone.

2. **Individual reflection, silent writing (8 minutes).** Everyone adds cards to the board simultaneously. No talking. This prevents groupthink and gives introverts equal voice.

3. **Read and cluster (10 minutes).** Read cards aloud without commentary. Group similar themes. Don't debate yet.

4. **Dot vote on themes (3 minutes).** Each person gets 5 votes. They can stack votes on one issue. The top 3 clusters get discussed.

5. **Discussion on top items (30 minutes).** Go deep on 3 things, not shallow on 12. Ask "why did this happen" at least twice before jumping to solutions.

6. **Action items with owners and due dates (7 minutes).** Every action item needs one named owner and a deadline. "We should improve our bug triage process" is not an action item. "Maria will draft a new bug priority rubric by Tuesday" is.

7. **Close with appreciations (5 minutes).** One specific callout per person if time allows. Specific, not generic. "Thanks for covering the build break at 11pm on Thursday" lands better than "thanks for working hard."
{{< /ib >}}

## Turning Retro Output Into Real Change

This is where most teams drop the ball. You collect action items, put them in a doc or a Notion page, and never look at them again.

The fix is brutally simple: open every retro by reviewing the action items from the last one. What got done? What didn't? If the same item appears three retros in a row with no progress, that item isn't an action item. It's a systemic problem that needs a different kind of intervention, a conversation with leadership, a tool change, a headcount decision.

Track your retro action items inside your actual project management system, not a separate doc. If your team uses **Jira**, **Shortcut**, or **Linear**, retro tasks should live there. Visibility creates accountability.

Morale tends to improve quickly when you do this consistently, not because the problems disappear immediately, but because people see that raising an issue actually leads to something. That feedback loop is the whole point.

## Tools Worth Having in Your Producer Toolkit

**Project Management:**
- **Shortcut** (formerly Clubhouse) is excellent for game dev teams that need sprint tracking without Jira's overhead
- **Hack 'n' Plan** is built specifically for game development and worth evaluating
- **Linear** is fast and opinionated, great for small indie teams

**Retrospective Tools:**
- **EasyRetro**: simple, free tier available, solid for remote teams
- **Parabol**: open source, integrates with Jira and GitHub, has good async support
- **FunRetro**: lightweight, gets out of your way

**Books worth reading:**
- *[Agile Game Development](https://www.amazon.com/s?k=agile+game+development+clinton+keith+book&tag=contentportfo-20)* by Clinton Keith is the definitive text for applying agile to game dev specifically
- *The Retrospective Handbook* by Patrick Kua is short, practical, and worth reading in a single afternoon
- *The Game Production Handbook* by Heather Maxwell Chandler is dense but comprehensive

**Courses:**
- Clinton Keith's courses on LinkedIn Learning translate his book into practical walkthroughs
- The Game Production Masterclass series on Udemy has solid content for producers new to agile ceremonies

The teams that get the most out of retrospectives aren't the ones with the fanciest process. They're the ones where running a retro is treated as seriously as a sprint review or a milestone build. The ceremony matters less than the commitment: we are going to look honestly at how we work, and we're going to actually change something. One small, specific, owned action item per retro, applied consistently, compounds over the life of a project into something that genuinely ships better games.

## Sources

- [The 2020 Scrum Guide](https://scrumguides.org/scrum-guide.html): Sprint retrospective purpose and three-hour maximum for one-month sprints.
- [GitHub - ParabolInc/parabol](https://github.com/parabolinc/parabol): Parabol retrospective features and Jira and GitHub integrations.

*Photo: [Quyn Phạm](https://www.pexels.com/@quyn-ph-m-255082234) via Pexels*
