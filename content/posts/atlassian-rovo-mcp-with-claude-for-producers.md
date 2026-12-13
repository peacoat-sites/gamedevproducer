---
title: "Atlassian Rovo MCP With Claude: What a Game Producer Can Automate"
date: 2026-12-13T17:30:00+00:00
lastmod: 2026-12-13T17:30:00+00:00
draft: false
description: "Connect Claude to Jira and Confluence with Atlassian's official MCP server: setup for Claude, Claude Desktop and Claude Code, the permissions that matter, and the producer tasks worth automating."
image: "/img/heroes/15543122.jpg"
categories: ["ai for producers"]
tags: ["ai in games", "dev tools", "task estimation"]
author: "Stephen Brenish"
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
slug: "atlassian-rovo-mcp-with-claude-for-producers"
faq:
  - q: "What is the Atlassian Rovo MCP server?"
    a: "It is Atlassian's official remote MCP server. It lets AI tools such as Claude, ChatGPT, Cursor and VS Code work with Jira, Confluence, Jira Service Management, Bitbucket, Compass and other Atlassian apps, using your own Atlassian login."
  - q: "What is the endpoint for Claude Code?"
    a: "Atlassian recommends https://mcp.atlassian.com/v2/mcp. Add it with: claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp, then run /mcp to sign in. The older v1 /sse endpoint stops being supported after 30 June 2026."
  - q: "Do I need Rovo licenses to use it with Claude?"
    a: "Check your Atlassian plan and admin settings. The server needs an Atlassian Cloud site, and your org admin controls which external AI tools can connect and whether API token sign-in is allowed."
  - q: "Can Claude delete Jira issues through it?"
    a: "Not by default. Atlassian keeps the delete and admin-level Jira tools switched off until an org admin enables them."
---

Atlassian's own MCP server is the cleanest way to give Claude access to Jira and Confluence. It is official, hosted by Atlassian, signs in with your account, and respects every permission you already have. For a producer, that turns Claude from a writing assistant into something that can read the actual state of the project.

This is the setup and automation guide. For the wider picture of connecting Jira, Confluence and Slack together, start with [Claude connectors for game producers](/posts/claude-connectors-for-game-producers/).

## What it covers

The server reaches Jira, Confluence, Jira Service Management, Bitbucket Cloud and Compass, plus newer Atlassian apps such as Loom, Goals and Teams. It needs an **Atlassian Cloud** site; studios on self-hosted Jira Data Center are not covered by Atlassian's hosted server.

Two details matter for a production team:

- **Permissions carry over.** Every action respects your existing access, including project and space roles. If you cannot see the unannounced project, neither can Claude.
- **Destructive tools are off.** Atlassian ships the delete and admin-level Jira tools disabled until an org admin turns them on.

## Setup

### Claude on the web

Open the Atlassian listing in the [Claude connectors directory](https://claude.ai/directory/connectors/atlassian), choose to add it, sign in with your Atlassian account and approve access to your site.

### Claude Desktop

Atlassian's instructions point to **Settings → Extensions → Browse extensions**, then a search for "Atlassian".

### Claude Code

```
claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp
```

Then run `/mcp` inside Claude Code to sign in. Use the v2 endpoint; Atlassian ends support for the old v1 `/sse` endpoint after 30 June 2026, so older guides that use it will break.

### Before you connect

Sign-in uses OAuth by default. API token sign-in is also supported, but an org admin has to enable it, and Jira Service Management tools need it. Admins can also allow or block specific external AI tools, so if the connection is refused, that is the first thing to ask IT about.

## What a producer can automate

These are ordered from safest (read-only) to the ones that write back to Jira.

| Task | Reads | Writes | Start here? |
|---|---|---|---|
| Sprint summary by team | Jira | No | Yes |
| Blocked and aging ticket sweep | Jira | No | Yes |
| Milestone criteria vs ticket status | Confluence, Jira | No | Yes |
| Decision log from meeting notes | Confluence | Draft page | After a few weeks |
| Ticket hygiene (missing owners, estimates, components) | Jira | Optional comments | After a few weeks |
| Bulk ticket creation from a feature brief | Confluence | Creates issues | Only with review |

### Sprint summary by team

> Using Jira, summarise sprint 14 for project LANTERN by team: committed vs completed points, carry-over, anything added after sprint start, and blocked issues older than two days with owners. Keep it to one screen.

This is the core of a [sprint review](/posts/sprint-planning-for-game-development-teams/) and the raw material for your weekly status.

### Blocked and aging sweep

> Find every LANTERN issue in progress for more than 10 days or blocked with no comment in 3 days. Group by assignee and suggest one question I should ask each person.

The suggested questions are the useful part. It turns a list into a set of five-minute conversations.

### Milestone readiness

> Read the Alpha milestone page in Confluence. Map each acceptance criterion to the Jira issues that deliver it and their status. List criteria with no linked issue, and issues still open.

Run it a few weeks out from every [milestone](/posts/how-to-set-realistic-game-dev-milestones/) and again the week of.

### Ticket hygiene

> List LANTERN stories in the next two sprints with no estimate, no owner or no component. Draft a comment for each asking for the missing field, but do not post anything.

Once you trust the output, you can let it post the comments. Keep "do not post anything" in the prompt until then.

### Bulk ticket creation

Breaking a feature brief into epics and stories is where Claude saves the most typing and carries the most risk. Ask for the breakdown as a table first, review it with the lead, then ask Claude to create exactly those issues. Never let it create from the brief in one step.

## Where this stops being a producer's call

Writing to Jira at scale, enabling API tokens and allowing a new AI tool against company data are IT and security decisions at most studios. Bring them a short proposal: which projects, read-only to start, which prompts you will run, and how you will review changes. That conversation goes faster when it is specific.

## Sources

- [Atlassian MCP server (official GitHub)](https://github.com/atlassian/atlassian-mcp-server)
- [Atlassian connector in the Claude directory](https://claude.ai/directory/connectors/atlassian)
