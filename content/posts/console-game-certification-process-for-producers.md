---
title: "Getting Your Game Certified: Console Approval Roadmap"
date: 2026-05-24T09:15:10.803142+00:00
draft: false
description: "How console certification works: TRC, XR and Nintendo Guidelines, age ratings, submission steps, how to prepare a Unity game, and the failures to avoid."
image: "/img/heroes/4523032.jpg"
categories: ["industry intel"]
tags: ["console certification", "testing and qa"]
author: "Stephen Brenish"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
slug: "console-game-certification-process-for-producers"
affiliate_disclosure: true
faqs:
 - q: "How far in advance should I start the certification process?"
   a: "Start your internal compliance pass no later than eight weeks before your target ship date. If you're doing a simultaneous multi-platform launch, add another two weeks of buffer. Platform cert windows are largely outside your control, so the only variable you can manage is how ready your build is when it enters the queue."
 - q: "What happens if we fail certification?"
   a: "You'll receive a report listing the failures the platform holder found. You fix the issues, cut a new build, and resubmit. There's no penalty beyond time lost. That said, if you're on a tight retailer-mandated ship date for a physical release, repeat failures can have real business consequences."
 - q: "Can we ship a patch day-one to fix things that didn't make cert?"
   a: "Yes, but the patch goes through its own certification review, which is usually faster. The launch build still has to pass on its own, so a day-one patch can't rescue a build that failed."
 - q: "Is certification different for patches and DLC?"
   a: "Yes, and usually faster. Patch and DLC submissions go through a lighter review process than a full game submission. Turnaround is usually quicker than for a full game submission. The requirements still apply, but the scope of testing is smaller."
 - q: "Do indie studios get treated differently in cert than large publishers?"
   a: "The requirements are the same regardless of studio size. What differs is access to platform support. Larger publishers often have a dedicated platform relations contact who can expedite questions or flag issues before submission. Indie studios working through the standard developer programs typically rely on documentation and developer forums. Joining programs like the ID@Xbox or PlayStation Indies initiative can improve your access to support resources."
 - q: "How do I prepare a Unity game for console certification?"
   a: "Get approved by each platform holder, move the project to Unity Pro, and install the closed-platform modules you then get access to. Build for the console early, route accounts, achievements and saves through one layer such as Unity's Platform Toolkit, then test the build against the TRC, XR or Nintendo Guidelines on real hardware before you submit."
 - q: "Do I need a developer account to get my game certified?"
   a: "Yes. You need an approved developer account and access to the platform's partner portal before you can submit a build. Registration can take weeks, so start it well before you plan to submit."
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
lastmod: 2026-12-29T21:00:00Z
---
You've just hit your ship date. The build is stable, the team is exhausted, and someone in the room asks, "So how long does cert actually take?" The honest answer is: longer than you budgeted, almost certainly. Each submission takes time, turnaround varies by platform and by season, and a single failure means another round. If you didn't plan for that buffer, you're already in trouble. Console certification is the mandatory approval process where Sony, Microsoft, or Nintendo tests your game against their technical requirements before it can release on their platform. To get through it, you register as a developer, secure age ratings, build a submission-ready binary, test it against the platform's requirements, submit it through the partner portal, and fix any failures. This article is for producers who want to stop being surprised by that timeline.

## What Certification Actually Is (and Why It Exists)

Cert isn't a formality. It's a mandatory quality and compliance gate controlled by the platform holder. Sony, Microsoft, and Nintendo each maintain their own set of technical requirements, and your game has to pass every single applicable one before it can appear on their storefronts.

These requirements aren't arbitrary. They're designed to protect the platform experience: consistent network behavior, correct handling of system-level events like low storage or incoming calls, accessibility standards, age rating compliance, and crash-free operation across all supported hardware SKUs. Players expect a certain floor of quality when they buy from a walled-garden storefront. Certification is how the platform holder enforces it.

Each platform runs its own process with its own documentation. The mechanics differ, but the stakes don't: fail, and you don't ship.

{{< take >}}
The late-stage surprise is usually not one big bug. It's the platform edge cases nobody hits in normal playtesting: suspend and resume, a controller disconnecting mid-match, switching accounts, child-account permissions, and losing the network during a session. Run a full pre-cert pass against the TRC, XR or Lotcheck list by alpha, not after content lock. Treat every requirement as a ticket with an owner. Also schedule at least one resubmission as if you know you'll need it. Each failed submission can cost days or weeks in the queue, and that time comes out of your launch window.
{{< /take >}}

## The Cert Requirements Documents You Need to Read Before Your Pre-Alpha

