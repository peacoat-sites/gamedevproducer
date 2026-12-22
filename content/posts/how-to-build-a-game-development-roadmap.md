---
title: "Game Development Roadmap: How to Build One (With Template)"
date: 2026-06-12T11:58:23.150495+00:00
draft: false
description: "A game development roadmap is a milestone plan from First Playable to Gold. Learn the steps, a template, scope trade-offs and certification timing."
image: "/img/heroes/7964147.jpg"
categories: ["project management"]
tags: ["production planning", "milestones", "launch planning"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "how-to-build-a-game-development-roadmap"
affiliate_disclosure: true
faqs:
  - q: "What is a content roadmap?"
    a: "A content roadmap is the plan for what new content a game releases after launch, and when: seasons, events, updates, new modes and the production work behind each one. It is the central planning document for live-service games, built backward from release dates, and a healthy one shows two or three content beats in production at once."
  - q: "How far out should a game development roadmap go?"
    a: "For most projects, plan in detail for the next three to four months and keep everything beyond that at milestone granularity. If your total production timeline is under 18 months, you can sketch the full arc. Beyond 24 months, detailed long-range planning is mostly fiction."
  - q: "What's the difference between a roadmap and a production schedule?"
    a: "A roadmap defines what you're building and when you'll hit key gates. A production schedule defines who is doing what task on which days. You need both, but they live at different levels of detail and change for different reasons. Don't conflate them or you'll manage by spreadsheet and lose sight of direction."
  - q: "Should I use Agile or a milestone-based approach for my game?"
    a: "Honestly, most successful game teams I've worked with use both. Agile sprints handle day-to-day task management and keep teams moving. Milestone gates handle the bigger directional decisions. The mistake is trying to use pure Scrum all the way to ship, because it creates the illusion of progress without answering whether you're building the right thing."
  - q: "When should I first share the roadmap with my team?"
    a: "Early and often. The roadmap shouldn't be a producer artifact handed down from above. Getting your leads involved in setting milestone definitions and identifying the critical path dramatically improves buy-in and surfaces risks you won't see from a spreadsheet. Even a 30-minute working session with your leads before you finalize anything is worth it."
  - q: "What do I do when the roadmap is clearly wrong but leadership won't adjust it?"
    a: "Document everything. Update your confidence percentages. Make the delta between the current plan and realistic delivery visible in writing, repeatedly. If you're being pressured to maintain a roadmap you know is wrong, that's a project health problem, not a roadmap problem, and your job is to make the risk legible, not to paper over it."
  - q: "How do you write a good roadmap for a video game?"
    a: "Start with three to five milestones, each with a concrete, demonstrable definition such as what a player can do and who signs it off. Attach dates to milestones rather than individual tasks, and map the critical path, team capacity, and fixed external dates like certification windows. Give a target window for ship date until the Vertical Slice proves the game works."
  - q: "What should a game roadmap include?"
    a: "At minimum: major milestones with written definitions, milestone dates, the critical path, a rough capacity map, and known external dependencies such as platform submission deadlines. Leave out individual task assignments, weekly granularity, and speculative features that have not been decided."
  - q: "Does an indie game need every milestone in its roadmap?"
    a: "Usually not. Smaller teams probably do not need every gate, but they do need a shared, written definition of each one they use. For a project under two years, four or five major milestones is enough."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-22T16:00:00Z
---
A game development roadmap is a milestone-based plan that shows where the project is going and how you will know you have arrived: First Playable, Vertical Slice, Alpha, Beta, and Gold, each with a concrete definition, plus the scope decisions, certification windows, and post-launch content plans around them. Most roadmaps fail because they are either dishonestly optimistic or so vague they're useless.

The roadmap problem in game dev is specific and weird. Unlike software products shipping to millions of users with clean analytics and fast feedback loops, games have long creative development cycles, enormous scope uncertainty, and a finish line that keeps moving because "fun" is a design target, not a checkbox. The tools that work great for SaaS sprints don't translate cleanly. Scrum purists will tell you to run two-week sprints and hold your standups and trust the process. What they won't tell you is that a sprint velocity means almost nothing when your lead designer is prototyping a combat system that might get cut in month four.

So let's talk about what actually makes a game development roadmap useful.

## How do you make a game development roadmap?

Build a game development roadmap around a few concrete milestones, attach dates to those milestones instead of tasks, and label each date with how confident you are in it. The steps:

1. **Define four or five milestones.** For a project under two years, use gates such as First Playable, Vertical Slice, Alpha, Beta, and Gold. Write what each one means for your project so it can be shown to a publisher, investor, or playtest group without explanation.
2. **Put the biggest risks first.** Ask what three things are most likely to kill the project, and answer them before the Vertical Slice.
3. **Add the planning basics.** Record the critical path, a rough capacity map of people and disciplines, and immovable external dependencies such as certification windows and demo dates.
4. **Attach confidence and trade-offs to dates.** Give firm dates for the next quarter, ranges for the two after, and themes beyond that. Note which scope gives way if a date slips.
5. **Hold off on a ship date.** Give a target window until the Vertical Slice shows the game works.
6. **Schedule backward from certification.** Plan from the submission date, not the store date.
7. **Review at least monthly.** Do it more often in pre-production.

The template below turns these steps into a table you can copy.

## Start with milestones, not tasks

The first mistake most new producers make is building a roadmap that's really just a massive backlog sorted by date. That's a schedule. Not a roadmap. A roadmap answers a different question: *where are we going, and how will we know we've arrived?*

For game development, milestones are the answer. Specific, demonstrable milestones. Not "complete combat" but "player can attack, dodge, and die with final placeholder animations, reviewed and signed off by creative director." The difference matters enormously when you're three months in and someone's debating whether combat is "done enough" to move on.

The industry has fairly standard milestone gates: First Playable, Vertical Slice, Alpha, Beta, Gold. But the definitions vary wildly between studios, and if you're building a roadmap for an indie project or a smaller team, you probably don't need all of them. What you do need is a shared understanding of what each gate means *for your specific project*. Write that definition down, ideally in a real [milestone document](/posts/how-to-write-a-game-production-milestone-document/), and make it concrete. It's common for two senior developers to hold completely different mental models of what "Alpha" means, and neither is wrong by generic industry standards. They are just building different things in their heads.

Define no more than four or five major milestones for a project under two years. Each one should be something you can put in front of a publisher, investor, or even just a fresh playtest group and have them understand the state of the game without you explaining it. If you need to explain why something counts as a milestone, it probably doesn't.

{{< take >}}
My rule is that every date comes with a confidence level and a named scope trade-off. I give firm dates for the next quarter, ranges for the two after that, and only themes beyond that. When a stakeholder needs a fixed date, I agree to it and put in writing, at that moment, which scope gives way if things slip. Then the conversation is about what we cut rather than whether the date was a lie.
{{< /take >}}

## The Vertical Slice is doing a lot of heavy lifting

The Vertical Slice milestone deserves extra attention here because it's where most roadmaps silently fail.

![A winding road map with milestone flags crossing small game worlds](/img/heroes/z2-how-to-build-a-game-development-roadmap.jpg)

The Vertical Slice is supposed to be a representative slice of your finished game: one level, one encounter, one complete loop, built to near-shipping quality. The point is to prove the concept before you commit to full production. What often happens is that the Vertical Slice becomes a showcase artifact built by your best people under crunch, completely disconnected from the [production pipeline](/posts/what-is-a-game-production-pipeline/) the rest of the team will use. Then Full Production starts and everything slows to a crawl because nobody built the actual systems during the VS, they built the *impression* of the systems.

Producers approach this very differently. Some skip a formal VS entirely in favor of aggressive prototyping phases where the team is explicitly allowed to throw things away. Others treat the VS as a systems test, not a visual quality test. The specific approach matters less than the intent: use the pre-production phase to answer your highest-risk questions, not to build something impressive.

When you're plotting this milestone on your roadmap, ask yourself: what are the three things most likely to kill this project? Put those in front of the VS. If the core loop is risky, prototype it first. If the tech is risky, prove the tech. Don't build the UI before you know whether the core mechanic is fun.

## Building the actual roadmap document

Okay, practically speaking. Here's a sensible way to approach this.

Start in whatever tool your team will actually look at. Notion, Confluence, even a shared Google Doc works better than a beautifully formatted document in a tool nobody opens. Hacknplan is built specifically for game dev and is solid for studios that want game-specific task tracking. Productboard works if you're managing a more complex stakeholder situation. For most indie teams, an honest Notion database with a timeline view is completely sufficient.

Your roadmap document should contain, at minimum:

The major milestones with their concrete definitions. Dates attached to milestones, not to individual tasks (you'll move tasks constantly; you move milestone dates rarely and deliberately). The critical path: which features or systems have to be done before other things can start? A rough capacity map: how many people are on the project, in what disciplines, and for how long? Any known external dependencies: hardware certification windows, platform submission deadlines, convention demo dates that are immovable.

What the roadmap should *not* contain at this level: individual task assignments, daily or weekly granularity, speculative features without a decision made, or a final ship date before you've completed your Vertical Slice. That last one is uncomfortable when publishers or bosses want a date. The honest answer is that you can give a target window, but committing to a specific ship date before you know your game works is how you end up in a death march.

To turn milestones into dates quickly, the [game development schedule planner](/game-development-schedule-planner/) builds phases, milestone gates, buffer and platform deadlines from a target launch date, and exports them to your calendar.

## Game development roadmap template

Copy this structure into whatever tool your team uses. Each row is a milestone gate, and the exit criteria are what make it a roadmap rather than a wish list. The order follows the usual path from concept to launch; the right duration for each phase depends on your scope and team, so set dates only after the vertical slice tells you how fast the team really works.

| Milestone | Goal | Exit criteria (done means) | Key decision at the gate |
| --- | --- | --- | --- |
| Concept | Agree what the game is | One-page pitch, target platforms, audience, rough budget range | Is this worth prototyping? |
| Prototype | Prove the core loop is fun | Playable loop tested with people outside the team | Keep, change or kill the core idea |
| Vertical slice | Prove you can make it at final quality | One short section at shipping quality, measured production speed | Lock scope, team size and target window |
| Production | Build the content and features | Feature-complete and content-complete builds on schedule | What to cut if the schedule slips |
| Alpha | Everything in, nothing polished | All features playable end to end | Begin the bug-fixing and balance phase |
| Beta | Stable and content-locked | No new features; bug count trending down | Is the build ready for certification? |
| Certification and gold | Pass platform requirements | Platform submissions passed, release build approved | Final launch date |
| Launch and live | Ship and support | Day-one patch, first post-launch update in production | Content roadmap for the first seasons |

For the certification row, the [console certification checklist](/console-certification-checklist/) lists what platform holders test, and the [schedule planner](/game-development-schedule-planner/) turns these gates into dates.

## Scope: the conversation nobody wants to have

Strong producers tend to develop a habit that could be called aggressive scope interrogation. You question everything on the list, repeatedly, throughout the project. Not because you're trying to make a smaller game, but because you're trying to ship a *finished* game.

The research on this is genuinely mixed. Some designers argue that constraints breed creativity and a tight scope forces better design decisions. Others, particularly on bigger systemic games like RPGs or sims, argue you need generous scope to find the fun through iteration. Both are true in different contexts. Scope management is more about *when* you cut than *how much* you cut.

The roadmap is your tool for making scope decisions visible. When someone wants to add a feature, the question isn't "is this a good idea?" The question is: "which milestone does this fall before, and what does it push out?" Making the tradeoff explicit changes the conversation. Feature requests often evaporate the moment a developer has to say out loud which other thing they're willing to delay.

Two books are worth reading on this. "[The Art of Game Design](https://www.amazon.com/s?k=the+art+of+game+design+jesse+schell+book&tag=contentportfo-20)" by Jesse Schell covers design decision-making in ways that directly inform scope conversations. For the production and business side, "[Blood, Sweat, and Pixels](https://www.amazon.com/s?k=blood+sweat+and+pixels+jason+schreier+book&tag=contentportfo-20)" by Jason Schreier is required reading. Not as a how-to, but because it documents, with brutal specificity, what happens when scope and roadmap discipline break down.

{{< ib "decide" />}}

## Content roadmaps: planning what ships after launch

A content roadmap is the plan for what new content a game releases after launch, and when: seasons, events, updates, new modes, and the production work behind each one. It is the central planning document for live-service games, and increasingly for premium games that ship post-launch updates or DLC.

It differs from a development roadmap in three ways:

- **It runs on a fixed cadence.** A season or major update ships on a date players can see coming, so the content roadmap is built backward from release dates rather than forward from features.
- **It is staggered.** While one season is live, the next is in final production and the one after that is in pre-production. A healthy content roadmap shows two or three beats in flight at once.
- **It often has a public version.** Many live games publish a simplified roadmap to set player expectations. Keep the internal version, with real confidence levels and dependencies, separate from the public one, and only publish what you are confident you can ship.

A useful rule for launch: have your first season finished and the second in production before day one. The cadence you promise at launch is the one players will hold you to. The full approach is in [how to plan a games-as-a-service roadmap](/posts/how-to-plan-a-games-as-a-service-roadmap/).

## The endgame: code lock, cert, and going gold

There's one stretch of the roadmap worth calling out on its own, because it runs on someone else's clock: the path from code lock to a shipping build. On console especially, "launch" is not the real deadline. Certification is, and it sits weeks earlier.

The back end of the schedule usually runs in this order:

- **Feature complete / code complete.** Everything intended is in and building; no new systems after this point.
- **The locks.** Larger teams lock in stages to stabilize: art lock, audio lock, design lock. A locked department stops producing new content and only fixes and tunes. The last of these, content lock, is the bridge to certification.
- **Code lock (hard lock).** Only critical, cert-blocking fixes go in, because every change is now a risk to a build you are about to submit.
- **Release candidate / candidate master.** The build you actually submit.
- **Certification.** The platform holders test your build against their technical and policy requirements. Sony's requirements are the TRC, Microsoft's are the Xbox Requirements (XR, formerly TCR), and Nintendo's submission testing is known as Lotcheck.
- **Gold master.** The approved build, locked for distribution. Going gold means certification passed.

The reason this belongs on the roadmap and not just in a QA plan is the calendar cost. Certification review commonly runs one to four weeks per submission, and roughly six to ten weeks per platform from first submission to approval once resubmissions are counted. First submissions frequently come back with issues, so it's reasonable to budget two to three rounds per platform, with each rejection adding a few weeks to fix, rebuild, regression-test, and resubmit. On a multi-platform launch, those windows stack.

The practical implication is straightforward: schedule backward from the certification submission date rather than the store date, and set code lock earlier than the team expects to need it. Placing the cert window on the roadmap early, and treating it as fixed, lets the final stretch of production plan around it instead of colliding with it.

## Living with uncertainty without lying to yourself

Your roadmap is a hypothesis. The moment you treat it as a commitment, it starts killing your project. This sounds obvious but the pressure comes from everywhere: publishers want dates, team members want clarity, you want to believe you know what you're doing. The answer isn't a more detailed roadmap. It's a more honest conversation about confidence levels.

One practice worth adopting is explicitly labeling each milestone with a confidence percentage. Not "the game ships in Q3 2026" but "we're targeting Q3 2026, currently 60% confident." That number forces a conversation. When it drops, something's wrong. When it rises, you've de-risked something real. It sounds soft but it's actually more rigorous than a clean date, because it acknowledges what you actually know.

Update your roadmap in a regular cadence, at least monthly, more often if you're in pre-production. Treat updates as a ritual, not a crisis response. If your roadmap only changes when something goes catastrophically wrong, you've lost the plot.

## Sources

- [Game development process and milestone gates (GDKeys)](https://gdkeys.com/game-development-process/)
- [Certification and submission testing: TRC, TCR, and Lotcheck (Kudos QA)](https://www.kudosqa.com/services/certification-submission-testing)

*Photo: [Felicity Tai](https://www.pexels.com/@felicity-tai) via Pexels*
