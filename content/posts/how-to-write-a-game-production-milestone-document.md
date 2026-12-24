---
title: "Create Game Milestones Your Team Will Actually Track"
date: 2026-05-22T02:14:04.189083+00:00
draft: false
description: "Learn how to write a game production milestone document with clear goals, deliverables, and timelines to keep your development team on track and on budget."
image: "/img/heroes/7580999.jpg"
categories: ["pm frameworks"]
tags: ["milestones", "documentation"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "how-to-write-a-game-production-milestone-document"
affiliate_disclosure: true
faqs:
 - q: "Should a milestone document include exact asset counts and feature lists?"
   a: "Include them when the numbers affect the timeline or platform constraints, such as a stated number of enemy types or a specific memory budget. Leave out counts that do not influence any decision."
 - q: "Is one master milestone document enough, or does each milestone need its own?"
   a: "A single document updated for each milestone can work for a small team. Larger studios, or projects with external parties such as publishers or certification boards, are better served by a separate document per milestone that can be referenced on its own."
 - q: "How long should a milestone document be?"
   a: "Long enough to eliminate ambiguity, short enough that people actually read it. In practice, a well-written milestone document for a single milestone is usually 1 to 3 pages. If you're writing a full project milestone plan covering all major checkpoints from concept to ship, 8 to 15 pages is normal. The length problem I see most often is the opposite of what you'd expect: documents are too short, not too long, because producers skip the acceptance criteria section."
 - q: "What's the difference between a milestone document and a GDD?"
   a: "Completely different artifacts. A Game Design Document describes what the game is and how it works. A milestone document describes what evidence you'll produce by a specific date to demonstrate that development is on track. The GDD is a design reference. The milestone document is a production contract. You need both."
 - q: "Should the development team see the milestone document?"
   a: "Yes, always. I've encountered studios where milestone documents were treated as publisher-facing artifacts that the team wasn't shown. This is almost always a sign that leadership doesn't trust the team with business information, and it creates the exact misalignment that milestone documents are supposed to prevent. The team needs to know what 'done' means so they can make good daily decisions about priority and scope."
 - q: "How do you handle milestone documents when you're using Agile or Scrum?"
   a: "Milestones and sprints operate at different time scales and serve different purposes, so they're not in conflict. Sprints manage two-week execution cycles. Milestones manage 6 to 16 week strategic objectives. In practice, I map milestones to groups of sprints, write the milestone document first to define the outcomes, and then let the sprint planning process figure out how to get there. The acceptance criteria from your milestone document become useful reference points during sprint reviews when you're asking: are we moving toward this thing?"
 - q: "What happens when you can't hit a milestone?"
   a: "You communicate early, document the gap formally, and revise with a recovery plan attached. Never let a milestone slip quietly. The moment you know a milestone is at risk, that information goes to every stakeholder immediately, along with a revised date and a clear account of what changed and why. Publishers and investors can usually absorb a delay. What they can't absorb is finding out about it on the day the milestone was due."
 - q: "What are game milestones?"
   a: "Game milestones are agreed checkpoints in a development schedule, each tied to specific deliverables and acceptance criteria. They show whether a project is on track and often trigger reviews, approvals or, in publisher deals, payments. Common examples are proof of concept, vertical slice, alpha, beta and gold."
 - q: "What should a game development checklist include for a milestone?"
   a: "Start with the milestone's goal, then list deliverables, acceptance criteria, known exclusions, dependencies and risks, and the sign-off process. Each item should be something a reviewer can mark as met or not met. If an item can't be checked yes or no, rewrite it."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-21T19:00:00Z
---

Game milestones are agreed checkpoints in development, each with a clear definition of what must be true for it to count as done. A milestone document writes that agreement down: the goal, the deliverables, the acceptance criteria, and what happens if you hit or miss it. Many milestone documents are basically vibes dressed up in a table. A date. A vague deliverable name like "Alpha Build Ready." Maybe a sign-off field that nobody fills in. Then everyone proceeds to have completely different ideas about what "Alpha" actually means. Months later, the publisher's furious, the team's demoralized, and the [post-mortem](/posts/how-to-run-a-game-development-retrospective/) will diplomatically describe it as "misaligned expectations." It's avoidable, and a well-written milestone document is one of the cheapest insurance policies in game development. Almost nobody writes one well.

## What a Milestone Document Actually Is (And What It Isn't)

A milestone document is not a schedule. It's not a Gantt chart. It's not a sprint plan. It's a shared agreement between everyone with skin in the game, your publisher, investors, leadership, development team, about what "done" looks like at a specific point and what happens when you hit it or miss it.

Here's why that distinction matters: lots of producers create milestone documents by reverse-engineering their task list. They look at what the team's working on, draw a line at a date, and label it. That's a schedule pretending to be a milestone. A real one starts from outcomes. What does this game need to demonstrate to prove it's on track? What's the minimum viable evidence of that?

The funding model changes the stakes. Publisher-funded projects often have contractual milestones that correspond to payment instalments, which adds legal teeth to every deliverable. Indie projects have more flexibility but less external accountability. That means milestone documents serve different functions, but they're equally critical either way, they force the hard conversations before the deadline, not during it.

{{< download file="/downloads/game-milestone-document-template.docx" title="Milestone definition document template" desc="Word template for a single milestone: plain-language description, deliverables with acceptance criteria, exit criteria, out of scope, dependencies and sign-off." format="Word (.docx)" >}}

## The Core Components Every Milestone Document Needs

Good milestone documents tend to share the same structure across genres and team sizes. Here's what they include.

**A plain-language milestone description.** One paragraph, no jargon, readable by someone outside the team. "By November 15th, the game's core combat loop will be playable from start to a win state in one representative level, without programmer intervention." That's a milestone description. "Combat Alpha" is not.

**Explicit acceptance criteria.** This is the piece almost everyone skips and everyone regrets skipping. Acceptance criteria are specific, testable conditions that must be true for the milestone to count as met. Not "the game is fun" but "a first-time player can complete the tutorial level in under 12 minutes without external guidance." As a rough planning assumption, aim for 5 to 10 per milestone, written so they're falsifiable. If you can't point at it and say yes or no, it's not an acceptance criterion.

**Known exclusions.** What's explicitly out of scope? If audio is placeholder, say it. If multiplayer isn't being tested, say it. This protects your team from [scope creep](/posts/scope-creep-prevention-in-game-development/) and protects you from a publisher reviewer who shows up and starts filing bugs against systems you never intended to demonstrate.

**Dependencies and risks.** What has to be true for this milestone to happen? Third-party SDK approvals. Licensed IP sign-off. Hardware certification timelines. Risks aren't admissions of failure, they're proof you've thought things through. A producer who has allowed for platform certification, using a rough planning assumption of several weeks per submission round, is more trustworthy than one who hasn't mentioned it.

**Sign-off process.** Who reviews it, how, by when, and what happens if there's a dispute. Even a small indie team benefits from writing this down.

## Build Information, Test Matrix and Known Issues for a Milestone Review

A milestone document is more useful months later if it records exactly what was delivered and how it was checked. Three additions make that possible.

### Build information

Record the specific commit hash or tag the milestone was delivered from, and note the build server if one was used. Someone will eventually ask what was in the build shown at a conference or review. Without a recorded reference, nobody can recreate it.

### Test matrix

List the platforms, configurations and devices the milestone was actually validated on. A line such as "Tested on Windows 10 and 11 with named CPU and GPU minimums and DirectX 12" is useful. "Fully tested" is not. The more specific the matrix, the less room there is for a dispute about whether the milestone was really met.

### Known issues

Write down issues that exist at sign-off but did not block the milestone. For example, a memory leak that only affects certain GPUs can be listed with a note that it is being addressed after the milestone. This is transparency, not an excuse. It stops reviewers from treating a known problem as a surprise and shows the team has the issue under control.

### Scope by discipline

When listing what is included, split it by discipline: design, engineering, art, audio, narrative and QA. Name concrete content where it matters, such as which playable characters or how many dungeons are in an alpha. The aim is that someone who missed every meeting can still understand what the milestone contains.

## How to Write Acceptance Criteria That Actually Work

This is the step-by-step part because it's both the hardest skill to develop and the highest-impact one.

1. **Start with the goal, not the feature.** What does this milestone need to prove? Write that in one sentence before you touch a single criterion.

2. **Use the [Given/When/Then format](https://cucumber.io/docs/gherkin/reference/) borrowed from software QA.** "Given a new player with no prior exposure to the game, when they load a fresh save, then they should be able to find their way to the first combat encounter without accessing a help menu." This format forces specificity.

3. **Assign a measurable threshold wherever possible.** Frame rates. Load times. Player test session lengths. Bug counts by severity. Numbers beat adjectives every time. "Stable performance" is an adjective. "Maintains 60fps on target hardware under normal gameplay conditions with fewer than 3 crashes per 2-hour session" is a threshold.

4. **Run each criterion through this test: could two reasonable people disagree about whether this is met?** If yes, rewrite it. The goal is criteria a reviewer you've never met could evaluate independently.

5. **Get the team to draft them, not just you.** Programmers and designers will catch gaps you'll miss. This also builds team ownership of the milestone, which matters when the sprint before delivery gets brutal.

6. **Cap the list.** As a rule of thumb, more than 12 criteria per milestone suggests you're either defining something too large or drifting into task management. Trim to essentials.

## Writing Acceptance Criteria for Controller Support, Network Stability and Polish

Sorting criteria into categories helps make sure nothing is missed. Four groups cover most milestones:

- **Functionality:** do the features work?
- **Performance:** frame rate targets, load time maximums, memory footprints.
- **Polish:** animation completeness, UI responsiveness, visual finish.
- **Quality assurance:** which platforms were tested and what bug severity threshold must be met.

### Controller support

"Controller support implemented" cannot be checked. A testable version reads: all gameplay, menu navigation and cutscene skipping work with standard Xbox and PlayStation controllers, on-screen button prompts match the controller in use, and no gamepad input drops occur on any of three test units during 2-hour play sessions.

### Network stability

For a multiplayer milestone, tie each criterion to something that can be measured, such as matchmaking time with a stated number of simultaneous players, server uptime across a stress test, or no disconnections during a continuous play session of a set length. State the numbers your project actually needs and the conditions they are measured under.

### Subjective areas like polish

Make them as objective as possible. "The menu looks polished" becomes: all menu buttons have hover states, all text fits within UI bounds at 1080p and 4K, and menu transitions complete in under 300ms. The question to ask is whether a reviewer could mark it met or not met without needing to ask what the author meant.

### Counts and numbers

Include asset or feature counts when they affect the timeline or platform constraints. "40 unique enemy types implemented and animated" is more useful than "all enemy types ready." Skip numbers that do not influence any decision.

## Common Milestone Types in Game Development

| Milestone | Typical Purpose | Key Things to Prove |
|---|---|---|
| Proof of Concept | Validate core mechanic | The central idea works and is fun to interact with |
| Vertical Slice | Demonstrate full game experience in miniature | Art direction, core loop, and tech all working in concert |
| Alpha | Feature complete, content incomplete | All systems are in and functional; known bugs acceptable |
| Beta | Content complete, polish incomplete | Full game is playable; focus shifts to stability and balance |
| Gold / Release Candidate | Ship-ready | All acceptance criteria met; certification requirements satisfied |

These definitions are contested, and [the meaning of a vertical slice and its acceptance criteria vary by studio and game type](https://vfs.edu/news/game-development-pipeline-from-first-idea-to-launch-and-beyond). "Alpha" especially means radically different things at different studios. The table reflects common usage, such as [beta meaning all content is in and the focus is on bug fixes, balancing and optimization](https://gameworldobserver.com/2023/11/22/game-production-stages-prototype-alpha-beta-ship-tim-cain), but your milestone document should always include a one-paragraph definition of what the term means at your studio, for your project, right now.

## Tools That Make This Easier

You don't need specialized software to write a good milestone document, but certain tools make it significantly faster and more collaborative. [Notion](https://www.notion.so/) is excellent for this because it lets you embed tables, link to sprint boards, and comment inline without losing version history. If you're already in Atlassian's ecosystem, [Confluence](https://www.atlassian.com/software/confluence) paired with [Jira](https://www.atlassian.com/software/jira) epics gives you traceability from milestone criteria down to individual tickets.

For deeper grounding, Heather Maxwell Chandler's *[The Game Production Handbook](https://www.amazon.com/s?k=the+game+production+handbook+heather+maxwell+chandler&tag=contentportfo-20)* remains genuinely practical for milestone planning in a publisher context. For applied examples, the production-focused sessions on [GDC Vault](https://gdcvault.com/), many of them free, show how real teams planned, and missed, milestones on shipped projects. For tracking your own work and milestone prep, [Todoist](https://todoist.com/) or [Linear](https://linear.app/) handle personal production task management without the overhead of enterprise tools.


## Before Review: Checklist, Sign-Off Notes and Updating After a Slip

### Pre-review checklist

Run these checks before sending the document out:

- **Clarity:** can someone who skipped the daily standups understand the scope from the document alone?
- **Testability:** can each acceptance criterion be measured and proven? If the answer is "maybe," rewrite it.
- **Completeness:** is every feature discussed in sprint planning either listed in scope or listed as deferred?
- **Sign-off readiness:** have the leads who will sign (engineering, art, QA) read the criteria and agreed the targets are realistic? A lead who is surprised by a criterion is a sign to revise before the milestone, not after.
- **Timeline:** is there a specific date, such as "September 28" rather than "end of Q3," and are dependencies flagged early enough?
- **Assumptions:** what is assumed to go smoothly? List the three biggest risks and how each is being handled.

### Recording sign-off

Sign-off works best with initials, a date and an optional one-line caveat. "Approved, with note that shader optimization is ongoing but frame rate targets are met on the specified hardware" tells later readers the work is accepted without implying that nothing remains.

### If the milestone slips

Do not rewrite the document from scratch. Update it to show what shipped and what slipped, add the new delivery date, move deferred work into the next milestone document, and note why the slip happened. That record becomes valuable input for a postmortem.

### Keep it findable

Store the document in a shared place that is linked from the project management tool, such as a wiki page or shared doc. A milestone document buried in chat or email will not be found when it is needed.

## Sources

- [Gherkin Reference (Cucumber)](https://cucumber.io/docs/gherkin/reference/): Given/When/Then steps: initial context and expected outcome.
- [Game Development Pipeline: From First Idea to Launch and Beyond (VFS)](https://vfs.edu/news/game-development-pipeline-from-first-idea-to-launch-and-beyond): Vertical slice and milestone definitions vary by studio.
- [9 stages of game production according to Tim Cain](https://gameworldobserver.com/2023/11/22/game-production-stages-prototype-alpha-beta-ship-tim-cain): Beta described as content complete, focused on fixes and balancing.
