---
title: Pulse MCP Server
layout: default
parent: Pulse Ecosystem
nav_order: 9
permalink: /pulse-ecosystem/mcp-server/
has_children: true
has_toc: false
---

# Pulse MCP Server
{: .no_toc }

Connect Claude, Claude Code, Codex or another AI assistant to Pulse and ask about your cloud estate in plain language - assets, costs, budgets, savings and compliance - without leaving the tool you already work in. The Pulse MCP server gives assistants such as Claude and Codex read-only access to the same data you see in Pulse, signed in as you.
{: .fs-6 .fw-300 }

{: .important }
The assistant sees what you can see in Pulse, and nothing more. Results follow your company's plan and your own roles. See [What Your Assistant Can See](#what-your-assistant-can-see).

<details open markdown="block">
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## How It Works

MCP (Model Context Protocol) is an open standard that lets an AI app call tools on a remote server. The Pulse MCP server offers about 60 such tools, each of which reads one kind of Pulse data.

1. You add the server to your AI app once, using the details below.
2. The app opens the Pulse sign-in page in your browser, and you sign in the way you always do.
3. From then on the assistant can look things up in Pulse while it answers you.

**It is read-only.** The assistant cannot create a budget, change a policy, approve an exemption or touch anything in your cloud. Where you want a change made, it can prepare it for you, and you make it in Pulse.

---

## Connection Details

Every app needs the same three values:

| Setting | Value |
| --- | --- |
| **Server URL** | `https://agent-mcp.pulse.devoteam.com/mcp` |
| **OAuth client ID** | `pulse-mcp-agents` |
| **OAuth client secret** | None - leave it empty |

The client ID is not a secret. It only tells Pulse which kind of app is asking you to sign in; your own Pulse sign-in is what grants access.

{: .note }
The client ID must be set explicitly. Pulse does not let apps register themselves, so an app that is given only the server URL stops with a registration error.

---

## Connect Your AI App

Pulse MCP is always hosted by Devoteam. There is nothing to install or run on your computer. You only add the connection settings to your AI app: in Claude web and desktop as a connector in your Claude account; in Claude Code, Codex, VS Code and Gemini CLI as settings on your computer.

### Claude (web and desktop)

Pulse is added as a **custom connector**, on any Claude plan.

