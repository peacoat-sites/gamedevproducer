---
title: "Onboard Live Game Developers Without Breaking Your Sprint"
date: 2026-05-26T06:45:30.142207+00:00
draft: false
description: "Discover proven ways to onboard new team members onto a live game without disrupting updates, player experience, or existing development."
image: "/img/heroes/8550657.jpg"
categories: ["team psychology"]
tags: ["live service", "team management"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "onboarding-new-team-members-on-a-live-game-project"
affiliate_disclosure: true
faqs:
 - q: "How long should onboarding realistically take on a live game?"
   a: "Plan for 90 days before someone is fully independent on a live title. On a greenfield project you might get there in 45. Live games have too many invisible dependencies and undocumented decisions. Anyone who claims they're 'fully up to speed' in three weeks on a live game either has exceptional prior context or doesn't know what they don't know yet."
 - q: "What do I do if the new hire's first week overlaps with a major release?"
   a: "Don't cancel onboarding, but do adjust it. Have them shadow the release process closely. This is actually some of the best real-world context you can give them. Just be explicit: 'This week is unusual, here's why, here's what you're watching for.' Then debrief with them afterward. That single release, with commentary, teaches more than two weeks of documentation review."
 - q: "Should I give a new hire access to all our internal tools immediately?"
   a: "Yes, with one caveat: access without context is how accidents happen. Give them read access to everything from day one. Hold write access to production systems until they've completed a supervised walkthrough of the relevant process. This isn't distrust, it's how you protect your live environment from well-intentioned mistakes."
 - q: "How do I handle onboarding when my team is fully remote?"
   a: "The documentation burden is higher and the informal knowledge transfer is lower. Compensate by being more deliberate: daily 15-minute check-ins for the first two weeks (not optional), async video walkthroughs for every major system, and a clear list of who to message for what. Loneliness is a real retention risk in remote onboarding. Over-communicate during the first 30 days."
 - q: "What's the biggest mistake producers make when onboarding onto a live game?"
   a: "Throwing someone into ownership too fast because the team is stretched thin. I've seen this kill confidence in genuinely strong hires. Two weeks of shadow mode feels like lost time when you're short-staffed. It isn't. The cost of a mistake on a live game with active players is orders of magnitude higher than two weeks of slower ramp-up."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-21T19:00:00Z
---
Someone just accepted your offer. They start Monday. The game launched eight months ago, it's got 200,000 active players, three live events running in parallel, a hotfix due Thursday, and a Confluence wiki that hasn't been touched since beta. Congratulations. You now have approximately two weeks before this person either clicks into gear or quietly starts wondering if they made a mistake.

Most onboarding advice is written for greenfield projects. Clean slate, fresh repo, nobody's production is on fire. Live games are a different animal entirely. The codebase is scar tissue. The processes evolved under pressure. Half the "why we do it this way" knowledge lives in the heads of three people who were there during the Week One Crisis. Getting someone up to speed without dropping the ball on live ops is one of the hardest producer challenges there is, and it often gets treated like a checkbox. Across all industries, [only 23% of employees strongly agree that the onboarding process for their current job was exceptional](https://www.gallup.com/workplace/323573/employee-experience-and-workplace-culture.aspx), according to Gallup.

## Build a Live Game Context Document Before They Arrive

Don't wait for day one. Before your new hire logs in, create a single living document that answers the questions they'll be too embarrassed to ask: Why does the economy system work this way? What happened with the Season 2 rollout? Who actually makes the call on emergency hotfixes?

This isn't a wiki dump. It's a curated narrative. Three to five pages covering: the game's current state by the numbers (DAU, retention curve, revenue trend), the five decisions that most shaped current architecture, the political landmines (that integration your lead engineer hates but the publisher requires), and the communication channels that actually matter versus the ones that exist on paper.

New hires often spend their early weeks reverse-engineering context that five people in the room already have. Write it down once. Save everyone the time.

## Define a 30/60/90 Plan Built Around Live Cadence, Not Generic Milestones

| Onboarding Phase | Duration | Primary Activity | Ownership | Deliverable |
| --- | --- | --- | --- | --- |
| Shadow Mode | Days 1-7 | Attend standups, live ops reviews, incident calls | New hire observes only | Written questions become documentation |
| Contained Ownership | Days 8-30 | Own one small, low-risk deliverable | New hire drives | Minor balance pass, localization QA, or content update coordination |
| Recurring Responsibility | Days 31-60 | Take on one recurring task with backup | New hire leads, senior staff loops in | Weekly release checklist or similar process |
| Full Accountability | Days 61-90 | Own core role with clear escalation | New hire fully responsible | Independent decision-making with defined backup |

Generic 30/60/90 plans are useless for live games. "Learn the codebase by day 30" means nothing when a content patch drops in week two.

Structure the plan around your actual release cadence instead:

**Days 1-7:** Shadow mode. They attend every standup, every live ops review, every incident call. They don't own anything. They ask questions in writing so the answers become documentation.

**Days 8-30:** Own one small, low-risk deliverable end to end. Not a feature. Something contained: a minor balance pass, a localization QA cycle, coordinating one content update through the pipeline.

**Days 31-60:** Take on one recurring responsibility with a backup. They run the weekly release checklist. You or someone else is still in the loop, but they're driving.

**Days 61-90:** Full accountability on their core role. Escalation path is clear, they know who to call, and you've had at least two explicit feedback conversations.

The key distinction: every milestone should be tied to a real deliverable on your existing roadmap, not a hypothetical learning exercise.

## Pair Them With the Right Person, Not Just an Available One

Buddy systems work when the buddy is chosen deliberately. The person with the most tenure isn't automatically the right pick. You want someone who communicates well, has patience for questions, and isn't carrying a 60-hour week right now.

On live projects, also consider rotating shadowing. Have your new hire spend two days each with the engineer who owns the backend, the live ops lead, the community manager, and the QA lead. Not to learn everyone's job. To understand the dependencies and friction points before they accidentally create an incident by not knowing that "approved for deploy" and "safe to deploy Friday afternoon" are not the same thing.

## Establish Incident Awareness Early, Not After the First Incident

New team members on live games will eventually be in the room when something breaks. If you haven't prepared them for that moment, the first real incident is going to be a terrible experience for everyone.

Run a tabletop review of a past incident during their first two weeks. Walk through an actual postmortem: what broke, how it was detected, who was called, what the communication chain looked like, what the player-facing impact was, and what changed afterward. Real examples beat any process document. Google's SRE book describes a [blameless postmortem culture](https://sre.google/sre-book/lessons-learned/), where the focus is on what went wrong and how to prevent it, which is a useful tone to set for this review.

Also be explicit about escalation thresholds. What severity warrants waking up the technical director at 2am versus handling it in the morning? New producers often either escalate everything or, worse, try to handle something silently because they don't want to look like they can't manage. Clear thresholds eliminate both problems.

## Recommended Tools to Support Live Game Onboarding

A few things that actually help:

**Project management:** Jira with a dedicated onboarding epic linked to your live roadmap. HacknPlan works well for smaller teams who find Jira overkill. The point is that their tasks live in the same system as everyone else's from day one, not in a separate "training" silo.

**Documentation:** Notion or Confluence for the context document. If you're on Confluence already, create an "Orientation" space separate from your main wiki. It signals that someone thought about them specifically.

**Knowledge capture:** Loom for async video walkthroughs of complex systems. A 10-minute screen recording of how the content pipeline works beats a 40-page doc.

**Books worth assigning:** *[The Art of Game Design](https://www.amazon.com/s?k=the+art+of+game+design+jesse+schell+book&tag=contentportfo-20)* by Jesse Schell for design philosophy grounding, and *[Agile Game Development](https://www.amazon.com/s?k=agile+game+development+clinton+keith+book&tag=contentportfo-20)* by Clinton Keith for understanding how sprint cadence applies to live ops specifically. For producers who are also managing people dynamics on a tight team, *The Making of a Manager* by Julie Zhuo is genuinely practical.

**Talks:** GDC's free production talks, on YouTube and in the GDC Vault, include live-service postmortems, such as the [League of Legends postmortem on the GDC Vault](https://gdcvault.com/play/1014157/LEAGUE-OF-LEGENDS-Postmortem-One), that are good context-setting without pulling senior staff away from their actual work.

---

The new hire who becomes your best team member in year two often had a structured first 90 days. It's not complicated, but it requires someone to actually own the onboarding process the same way they'd own a feature launch. Assign it, resource it, and treat it like it matters, because on a live game, a bad start doesn't just hurt one person. It affects everyone who has to pick up the slack while they find their footing.

## Sources

- [Employee Experience: Strategies for Improvement - Gallup](https://www.gallup.com/workplace/323573/employee-experience-and-workplace-culture.aspx): Only 23% of employees strongly agree their onboarding was exceptional.
- [Gallup's Perspective on Creating an Exceptional Onboarding Journey for New Employees](https://acrip.co/contenidos-acrip/gallup/2020/octubre/gallup-perspective-creating-an-exceptional-onboarding-journey-for-new-employees.pdf): Active manager involvement makes exceptional onboarding 3.4 times as likely.
- [Google SRE: Lessons Learned from Other Industries](https://sre.google/sre-book/lessons-learned/): Blameless postmortems focus on what went wrong and preventing recurrence.
- [GDC Vault - LEAGUE OF LEGENDS Postmortem: One Year Later](https://gdcvault.com/play/1014157/LEAGUE-OF-LEGENDS-Postmortem-One): Example live-service postmortem talk in the GDC Vault.
