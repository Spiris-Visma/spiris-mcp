# Spiris MCP

Connect your AI tools to Spiris. Use Claude, ChatGPT or any other MCP-compatible AI platform directly with your accounting – create invoices, look things up, manage customers and more, without leaving the AI tool you already use.

In this first phase, Spiris MCP works against **Bookkeeping & Invoicing**. More areas will follow.

This repository hosts the public release notes. The server is hosted by Spiris — there is nothing to install or run.

> **Out of beta.** Since 1 December 2026 Spiris MCP is out of beta and included in **Spiris Integration**. Did you use the beta? See [Coming from the beta](#coming-from-the-beta).

***

## What is MCP?

MCP (Model Context Protocol) is an open standard that lets AI assistants connect directly to external tools and data sources. Think of it as a universal connector between AI and the software you already use.

MCP is developed by Anthropic and supported by a growing number of AI platforms and tools.

***

## What you can do

Once connected, you can use your AI to work with **Bookkeeping & Invoicing**. In this first phase the available tools are:

**Sales**

* **Customers** – find, create and update customers; view customer groups
* **Quotes** – create and search quotes, and convert a quote to an order or directly to an invoice
* **Orders** – create, search and update orders, and convert an order to an invoice
* **Customer invoices** – create, send and search invoices, register payments, send reminders, and void
* **Invoice drafts** – draft an invoice for your review, search and update drafts, and convert an approved draft to a real invoice
* **Articles** – create, search and update products and services, including their accounting rules; view article groups

**Purchasing**

* **Suppliers** – find, create and update
* **Supplier invoices** – create and search
* **Supplier invoice drafts** – draft a supplier invoice for your review, search and update drafts, and convert an approved draft to a real supplier invoice

**Accounting**

* **Vouchers** – create and search journal entries, including by fiscal year
* **Voucher drafts** – draft a journal entry for your review, search and update drafts, and convert an approved draft to a booked voucher
* **Accounts** – browse, create and update the chart of accounts and account types; check balances at a given date
* **Financial reports** – balance sheet and income statement, with prior-year comparison
* **Bank transactions** – view matched and unmatched bank transactions, and match unmatched ones against an existing voucher, a new voucher or an open customer or supplier invoice
* **Company summary** – multi-year overview of the company's financial health

**Other**

* **Attachments** – list and link files to your documents
* **Projects** – create, search and update
* **Cost centers** – list cost centers
* **Company settings** – view your company settings

**A note on drafts:** creating an invoice or voucher directly posts it to your accounts immediately. The draft tools exist so the AI can prepare something for you to look at first – nothing is booked until you approve the conversion.

**Tool names:** in your AI tool, the Bookkeeping & Invoicing tools are prefixed `bf__` (for example `bf__spiris_list_invoices`) and shared tools are prefixed `common__` (for example `common__submit_feedback`). AI tools that show tool titles show a readable name instead, such as "List customer invoices".

We're continuously improving existing tools and adding new ones based on what users need.

***

## Before you begin

To use Spiris MCP you need two things:

1. **A Spiris subscription with Spiris Integration** – Spiris Integration is included in Skala, Växa and Lyfta, and can be added to other subscriptions. See [Pricing](#pricing).
2. **An AI platform that supports MCP** – your own account or subscription with an AI platform that has MCP connectors enabled (for example Claude or ChatGPT).

## Activate the service

Getting Spiris MCP ready takes three steps:

1. In **My Services**, under **[Manage subscriptions](https://vismaonline.com/subscriptions)**, add **Spiris Integration** if your subscription doesn't already include it. This makes it available to the company, but doesn't give anyone access yet.
2. Under **[Manage users](https://vismaonline.com/users)**, add **Spiris MCP** for each user who should be able to connect – including yourself.
3. On the **Home** page, open **Spiris MCP** and click **Accept terms and conditions**.

Steps 1 and 2 require the **Administrator** role. As an accounting firm, you add Spiris Integration for your clients in Byråstöd.

### Coming from the beta

The beta stopped working on 1 December 2026. To keep using Spiris MCP, add Spiris Integration if you don't already have it, then add **Spiris MCP** again for each user under **Manage users** – even if you already have Spiris Integration.

***

## Getting started

Once the service is active, connect your AI tool using this URL: `https://mcp.spiris.se/mcp`

The general steps are the same regardless of which tool you use:

1. Find the MCP or custom connector settings in your AI tool
2. Add a new connector with the URL above
3. Complete the OAuth login to authorise access to your Spiris account, and choose the company you want to work in
4. Activate the connector in your chat or workspace

Below are specific instructions for the most common platforms. If your platform isn't listed, look for "MCP", "custom connectors" or "external tools" in its settings.

### Claude

Custom connectors are supported on Claude Free, Pro, Max, Ultra, Team and Enterprise. On the Free plan you can add one custom connector. Add Spiris on the web or in the desktop app; it is then also available in the Claude iOS and Android apps.

#### On Free, Pro, Max or Ultra

1. Go to **Customize → Connectors**, click **+ Add** and choose **Add custom connector**
2. Enter name `Spiris` and URL `https://mcp.spiris.se/mcp`, then click **Continue**
3. Keep the sign-in settings Claude detects and click **Add**
4. If Spiris shows **Connect**, click it and complete the Spiris login
5. In a conversation, click **+** at the bottom left, choose **Connectors** and switch on Spiris

#### On Team or Enterprise

1. An Owner adds the connector under **Organization settings → Connectors → Add → Custom → Web**, with name `Spiris` and URL `https://mcp.spiris.se/mcp`
2. Each member then goes to **Customize → Connectors**, finds Spiris and clicks **Connect**

To have Claude ask before it changes anything, open Spiris under **Customize → Connectors** and set its tools to **Needs approval** (the options are **Always allow**, **Needs approval** and **Blocked**). On Team and Enterprise, Owners set this for the whole organization on the connector's **Tools** tab.

#### Claude Code

```bash
claude mcp add --transport http --scope user spiris https://mcp.spiris.se/mcp
```

`--scope user` makes Spiris available in all your projects. Leave it out to add Spiris to the current project only. Then run `/mcp` inside Claude Code, select `spiris` and choose **Authenticate** to complete the login in the browser.

If you have already added Spiris as a connector on claude.ai, it shows up in Claude Code automatically when you're logged in with the same account.

### ChatGPT

Add Spiris in ChatGPT on the web – custom MCP servers can't be added from the mobile app. Developer mode is no longer needed.

* **Business, Enterprise and Edu:** full support, including actions that create or change data. On Business, only workspace owners and admins can add Spiris. On Enterprise and Edu, admins can also give other roles the **Create plugins with MCPs** permission under **Workspace settings → Permissions & roles**.
* **Pro:** read-only. The AI can look things up in Spiris but not create or change anything.
* **Free, Go and Plus:** custom MCP servers aren't available.

#### Add Spiris

1. Open **[Plugins](https://chatgpt.com/plugins)**, click **+** and choose **Add custom MCP server**
2. Name: `Spiris` · under **Connection**, Server URL: `https://mcp.spiris.se/mcp` · Authentication: `OAuth`
3. Review the risk warning, tick **I understand and want to continue** and click **Create as a plugin**
4. Install the plugin and complete the Spiris login
5. Start a new conversation, type `@` in the prompt box and choose Spiris

#### Share it with your workspace (Business, Enterprise and Edu)

A new workspace plugin is private. To let colleagues use it, open Spiris under **Plugins**, click **•••** → **Share plugin**, choose who has access (for example **Anyone in this workspace with the link** or **Visible in workspace directory**) and click **Save**. Each member then installs Spiris from **Plugins** and logs in with their own Spiris account.

ChatGPT asks you to confirm before it runs tools that create or change data. OpenAI changes these menus often – if something looks different, see OpenAI's guide [Connecting custom MCP servers in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### VS Code

MCP servers are supported in VS Code with GitHub Copilot. On Copilot Business and Enterprise, an organization admin must first turn on the **MCP servers in Copilot** policy, which is off by default.

1. Open the Command Palette and run **MCP: Add Server**
2. Choose **HTTP**, enter `https://mcp.spiris.se/mcp` and name the server `spiris`
3. Choose **Global → Copilot Global** to make Spiris available in all your workspaces
4. Accept the trust prompt if one appears, then choose **Authenticate** when VS Code offers it and complete the Spiris login in your browser

To add it by hand instead, put this in `~/.copilot/mcp-config.json`, or in `.mcp.json` at the root of a project to share it with your team:

```json
{
  "mcpServers": {
    "spiris": {
      "type": "http",
      "url": "https://mcp.spiris.se/mcp"
    }
  }
}
```

The older `.vscode/mcp.json` format still works for now, but VS Code has deprecated it.

***

## Login and re-authentication

When you connect, you log in with OAuth via Spiris. The AI never sees your password – it receives a time-limited access token tied to your user account. When it expires, you'll be prompted to log in again.

Each connection works in one company – the one you choose when you log in. To work in another company, disconnect Spiris in your AI tool, connect again and choose the other company. Support for working in several companies in one connection is on its way.

***

## Data and privacy

When you ask an AI to look something up or take an action in Spiris, that data travels through the AI platform – not just Spiris. The AI needs to see the data in order to work with it, just as you would. What the platform does with that data afterwards is governed by your subscription with them.

### How it differs by plan

* **Consumer plans** (free and personal paid tiers): Your conversations – including any accounting data shared during them – may in some cases be used to improve the model, unless you've actively opted out. Rules vary between providers, so check your specific settings.
* **Business plans** (Team, Business, Enterprise and equivalent): Data is generally not used for training, data processing agreements (DPAs) are in place, and you have more control over data handling.

**Our recommendation:** If you're handling financial data on behalf of clients – for example as an accountant – or if your company policy requires data to stay within defined boundaries, use a business plan with your AI provider. Always verify the current terms directly with your AI provider, as policies can change.

On Spiris's side: Spiris MCP runs and stores data within the EU, and we process data as we do with the rest of our product, in accordance with our privacy policy. We do not store your AI conversations – we see API calls the same way we see all other API calls to our platform. Once data is part of a conversation, your AI provider's terms apply, including where they store it.

***

## You are responsible for your accounting

AI can make mistakes. It may post to the wrong account, create an incorrect invoice, or suggest an action you didn't intend. Always review what the AI does before confirming – especially actions that send, post or modify your accounts.

Responsibility for the accuracy of your accounts lies with you, as it always has.

***

## Pricing

Spiris MCP is included in **Spiris Integration** at no extra cost.

* **Skala, Växa and Lyfta:** Spiris Integration is included.
* **Starta, Driva and older subscriptions:** add Spiris Integration for SEK 119 per month and company, excluding VAT.

The API and MCP are included in the same price, with no cost per call. Your AI platform is paid separately, according to your plan there. Read more about [Spiris Integration](https://www.spiris.se/integrationer) (in Swedish).

***

## Releases

Release notes are published as [GitHub Releases](https://github.com/Spiris-Visma/spiris-mcp/releases) on this repository. Subscribe via GitHub's "Watch → Releases" to be notified.

***

## Feedback

We're building this based on what we hear. Found something that doesn't work, or missing a tool that should exist? Reach out – it directly shapes what comes next.

The fastest way is directly from your AI: the MCP server has a built-in `common__submit_feedback` tool. Just tell the AI you want to send feedback to the Spiris development team, and it handles the rest – no forms, no copy-pasting.

We actively monitor everything that comes in through `common__submit_feedback` and use it to fix issues and prioritise improvements.

***
