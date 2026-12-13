---
title: "Sprint Capacity Calculator for Game Teams"
hide_title: true
date: 2026-12-13
lastmod: 2026-12-13
slug: "sprint-capacity-calculator"
categories: ["planning"]
tags: ["agile methods", "team management", "production planning"]
tool: true
description: "Free sprint capacity calculator: subtract time off, meetings and interrupts, see focus hours by discipline, spot bottlenecks and get a safe story point commitment from recent velocity."
image: "/img/heroes/159393.jpg"
author: "Stephen Brenish"
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
faqs:
  - q: "How do you calculate sprint capacity?"
    a: "For each person, take the working days in the sprint minus time off, multiply by the hours per day left after meetings and admin, then by their share of time on this team. Multiply the total by a focus factor (usually 70 to 85 percent) to account for interruptions, reviews and bug fixes nobody planned."
  - q: "What is a focus factor?"
    a: "The share of available hours that actually goes into planned sprint work. Code review, helping teammates, build breaks and urgent bugs eat the rest. New teams and live games tend to run lower; stable teams on a single product run higher."
  - q: "How many story points should we commit to?"
    a: "Use your recent velocity, scaled by how this sprint's capacity compares with those sprints. Commit to the lower end of the range and pull in more work if you finish early. Missing commitments every sprint erodes trust faster than committing a little less."
  - q: "Why does the calculator show capacity by discipline?"
    a: "Game teams rarely run out of total hours; they run out of one discipline. If the sprint needs three days of animation and you have one animator at half time, that is your bottleneck whatever the total says."
---

Sprint planning goes wrong when the team commits against the hours on paper instead of the hours they really have. Holidays, meetings, support work and that one person shared with another team all come out of the same pot.

Enter the sprint and the people in it. The calculator shows real focus hours, how they split by discipline, where coverage is thin, and a safe commitment based on your recent velocity. Your team saves in this browser for next sprint.

{{< sprint-capacity >}}

{{< ai-box title="Build the capacity table from your calendar and Jira" intro="If your assistant has connectors to your calendar or HR tool and Jira, let it gather the numbers. Otherwise paste the team list, time off and last sprints' velocity." >}}
Help me plan capacity for the next sprint of my game team, from [START DATE] to [END DATE].

Using your connectors (calendar or shared time-off calendar, and Jira) or the data I paste:
1. Make a table: Person | Discipline | Days off this sprint | % of time on this team.
2. From Jira, give the completed story points for each of our last 3 sprints.
3. List anyone who is shared with another team or has on-call or support duty this sprint.
4. List the stories planned for this sprint that need a discipline with little capacity, so we can rebalance before planning.

Only use real data. Mark anything you could not find as unknown.
{{< /ai-box >}}

## Reading the results

**Focus hours** is what the team can realistically put into planned work. If it is far below what you expected, look at the meeting load first; an hour of meetings a day per person is often 15 to 20 percent of the sprint.

**Share of paid hours** shows how much of the team's time goes to sprint work at all. Watch the trend over several sprints. A steady fall usually means growing support, process or interrupt load.

**Thin coverage** lists disciplines with little capacity this sprint. Move work that needs them earlier, find help, or plan around them.

**Points to commit** scales your recent velocity by this sprint's capacity. If you leave the capacity field for those sprints blank, it assumes the team was the same size.

## Related tools

- [Task Estimate Calculator](/task-estimate-calculator/): estimates with honest ranges to plan against.
- [Schedule & Milestone Planner](/game-development-schedule-planner/): see how sprints add up to milestones.
- [AI for Game Producers](/ai-for-game-producers/): resource allocation and multi-team status prompts.
