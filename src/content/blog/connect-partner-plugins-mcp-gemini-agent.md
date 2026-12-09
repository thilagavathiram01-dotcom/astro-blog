---
title: "Connect Partner Plugins to Gemini Agent: Practical Guide"
description: "Step-by-step how to activate partner plugins and 300+ MCP connectors in the Gemini agent for Workspace multi-step workflows."
pubDate: 2026-12-09T22:00:00
heroImage: "https://images.unsplash.com/photo-1758691737212-3eebbc8f84ed?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google", "productivity", "how-to"]
noindex: false
---

Google expanded the Gemini agent on December 9, 2026, with 20+ validated partner plugins and support for more than 300 Model Context Protocol (MCP) connectors. These let the agent read live data and take actions in tools you already use, under your existing permissions.

This guide shows how to find, enable, and use them for practical multi-step work in Google Workspace. If you already use the Gemini agent for tasks inside Gmail or Docs, see our [how-to guide on the Gemini agent in Workspace](/blog/how-to-use-gemini-agent-google-workspace/) for the basics first.

## What Partner Plugins and MCP Connectors Do

A standard connector links the Gemini agent to an app so it can query data or trigger actions via authenticated APIs. A partner plugin adds expert-written skills from the provider. These skills include best practices and ready multi-step workflows, so you avoid writing long prompts.

Plugins and connectors inherit your OAuth permissions and role-based access. The agent sees only what you can see. Data stays in the partner system; Google does not use it to train foundation models. Admins can set approval gates for sensitive actions.

The launch covers domains such as productivity (Airtable, Box, monday.com, Smartsheet, Slack), developer tools (Atlassian, Datadog, GitHub, Linear), CRM and sales (Salesforce, HubSpot, Zendesk), and enterprise systems (Oracle NetSuite, ServiceNow, Workday).

## Check Availability and Access

The features roll out to Workspace Business and Enterprise plans that already have the Gemini agent. New self-service customers on Business Standard and Business Plus receive access first. Existing customers phase in over the coming weeks. Personal Google accounts and Education plans are excluded from this initial wave.

Confirm with your admin that the Gemini agent is enabled for your account. Join the Gemini Beta program if you need faster access on eligible Plus plans. The unified admin console at gemini.admin.google.com lets IT control which groups can use plugins and connectors.

## Step-by-Step: Enable a Partner Plugin

1. Open the Gemini agent surface. This can be the standalone Gemini agent on web or mobile, or the agent experience inside Gmail’s AI Inbox, Docs, Chat, or Sheets.

2. Look for tools, integrations, or plugins. In many surfaces you find them under a Tools menu or by asking the agent to list available plugins.

3. Browse the catalog or visit the AI Solution Finder (aisolutionfinder.withgoogle.com) to see validated plugins with pre-built skills. Select one that matches your work, such as Smartsheet for project tracking or Atlassian for Jira and Confluence.

4. Authorize the connection. You will complete an OAuth flow that uses your existing account in the partner app. Review the permissions. The agent will only inherit the access you already have.

5. Test with a small objective. Ask the agent something specific, such as “Summarize open high-priority tickets in Jira for the current sprint and draft a status note.” Review the output and any proposed actions before approving.

Repeat for additional plugins as needed. Start with one or two that cover your most frequent cross-app tasks.

![Team collaborating around laptops in a modern office](https://images.unsplash.com/photo-1758691737212-3eebbc8f84ed?auto=format&fit=crop&w=800&q=80)

## Using MCP Connectors for Broader Tools

Beyond the 20+ launch plugins, the agent supports 300+ MCP connectors for enterprise and SMB tools. These cover ERP, HR, ITSM, CRM, code repositories, observability, data warehouses, and more. If your organization uses an internal tool or an app not in the built-in list, engineering teams can connect a custom MCP server.

In Gemini Enterprise workflows, you add MCP tools to an agent step. Open the agent configuration, go to Tools & Integrations, and toggle Authorize for the connector. The model can then discover and call the tools during reasoning.

For custom servers, provide the MCP endpoint URL and complete authentication. The agent routes external tool traffic through an agent gateway for inspection and auditing.

## Practical Examples

- Project status: Connect Smartsheet or monday.com. Ask the agent to pull project health, list overdue items, and generate a stakeholder summary in a Google Doc.

- Sales prep: Use the Salesforce or HubSpot plugin. Request a call brief that combines recent emails, opportunity stage, and past interactions, then draft follow-up points.

- Incident response: Link Datadog or ServiceNow. Have the agent query metrics or create a ticket while you stay in Chat or Docs.

- Content and files: Enable Box. Ask the agent to search documents, extract metadata, and write structured notes back to a shared folder.

Always review proposed external actions. Human-in-the-loop gates pause before sending messages, updating records, or publishing changes when admins enable them.

![Two colleagues reviewing work together at a desk](https://images.unsplash.com/photo-1752650733687-d47e88c20853?auto=format&fit=crop&w=800&q=80)

## Admin and Governance Tips

Admins manage the fleet from gemini.admin.google.com. Turn plugin creation or specific connectors on or off by group. Review usage and spending. Semantic governance policies evaluate intent rather than simple keyword lists.

Team minis (when available in your rollout) can also use shared connectors once onboarded with the right folders or Chat spaces. Personal minis stay under your individual identity.

Set clear approval rules for high-risk actions such as financial updates or external communications. Monitor anomaly detection for loops or unexpected behavior.

## Troubleshooting Common Issues

If a plugin does not appear, confirm your plan includes the Gemini agent and that your admin has not restricted the category. Re-authorize the OAuth connection if permissions changed in the partner app.

For MCP errors, verify the endpoint is reachable and that your token has the required scopes. Check the agent gateway logs if available.

Start with read-only queries before enabling write actions. This reduces risk while you learn the skills included in each plugin.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PuNNzJUFQGs"
    title="Meet the Gemini agent in Google Workspace"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Partner plugins and MCP connectors turn the Gemini agent from a Workspace assistant into a governed layer across your full tool stack. Enable one plugin that matches a repeating workflow, test with a clear objective, and expand as you see results.

The rollout continues over the coming weeks. Check the Google Cloud and Workspace blogs for the latest list of plugins and connector updates.

## Sources

- Google Cloud Blog: Bringing context to Gemini agent: Introducing 20+ partner plugins and 300+ connectors (December 9, 2026)
- Google Workspace Blog: Welcome to the agentic workspace (December 9, 2026)
- AI Solution Finder: aisolutionfinder.withgoogle.com
- Google Workspace YouTube: Meet the Gemini agent in Google Workspace
