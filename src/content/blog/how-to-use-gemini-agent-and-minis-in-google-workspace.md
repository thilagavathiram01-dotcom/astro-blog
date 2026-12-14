---
title: "How to Use Gemini Agent and Minis in Workspace"
description: "Practical steps to set up and use the Gemini agent plus personal and team Minis for multi-step tasks in Google Workspace."
pubDate: 2026-12-14T18:00:00
heroImage: "https://images.unsplash.com/photo-1664575602276-acd073f104c1?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "productivity", "google"]
noindex: false
---

Google expanded the Gemini agent to businesses worldwide on December 9, 2026. The agent handles multi-step work across Workspace apps. Specialized agents called Minis handle focused or shared tasks. This guide shows how to access both and put them to work.

The rollout starts with new Google Workspace Business customers. Existing customers phase in over the following weeks. You can join the Gemini Beta program for earlier access on eligible Plus plans. The feature works on web and mobile, with a desktop app coming later.

![Person working at a desk with laptop and documents](https://images.unsplash.com/photo-1664575602276-acd073f104c1?auto=format&fit=crop&w=800&q=80)

## Access the Gemini Agent

Open Gmail and look for the AI Inbox. Priority emails appear at the top. One click hands the message to the Gemini agent. The agent pulls relevant files from Drive, drafts a reply, or builds a tracker in Sheets.

You can also open the standalone Gemini agent on the web or mobile. Describe an objective in plain language. The agent runs in the cloud. You can start a task on one device and check progress on another. Scheduled tasks continue after you close the laptop.

Connectors extend the agent to Jira, Microsoft 365, Salesforce, ServiceNow, Slack, and more through the Model Context Protocol. Admins control which connections are allowed.

## Create and Use Personal Minis

Personal Minis act as private extensions of your own Gemini agent. They run under your credentials. They access only the systems and data you grant them. They interact only with you.

To create one, open the Gemini agent interface and select the option to build a Mini. Describe the role in plain language. Example: a brand-voice specialist that follows your style guide and past campaigns.

Assign standing tasks. The Mini can draft weekly reports or prepare onboarding checklists. It asks for approval before sending external communications. Feedback improves its skills over time.

## Set Up Team Minis

Team Minis are shared coworker agents. Each receives its own verified Workspace account, email address (name@agents.yourcompany.com), Drive storage, Calendar, and cloud computer. A new team Mini starts with zero access to private data.

Onboard it like a new hire. Share specific Drive folders, forward relevant email threads, or invite it into a Chat space. It sees only the context you provide.

In Google Chat, @mention the Mini to draft checklists or triage issues. The whole team sees the thread. In Google Docs, highlight text and @mention the Mini in a comment. Its cursor appears in real time. Suggested edits stay in version history under its identity.

Creating team Minis is off by default for enterprise organizations. Admins enable it for specific groups from the unified console at gemini.admin.google.com.

![Team collaborating around a table with laptops](https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=800&q=80)

## Practical Workflows

1. Inbox triage: After time away, ask the agent to summarize unread threads and stage replies for review.
2. Cross-company scheduling: Tell the agent to set up a client visit. It identifies attendees from past threads, drafts the email, and pauses for your approval before sending.
3. Pipeline report: Create a team Mini that compiles weekly sales data from Sheets and Slack, then posts a summary in Chat.
4. Launch readiness: A personal Mini tracks checklist items across Docs and Calendar, flags missing items, and prepares a status deck.

All external actions require human approval. Code execution and web browsing run in isolated sandboxes. Admins set policies, budgets, and audit trails.

## Model Choice and Availability

The agent is optimized for Gemini 4 Neon. Administrators can also enable Anthropic Claude Opus 5.5 and Claude Sonnet 5.5. OpenAI models enter preview the following week. Auto mode lets the system pick the best model for the task.

The feature excludes Enterprise Starter, Workspace for Education, and personal Google One accounts in the initial phase. Additional residency and compliance controls arrive in early 2027.

## Tips for Best Results

Give clear objectives rather than step-by-step instructions. Share only the files the Mini needs. Review outputs before approval. Provide feedback so the agent learns reusable skills. Monitor usage from the admin console.

For developers building similar agents, see the guide on [Gemini 4 developer tips](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-RuXtqLT0Cc"
    title="What's new with the Gemini agent: live demos from Google team"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Gemini agent and Minis move Workspace from assistance to outcome-driven execution. Personal Minis handle private recurring work. Team Minis collaborate under strict data boundaries. Start with a single objective in Gmail or the standalone interface, grant minimal access, and expand as you verify results.

Sources: Google official announcements on blog.google and the Google Workspace blog, December 9, 2026.
