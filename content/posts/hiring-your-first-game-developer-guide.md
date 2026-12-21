---
title: "How to Hire a Game Developer and Pick the Right First Role"
date: 2026-06-11T12:26:14.180801+00:00
draft: false
description: "Hire game developers by matching your biggest blocker to one role, starting with a contractor. Find candidates, vet portfolios, and set fair pay."
image: "/img/heroes/36706460.jpg"
categories: ["team management"]
tags: ["hiring", "contracts"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "hiring-your-first-game-developer-guide"
affiliate_disclosure: true
faqs:
 - q: "How do I hire a game developer when I have no budget?"
   a: "Revenue share can attract the right people, but only if you're transparent upfront and the project has evidence behind it (a playable demo, a track record, real momentum). Most experienced developers won't work for equity alone. Your realistic options are: find a co-founder instead of an employee, use a game jam to identify collaborators organically, or scope the paid work small enough to be affordable."
 - q: "Do I need a lawyer to hire my first contractor?"
   a: "You don't need one for a basic contractor agreement, but you do need a written contract with an IP assignment clause. Low-cost template services such as Clerky exist for exactly this. For anything more complicated (equity, exclusivity, complex IP situations), pay for an hour with an attorney who knows software or games. Zachary Strebeck's blog is a solid free starting point to understand what you actually need."
 - q: "Should I hire someone I met at a game jam?"
   a: "Yes, potentially, and honestly this is one of the better talent pipelines for indie studios. You've already seen how they work under pressure, how they handle constraints, and whether you can spend 48 straight hours around them. Just make sure the jam project gives you real signal on the skills you actually need. A great jam writer isn't automatically a great programmer."
 - q: "What's the biggest mistake first-time studio founders make when hiring?"
   a: "Hiring a generalist when they need a specialist. 'Someone who can do everything' is tempting when budget is tight, but generalists who claim to do everything usually do three things adequately and six things poorly. Know the one or two specific gaps that are blocking you and hire for exactly those."
 - q: "How long should a trial contract be?"
   a: "Sixty days is a reasonable starting point for most first hires on an indie project. Long enough for both of you to understand the working rhythm and see real output. Short enough that a bad fit doesn't cost you four months of runway. Structure it around a defined deliverable rather than just time: 'complete the movement system and first enemy AI by this date' beats 'work for sixty days.'"
 - q: "Where is the best place to find game developers to hire?"
   a: "Discord communities such as Game Dev League and the Unity and Godot servers are a strong first move, along with the Itch.io jobs board and r/gamedev. LinkedIn suits senior or mid-level people, and Handshake suits recent graduates."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-21T19:00:00Z
---
**Hire the role that removes your biggest blocker to shipping, and make that first hire a contractor unless you have meaningful funding.** A producer should write down the three things that, if undone, mean the game does not ship, then match them to a role such as a generalist programmer, artist or audio specialist. As a rough planning assumption, a full-time employee with equity only makes sense with meaningful funding (roughly $500,000 or more) and a team of five-plus.

The rest of this article covers where to find candidates, how to read portfolios, contractor versus employee tradeoffs, interview questions, and what to pay.


<div class="value-module">
 <div class="vm-head">First Hire Decision Matrix by Project Type</div>
 <div class="vm-body">
 <p class="vm-intro">Match your game's primary technical bottleneck to the right first hire-wrong role selection is the most common indie studio hiring mistake.</p>
 <table><thead><tr><th>Your Current Blocker</th><th>Hire This Role First</th><th>Key Portfolio Evidence</th><th>Rough Planning Range (USD per Hour, Contractor)</th><th>Red Flag to Watch</th></tr></thead><tbody><tr><td>Prototype code is fragile/unscalable</td><td>Generalist Programmer (mid-level)</td><td>Refactored or maintained someone else's codebase; shipped at least one complete project</td><td>$35-65</td><td>Only shows game jam projects with no post-jam polish</td></tr><tr><td>Art placeholder blocking funding pitches</td><td>2D Artist or 3D Generalist</td><td>Consistent style across 10+ pieces; assets that shipped in a real game</td><td>$30-55</td><td>Beautiful concept art but no in-engine or export-ready work</td></tr><tr><td>No build pipeline for multi-platform release</td><td>Technical Artist or DevOps-savvy Programmer</td><td>CI/CD setup experience; has shipped to Steam + console or mobile</td><td>$50-80</td><td>Only worked on single-platform projects</td></tr><tr><td>Game feel is off (controls, juice, feedback)</td><td>Gameplay Programmer</td><td>Playable demos with tight controls; iteration history visible</td><td>$40-70</td><td>Talks about systems but can't show a 30-second feel-good loop</td></tr><tr><td>Narrative/dialogue system doesn't exist</td><td>Technical Writer or Narrative Designer with scripting skills</td><td>Ink, Yarn, or Twine projects; branching dialogue samples</td><td>$25-45</td><td>Writing samples only, no implementation or tool experience</td></tr><tr><td>No sound and you're 3 months from release</td><td>Audio Generalist (SFX + music)</td><td>Audio implemented in a shipped game, not just standalone tracks</td><td>$30-50</td><td>Sends a SoundCloud link but has never integrated with Wwise/FMOD/Unity</td></tr></tbody></table>
 <p class="vm-note">General information for comparison, confirm specifics for your situation. The hourly ranges are rough planning assumptions, not sourced rates.</p>
 </div>
</div>

## How do you hire game developers for an indie studio?

Start by naming the role that removes your biggest blocker to shipping, then hire that person as a contractor unless you have meaningful funding. As a rule of thumb, a full-time employee with equity only makes sense with roughly $500,000 or more in funding and a team of five-plus.

A practical order of steps:

1. **Write down the three things that, if undone, mean the game does not ship.** That list is your real job description, not a wish list for a senior engineer who does everything.
2. **Match the blocker to a role.** Fragile prototype code points to a mid-level generalist programmer, a placeholder art problem to a 2D or 3D artist, and missing sound three months from release to an audio generalist.
3. **Search where indie developers actually look.** Itch.io's jobs board, Discord servers such as Game Dev League and the Unity and Godot communities, r/gamedev and r/gamedevclassifieds, LinkedIn for mid or senior people, and Handshake for recent graduates.
4. **Vet the portfolio.** Ask what technical problem the candidate personally solved, check GitHub commit history, and look for work that shipped in a real game.
5. **Run a small paid test.** For programmers, a paid test of 3-5 hours on a scoped problem shows how the person works. As a starting point, budget $150-300 for it.
6. **Sign IP terms first.** Every contractor or employee agreement needs a clear work-for-hire or IP assignment clause before any file is created.

Be upfront about budget in every listing. If pay is below market, say so and explain the trade, such as equity or revenue share, so the right people self-select.

## Know What You're Buying Before You Shop

Before you post a single job listing, you need brutal clarity on one thing: what does your game require in the next six months, specifically?

Not what would be *nice*. What is actually blocking you from shipping a vertical slice or hitting your next funding milestone. If you're building a narrative adventure in Twine and you can't write dialogue systems yourself, you need a programmer who knows JavaScript or Harlowe. If you're making a physics-heavy platformer in Unity and your prototype is held together with Stack Overflow answers, you need a mid-level generalist who can refactor a mess. If you've never built a build pipeline and your game is releasing on three platforms, that's a specific hire.

Most people posting "game developer wanted" ads skip this step entirely. The listing reads like a wish list for a fictional senior engineer who also handles UI, audio, and "a bit of design." That person either doesn't exist or costs far more than a first hire can and won't answer your Itch.io forum post.

Write down the three things that, if undone, mean your game doesn't ship. That's your actual job description.

## Where to Actually Find Candidates

Job boards work if you pick the right ones. For indie games specifically:

Itch.io has a [jobs board](https://itch.io/jobs). It's small, and [itch.io states the job board is its only paid service](https://itch.io/post/8611638), so check current posting costs before you list. The people browsing it actually understand what indie game development looks like. No one on Itch.io expects a AAA salary. That matters when you're working with limited budget.

Discord is genuinely your best first move. Servers like Game Dev League, r/gamedev's Discord, and engine-specific communities (Unity's official server, Godot's) all have job posting channels. Post there before you pay for anything else.

LinkedIn works for finding senior or mid-level people who want to leave a studio for something smaller, but expect to sift through noise. The signal-to-noise ratio is honestly rough.

Reddit's r/gamedev and r/gamedevclassifieds work depending on how transparent you are about budget. If you're paying below market, say so upfront and explain why (equity, passion project, revenue share). People hunting for those things will self-select. Hiding your budget until the fourth email wastes everyone's time and tanks the relationship before it starts.

Handshake is worth a shot if you're open to recent graduates. A junior programmer fresh out of DigiPen or Full Sail who shipped even one student project is someone to talk to.

## Reading Portfolios Without Getting Fooled

Here's where non-technical founders usually get burned. You look at someone's portfolio, you see a polished game, and you assume they built it. Sometimes they did. Sometimes they were one of twelve people and their actual contribution was a single system that another engineer designed.

Ask specific questions during that first conversation. Skip "tell me about your best project." Instead ask: "Walk me through one technical problem you personally solved on that project. What broke, what did you try first, what actually worked?" Anyone who built it can answer that in detail. Anyone padding their resume will give you a vague answer or deflect.

For programmers, look at GitHub. Not just whether they have one, but what the commit history shows. Consistent commits over months tells you way more than a polished demo. One repo with 400 commits in a two-week burst followed by nothing is a red flag.

For artists, ask to see the early stuff: the blockout, the first concept pass, the thing that didn't make the final game. People who understand craft can talk about their failures. People who only show the finished work are riskier.

If you're hiring a programmer and you have any technical chops, give them a small paid test. Not spec work, not "build this for free." Pay them for 3-5 hours (as a rough guide, $150-300) to solve a scoped problem that mirrors what they'd actually work on. A 2D movement controller in Unity. A Godot shader that does X. You'll learn more about working with that person in one test than in six interviews.

## The Contractor vs. Employee Question

For a first hire at an indie studio, hire a contractor unless you have a really good reason not to. That's not the answer some people want, but it's the honest one.

Employees mean payroll taxes, benefits obligations, state compliance headaches, and in some places, strong protections that make ending a bad fit slow and expensive. If you're a two-person LLC with $80,000 in seed money or Kickstarter funds, you cannot afford to get an employment decision wrong.

Contractors give you flexibility. You scope a contract to a milestone, a feature, a vertical slice. If it works out, you expand. If it doesn't, you pay out and move on. The IRS requires [Form 1099-NEC](https://www.irs.gov/businesses/small-businesses-self-employed/forms-and-associated-taxes-for-independent-contractors) for contractor payments above its reporting threshold, and tools such as Deel or Gusto can help with contractor payments and 1099 generation for US studios.

One real exception: if you have meaningful funding (as a rule of thumb, $500,000 or more), you're building a team of five-plus, and you want someone deeply committed to long-term success, a full-time employee with equity makes sense. Just don't skip the legal setup. Use Clerky or work with an actual games industry attorney (Zachary Strebeck is well-known in indie circles) to get your offer letters, IP assignment agreements, and contractor agreements locked in from day one.

Here's the thing about IP: every single agreement, contractor or employee, needs a clear work-for-hire or IP assignment clause. This is the most common legal mistake first-time studio founders make. Code, art, music written on your dime belongs to your studio, in writing, before any file gets created.

## Running the Actual Interview

Skip brain teasers. Skip "where do you see yourself in five years." You're not a Fortune 500 company and pretending to run a corporate hiring process will feel hollow to everyone in the room.

What actually matters for a small game team:

**Can they work with uncertainty?** Small indie projects change constantly. Scope shifts, design pivots, features get cut. Ask directly: "Tell me about a time a project you were on changed direction significantly. What was your reaction, and how did you adapt?" Candidates who describe pivots as exciting or at least manageable are different from candidates who describe them as frustrating or someone else's fault.

**How do they handle feedback?** Show them something from your current build, ideally something you know has problems. Ask what they'd do differently. You want someone who engages critically with your work without cruelty and without false agreement. Both extremes break small teams.

**Can they communicate asynchronously?** If you're working with a remote contractor, their Slack and Discord messages matter as much as their code. Ask about their preferred working style. Have they worked remotely? What tools did they use? Do they send long detailed updates or short check-ins?

References still matter. Ask for two people they shipped something with, not managers, collaborators. Ask those references one honest question: "Was there ever a point where they frustrated you, and how did they handle it?" That gets you real information. "Would you work with them again?" gets you yes or no.

## What to Actually Pay

This is the section most guides skip because it's awkward. Don't be awkward. Money is information.

Contractor rates vary a lot with experience, specialty and location. As a rough guide for US-based contractors, junior programmers charge the least, mid-level engineers with a solid portfolio more, and senior specialists who know your stack deeply may charge $100 an hour or more, as a starting point. Rates are usually lower outside major metros and outside the US, so check current rates in your market before you budget.

Revenue share deals are fine as a *supplement* to real pay but not as a substitute. "50% of profits when we launch" isn't compensation. It's a lottery ticket. If you don't have budget to pay something real, be straight about that and find a co-founder instead of pretending it's a job.

For tracking budget and contractor costs, a no-code spreadsheet works at the start. Once you're managing multiple contractors, Notion with a proper template or Airtable keeps things organized without heavier software costs. For project management once the hire's made, Linear is genuinely great for small game dev teams. Simple enough for one or two people, structured enough that it doesn't fall apart at ten.

---

## Sources

- [Software Developers, Quality Assurance Analysts, and Testers: Occupational Outlook Handbook (BLS)](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm): Median annual wage for software developers, May 2025: $135,980.
- [Forms and associated taxes for independent contractors (IRS)](https://www.irs.gov/businesses/small-businesses-self-employed/forms-and-associated-taxes-for-independent-contractors): Form 1099-NEC reports payments to independent contractors above a threshold.
- [itch.io forum post on paid services](https://itch.io/post/8611638): Job board is described as itch.io's only paid service.

*Photo: [Zayed Hossain](https://www.pexels.com/@zayed-hossain-52728970) via Pexels*
