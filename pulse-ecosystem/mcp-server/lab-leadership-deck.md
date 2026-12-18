---
title: "Lab: Build a Leadership Deck from Pulse with Claude"
layout: default
parent: Pulse MCP Server
grand_parent: Pulse Ecosystem
nav_order: 2
permalink: /pulse-ecosystem/mcp-server/lab-leadership-deck/
description: "Build a CEO, CIO and CTO slide deck from your Pulse data with Claude and the Pulse MCP server."
---

# Lab: Build a Leadership Deck from Pulse with Claude
{: .no_toc }

You build a three-slide deck for your CEO, CIO and CTO from your own Pulse data. The same data tells a different story for each role, and this lab shows how to ask for each one.
{: .fs-6 .fw-300 }

*Time: about 15 minutes. Last checked: December 2026.*

<details open markdown="block">
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## What You Need

- Claude with the Pulse connector set up. See [Pulse MCP Server](../mcp-server.md).
- The name of your company in Pulse.
- A Pulse role that can see costs, cost savings and compliance. With a narrower role, the assistant tells you what it can't read.
- Pulse Premium or a higher plan for most Economics and Compliance data, such as cost savings. On a lower plan, the cards leave that data out.

---

## Steps

Each prompt says exactly which data to get and what the card shows. That keeps every card to one page and answers only that role's question. Copy a prompt, replace `[Company]` with your company name in Pulse, and send it. The format line at the end of each prompt makes all three cards look alike.

### 1. Build the CEO Card

The CEO asks: are we within budget, and is anything wrong?

```
Using Pulse MCP, make a one-page CEO card for [Company] that answers: "Are we within budget, and is anything wrong?" No year history.

Data to get from Pulse:
- This month's forecast and last month's spend (all clouds, EUR), with the % change
- All budgets, and budget coverage (accounts with and without a budget)
- Compare this month's forecast with each monthly budget. For quarterly budgets, compare the quarter so far plus this month's forecast. Leave out budgets whose period or scope has no matching spend figure.
- Total budget = monthly provider budgets plus one third of any quarterly provider budget
- Active security alerts and the 30-day trend; count the alerts exposed to the internet and those in production (group from alert titles)
- Overall compliance score (compliant + exempted / total, across all frameworks) and the weakest framework
- Savings delivered and still open (estimated)

Card content:
- Header: "CEO · Cloud health check", the question under it, company, clouds, currency and month on the right
- Headline: two short sentences: are we within budget, and which area needs attention
- 4 numbers: % of budget used (forecast of total), spend vs last month, open security alerts with the 30-day trend, compliance score
- Left chart: this month's forecast as % of budget (total, each provider, then every account over 100%), with a 100% line; green under 90%, amber 90–100%, red over 100%
- Right panel "Health check": a green, amber or red dot for spend, budgets, security, compliance and savings, each with one line of detail
- Small notes under the charts: how the total budget is worked out, and that internet exposure is grouped from alert titles

No service or account jargon in the headline. Label savings as estimates.

Format: a static image card (PNG), 1000px wide, white card with rounded corners on a light grey background, clean sans-serif font. Layout from top: small uppercase role label and the question, company/date on the right; a bold two-line headline; a row of 4 number tiles; the charts in bordered panels. Colours: Azure blue #3b6fd8, AWS orange #f0a93b, Google green #3aa57a, bad red #d6455d, neutral grey #b9c0cc. No design system, no page or app layout. It's a card to look at, not a page to browse.
```

### 2. Build the CIO Card

The CIO asks: is our cloud estate governed and secure? This card leaves costs out.

```
Using Pulse MCP, make a one-page CIO card for [Company] that answers: "Is our cloud estate governed and secure? Who owns what, are we compliant, and where are the risks?" Leave out all cost figures.

Data to get from Pulse (all clouds):
- Tagging health: total assets and assets with no tags
- Compliance posture per framework: overall score (compliant + exempted / total) and the 5 weakest frameworks
- Security alerts: today's active count, whether it changed over the last 30 days, and the full alert list
- Group the active alerts into risk types from their titles: missing encryption, unpatched or out of support, logging and backup gaps, exposed to the internet, identity/keys/secrets. Also count how many are in production accounts.

Card content:
- Header: "CIO · Governance and security", the question under it, company, clouds and date on the right
- Headline: one sentence covering ownership (% of assets with no tags), compliance score and the security alert trend
- 4 numbers: % of assets with no tags (with the count), compliance score, active security alerts (with the 30-day trend), alerts exposed to the internet
- Two charts side by side, as horizontal bars with the value at the end:
  1. Security alerts by risk type, with a line under it on how many are in production, and a small note: "Risk types grouped from alert titles - Pulse has no category per alert."
  2. The 5 weakest compliance frameworks, coloured by cloud, with a legend

Format: a static image card (PNG), 1000px wide, white card with rounded corners on a light grey background, clean sans-serif font. Layout from top: small uppercase role label and the question, company/date on the right; a bold two-line headline; a row of 4 number tiles; the charts in bordered panels. Colours: Azure blue #3b6fd8, AWS orange #f0a93b, Google green #3aa57a, bad red #d6455d, neutral grey #b9c0cc. No design system, no page or app layout. It's a card to look at, not a page to browse.
```

