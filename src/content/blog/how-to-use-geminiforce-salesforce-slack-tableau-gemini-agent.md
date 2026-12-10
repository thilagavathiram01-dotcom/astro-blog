---
title: "How to Use Geminiforce with Salesforce Slack Tableau"
description: "Step-by-step guide to Geminiforce: connect Salesforce, Slack, and Tableau to the Gemini agent for sales workflows without switching apps."
pubDate: 2026-12-10T12:00:00
heroImage: "https://images.unsplash.com/photo-1758518728154-d10275e0515e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "productivity", "google", "tutorials", "how-to", "ai-tools"]
noindex: false
---

Google Cloud and Salesforce launched Geminiforce on December 9, 2026. The partnership connects Salesforce, Slack, and Tableau with the Gemini agent so sellers and teams can prep, pitch, and follow up without leaving Google Workspace.

No data migration is required. Existing permissions and governance stay in place. Employees approve every Salesforce update before it saves.

This guide explains the available pieces, how to start using them, and practical steps for common sales workflows. All details come from the official joint announcement.

## What Geminiforce includes today

Geminiforce brings three main connections into the Gemini agent:

- **Salesforce in Gemini** (beta): Access live deal context, workflows, and custom sales skills. Create customer briefs, pitch decks, or meeting follow-ups from current Salesforce data while working in Gmail, Docs, or other Workspace apps.
- **Slack in Gemini** (available now): Search Slack conversations and send messages from Gemini. Outputs stay grounded in the decisions and context already shared in channels.
- **Tableau in Gemini** (available now): Ask business questions in plain language or request a specific visualization. Results come from live Tableau data and respect Tableau’s governance, row-level security, and semantic layer.

Gemini in Slack (the ability to @mention Gemini inside Slack threads and turn conversation context into Docs, Sheets, or Calendar events) is coming soon. No date has been announced.

KPMG serves as a strategic design partner and has identified more than 20 use cases, including account research and campaign activation.

![Business professionals collaborating around a table with documents and charts](https://images.unsplash.com/photo-1758518728154-d10275e0515e?auto=format&fit=crop&w=800&q=80)

## How to access Salesforce in Gemini (beta)

Salesforce in Gemini is the flagship plugin. It is available in beta for eligible customers. Setup typically happens through Salesforce Go and the Gemini Enterprise admin console.

1. In your Salesforce org, go to Salesforce Go and search for the Salesforce in Gemini (beta) listing.
2. Enable the feature and generate the consumer key and secret for your Gemini Enterprise administrator.
3. In the Gemini Enterprise admin console, add the Salesforce connector using the provided credentials.
4. Users connect their individual Salesforce accounts inside the Gemini agent.
5. Once connected, ask natural-language questions such as “Summarize open opportunities for Acme Corp and draft a follow-up email.”

Every proposed change to Salesforce requires your approval before it is written back. Your existing Salesforce permissions control what the agent can see and do.

Prebuilt sales skills follow the processes your organization already uses, so sellers start faster without learning new workflows.

## Use Slack and Tableau from the Gemini agent

Slack context is available immediately. You can search prior conversations and send messages without leaving the Gemini interface.

For Tableau, open the Gemini agent and request a visualization or ask a question about live data. Example: “Show quarterly revenue by region as a bar chart using the current Tableau data.” The connector applies Tableau’s security rules to every query.

Work can move in either direction. A discussion that starts in Slack can continue in Gemini, and output created in Gemini can be shared back to Slack. All actions remain inside the user’s existing permissions on both platforms.

![Modern office workspace with desks, computers, and a city skyline view](https://images.unsplash.com/photo-1787069907496-90f112b85cb9?auto=format&fit=crop&w=800&q=80)

## Practical steps for a sales workflow

Here is a concrete sequence using the currently available pieces:

1. Open the Gemini agent in Google Workspace or the standalone Gemini interface.
2. Ask it to pull the latest Salesforce account history and open opportunities for a specific customer.
3. Request a short customer brief and a draft pitch outline in Google Docs.
4. Search recent Slack channels for any internal notes or decisions about the same account.
5. Ask for a Tableau visualization comparing this account’s performance to the regional average.
6. Review the generated materials, approve any Salesforce updates, and share the finished Docs or Slides with your team.

Soon you will also be able to prepare for a calendar meeting directly and push meeting notes back into Salesforce. Those capabilities are listed as forthcoming.

For more on the broader Gemini agent and minis features in Workspace, see [How to Use Gemini Agent and Minis in Google Workspace](/blog/use-gemini-agent-minis-google-workspace/).

## Tips for better results

- Start with read-only requests so you can confirm the data quality before asking for updates.
- Approve Salesforce changes carefully; the system is designed so nothing is written without your confirmation.
- Use clear, specific prompts that reference the customer or opportunity name.
- Combine Tableau charts with Salesforce context in the same session to keep everything grounded.
- Check with your admin if the Salesforce plugin is not yet visible; the beta rolls out through the Salesforce AppExchange listing.

Geminiforce keeps data inside its original systems. There is no bulk migration step and no new permission model to configure.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PuNNzJUFQGs"
    title="Meet the Gemini agent in Google Workspace"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Geminiforce removes the constant switching between Salesforce, Slack, Tableau, and Google Workspace. Sellers can pull live CRM data, search team conversations, and generate governed visualizations from one agent interface.

The Salesforce plugin is in beta today, Slack search and Tableau queries are available now, and deeper Slack integration is coming. Start with a simple account brief or visualization request once your admin has enabled the connections.

Official details and setup links are on the Salesforce announcement page and the Google Workspace blog.

**Sources**

- Salesforce News: Google Cloud and Salesforce Launch Geminiforce (December 9, 2026)
- Google blog: Bringing the Gemini agent to businesses everywhere (December 9, 2026)
- Google Workspace YouTube: Meet the Gemini agent in Google Workspace
- Salesforce Help: About Salesforce in Google Gemini
