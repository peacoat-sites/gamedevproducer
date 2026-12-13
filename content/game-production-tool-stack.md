---
title: "Game Production Tool Stack Picker: Tracking, Docs, Version Control and AI"
hide_title: true
date: 2026-12-13
lastmod: 2026-12-13
slug: "game-production-tool-stack"
categories: ["production"]
tags: ["dev tools", "version control", "ai in games"]
tool: true
description: "Answer four questions to get a starting production tool stack for your game team: task tracking, docs, version control, builds, communication, bug reports, playtesting and where AI fits."
image: "/img/heroes/14553707.jpg"
author: "Stephen Brenish"
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
faqs:
  - q: "What project management tool is best for game development?"
    a: "For small teams, Codecks and HacknPlan are built for games and easy for artists and designers to adopt. Larger studios and most publishers use Jira, so it is often required once you work with partners. Linear suits teams that already work like software teams. The best tool is the one the whole team keeps up to date."
  - q: "Should a game team use Git or Perforce?"
    a: "Git with Git LFS is free and works well for small teams and engines with text-based assets, such as Godot. Perforce is the long-standing standard for Unreal and large binary assets because of its file locking and performance with big files, and it has a free tier for small teams. Unity Version Control is a strong option inside Unity."
  - q: "Where does AI fit in a production tool stack?"
    a: "Start with the AI built into tools you already have, such as meeting summaries and tracker assistants. Then add a general assistant with connectors to your tracker, docs and chat for status, resourcing and risk work. Engineering teams often add a coding assistant. At that point, write a short AI policy covering approved tools, what data can go in, and how AI use is logged for store disclosures."
---

The right tools will not make a game, but the wrong ones quietly tax every person on the team every day. This picker gives you a sensible starting stack for your team size, engine and budget, one pick per job with the reason behind it, including where AI should fit.

{{< stack-picker >}}

{{< ai-box title="Audit the tools you already have" intro="Before adding anything, ask your assistant to review what you use today. With connectors it can look at your tracker and docs directly." >}}
I am a producer on a game team of [TEAM SIZE] using [ENGINE]. Our current tools are: [LIST TOOLS FOR TRACKING, DOCS, VERSION CONTROL, BUILDS, CHAT, BUGS].

1. For each job (tracking, docs, version control, builds, communication, bug reporting, playtesting), say whether our current tool is a good fit for our size, and why.
2. List overlaps where two tools do the same job and information gets split.
3. List jobs we are not covering at all.
4. Recommend at most two changes for the next quarter, with the migration effort for each.
5. List the AI features already included in the tools we pay for that we are probably not using.

Do not recommend tools just because they are new. Prefer fewer tools that the team keeps up to date.
{{< /ai-box >}}

## How to roll out a new tool without losing the team

- **Change one thing at a time.** Moving tracker, wiki and version control in the same month guarantees lost work and frustrated people.
- **Migrate the current milestone only.** Archive the old system read-only instead of moving years of history.
- **Pick an owner.** Someone keeps the workflow simple, fields tidy and permissions right. Usually the producer.
- **Measure adoption, not setup.** A tool is working when people update it without being asked.

## Related tools

- [AI for Game Producers](/ai-for-game-producers/): connect AI to Jira, Confluence, Drive and Slack.
- [Game Engine Comparison](/game-engine-comparison/): compare engines by language, focus, pricing and royalties.
- [Sprint Capacity Calculator](/sprint-capacity-calculator/): plan sprints on real team hours.