1. In Claude, open the **Connectors** settings and add a custom connector. On a personal plan you do this yourself; on a Team or Enterprise plan an owner adds it once under the organisation's settings.
2. Enter a name, for example `Pulse`, and the server URL from [Connection Details](#connection-details).
3. In the **OAuth client** part of the form, enter the client ID. Leave the client secret empty.
4. Save the connector, select **Connect**, and sign in to Pulse in the window that opens.

Every person connects with their own Pulse account, also when an owner added the connector for the whole organisation. Where the buttons are differs slightly between Claude plans; Anthropic's guide [Get started with custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) shows each one.

### Claude Code

1. Add the server:

   ```bash
   claude mcp add --transport http \
     --client-id pulse-mcp-agents \
     pulse-mcp https://agent-mcp.pulse.devoteam.com/mcp
   ```

2. In Claude Code, run `/mcp`, select `pulse-mcp` and choose **Authenticate**. From a terminal, `claude mcp login pulse-mcp` does the same.
3. Sign in to Pulse in the browser window that opens.

### Codex

1. Add the server:

   ```bash
   codex mcp add pulse-mcp \
     --url https://agent-mcp.pulse.devoteam.com/mcp \
     --oauth-client-id pulse-mcp-agents
   ```

2. Sign in to Pulse in the browser window that opens. To sign in again later, run `codex mcp login pulse-mcp`.

### Other apps

Any app can connect if it meets all three conditions:

- It supports **remote MCP servers over HTTP** (also called Streamable HTTP).
- It lets you **enter an OAuth client ID** for the server, without a client secret.
- It finishes the sign-in on **your own computer** - a `http://localhost` or `http://127.0.0.1` address - which is how command-line and desktop apps normally do it. Claude web and desktop are the one exception: they finish the sign-in on Claude's own address, which Pulse accepts, and are set up as described under [Claude (web and desktop)](#claude-web-and-desktop).

Add the server with the values from [Connection Details](#connection-details), then start the sign-in from the app. Where the client ID goes differs per app:

| App | Where to set it | Start the sign-in |
| --- | --- | --- |
| **VS Code** (desktop, with GitHub Copilot) | `oauth.clientId` on the server entry in `mcp.json` | Start the server; VS Code opens the browser |
| **Gemini CLI** | `oauth.clientId` on the server entry under `mcpServers` in `settings.json`, with the server URL as `httpUrl` | `/mcp auth pulse-mcp` |

For VS Code, the entry in `.vscode/mcp.json` or in your user `mcp.json` looks like this:

```json
{
  "servers": {
    "pulse-mcp": {
      "type": "http",
      "url": "https://agent-mcp.pulse.devoteam.com/mcp",
      "oauth": {
        "clientId": "pulse-mcp-agents"
      }
    }
  }
}
```

Apart from Claude web and desktop, apps that finish the sign-in on their own web address or through a custom link are refused by Pulse with an *Invalid parameter: redirect_uri* message. VS Code for the Web is one example, and so are Cursor versions that sign in through a `cursor://` link. If your app is refused, contact Devoteam support and say which app you use.

---

## What You Can Ask

Ask in your own words. The assistant chooses which Pulse data to read.

| Area | Examples |
| --- | --- |
| **Assets** | "How many virtual machines do we run, per cloud?" · "Show the details of this resource." · "Which Kubernetes clusters are on an old version?" |
| **Costs** | "What did we spend per service over the last 90 days?" · "Which asset group costs the most this month?" |
| **Tags and ownership** | "How much of our estate is untagged?" · "Which asset groups do we have, and who owns them?" |
| **Recommendations and security** | "What are our highest-severity recommendations?" · "How have security alerts changed since last week?" |
| **Budgets** | "Which subscriptions have no budget?" · "How is spend tracking against our budgets?" |
| **Cost savings and rate optimisation** | "Where are the biggest savings?" · "How well are our reservations and savings plans used?" |
| **Compliance** | "What is our compliance score per framework?" · "Which policies have the most violations?" · "Which exemption requests are waiting for a decision?" |

If you belong to more than one company in Pulse, say which one you mean. The assistant can list the companies you have access to.

For ready-made prompts with example answers, see [What You Can Do with Pulse MCP](mcp-server/use-cases.md). For step-by-step projects, try the labs: [Build a Leadership Deck from Pulse with Claude](mcp-server/lab-leadership-deck.md) and [Cloud Health Widget on Your iPhone](mcp-server/lab-iphone-widget.md).

---

## What Your Assistant Can See

The Pulse MCP server makes no access decisions of its own. Every question goes to Pulse under your account, and Pulse answers it exactly as it would answer you on the matching page. Three things decide the result:

| What decides | Effect |
| --- | --- |
| **Your company's plan** | Data from a feature your company does not have is not returned. See [Pulse Ecosystem](README.md) for what each tier includes. |
| **Your roles** | A role gives access to pages and their data, as described in [User Management](user-management.md). What you cannot open in Pulse, the assistant cannot read. |
| **Asset Group delegation** | If your access is limited to the Asset Groups delegated to you, so is the assistant's. See [Asset Ownership](asset-ownership.md). |

The server is available on every plan. What differs is how much it can return:

| Your company has | The assistant can read |
| --- | --- |
| **Cloud Essentials** | Assets, costs, tags, locations, recommendations, security alerts, budgets and compliance posture - the [Cloud Essentials](cloud-inventory.md) scope |
| **Pulse Premium** | All of the above, plus [Cloud Economics](cloud-economics/README.md) (cost savings, rate optimisation, budget suggestions) and [Cloud Compliance](cloud-compliance/README.md) (policies, violations, exemptions, guidance) |
| **Managed Cloud Economics** or **Managed Cloud Compliance** | The data of that service, as with Pulse Premium |

### When the assistant cannot answer

When Pulse refuses a question, the assistant gets the reason and passes it on, so you know what to do next:

| The assistant says | What it means | What to do |
| --- | --- | --- |
| The data is available only with Pulse Premium or a managed service | Your company's plan does not include that feature. Your roles are not the cause. | See [Plans & Billing](billing.md) to upgrade, or talk to Devoteam about managed services. |
| Your roles in the company do not allow it, and lists your roles | Your company has the feature, but your role does not open it. | Ask a Manager or Owner to change your role - see [User Management](user-management.md). |
| You are not part of any Asset Group | Your access depends on delegation, and nothing is delegated to you yet. | Ask an Ownership Manager to delegate you - see [Asset Ownership](asset-ownership.md#delegating-users). |
| You have no access to that company | The company is not one you belong to in Pulse. | Check the company name, or ask to be added to it. |

---

## Tips for Better Answers

- **Name the company.** If you belong to more than one, say which one you mean.
- **Set the period and currency.** "Last month, in euro" avoids a mismatch with what you see on a page.
- **Ask how it got the number.** "Which period, currency and filters did you use?" makes figures easy to check in Pulse.
- **Follow up.** "Now show only production" or "Which assets are behind that?" builds on the last answer.
- **Save what works.** Keep your best prompts and run them every month for a consistent report.

---

## Privacy and Safety

- **Read-only.** The server reads data. It changes nothing in Pulse and nothing in your cloud.
- **Your own sign-in.** Each person connects with their own Pulse account. There is no shared key, and the assistant never has more access than that account.
- **One company per question.** Every request names a single company, and Pulse checks that you belong to it.
- **What you ask for goes to your AI app.** Data the assistant reads from Pulse becomes part of your conversation in that app, and is handled under that app's terms. Connect only AI apps your company allows for this kind of data.

---

## Q&A

### The sign-in fails with "Invalid parameter: redirect_uri"
{: .no_toc }

The app finishes its sign-in on an address Pulse does not accept. Pulse accepts Claude web and desktop, which finish it on Claude's own address, and any other app that finishes it on your own computer; see [Other apps](#other-apps).

### The app reports a registration error
{: .no_toc }

The OAuth client ID is missing. Add `pulse-mcp-agents` to the server's settings in your app and try again.

### The assistant says the data needs Pulse Premium, but I can open the page in Pulse
{: .no_toc }

Some pages are partly open on Cloud Essentials - see [Where Features Are Partly Available](README.md#where-features-are-partly-available). The assistant gets the same part you do, so a question about the rest is refused in the same way the page would lock it.

### The assistant's figures differ from what I see in Pulse
{: .no_toc }

Both come from the same data. Differences usually come from the question: another time range, currency or grouping than the page uses. Ask the assistant which period, currency and filters it used.

### Can the assistant change anything?
{: .no_toc }

No. Every tool only reads. Changes are made by you in Pulse.

### How do I disconnect?
{: .no_toc }

Remove the Pulse server or connector in your AI app's settings. This ends that app's access; your Pulse account is not affected.

---

## Next Steps

- Try ready-made prompts: [What You Can Do with Pulse MCP](mcp-server/use-cases.md)
- [Lab: Build a Leadership Deck from Pulse with Claude](mcp-server/lab-leadership-deck.md)
- [Lab: Cloud Health Widget on Your iPhone](mcp-server/lab-iphone-widget.md)
- See what each tier includes: [Pulse Ecosystem](README.md)
- Check who has which role: [User Management](user-management.md)
- Limit what users, and their assistants, see to their own assets: [Asset Ownership](asset-ownership.md)
- Upgrade to Pulse Premium: [Plans & Billing](billing.md)
