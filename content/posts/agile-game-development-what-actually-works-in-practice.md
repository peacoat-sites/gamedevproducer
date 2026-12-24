---
title: "Agile Methods That Actually Work for Game Teams"
date: 2026-05-29T07:07:23.445614+00:00
draft: false
description: "Agile game development methodologies explained for teams. Learn proven practices, sprint strategies, and tools that actually work in real projects."
image: "/img/heroes/8117407.jpg"
categories: ["pm frameworks"]
tags: ["agile methods", "production planning"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "agile-game-development-what-actually-works-in-practice"
affiliate_disclosure: true
faqs:
 - q: "What if our team is mostly remote? Does agile still work?"
   a: "Absolutely, but your ceremonies need to be stricter. Remote teams need more structure, not less. Asynchronous standups work well: post updates in Slack, read them async, schedule sync conversations for blockers. Use a shared Jira board as your source of truth for what's happening. Remote retrospectives work better when shorter and more focused."
 - q: "How do we handle scope creep in agile? Doesn't agile make it worse?"
   a: "Agile doesn't cause scope creep, poor product ownership does. Assign a single person with veto power over scope changes mid-sprint. They exist to say 'no' and defer to the next sprint. This sounds anti-agile but it's the opposite: you're protecting sprint goals so you can be flexible about what's next."
 - q: "We're shipping on three platforms. Do we need separate sprints for each?"
   a: "No. Build once, test on three platforms. If platform-specific work comes up (like optimization for Switch hardware), make it a feature story that pulls in whoever's qualified. Same sprint, shared velocity."
 - q: "Should we track velocity differently for artists and engineers?"
   a: "Yes, track them separately so you can see bottlenecks. If artists have 100 points and engineers have 150 consistently, your feature planning is mismatched. Use that signal to rebalance work or bring in more art support."
 - q: "How do we know if our agile process is actually working?"
   a: "You're hitting milestones. Team morale isn't declining. You're not shipping crunch regularly. You can see what's blocking progress. You can add new features without cascading failures. If those things are true, your process is working. The goal isn't perfect agile. It's shipping better games with sustainable practices. If your process gets you there, it's working. If it doesn't, change it."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-21T19:00:00Z
---
You're three weeks into sprint planning, and your tech lead just told you that the animation system needs a complete rebuild. Your art director says they can work around it. Your marketing team says you've already committed to a vertical slice demo next month. Your lead producer looks at you like you're supposed to have an answer. This is where agile meets reality in game development, and it's rarely as clean as the textbooks suggest.

Agile methodologies promise flexibility, faster iteration, and better team morale. For game studios, that's genuinely appealing. But "agile" has become a catch-all term that means different things to different teams. Some studios run true Scrum. Others use Kanban. Many frankly do neither and just call it agile because they have standups and [sprint retrospectives](/posts/how-to-run-a-game-development-retrospective/). The uncomfortable truth is that cargo cult agile, without real adaptation to game dev constraints, creates as many problems as it solves.

What actually works in practice is pragmatic agile: taking the useful principles from agile methodologies and bending them to fit how games are actually made. That means respecting the reality that you can't fully predict creative output, that art and code have different workflows, and that [publisher milestones](/posts/how-to-write-a-game-production-milestone-document/) don't disappear just because you're doing two-week sprints.


<div class="value-module">
 <div class="vm-head">Agile Practice Fit Matrix by Discipline</div>
 <div class="vm-body">
 <p class="vm-intro">Different game development disciplines have fundamentally different workflow characteristics-this matrix shows which agile practices actually align with each team's reality.</p>
 <table><thead><tr><th>Agile Practice</th><th>Engineering</th><th>Art/Animation</th><th>Design</th><th>QA</th><th>Audio</th></tr></thead><tbody><tr><td><strong>2-week fixed sprints</strong></td><td>Good fit</td><td>Poor fit-iteration cycles rarely align</td><td>Moderate-depends on prototype scope</td><td>Good fit</td><td>Poor fit-asset delivery is bursty</td></tr><tr><td><strong>Story point estimation</strong></td><td>Useful after 3-4 sprints calibration</td><td>Unreliable-creative discovery skews estimates</td><td>Moderate-prototypes are estimable, tuning is not</td><td>Useful for regression, not exploratory</td><td>Unreliable-implementation complexity varies wildly</td></tr><tr><td><strong>Daily standups</strong></td><td>Valuable for dependency tracking</td><td>Often wasteful-async updates work better</td><td>Valuable during active prototyping</td><td>Essential during crunch, optional otherwise</td><td>Weekly sync usually sufficient</td></tr><tr><td><strong>Definition of Done</strong></td><td>Clear criteria possible</td><td>Subjective-requires art director sign-off gate</td><td>Requires playtest validation, not just completion</td><td>Clear criteria possible</td><td>Requires mix-in-context validation</td></tr><tr><td><strong>Kanban continuous flow</strong></td><td>Good for live ops, weaker for features</td><td>Strong fit-matches actual workflow</td><td>Good for iteration phase</td><td>Strong fit</td><td>Strong fit</td></tr><tr><td><strong>Sprint retrospectives</strong></td><td>High value</td><td>High value</td><td>High value</td><td>High value</td><td>Moderate-smaller team, less process debt</td></tr></tbody></table>
 <p class="vm-note">General information for comparison, confirm specifics for your situation.</p>
 </div>
</div>

## How Traditional Agile Breaks in Game Development

Standard Scrum assumes that tasks are divisible into roughly equal chunks of effort, that velocity becomes predictable after a few sprints, and that a feature is done when it's done. None of these assumptions hold well in [game production](/game-production-guide/).

Art is inherently unpredictable. A character animator might discover that the rig doesn't support a specific motion they're trying to execute. That's not a scope management failure, it's just how character animation works. Same with vfx, environment art, and technical art. The work is exploratory. You can't know for certain how long it'll take until you're doing it.

Code work in games is also less predictable than in typical software. You're not building a standard web application with well-defined requirements. You're building systems that interact with physics engines, rendering pipelines, and AI frameworks. A networking bug might not surface until you're stress testing with 32 players. A performance optimization that works on one GPU might crater on another.

Then there's the external constraint that most game teams can't escape: publisher milestones. You need a playable demo for Gamescom in 14 weeks. You need alpha content lock in 20 weeks. These aren't negotiable. So pure Scrum's "we commit to whatever fits in the sprint" model breaks down when you have hard external deadlines that feed backward into what you can actually commit to.

Finally, game teams are cross-disciplinary in a way that software teams usually aren't. When you try to put artists and engineers in the same sprint with the same velocity tracking, you create friction. Their dependencies aren't linear. Their estimation methods are different. Their definitions of "done" often conflict.

{{< take >}}
Scrum works well for feature teams whose work splits into small pieces and gets quick feedback, such as gameplay systems, online services and UI. It breaks down with long-lead art and content pipelines, outside dependencies like platform cert or partners, and fixed launch dates. A sprint that meets its "definition of done" still isn't shippable on console. Most healthy studios I've seen run a hybrid. Teams use Scrum internally, content and live work run on Kanban, and a milestone plan sits on top that leadership can actually commit to.
{{< /take >}}

## Sprint Length and Structure for Games

Most game studios that claim to use Scrum actually use a hybrid approach, often without admitting it. The [Scrum Guide](https://scrumguides.org/scrum-guide.html) only caps Sprints at one month or less, so the length is a team choice. As a rough planning assumption for game development, use two weeks, sometimes three. Longer than that and external dependencies (waiting on art, waiting on network testing, waiting for publisher feedback) make the sprint feel stale. Shorter than two weeks and you spend more time in ceremonies than shipping work.

Here's what actually works: run two-week sprints, but separate your sprint planning into at least two tracks. One for engineering, one for art. They'll have different definitions of "done." An engineer's task is done when code is integrated, tested, and doesn't break the build. An artist's task might be done when it's blocked in white box form, or when it's fully textured. Accept this difference instead of fighting it.

Structure your sprints around your milestone deadlines, not the other way around. If you have a vertical slice for a publisher in 16 weeks, work backward. Plan four sprints of focused feature work, then two sprints for stability and polish. Don't try to fit that structure into arbitrary calendar-based sprint boundaries.

Standups should be shorter than they usually are. Many teams let a 15-minute standup drift into status theater. Try 5-minute standups three days a week. Monday, Wednesday, Friday. Just status and blockers. If someone needs help, you schedule a follow-up conversation. You'll get information faster.

## Kanban vs. Scrum: What Works Better

The conversation between Kanban and Scrum is framed as either-or, but for games it's really and-or. If you're trying to decide between Kanban and Scrum for game development, the answer depends on how much certainty you have about what you're building.

Early in production, before core systems are locked down, Kanban works better. Your work is flowing, priorities shift constantly, and you're discovering scope. A Kanban board with columns for "Backlog," "In Progress," "Testing," "Done" lets you see bottlenecks immediately. If art is backed up but engineering is rolling, you see it and can respond.

Later in production, as you approach milestones, Scrum becomes more valuable. You need predictability. You need to know that certain features will be done by certain dates. Scrum's time-boxed structure forces that commitment and makes it visible when you're not going to hit deadlines.

Many successful studios use a hybrid: Kanban for the backlog to manage what's coming, but Scrum-like sprint planning to create time-boxed delivery commitments. Jira and Azure DevOps both support this hybrid approach well. You get the flexibility of Kanban with the predictability of sprint-based delivery.

## Managing Technical Debt and Art Debt Inside Sprints

This is where most game teams struggle. You commit to features, but you also need time to maintain systems. Art debt in game production grows just as fast as technical debt, and both kill velocity if left unmanaged.

As a rule of thumb, reserve 20% of sprint capacity for stabilization, fixes, and debt reduction. Don't call it "buffer." Call it what it is: essential maintenance. If you have 200 points of capacity in a sprint, allocate 160 to new features and 40 to tech debt, bug fixes, and optimization.

If you don't make this explicit, it happens anyway. Team members work on debt in the evening or weekend, burnout creeps in, and you hit a wall later in production. That's not a culture problem. That's a production failure.

Assign one engineer per sprint to be on "tech debt duty." They own optimization passes, refactoring, memory leaks, and whatever's been nagging the team. Rotate this role every sprint so it's not punishment and everyone understands the work. Same for art: designate one artist per sprint for polish and cleanup passes.

## Cross-Disciplinary Team Coordination

Game teams have engineers, artists, designers, and producers all working on the same features. Agile ceremonies often don't account for this well.

The pattern that works: feature-based vertical slices, not role-based sprints. Instead of "engineers work on rendering," you do "complete a playable demo scene with final art, working gameplay, and optimized performance." Everyone involved in that feature is in the same sprint conversation.

This means your standups need to be feature-based, not role-based. You don't say "what did engineering do" and "what did art do." You say "the player hub is blocked waiting on character models" and "we hit a performance target on the marketplace screen." This changes how people think about their work. They're thinking in terms of features shipping, not tasks completing.

Dependency mapping becomes critical. Before sprint planning, map which features depend on which other features. If the UI team needs the networking layer to test multiplayer menus, that needs to be visible and scheduled. Use tools like Jira's dependency tracking, or even just draw it on a [whiteboard](https://www.amazon.com/s?k=whiteboard&tag=contentportfo-20). Miro has a good template for this.

## Ceremonies That Actually Serve the Team

Most game studios run too many meetings. Standups, sprint planning, backlog refinement, sprint review, retrospective. That's five ceremonies per sprint, and they add up quickly. The [Scrum Guide](https://scrumguides.org/scrum-guide.html) sets maximums of eight hours for Sprint Planning, four for Sprint Review and three for the Retrospective in a one-month Sprint, and says shorter Sprints usually mean shorter events. Cut it down.

Daily standup: three times a week, five minutes. Monday, Wednesday, Friday. Status and blockers only.

Sprint planning: 90 minutes for a two-week sprint. Don't design solutions. Just commit to what's getting done.

Backlog refinement: One hour, once a week. Estimate upcoming work with the team that'll do it. Don't batch it all into one ceremony.

Sprint review: 45 minutes. Show what shipped. Get feedback. Move on. Don't make it a formal presentation.

Retrospective: 30 minutes. What went well, what didn't, one thing to try next sprint. That's it.

Cut ceremonies ruthlessly. Every meeting should earn its time. If a standup isn't surfacing blockers that need immediate attention, you don't need it.

## Platform Concerns and Fixed Deadlines

Game producers need to account for external constraints that most software teams don't face. If you're shipping on console, platform certification is a fixed deadline. You submit, you get feedback, you have a window to fix it. That can't slip into the next sprint casually.

Plan for certification time in your sprint structure. As a starting point, freeze new features three weeks before submission, lock code two weeks before, and treat one week before as submission prep. Your sprints need to feed into these deadlines, not ignore them.

If you're working with a publisher, milestone delivery dates are non-negotiable. They're not user stories. They're infrastructure around your plan. Your sprints should align to those milestones, not cross them. It's fine to have a sprint that runs partially into two calendar milestones, but try to keep them aligned.

## Practical Step-by-Step: Setting Up Agile for a Game Team

If you're starting fresh or restructuring an existing team, here's a concrete approach:

1. Identify your hard external deadlines (publisher milestones, platform submissions, marketing events). Write them down. Plan backward from those dates.

2. Break your development into phases: pre-production (core systems), production (features and content), optimization (performance and stability), submission (polish and cert prep). Assign sprints to each.

3. Separate engineering and art into two tracks with their own definitions of done. They report status in the same standups but estimate differently.

4. For your first sprint, as a rough guide, commit to 70% of what you think you can do. Measure actual velocity. Adjust. As a rule of thumb, expect velocity to take 3-4 sprints to stabilize.

5. Reserve 20% of capacity for maintenance. Make it explicit in your sprint commit.

6. Run ceremonies three times a week max. Standup, planning, retro. Everything else is on-demand.

7. Use a tracking tool that supports feature tracking and dependency mapping. Jira, Azure DevOps, or even a Trello-based system will work if you're disciplined.

8. Create a "parking lot" for tasks that are blocked or deprioritized mid-sprint. Don't let them clutter your active work. Review them in retro.

## Tools That Help

Jira is the industry standard, though small teams often find it heavier than they need. [Autodesk Flow Production Tracking](https://www.autodesk.com/products/flow-production-tracking/overview) (formerly ShotGrid) is a production management and review tool for managing resources and tracking assets. Monday.com is easier for non-technical teams. Trello works for smaller teams if you're disciplined about workflow states.

Azure DevOps is actually better than Jira for cross-disciplinary work if you're on Microsoft stack. It has better dependency tracking and can integrate with GitHub or on-premises Git.

For documentation and ceremony notes, Notion is popular with smaller studios because it is flexible and light; Confluence remains common at larger ones, especially alongside Jira.

Books worth reading: [*Agile Game Development: Build, Play, Repeat*](https://www.pearson.com/en-us/subject-catalog/p/Keith-Agile-Game-Development-Build-Play-Repeat-2nd-Edition/P200000000362?view=educator) by Clinton Keith (second edition, published by Addison-Wesley Professional in 2020) is a book-length guide to applying Scrum and agile methods to game development. For live-service teams, *Release It!* by Michael Nygard covers the production-stability side that game producers often miss.

## Sources

- [Scrum Guide](https://scrumguides.org/scrum-guide.html): Sprints are one month or less; event timebox maximums.
- [Agile Game Development: Build, Play, Repeat, 2nd edition (Pearson)](https://www.pearson.com/en-us/subject-catalog/p/Keith-Agile-Game-Development-Build-Play-Repeat-2nd-Edition/P200000000362?view=educator): Publisher page confirming second edition, July 2020, Addison-Wesley.
- [Autodesk Flow Production Tracking (Formerly ShotGrid)](https://www.autodesk.com/products/flow-production-tracking/overview): Confirms rename and describes asset tracking and production management.
