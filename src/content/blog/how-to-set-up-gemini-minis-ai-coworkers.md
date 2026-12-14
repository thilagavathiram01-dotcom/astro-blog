---
title: "How to Set Up Gemini Minis AI Coworkers in Workspace"
description: "Step-by-step guide to creating Gemini Minis, Google's specialized AI agents for repeatable tasks like reports and onboarding in Workspace."
pubDate: 2026-12-14T16:00:00
heroImage: "https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "productivity", "google", "tutorials"]
noindex: false
---

Google expanded the Gemini agent for businesses globally on December 9, 2026. Part of that expansion introduces specialized coworker agents called Minis. These handle repeatable workflows without custom code.

Minis come in two forms. Personal Minis act as private extensions of your own Gemini agent. Team Minis receive their own Workspace accounts and collaborate across teammates. Both remain in preview for now.

This guide shows how to access the Gemini agent, enable Minis where required, and create your first one for common tasks such as weekly reports or onboarding checklists. Facts come from Google's official announcements.

## What the Gemini agent and Minis do

The Gemini agent connects to your Workspace data and external tools such as Slack, Microsoft 365, Salesforce, and Jira. A single prompt can start multi-step work: drafting replies in Gmail, pulling data into Sheets, or coordinating schedules.

Minis take this further for tasks that teams repeat. Google lists examples including customer onboarding, weekly pipeline reports, and launch readiness. You describe the role in plain language. Gemini sets up the agent with the needed skills and tools.

Personal Minis run under your credentials and see only what you grant them. Team Minis start with no access to private data. You share specific Drive folders, forward relevant emails, or invite them into Chat spaces. Each Team Mini has its own address in the form mini-name@agents.yourcompany.com and a designated human owner.

The agent and Minis are optimized for Gemini 4 Neon. Administrators can also enable Anthropic Claude models, with OpenAI models entering preview shortly after launch.

![Team collaborating around laptops in a modern office](https://images.unsplash.com/photo-1519389950473-47ba0277781c?auto=format&fit=crop&w=800&q=80)

## Check eligibility and enable access

Access rolls out in phases on web and mobile. A native desktop app follows. Existing Workspace organizations may need Gemini Beta turned on in the Admin console under AI and agents settings.

For Team Minis on Enterprise plans, creation is off by default. An administrator with Security Settings privilege opens the console at gemini.admin.google.com or admin.google.com, navigates to AI and agents > Settings > Gemini agents > Agent creation, selects an organizational unit or pilot group, and enables Allow users to create Coworker agents.

Confirm your plan supports the feature. Google started with select enterprise customers in October 2026 before the global expansion. Check the Gemini section in your Workspace apps or the AI Inbox in Gmail for the agent entry point.

Once visible, the agent appears inline in Workspace products. From Gmail's AI Inbox a single click can launch multi-step work with your permission.

## Create your first Mini

Open the Gemini agent interface in Workspace. Ask it to create a new Mini and describe the role, skills, and tools it needs. Keep the scope narrow. One Mini for weekly pipeline summaries works better than a catch-all agent.

Example prompt for a Team Mini: "Create a Weekly Pipeline Report Mini. Every Friday it reads the shared Project Alpha Drive folder and the Project Alpha Chat space, then posts a one-page status summary in that space. Sort items into Done, In progress, Needs a decision, and Blocked."

Gemini provisions the Mini and assigns the address. For a Team Mini, name a human owner. Share only the required Drive folders (Viewer for read-only, Commenter or Editor as needed). Forward specific email threads or add the Mini to one Chat space. Do not grant broader access.

Test with sample data first. Create a few mock documents that contain one contradiction and one missing owner. Confirm the Mini surfaces the issues rather than inventing answers. Both personal and team Minis carry a visible agent badge.

Sensitive actions require human approval. The Mini proposes changes in Docs comments or Chat; you review before anything finalizes. Version history tracks edits.

## Use Minis in daily workflows

In Google Chat, @mention the Team Mini to draft checklists, triage issues, or post finished files. In Docs, highlight text and @mention it in a comment. It replies in the margin with suggested edits.

For onboarding, set a Mini that collects standard documents, creates a checklist, and posts progress updates. For launch readiness, assign it to monitor a shared folder and flag missing items.

The agent itself remains available for one-off questions while Minis handle standing responsibilities. You can run them in parallel. Google notes that Logitech onboarded Minis like new teammates with their own inboxes and seats in team chats.

Knowledge Catalog, enabled by default in preview, helps the agent understand business context and see only authorized records. This improves answer accuracy while reducing latency and token use.

![Modern open-plan office with desks and city view](https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=800&q=80)

## Tips for better results

Define clear success criteria when you create the Mini. Specify the exact output format, frequency, and data sources. Ask clarifying questions during setup so the scope stays tight.

Limit data access to the minimum required. Review the activity log periodically. Google provides seven days of logs per Mini in some descriptions.

Combine with existing Gemini practices. If you already use Gemini 4 for coding or research, the same alignment and verification habits apply. See the [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) for patterns that transfer to agent work.

Monitor model choice. Neon suits most knowledge work. Switch to Claude models for specific tasks if your administrator has enabled them. Track cost through the Workspace or Cloud console as agent fleets grow.

Start with one Mini on a low-stakes weekly task. Expand only after you confirm reliable behavior and proper approvals.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-RuXtqLT0Cc"
    title="What's new with the Gemini agent: live demos from Google team"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Limitations and rollout notes

Minis are in preview. Personal Minis and multi-user collaboration features for Team Minis expand over the coming weeks. Availability depends on your Workspace edition and admin settings. Education and personal Google One accounts are excluded from the initial business rollout.

The agent connects to third-party systems without moving files, but you must authorize each connection. No single model fits every job; the platform lets you choose among Gemini 4, Claude, and soon OpenAI options.

Early customer examples include Deloitte turning multi-day proposal workflows into overnight tasks and AirAsia connecting live data for engineering fixes. Results vary by data quality and how tightly you define the Mini's job.

## Conclusion

Gemini Minis turn repeatable workplace tasks into standing agents you create in plain language. Enable the feature through your admin if required, describe a narrow role, share only the necessary data, and require human approval on sensitive steps.

The global expansion puts the Gemini agent and Minis into Gmail, Docs, Chat, and connected tools for more organizations. Start with one weekly report or onboarding checklist to test the workflow on your team.

**Sources**

- Google Blog: Bringing the Gemini agent to businesses everywhere (December 9, 2026)
- Google Cloud and Workspace announcements on Gemini agent and Minis
- Official Google Cloud Live demos of the Gemini agent