Read the technical requirements documentation now, not six weeks before submission. All three major holders publish their requirements documents through their developer portals. Sony has the Technical Requirements Checklist (TRC). Microsoft has the [Xbox Requirements (XR)](https://docs.xbox.com/publishing/certification/console-cert-tested-requirements). Nintendo has their Guidelines documentation.

![A game disc passing through a security gate with a green check mark light](/img/heroes/z2-console-game-certification-process-for-producers.jpg)

These documents are dense, sometimes hundreds of items long, but they're your actual test plan. The ones that bite studios most often are:

- **Save and load behavior**: Your game must handle corrupt or missing save data gracefully, without crashing or hanging.
- **Network error handling**: Every online feature must fail cleanly if the connection drops mid-session.
- **System notifications**: If a party invite, trophy notification, or system alert appears during gameplay, your game can't break.
- **Suspend and resume**: On modern consoles, players can put their system in rest mode and come back. Your game needs to handle that without data loss.
- **Trophy and Achievement integration**: These must behave exactly as the platform specifies, including offline unlocking behavior.

Assign someone on your team the explicit job of tracking your compliance against these requirements from day one. It's infinitely easier to build to spec than to retrofit compliance in the last two months.

## The Submission Process, Step by Step

This is the part producers actually need to manage. The exact steps vary by platform, but here's the general shape:

1. **Complete your first-party developer registration**: You need an approved developer account and access to the partner portal before you can submit anything. On Xbox, for example, [certifying a game requires an active Partner Center account](https://docs.xbox.com/publishing/game-publishing/tutorial-xbox-managed/how-to-certify-a-game). This alone can take weeks if you haven't started the process.
2. **Obtain your age ratings**: You'll need ratings from ESRB (North America), PEGI (Europe), and any other relevant regional bodies before submission. Apply early. [IARC](https://web.iarcservices.com/) (the unified self-classification tool) speeds this up for digital releases, because it lets developers obtain ratings for multiple territories and storefronts at once through a single system.
3. **Build your submission binary**: This is a cert-specific build, not your debug build. It has to be close to final, with [gold master-level stability](/posts/what-is-a-game-milestone-alpha-beta-gold/).
4. **Run your internal first-party compliance pass**: Using the requirements documents, your QA team needs to systematically verify your build against every applicable requirement. Use a spreadsheet or a purpose-built test management tool. Zephyr Scale inside Jira or TestRail are both solid choices here.
5. **Submit your build and documentation through the partner portal**: This includes your submission form, marketing assets, and any required legal agreements. Missing documentation is a fast path to rejection.
6. **Wait for first-party QA**: The platform holder's team will test your build. Turnaround varies by platform and by season, and queues tend to lengthen ahead of the holidays, so ask for current estimates when you book.
7. **Address any certification failures (CFs)**: If you fail, you'll get a report. On Xbox, [Condition for Resubmission (CFR) issues are title-failing issues that must be fixed before resubmission](https://learn.microsoft.com/en-us/gaming/game-publishing/concepts/certification/certification-guide). Fix the issues, cut a new build, resubmit. This cycle can repeat.
8. **Receive cert approval**: Once you pass, you'll get a cert approval and can schedule your release date.

Plan for at least two submission attempts. Plenty of games don't pass on the first try. That's not a failure of your team; it's the reality of how many requirements exist. The [game development schedule planner](/game-development-schedule-planner/) builds that resubmission window into your dates automatically.

## How to Prepare a Unity Game for Console Certification

Unity doesn't certify anything for you, and the platform holder tests a Unity game against the same requirements as any other. What changes is the setup work, and most of it has a lead time a producer needs to own.

| When | What to do | Who owns it |
|---|---|---|
| Before you commit to a console date | Apply to each platform holder. Unity's [console page](https://unity.com/solutions/console) sends you to Nintendo, Sony and Microsoft for approval first, and lists Unity Pro as required | Producer |
| Right after approval | Install the closed-platform modules and packages, and get a build running on a dev kit, even an ugly one | Lead engineer |
| Pre-alpha | Decide how the game handles accounts, achievements and save data on every platform | Lead engineer and producer |
| Alpha onward | Turn each TRC, XR or Guidelines item that applies into a ticket, and test it on hardware | QA lead |
| Before submission | Freeze the Unity version and run the full compliance pass on the submission build | Producer and QA lead |

Accounts, achievements and saves deserve the early decision, because they touch rules on every console. Unity's [Platform Toolkit](https://docs.unity3d.com/Packages/com.unity.platformtoolkit@1.0/manual/index.html) puts all three behind a single API, which Unity says is meant to help you meet submission and certification requirements on several platforms at once. It [supports](https://docs.unity3d.com/Packages/com.unity.platformtoolkit@1.0/manual/install-platform-modules.html) PlayStation 5, Xbox Series X|S, Xbox One, Switch and Switch 2. You can also simulate different platform behaviors in the editor.

Editor tests catch logic errors early. They don't replace a pass on real hardware, where suspend and resume, controller disconnects, memory limits and load times show up.

## Platform Comparison: What's Different Between Sony, Microsoft, and Nintendo

| Factor | PlayStation (Sony) | Xbox (Microsoft) | Switch (Nintendo) |
|---|---|---|---|
| Requirements documentation | TRC (Technical Requirements Checklist) | Xbox Requirements (XR) | Guidelines on the Nintendo Developer Portal |
| Where you manage submissions | PlayStation Partners | Partner Center | Nintendo Developer Portal |
| Age ratings | ESRB, PEGI and IARC as applicable | ESRB, PEGI and IARC as applicable | ESRB, PEGI and IARC as applicable |
| Physical release | Arranged with the platform holder or your publisher | Arranged with the platform holder or your publisher | Game cards are manufactured through Nintendo |

Budget the timeline separately for each platform you ship on. Requirements, tooling and turnaround differ, and passing on one platform tells you nothing about the others. If you ship on handheld hardware such as Switch, give memory and performance particular attention.

## Common Certification Failures and How to Prevent Them

The same categories of failures show up across almost every studio going through cert for the first time.

**Crash on edge-case hardware configurations**: Test on every hardware SKU the platform supports, including older models and digital editions. A PS5 crash on the disc version that doesn't happen on the digital edition is a cert failure.

**Improper handling of mid-session events**: A notification pops up, the player gets a friend request, or the system goes into standby. If your game can't handle these cleanly, you'll fail.

**Incorrect trophy or achievement logic**: Offline unlocking needs to sync properly. Trophies can't be awarded for things that haven't happened. Platinum logic must work correctly.

**Missing or broken localization**: If you've declared support for a language, every piece of player-facing text and UI must be translated. Partial localization gets flagged.

**Store page asset errors**: Wrong resolutions, incorrect aspect ratios, missing required screenshots. This sounds trivial, but it delays submission.

Run a pre-certification audit six to eight weeks before your planned submission date. This gives you time to fix issues without torching your ship date.

## Tools That Help Producers Manage Cert

You don't need to manage this process in a spreadsheet and prayer.

**TestRail** is purpose-built for test case management. Create a test suite directly mapped to the TRC or XR document items and track your team's compliance pass results in one place.

**Jira with Zephyr Scale** works well if your studio already lives in Jira. You get test cycle tracking alongside your existing project backlog.

**Notion or Confluence** are solid for building your certification knowledge base. Document every certification failure you receive, how you fixed it, and what caused it. That institutional memory is gold on your next project.

Before your first submission, run the build through the [console certification readiness checklist](/console-certification-checklist/). It covers the areas every platform tests, saves your progress, and exports to CSV for your test tracker.

---

Certification isn't the enemy. It's a system you can learn, plan for, and build around. The studios that get blindsided are the ones who treated it as someone else's problem until the last month of development. The ones who ship on time are the ones who made compliance a first-class part of production from the start. That's the whole secret.

## Sources

- [Certification Tested XBOX Requirements for XBOX Games - XBOX Game Development Documentation](https://docs.xbox.com/publishing/certification/console-cert-tested-requirements): Official Xbox Requirements (XR) list used in console certification.
- [Certification step-by-step guide - Game Publishing Guide](https://learn.microsoft.com/en-us/gaming/game-publishing/concepts/certification/certification-guide): Xbox XR testing stages and CFR failures that block release.
- [Certify a game - XBOX Game Development Documentation](https://docs.xbox.com/publishing/game-publishing/tutorial-xbox-managed/how-to-certify-a-game): Xbox certification prerequisites, including an active Partner Center account.
- [Unity, console development](https://unity.com/solutions/console): platform holder registration and the Unity Pro requirement.
- [Unity Platform Toolkit manual](https://docs.unity3d.com/Packages/com.unity.platformtoolkit@1.0/manual/index.html): one API for accounts, achievements and save data.
- [IARC](https://web.iarcservices.com/): IARC gives ratings for multiple territories and storefronts via one system.

*Photo: [Polina Tankilevitch](https://www.pexels.com/@polina-tankilevitch) via Pexels*
