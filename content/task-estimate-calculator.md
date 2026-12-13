---
title: "Task Estimate Calculator: Three-Point (PERT) Estimates for Game Teams"
hide_title: true
date: 2026-12-13
lastmod: 2026-12-13
slug: "task-estimate-calculator"
categories: ["planning"]
tags: ["task estimation", "production planning", "scope management"]
tool: true
description: "Free three-point estimate calculator for game development: enter best, likely and worst case days per task and get totals at 50%, 80% and 95% confidence, plus the tasks to break down."
image: "/img/heroes/159369.jpg"
author: "Stephen Brenish"
author_slug: "stephen-brenish"
author_title: "Lead Game Producer"
author_bio: "Stephen Brenish is a Lead Game Producer and the founder of GameDevProducer, with 14+ years shipping and running live games at scale, previously as a Senior Program Manager at Blizzard Entertainment. Certified ScrumMaster."
faqs:
  - q: "What is a three-point estimate?"
    a: "Instead of one number, the person doing the work gives a best case, a most likely case and a worst case. The PERT formula weights them as (best + 4 x likely + worst) / 6 to get an expected duration, and the spread between best and worst gives a measure of uncertainty."
  - q: "Why do single-number estimates slip?"
    a: "A single number is usually close to the most likely case, and most tasks can overrun by far more than they can underrun. Add up enough most-likely numbers and the total is almost always too low. Three-point estimates make that skew visible."
  - q: "Which number should I commit to?"
    a: "Use the 80 percent figure for commitments and keep the gap between 80 and 95 percent as visible buffer. Committing to the 50 percent figure means you expect to miss about half the time."
  - q: "Can AI estimate tasks for me?"
    a: "Let AI break a feature down and suggest which tasks look uncertain, but get the numbers from the people doing the work. An estimate nobody on the team owns is a guess. The prompt on this page asks the AI for the breakdown and the questions to ask, then you fill in the team's numbers."
---

Most schedules slip for the same reason: every estimate is a single most-likely number, and most-likely numbers add up to a total that is almost always too low. A three-point estimate fixes that by asking for the best case and the worst case as well, then turning the spread into a date you can defend.

Enter each task with its best, likely and worst case in days. The calculator gives you totals at 50, 80 and 95 percent confidence and flags the tasks whose range is so wide they need breaking down first.

{{< estimate-calc >}}

{{< ai-box title="Break a feature down, then estimate with your team" intro="Use this with your assistant to get a task list with the right shape. Fill in the best, likely and worst numbers with the people doing the work, then paste the rows into **Paste from AI or a spreadsheet** above." >}}
I am a game producer planning this feature: [FEATURE]. Context: [GAME, ENGINE, TEAM SIZE].
(If you have a Confluence or Google Drive connector, read the design doc for this feature first.)

1. List the questions design must answer before anyone estimates.
2. Break the feature into tasks small enough for one person to finish in 1 to 5 days, grouped by discipline.
3. Output the tasks as a table with exactly these columns and nothing else in the table:
Task | Best case days | Likely days | Worst case days
Leave the three number columns blank; my team will fill them in.
4. Mark tasks that look risky or unclear so we spike them first.
{{< /ai-box >}}

## How the calculator works

For each task it uses the PERT formula: expected = (best + 4 x likely + worst) / 6, with a standard deviation of (worst - best) / 6. It adds the expected values, combines the deviations, and reports the total at three confidence levels. The 80 percent number is the one to commit to; the gap up to 95 percent is your buffer, and it should be visible on the schedule, not hidden inside each task.

The comparison with the sum of likely values is the point. That is the number most plans use, and it is why most plans are late.

## Getting honest three-point estimates

- **Ask the person who will do the work.** Your job is to ask good questions, not supply the numbers.
- **Ask for worst case last.** People anchor on the first number they say. Ask for likely, then best, then "what would have to go wrong for this to take much longer, and how long would that be?"
- **Treat wide ranges as information.** A task estimated at 2 to 15 days is telling you something is unknown. Spike it or break it down before committing to it.
- **Track actuals.** Compare actual time with the estimate at each retro. Teams that see their own history estimate better within a few sprints.

## Related tools

- [Sprint Capacity Calculator](/sprint-capacity-calculator/): check the total against the hours your team really has.
- [Risk Register Builder](/game-production-risk-register/): turn the widest ranges into tracked risks.
- [AI for Game Producers](/ai-for-game-producers/): more prompts for planning, status and resourcing.
