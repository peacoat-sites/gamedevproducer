---
title: "What Is a Game Production Pipeline? Stages and Workflow"
date: 2026-06-10T11:53:12.726680+00:00
draft: false
description: "A game production pipeline is the end-to-end process of making a game, from concept to ship. See the stages, how disciplines connect, and the tools involved."
image: "/img/heroes/4832263.jpg"
categories: ["production"]
tags: ["build pipeline", "production planning"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "what-is-a-game-production-pipeline"
affiliate_disclosure: true
faqs:
  - q: "What are pipelines in games?"
    a: "A pipeline is the set route a piece of work follows from idea to finished build. Studios run several at once: a production pipeline for the whole game, plus art, animation, audio, content and build pipelines. A rendering pipeline is different. It is how the engine draws each frame."
  - q: "How long does a game production pipeline take?"
    a: "It depends entirely on scope. A solo developer making a short narrative game might run a production pipeline of 6-12 months. A mid-size AA studio making a 15-hour action game might be looking at 3-4 years across pre-production and full production. The pipeline isn't a fixed-length thing; it's scaled to the project, and one of a producer's core jobs is figuring out how to size it correctly against your actual team capacity."
  - q: "What's the difference between a production pipeline and a development pipeline?"
    a: "Mostly terminology, and different studios use these words differently. In practice, 'production pipeline' tends to refer to the organizational and workflow structure, how work moves through the team. 'Development pipeline' sometimes refers more specifically to the technical infrastructure, build systems, version control, CI/CD tooling. In a lot of smaller studios, these are the same conversation."
  - q: "Do indie games need a production pipeline?"
    a: "Yes, though the scale is different. A solo developer absolutely needs a personal production pipeline, meaning a consistent workflow for moving from design to implementation to testing to release, even if that pipeline lives in a single Notion doc and a Trello board. The pipeline doesn't need to be complex. It needs to exist and be followed. Most indie projects that fail in development don't fail for lack of talent; they fail because there was no system keeping work moving forward."
  - q: "When should you define the pipeline on a new project?"
    a: "Pre-production, and specifically in the first few weeks of it. The worst time to define your pipeline is when you're already under production pressure. The second-worst time is never. If you're mid-production without a defined pipeline, it's not too late to establish one, but expect a painful transition period as the team adjusts to new processes mid-flight."
  - q: "What happens when the pipeline breaks down?"
    a: "Crunch, missed milestones, and a specific kind of team morale damage that's hard to recover from. When handoffs between disciplines consistently fail, people stop trusting each other's work, start duplicating effort defensively, and begin working around the process instead of through it. Fixing a broken pipeline usually requires stopping, doing a short honest retrospective, and re-establishing the agreements that make the workflow function. It's uncomfortable, and it takes time you feel like you don't have. You have less time if you don't do it."
  - q: "How do outsourced game development teams fit into an existing studio pipeline?"
    a: "An external team plugs into the same handoff points an internal team uses, so the studio needs to share its naming conventions, asset specs, review gates, and definition of \"done\" up front. Outsourced work should enter through the same tracking and version control systems and pass the same review steps before it reaches the build. Clear approval points matter even more here, because feedback loops take longer across companies."
  - q: "What is a game engine pipeline?"
    a: "A game engine pipeline usually refers to the part of the production pipeline where assets and features get imported into the engine and checked there. For art, that means getting a finished model, texture, or rig into the engine and reviewing it with tech art. For audio, it means integrating sound through middleware such as Wwise or FMOD. It is one section of the overall production pipeline, not a separate process."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-22T15:00:00Z
---
A game production pipeline is the end-to-end process a team uses to make a game, from first concept to the build that ships, covering the people, tools, workflows, and handoffs in between. Most people asking "what is a game production pipeline?" want an org chart: Pre-Production flows to Production flows to Post-Launch, nice and clean. What they actually need to know is messier and more useful: a pipeline is a set of agreements about how work flows through a team. When those agreements fall apart, games die.

Broken pipelines are a common way for projects to stall.

## What are pipelines in games?

In game development, a pipeline is the fixed route a piece of work takes from idea to finished build. The word gets used for several different things, so ask which one people mean:

| Pipeline | What moves through it | Typical route | Where it tends to jam |
|---|---|---|---|
| Production pipeline | The whole game | Concept, pre-production, production, alpha, beta, release | Decisions left open from the phase before |
| Art pipeline | Models, textures and environments | Concept, model, texture, import, review | Late feedback that sends finished work back |
| Animation pipeline | Character movement | Rig, block out, polish, hook up in engine | Rigs that change after animation starts |
| Audio pipeline | Sound, music and voice | Spot list, record or source, implement, mix | Levels and scenes that lock too late |
| Content pipeline | Source files turned into engine-ready data | Export, convert, validate, package | Broken naming rules and manual steps |
| Build pipeline | Code and content turned into a playable build | Commit, compile, test, package, distribute | Failed builds nobody owns |
| Rendering pipeline | Each frame, inside the engine | Geometry, lighting, effects, final image | Frame time; this one belongs to engineers |

{{< cta-row "/game-development-schedule-planner/" "Plan dates for each phase" >}}

A producer looks after the production pipeline and the handoffs between the others. The rendering pipeline is a graphics term and has nothing to do with scheduling, though it often comes up in the same conversation.

## The honest definition

A [game production](/game-production-guide/) pipeline is the end-to-end process through which a game gets made, from the first concept sketches to the build that ships on a storefront. It covers people, tools, workflows, and handoffs. Every discipline in game dev, art, design, audio, engineering, QA, has its own internal pipeline, and those pipelines have to connect to each other in ways that don't create constant bottlenecks.

The word "pipeline" is closely associated with the art side of game production. Character art pipelines, environment art pipelines, VFX pipelines. Raw input goes in one end, a game-ready asset comes out the other. That metaphor expanded over time to cover the whole production process, and it's useful because it keeps you thinking about flow rather than just tasks.

Here's what surprises most people new to production: the pipeline exists mainly to manage dependencies, not work. The reason you need a pipeline at all is because 40 people (or 4, or 400) can't each independently decide when to do what. Someone's finished character model needs a rig before an animator can touch it. That rig needs approved topology from art before the rigger starts. That topology decision needs a technical artist and an art director to agree. Without a pipeline, that sequence of handoffs becomes a game of broken telephone that costs you three weeks and a lot of goodwill.

## Game production pipeline stages at a glance

Most game production pipelines move through the same broad stages. Pre-production defines the concept, the scope, the tools, and the workflows the team will use. Production is where the game gets built, usually tracked through milestones such as vertical slice, alpha, beta, and gold or release candidate. Post-launch covers day-one patches, updates, localization, and any live service or DLC plans. Inside those stages, each discipline (art, design, audio, engineering, QA) runs its own smaller pipeline, and the production pipeline is what connects them so handoffs don't become bottlenecks. The phase-by-phase breakdown below covers each stage in more detail.

## What the pipeline actually looks like phase by phase

Pre-production is where the pipeline gets defined, not just where you make your GDD and prototype. A good producer asks: how are we going to track assets? What's our naming convention? How does a [design doc](/posts/how-to-write-a-game-design-document/) move from "idea" to "spec" to "in development" to "done"? What does "done" even mean on this project? Teams that skip this work, and plenty do, pay for it in production when they have to stop and answer these questions under deadline pressure.

The tools conversation happens here too. Are you using Jira, Flow Production Tracking (formerly ShotGrid), Hansoft, HacknPlan? Are your artists using Perforce or Git LFS? What's your import pipeline for audio? Small studios can lose a lot of production time to version control problems that an early pre-production decision would have prevented. If you're starting a project right now and haven't made these calls yet, stop and make them. Codecks is worth a look for smaller teams, by the way. It's genuinely built for games, and the card-based backlog suits how game designers think in a way that Jira often doesn't.

Production is where the pipeline gets stress-tested. This is your alpha-to-beta stretch, and it's where you'll discover every assumption you made in pre-production that turned out to be wrong. The art pipeline that worked fine for 50 assets starts choking at 300. The design-to-implementation handoff that worked when three people were in the same room breaks down when the team doubles. A good pipeline is designed to be revised. Bad ones are treated like law.

Work during production flows through what most studios call a milestone system, though terminology varies. You've got a vertical slice target, an alpha target (usually meaning all features in, rough), a beta target (content complete, bug fixing begins in earnest), and gold or release candidate. Each milestone forces the pipeline to process the full game, which is how you find the problems before your publisher does.

Post-launch isn't always in the pipeline conversation, but it should be. If you're shipping a live service game, your production pipeline includes a patch cycle, a content calendar, a hotfix protocol. Even for a "finished" single-player game, you need a pipeline for day-one patches, localization updates, DLC if that's in the plan. Studios that treat ship date as the end of the pipeline are the ones scrambling when a critical bug hits 48 hours after release with no process for getting a patch through certification quickly.

## The disciplines and where they connect

An art pipeline typically runs concept art, then modeling (high-poly and low-poly), then UV unwrapping, then texture and material creation, then rigging for characters and anything animated, then import into engine, then tech art review, then QA. That's simplified. In reality there are review gates between most of those steps, and the pipeline has to account for revisions looping back upstream. Good production software lets you track that. A [physical whiteboard](https://www.amazon.com/s?k=whiteboard+for+office&tag=contentportfo-20) usually can't.

The design pipeline is less linear and more iterative. A feature usually goes initial design doc, design review, prototype or paper design sign-off, implementation spec written (sometimes by the designer, sometimes with engineering), then development begins, then design review of the built feature, then iteration, then QA, then certification if it affects a platform-compliance-sensitive system. The gap between "design approval" and "implementation spec" is where the most friction tends to show up. Designers think a decision is made. Engineers see the spec and realize the decision left a dozen open questions. Budget time for back-and-forth here.

Audio gets chronically underestimated. Sound designers often don't get assets to work with until late in production because levels aren't locked. That creates a crunch-time crunch specifically in audio that's painful and avoidable. Good pipelines involve audio early, even with placeholder content, and build in proper middleware integration time. Wwise and FMOD integration aren't plug-and-play; they need engineering time and a clear data pipeline. Audiokinetic delivers Wwise to engines through [Unity and Unreal integration plug-ins](https://www.audiokinetic.com/en/wwise/integrations/), which still have to be set up and maintained alongside the game build.

[QA is not a phase](/posts/qa-testing-workflow-for-indie-games-explained/). It's a pipeline that runs parallel to everything else. The teams that understand this ship better games. QA needs reproducible build processes, ideally nightly automated builds, a bug tracking workflow that connects to the dev team's task management, and clear triage criteria so time isn't wasted on bugs that won't make the build anyway. The Pragmatic Programmer has a solid chapter on automation thinking that applies here even though it's not a games book. That kind of thinking eventually turns your QA pipeline from manual chaos into something scalable.

## Tools and resources worth knowing

If you're a producer trying to understand the pipeline more deeply, or build one from scratch, a few resources are worth knowing.

Jira (free for small teams, with paid plans per user) is widely used at mid-to-large studios, and for good reason. It's flexible enough to model almost any workflow. The downside is the setup overhead. For a team under ten people, it can feel like overkill.

[Autodesk Flow Production Tracking](https://www.autodesk.com/products/flow-production-tracking/overview) (formerly ShotGrid) is a production management and review toolset for VFX, animation, and games teams, and it handles asset tracking and review pipelines. If your bottleneck is in the art pipeline and you have the budget, it is worth evaluating.

For learning, Jason Schreier's *[Blood, Sweat, and Pixels](https://www.amazon.com/s?k=blood+sweat+and+pixels+book&tag=contentportfo-20)* isn't a how-to book, but it's the most honest account of how game pipelines break under pressure that's publicly available. Read it as a case study collection. Clinton Keith's *[Agile Game Development](https://www.amazon.com/s?k=agile+game+development+clinton+keith&tag=contentportfo-20)* is the closest thing to a production textbook that actually accounts for how game dev works, including how multidisciplinary teams hand work to each other.

For talks, the GDC Vault's production sessions and postmortems show how real pipelines held up, or didn't, under pressure.

The pipeline conversation is the production conversation. Everything else, the tools you pick, the methodology you use, the way you run standups, is in service of getting work to flow. When assessing a team you've never worked with before, start by asking not about their backlog or their roadmap, but how a piece of work moves from someone's head to something in the build. That answer tells you almost everything about whether the project is going to make it.

## Sources

- [Jira Cloud pricing | Atlassian](https://www.atlassian.com/software/jira/pricing?_mid=07d83b52c37c155be8696b696c82c0cb): Jira Free plan covers up to 10 users; paid tiers above.
- [Autodesk Flow Production Tracking (Formerly ShotGrid)](https://www.autodesk.com/products/flow-production-tracking/overview): Production tracking and review toolset for VFX, animation, and games teams.
- [Audiokinetic Wwise Integrations](https://www.audiokinetic.com/en/wwise/integrations/): Wwise integrates with Unity and Unreal through engine plug-ins.

*Photo: [Adonis Arias](https://www.pexels.com/@adonisariass) via Pexels*
