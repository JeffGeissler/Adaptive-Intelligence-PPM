---
title: Demo
nav_order: 6
permalink: /demo/
---

# Workshops and demonstrations

## Would You Fund This?

A fictional onboarding team has one sprint to improve a nine-business-day median wait. Use the [participant exercise](https://github.com/JeffGeissler/Adaptive-Intelligence-PPM/blob/main/demo/would-you-fund-this/participant.md) for independent voting. The [facilitator guide](https://github.com/JeffGeissler/Adaptive-Intelligence-PPM/blob/main/demo/would-you-fund-this/facilitator.md) contains staged evidence and private debrief notes. Keep it out of participant sessions.

## Resolve Faster

A fully fictional demo for talks and workshops. **Lumen Ridge Outfitters**, an invented online retailer, runs a program to cut customer-support resolution time without hurting quality. Its records are spread across the tools many teams actually use:

| Tool | What lives there |
|---|---|
| **monday.com** | Portfolio candidates and the executive status board, including a stale *green* status |
| **Jira** | Delivery backlog, test tracker, risks, and dependencies |
| **GitHub** | AIPPM records (outcome agreements, decision briefs, experiment cards) as issue forms on a Project board |
| **Documents** | Status notes, a vendor email, a business case, and experiment results |
| **Slack or Teams (optional)** | Synthetic thread context for acceptance scope, an unscheduled review, tentative capacity, and benefit overlap; local fixtures, not a provisioned live environment |

The data contains realistic tensions on purpose: contradictory status reports, a missing baseline, a scarce shared team, sunk-cost pressure, a failed experiment, and "savings" that are only released time. Each tension demonstrates one AIPPM skill.

Everything you need is in the [`demo/` folder on GitHub](https://github.com/JeffGeissler/Adaptive-Intelligence-PPM/tree/main/demo):

- **`README.md`**: setup for Jira Cloud Free, monday.com, and GitHub.
- **`scenario.md`**: the story, cast, and timeline.
- **`walkthrough.md`**: a 20-minute run of show, plus a prompt for each skill and what a good answer should notice.

All names, organizations, and numbers are synthetic.

For a connected portfolio story, use the [cross-source interaction script](https://github.com/JeffGeissler/Adaptive-Intelligence-PPM/blob/main/demo/portfolio-interactions.md). It includes bounded source access, conditional allocation scenarios, follow-up questions, and source-failure variants. The [evaluation protocol](https://github.com/JeffGeissler/Adaptive-Intelligence-PPM/blob/main/evals/cross-source-portfolio.md) separates prepared demonstrations from measured accuracy, usefulness, and total human effort. No efficiency gain is claimed from the script alone.

The [two-agent action-brief demo](https://github.com/JeffGeissler/Adaptive-Intelligence-PPM/blob/main/demo/multi-agent-review.md) extends the story to agents exchanging evidence and challenging risks, issues, and blockers before identifying PM/team actions. It includes unavailable-agent and disagreement variants; actual cooperation requires host support.

## Use the demo in a PMO review

Ask the sponsor which improvement deserves the next unit of capacity. Trace one support case from intake through resolution, check whether it reopened, and compare the options with the receiving team. Use the [advisory skills]({{ "/skills/" | relative_url }}) to document the evidence and the decision.
