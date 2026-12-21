---
title: "Overscoping in Indie Games: How to Scope Realistically"
date: 2026-05-31T11:11:35.901305+00:00
draft: false
description: "Stop overscoping your indie game by running a scope audit, estimating time honestly and checking real team capacity, with a scoped vs unscoped table."
image: "/img/heroes/14547032.jpg"
categories: ["project management"]
tags: ["scope management", "task estimation"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "how-to-scope-an-indie-game-project-realistically"
affiliate_disclosure: true
faqs:
 - q: "How do I know if my game idea is too big for my team?"
   a: "If completing your game requires skills, tools, or team members you don't currently have, it's probably too big. A useful test: can you build a playable prototype of the core mechanic in two weeks with the people and skills you have right now? If not, the idea needs to shrink until you can. The game you ship will teach you how to make the bigger game you imagined."
 - q: "Should I cut features or push the deadline when I'm behind?"
   a: "Cut features. Almost always. Deadlines are motivational anchors and moving them repeatedly destroys team morale and creates a culture where the schedule doesn't mean anything. Cutting a feature from a locked list is a production decision. Continuously extending the deadline is a sign that the scope was never real in the first place."
 - q: "How do I handle teammates who keep pitching new features mid-development?"
   a: "Create a formal backlog. Every new idea goes into the backlog, not into the current sprint. This does two things: it respects the idea without derailing the work, and it gives the pitcher a place to put enthusiasm that isn't 'let's do this right now.' Most backlog items look much less urgent three weeks later. Review the backlog only at the end of each milestone."
 - q: "My solo project has been in development for 18 months and I can't see the end. What now?"
   a: "Stop adding. Seriously, stop. Make a list of every incomplete feature and divide it into two columns: required to have any version of this game ship, and everything else. Move the second column to a post-launch document. Now set a hard ship date 90 days out and cut everything that won't be done by then. A flawed game that ships is infinitely more valuable to your career and sanity than a perfect game that doesn't."
 - q: "Is early access a valid strategy for scoping problems?"
   a: "It can be, but it's not a magic fix. Early access works when you have a genuinely playable core loop that players find fun, a transparent roadmap, and the discipline to keep shipping updates. It doesn't work as a way to sell an unfinished game while you figure out what you're building. Players remember bad early access launches and the refund rates will show you immediately if you misjudged your readiness."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-21T19:00:00Z
---
You've got a game idea. It's good. Maybe it's great. You've been sketching systems on napkins, you've got a Discord server with twelve friends who are "definitely in," and you've already mentally cast the launch trailer. Then someone asks: "How long do you think this will take?" You say six months. Everyone nods. Two years later, you're still in development, three people have quietly quit, and the scope has somehow expanded into something that would make a mid-size studio sweat. It happens to more teams than anyone could count. The problem is rarely passion or talent. It is scope.

To scope an indie game realistically, sort every feature into core, supporting, and nice-to-have buckets, estimate tasks in hours, apply a multiplier (2.5 is a reasonable rough planning assumption), and lock the feature list at the end of pre-production. Realistic scoping isn't about crushing ambition. It's about building something that actually ships.

---

## Why Developers Underestimate (And It's Not What You Think)

Most people blame scope creep on disorganization or lack of discipline. That's not really the issue. The actual culprit is something researchers call the [planning fallacy](https://spsp.org/news-center/character-context-blog/planning-fallacy-inside-view), an optimistic prediction bias in which people underestimate how long a task will take, even when similar tasks have taken longer in the past. You picture yourself working smoothly, no bugs, no life interruptions, no three-week void when your lead programmer gets mono.

Game development makes this problem worse than almost any other software field. Why? Because games require code, art, audio, design, and player feel all converging at once, and player feel is the one variable you can't estimate until you're actually building it. You don't know your combat loop feels floaty until you've built it and played it for a week. You don't know you need to rebuild the inventory system until you've playtested with strangers who do things you never thought of.

Here's what most people don't realize: the features you write down are only part of the actual work, often the smaller part. The rest is iteration, bug fixing, integration, polish, and the invisible connective tissue holding everything together. That invisible work is where schedules die.

---

## The Scope Audit: What You Actually Need to Ship

Before you write a single line of code or create a single asset, do a scope audit. This sounds formal but it's really just a structured interrogation of your own idea.

List every feature you want in the game. Don't filter yet. Now sort everything into three buckets:

**Core loop features.** The things without which the game doesn't function or isn't your game. For a platformer: movement, collision, a level, an end state. For a roguelite: one complete run from start to death or win.

**Supporting features.** These make the core loop worth playing repeatedly. Progression systems, enemy variety, level variety, audio feedback, UI that doesn't feel like punishment.

**Nice-to-haves.** Everything else. Cosmetics, achievements, controller remapping, photo mode, multiple endings, extra biomes.

Your minimum viable game is bucket one. Your shipping game is buckets one and two, trimmed down. Bucket three is your 1.1 patch or wishlist for when the game makes money.

Most teams planning to build a bucket-three game only have the capacity for bucket one. That's not a dream problem. That's a planning problem.

---

## How to Estimate Time Without Lying to Yourself

Here's a method that is not glamorous but works.

**Step 1: [Break work into tasks](/posts/how-to-write-good-user-stories-for-game-features/) of 1-3 days.**
Anything longer needs to be broken down. "Build the combat system" isn't a task. "Implement basic melee attack with hitbox and animation trigger" is. Granularity forces honesty.

**Step 2: Estimate each task in hours, not days.**
Days are psychologically deceptive. Eight hours sounds reasonable until you subtract meetings, context switching, debugging rabbit holes, and the fact that, as a rough planning assumption, a developer gets only four to five hours of actual focused work per day. Solo projects? As a rule of thumb, a solo developer with a day job gets ten to fifteen focused hours a week.

**Step 3: Apply a multiplier.**
Take your total estimated hours and multiply by 2.5 as a starting point, then adjust it using your own tracked actuals. That sounds extreme, but do it anyway, because first estimates are usually optimistic. Some teams need 3x. Very few experienced teams with tight scope get away with 2x.

**Step 4: Map it to a calendar.**
Take your multiplied hours and map them to weeks based on how many hours per week your team can realistically contribute. Not the hours you wish you could. The hours your actual life allows. A 500-hour project with a team doing 20 hours per week collectively? That's 25 weeks of clean work, which means roughly 8-10 months once you factor in holidays, sick days, and the inevitable two-week motivation crash.

**Step 5: Add a 20% buffer to your end date.**
Don't absorb this into your tasks. Keep it as a project-level reserve for unknowns. You will need it.

---

## Team Capacity Is Not What You Think It Is

| Aspect | Solo Developer | Small Team (5 people, part-time) | Full-time Team |
| --- | --- | --- | --- |
| Focused hours/week (rough planning assumption) | 10-15 | ~20 (collective) | 150+ |
| Typical shipped project scope | Short playtime, small content count | One core mechanic explored deeply | Multiple mechanics, extensive content |
| Time multiplier (rough planning assumption) | 2.5x-3x | 2.5x-3x | 2x-2.5x |
| Coordination overhead | Minimal | High (can exceed output) | Managed but present |

This is what kills the most indie projects: overestimating what your team can actually accomplish.

Five people sounds significant. But if those five all have day jobs, families, and other obligations? You might realistically have the equivalent of one full-time developer. Maybe less. A team of eight can produce less work per month than a solo developer with a day job, because coordination overhead, unclear ownership, and inconsistent availability swallow everything.

Before you scope anything, [build a capacity map](/posts/capacity-planning-for-game-development-teams/). Write down each person's name, their role, and honest hours per week they can commit. Have them tell you themselves. Discount it by 20% because people overestimate their availability. Now you know your actual throughput.

Solo developers have simpler math but sobering conclusions. Projects that ship tend to be genuinely small, with one core mechanic explored deeply rather than many explored shallowly. As a rough guide, aim for a short playtime and a modest content count. *Celeste* [started as a prototype made in a four-day game jam](https://www.gamedeveloper.com/business/celeste-has-sold-over-500-000-copies-since-january), and the developers later described the full version as [a two-year project](https://techraptor.net/games/celeste) in which they were never realistic with their timeline. *Vampire Survivors* [launched in early access with only one level](https://gameranx.com/features/id/287685/article/vampire-survivors-how-to-unlock-every-map-level/). These weren't accidents. They were scoping decisions.

---

## The Comparison Table: Scoped vs. Unscoped Projects

Here's what separates projects that ship from those that don't:

| Factor | Unscoped Project | Realistically Scoped Project |
|---|---|---|
| Feature list | Written once, grows continuously | Locked after pre-production, changes go through a formal process |
| Timeline | "When it's done" | Fixed end date with a defined feature set |
| MVP definition | Vague ("a full game") | Specific ("playable in one sitting, three levels, one boss") |
| New feature additions | Added freely during development | Evaluated against remaining time budget, most deferred |
| Team expectations | Assumed, rarely discussed | Documented, revisited monthly |
| Motivation | High at start, crashes mid-project | More consistent because progress is visible |
| Shipping risk | Higher, because the target keeps moving | Lower, because the target is fixed |

One of the most useful scoping habits is locking the feature list at the end of pre-production. Not a great engine. Not a big team. A locked list.

---

## Tools That Actually Help You Scope and Ship

Scoping isn't a one-time meeting. It's an ongoing production discipline, and the right tools make it dramatically easier to maintain.

For project management, **HacknPlan** was built specifically for game development and uses a task structure that maps naturally to [game production](/game-production-guide/). If you want something more flexible, **Linear** is fast, clean, and handles backlogs well. **Notion** works for documentation-heavy teams who want design docs and task tracking in one place.

For tracking estimates versus actuals, **Toggl Track** is a simple option that quickly shows you where estimates are wrong. After a few sprints of tracking real time, your estimates should get closer to reality.

For learning fundamentals, Heather Chandler's *[The Game Production Handbook](https://www.amazon.com/s?k=the+game+production+handbook+heather+chandler&tag=contentportfo-20)* is one of the most practical field guides available. For something shorter, GDC talks on scoping and finishing games are worth searching for.

If you want hands-on, indie-focused material, **GameDev.tv** courses cover production alongside technical work. To test your scope against a real calendar, run it through the [game development schedule planner](/game-development-schedule-planner/).

One underrated tool: a simple **weekly check-in template** in Google Docs. Three questions answered by each team member every Monday. What did you complete last week? What are you doing this week? What's blocking you? Five minutes, and it surfaces scope problems before they become crises.

---

Scoping is ultimately an act of respect: for your team's time, for your own energy, for the players who'll eventually play what you made. The games that change people are rarely the most ambitious ones. They're the ones that committed fully to a smaller vision and executed it with craft. Your idea is worth protecting. The best way to protect it is to build a version of it that actually makes it out the door.

## Sources

- [The Planning Fallacy: An Inside View (SPSP)](https://spsp.org/news-center/character-context-blog/planning-fallacy-inside-view): Defines the planning fallacy as underestimating task time despite past experience.
- [Celeste has sold over 500,000 copies since January (Game Developer)](https://www.gamedeveloper.com/business/celeste-has-sold-over-500-000-copies-since-january): Celeste prototype was made during a four-day game jam.
- [Celeste (TechRaptor)](https://techraptor.net/games/celeste): Developers say the full game took two years and timelines were unrealistic.
- [Vampire Survivors: How To Unlock Every Map (Gameranx)](https://gameranx.com/features/id/287685/article/vampire-survivors-how-to-unlock-every-map-level/): Early access launch had only one level.