### 3. Build the CTO Card

The CTO asks: what is driving cost and risk, and what should engineering fix?

```
Using Pulse MCP, make a one-page CTO card for [Company] that answers: "What is driving cost and risk, and what should engineering fix?"

Data to get from Pulse (all clouds, EUR):
- Cost per service for last month (top 5)
- Cost per account for last month and the forecast for this month; work out each account's growth % from these two numbers
- Open savings by action (rightsizing, commitments, scheduling, storage…), with the number of recommendations and the estimated monthly saving
- Failing compliance checks per framework and the total; take the top 4 frameworks by failing checks

Card content:
- Header: "CTO · Cost and risk drivers", the question under it, company, clouds, currency and date on the right
- Headline: one sentence naming the biggest cost driver, the fastest-growing account and the biggest open saving
- Four charts in a 2×2 grid, each as horizontal bars with the value at the end:
  1. Top services last month, coloured by cloud
  2. Accounts growing fastest (top 5); accounts above 5% in red, the rest grey
  3. Open savings by action (top 4), with the recommendation count in brackets and the total in the title
  4. Failing compliance checks per framework (top 4), coloured by cloud, with the total in the title

Technical names are fine. Label savings as estimates.

Format: a static image card (PNG), 1000px wide, white card with rounded corners on a light grey background, clean sans-serif font. Layout from top: small uppercase role label and the question, company/date on the right; a bold two-line headline; the charts in bordered panels. Colours: Azure blue #3b6fd8, AWS orange #f0a93b, Google green #3aa57a, bad red #d6455d, neutral grey #b9c0cc. No design system, no page or app layout. It's a card to look at, not a page to browse.
```

### 4. Turn the Cards into a Deck

```
Turn these three cards into one slide deck: one slide per card, in the order CEO, CIO, CTO.
```

You can then edit the slides, present them or download the deck as PowerPoint or PDF.

### 5. Check the Numbers

Before you present, ask the assistant how it got each figure:

```
Which period, currency and filters did you use for each figure?
```

Compare one or two figures with the matching Pulse page. Differences usually come from another period, currency or grouping.

**Tip:** if a card answers a question the role didn't ask, say so. For example: *"The CEO doesn't need compliance per framework. Replace it with the overall score."*

---

## Expected Result

These are the three cards built for Demo Company on 15 December 2026. Your cards show your own data, and the layout may differ.

**CEO: cloud health check**

![CEO card for Demo Company: spend on track at 77% of budget, security is the one area that needs attention](../../assets/images/mcp-server/mcp-lab-deck-ceo.png)

**CIO: governance and security**

![CIO card for Demo Company: 37% of assets have no tags, compliance is 83%, and 61 security alerts have not moved in 30 days](../../assets/images/mcp-server/mcp-lab-deck-cio.png)

**CTO: cost and risk drivers**

![CTO card for Demo Company: compute drives half the bill, pulse-demo-data growing 11%, rightsizing the biggest open saving](../../assets/images/mcp-server/mcp-lab-deck-cto.png)

---

## If Something Goes Wrong

| You see | What to do |
| --- | --- |
| A card leaves out savings or compliance data | Your company's plan or your Pulse role doesn't include that data. See [What Your Assistant Can See](../mcp-server.md#what-your-assistant-can-see). |
| A figure differs from the Pulse page | Ask which period, currency and filters were used, and name them in the prompt. |
| The card is a web page instead of an image | Repeat the format line: "a static image card (PNG)… It's a card to look at, not a page to browse." |

---

## Related

- Set up your AI app: [Pulse MCP Server](../mcp-server.md)
- More prompts to try: [What You Can Do with Pulse MCP](use-cases.md)
- [Lab: Cloud Health Widget on Your iPhone](lab-iphone-widget.md)
