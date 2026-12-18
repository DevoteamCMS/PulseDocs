---
title: "Lab: Cloud Health Widget on Your iPhone"
layout: default
parent: Pulse MCP Server
grand_parent: Pulse Ecosystem
nav_order: 3
permalink: /pulse-ecosystem/mcp-server/lab-iphone-widget/
description: "Put live Pulse cloud health figures on your iPhone Home Screen with a Claude widget."
---

# Lab: Cloud Health Widget on Your iPhone
{: .no_toc }

You put four live cloud health figures from Pulse on your iPhone Home Screen: budget used, spend against last month, open security alerts and compliance score. One look tells you whether anything needs your attention, without opening Pulse.
{: .fs-6 .fw-300 }

*Time: about 10 minutes. Last checked: December 2026. Widgets are a Claude beta feature, so requirements can change; see Anthropic's guide [Make your own phone widgets with Claude](https://claude.com/resources/articles/make-widgets).*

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

- A Claude Pro, Max or Ultra plan. Widgets are in beta on these plans only.
- An iPhone or iPad on iOS or iPadOS 26.4 or later, with the latest Claude app.
- The Pulse connector in Claude, with a short, plain name such as *Pulse*. See [Pulse MCP Server](../mcp-server.md).
- The name of your company in Pulse.
- A Pulse role that can see costs, budgets, security alerts and compliance. Without access to an area, that figure can't load.
- Pulse Premium or a higher plan for most Economics and Compliance data. On a lower plan, those figures can't load.

---

## Steps

### 1. Ask Claude for the Widget

Start a new chat in the Claude app, not an incognito chat. Pick the newest Opus or Sonnet model and turn on the Pulse connector. Copy the prompt, replace `[Company]` with your company name in Pulse, and send it.

```
Make me a Home Screen widget for [Company] using the Pulse connector. Show 4 figures in a 2×2 grid, each with a green, amber or red dot:
- Budget used this month: this month's forecast as % of the cloud-wide budgets (quarterly budgets count as one third, annual as one twelfth)
- Spend vs last month: this month's forecast against last month, in %
- Open security alerts, with the change over the last 30 days
- Compliance score: compliant + exempted / total, across all frameworks
Keep it to these four figures, nothing else.
```

### 2. Add the Widget to Your Home Screen

1. Open the Claude app once, so your iPhone gets the widget.
2. Touch and hold the Home Screen, then tap **Edit**.
3. Tap **Add Widget**.
4. Choose **Claude**, then swipe to **Widgets** and pick the medium size. It fits a 2×2 grid best.
5. Tap **Add Widget**, then **Choose**, then tap your widget.
6. Tap outside the sheet to close it.

### 3. Allow the Widget to Use Pulse

The widget waits until you allow it to use the Pulse connector. Tap it, then tap **Allow** in the Claude app. From then on, it reads Pulse under your own sign-in, even while the app is closed.

### 4. Check the Numbers

Compare one or two figures with the matching Pulse page. To change the widget, ask in the chat where you made it. For example: *"Show the weakest compliance framework under the score."*

---

## Expected Result

The widget built for Demo Company on 15 December 2026. Each tile's colour shows its status. Your widget shows your own data, and its layout may differ.

![Medium Claude widget on an iPhone Home Screen showing Pulse figures for Demo Company: Budget 77% and Spend +1.4% in green, Alerts 61 and Policy 83% in amber](../../assets/images/mcp-server/mcp-lab-iphone-widget.png)

---

## Good to Know

- **Refresh:** iOS decides when the widget loads new data. For a widget you look at often, expect every 15 to 60 minutes.
- **Keep it updating:** open the Claude app at least once a week. After about seven days without it, the widget stops updating and says *"Update in Claude"*.
- **Read-only:** the widget reads Pulse and changes nothing.
- **Personal:** each person makes their own widget from their own Pulse account.

---

## If Something Goes Wrong

| You see | What to do |
| --- | --- |
| Claude isn't in the Add Widget list | Touch and hold the Claude icon, then tap **Don't Require Face ID**. |
| Claude is in the list, but Widgets isn't | Update to iOS 26.4 or later and update the Claude app. |
| "This widget isn't available for this account" | Your Claude plan doesn't include widgets. |
| The widget "Can't reach" Pulse | Give the connector a short, plain name, such as *Pulse*, and try again. |
| A figure needs Pulse Premium or another role | Your company's plan or your Pulse role doesn't include that data. See [What Your Assistant Can See](../mcp-server.md#what-your-assistant-can-see). |

---

## Related

- Set up your AI app: [Pulse MCP Server](../mcp-server.md)
- More prompts to try: [What You Can Do with Pulse MCP](use-cases.md)
- [Lab: Build a Leadership Deck from Pulse with Claude](lab-leadership-deck.md)
