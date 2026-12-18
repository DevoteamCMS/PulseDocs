---
title: What You Can Do with Pulse MCP
layout: default
parent: Pulse MCP Server
grand_parent: Pulse Ecosystem
nav_order: 1
permalink: /pulse-ecosystem/mcp-server/use-cases/
description: "Five ready-made prompts for asking your AI assistant about Pulse cloud costs, ownership, savings, budgets and compliance."
---

# What You Can Do with Pulse MCP
{: .no_toc }

Pulse pages answer the questions we built them for. Your AI assistant, connected to the Pulse MCP server, answers yours.
{: .fs-6 .fw-300 }

Take one question: *"How much of our cloud spend does nobody own, why, and what could we save?"* In Pulse, that means four pages: Costs, Asset Ownership, Tags and Cost Savings. With the MCP server, you ask it once. This is the answer for Demo Company:

> Last month, €15,421 of €45,655 (34%) ran on assets in no Asset Group. 1,747 of 4,678 assets (37%) carry no tags at all, led by 306 EC2 instances and 293 EC2 volumes. Separately, 29 open recommendations could save €9,251 a month. Tagging the 306 EC2 instances is the quickest way to shrink the unowned share.

One question, four data sources, one answer you can act on.

Not connected yet? Set up your AI app first: [Pulse MCP Server](../mcp-server.md).

<details open markdown="block">
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Why Ask Your Assistant

The assistant reads the same Pulse data you see, under your own sign-in. What changes is what you can do with it:

- **Combine areas.** Costs, ownership, tags, savings, budgets and compliance in one question.
- **Group it your way.** By application tag, team, cost centre or environment.
- **Bring your own context.** Paste a project list or attach a CMDB export and ask how Pulse data maps to it.
- **Get the format you need.** A one-line answer, a table, a chart, a note to an owner or a summary for leadership.

---

## Five Things to Try

Copy a prompt, replace *Demo Company* with your company name in Pulse, and send it. Each example answer was given for Demo Company on 15 December 2026. Your answers show your own data.

### 1. Monthly Cost Review

```
Give me last month's cloud spend for Demo Company, the forecast for this month, the three biggest services and any account growing faster than 5%. Show the growth per account as a chart.
```

**Reads:** cost totals by service and by subscription.

**Example answer:** Last month cost €45,655. This month is forecast at €46,297 (+1.4%). The biggest services are Azure Virtual Machines (€12,647), Amazon EC2 (€6,742) and Azure SQL Database (€5,705). Three accounts are forecast to grow faster than 5%: AWS pulse-demo-data (+11.1%), Azure Development (+6.9%) and GCP pulse-demo-web (+5.6%).

![Horizontal bar chart of forecast December growth versus November per Demo Company account; AWS pulse-demo-data +11.1%, Azure Development +6.9% and GCP pulse-demo-web +5.6% highlighted](../../assets/images/mcp-server/mcp-monthly-cost-review.png)

**Instead of:** the Costs page, viewed twice with different groupings, plus your own maths.

**Follow up:** *"Which assets are behind the growth in pulse-demo-data?"*

### 2. Cost per Application

```
Show cost and asset count per application, using the project tag. How much spend has no project tag?
```

**Reads:** asset counts and cost grouped by tag value.

**Example answer:**

| Application | Assets | Cost last month |
| --- | --- | --- |
| analytics | 147 | €4,398 |
| storefront | 189 | €3,353 |
| core-platform | 181 | €2,184 |
| core-api | 10 | €2,143 |
| No project tag | 2,403 | €16,964 |

core-api costs as much as core-platform with one eighteenth of the assets. 37% of spend has no project tag, so it can't be charged to an application.

**Instead of:** filtering the Assets page once per tag value.

**Follow up:** *"Which of the untagged assets cost the most?"*

### 3. Savings Shortlist

```
What are our open cost savings, which single action saves the most, and how many recommendations have we already implemented?
```

**Reads:** Cost Savings overview and the open recommendations list. Needs Pulse Premium or Managed Cloud Economics.

**Example answer:** 29 open recommendations could save €9,251 a month. One Azure commitment discount alone is worth €3,260, 35% of the total. Rightsizing adds €3,879 across 11 resources. Of the recommendations you have already acted on, you implemented 79%.

**Instead of:** the Cost Savings page, sorted and filtered by hand.

**Follow up:** *"Write a short note to each owner with their rightsizing items."*

### 4. Budget Gaps

```
Which of our subscriptions have no budget, and how much do they spend? Will any budget be exceeded this month?
```

**Reads:** budgets, budget coverage and cost forecast per subscription.

**Example answer:** 6 of your 12 subscriptions have no budget. Together they spent €15,185 last month, a third of your total.

| Subscription | Cloud | Cost last month |
| --- | --- | --- |
| pulse-demo-platform | GCP | €4,421 |
| Data Platform | Azure | €4,017 |
| Non-Production | Azure | €3,895 |
| pulse-demo-analytics | GCP | €1,402 |
| Development | Azure | €1,046 |
| pulse-demo-web | GCP | €404 |

Three budgets will be exceeded this month: AWS pulse-demo-sandbox (129% of budget), AWS pulse-demo-data (127%) and Azure Shared Services (103%). Together they will run €0.8k over.

**Instead of:** comparing the Budgets page with the Costs page.

**Follow up:** *"Suggest a monthly budget for each subscription without one."*

### 5. One-Page Summary for Leadership

```
Write a five-line summary of our cloud spend, savings and compliance for our CIO.
```

**Reads:** cost totals, Cost Savings and compliance posture.

**Example answer:** Spend is stable at about €46,000 a month. Open savings are worth €9,251 a month, 20% of spend. Compliance scores range from 79.4% to 89.3% across 15 frameworks. The weakest is CIS Controls v8.1 on Azure, with 262 non-compliant items.

**Instead of:** three pages and a slide you build yourself.

**Go further:** turn it into a three-slide deck in [Lab: Build a Leadership Deck from Pulse with Claude](lab-leadership-deck.md).

---

## Before You Rely on an Answer

Ask the assistant which period, currency and filters it used, and compare one figure with the matching Pulse page. For more on getting good answers, see [Tips for Better Answers](../mcp-server.md#tips-for-better-answers). For what the assistant can and cannot read, see [What Your Assistant Can See](../mcp-server.md#what-your-assistant-can-see) and [Privacy and Safety](../mcp-server.md#privacy-and-safety).

---

## Related

- Set up your AI app: [Pulse MCP Server](../mcp-server.md)
- [Lab: Build a Leadership Deck from Pulse with Claude](lab-leadership-deck.md)
- [Lab: Cloud Health Widget on Your iPhone](lab-iphone-widget.md)
