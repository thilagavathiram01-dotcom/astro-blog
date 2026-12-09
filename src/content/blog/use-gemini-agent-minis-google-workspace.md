---
title: "How to Use Gemini Agent and Minis in Google Workspace"
description: "Step-by-step guide to the new Gemini agent and minis in Google Workspace for multi-step business tasks and team productivity."
pubDate: 2026-12-09T18:00:00
heroImage: "https://images.unsplash.com/photo-1758626099012-2904337e9c60?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "productivity", "google", "tutorials", "how-to"]
noindex: false
---

Google expanded the Gemini agent for business globally on December 9, 2026. The agent now lives inside Google Workspace apps. Teams can hand off multi-step work from Gmail, Docs, Chat, and more.

It also introduces specialized coworker agents called minis. These handle focused, repeatable tasks without custom code. Personal minis stay private to you. Team minis get their own Workspace identity.

This guide shows how to access the features, hand off tasks, and set up minis. Everything is based on official Google announcements.

## What the Gemini agent does in Workspace

The Gemini agent acts as a universal coworker for knowledge work. You give it an objective instead of step-by-step prompts. It pulls context from your connected data and completes the work across apps.

In Gmail’s AI Inbox, one click starts multi-step actions. Examples include drafting a reply after pulling the latest timeline from Drive, consolidating vendor email threads into a Sheets tracker, or synthesizing project updates into a Slides summary.

The agent connects to systems such as BigQuery, Databricks, Snowflake (in preview), Jira, Microsoft 365, Salesforce, ServiceNow, and Slack. It stays grounded in authorized data only. Knowledge Catalog (in preview) improves accuracy and reduces token use.

Administrators control access, model choice, and governance from a unified console. You can opt to use Gemini 4 models (including Neon), Anthropic Claude models, or OpenAI models (preview next week).

![Laptop showing an AI workspace interface on a wooden desk](https://images.unsplash.com/photo-1758626099012-2904337e9c60?auto=format&fit=crop&w=800&q=80)

## How to start using the agent today

Access rolls out in phases. New Workspace customers get it immediately. Existing users receive it over the coming weeks. Check your account for the Gemini agent option in Gmail, Chat, Docs, Sheets, and Slides.

1. Open Gmail and look for AI Inbox. Urgent or relevant messages surface at the top.
2. Click the Gemini action on a message. Describe the outcome you want, such as “Pull the project timeline from Drive and draft a reply confirming the new date.”
3. Review the staged reply or generated file. Approve before anything is sent externally.
4. In Google Chat, @mention the agent or a mini to draft checklists, triage issues, or post finished files.
5. In Google Docs, mention a mini in a comment. It proposes edits under a verified identity tracked in version history.

The agent runs in the cloud. You can start a task on one device and review results on another. It asks for approval on high-stakes actions such as sending email.

## Create and use personal minis

Personal minis are specialized extensions of your own Gemini agent. They run under your identity and access only what you grant them. Use them for focused parts of your role, such as a brand-voice specialist or weekly report builder.

Describe the mini in plain language. Assign standing responsibilities and give it feedback so it improves. It keeps persistent memory for its scope and cannot send external communications without your explicit approval.

Example prompt to create one: “Create a personal mini that reviews my weekly sales emails and produces a pipeline summary in Sheets every Monday.”

These roll out in private preview, starting with personal minis.

![Person working at a wooden desk with laptop and office supplies](https://images.unsplash.com/photo-1773332598413-a6d5279d1ae8?auto=format&fit=crop&w=800&q=80)

## Set up team minis for shared work

Team minis act as dedicated coworkers. Each receives its own verified Workspace account, email address (name@agents.yourcompany.com), Drive storage, Calendar, and cloud computer. They start with zero access to private data.

Onboard them like a new teammate. Share specific Drive folders, forward relevant email threads, or invite them into a Chat space. They only see the context required for their role.

Use team minis for ongoing functions such as onboarding, weekly pipeline reports, or launch readiness. Mention them in Chat or Docs comments. They can draft checklists, answer questions, and propose edits in real time.

Team minis arrive over the coming weeks after personal minis.

## Tips for better results

- Give clear objectives and success criteria. The agent plans the steps.
- Grant only the data and tools needed for the task. This improves accuracy and keeps governance tight.
- Review and approve external actions. The system is designed to ask first.
- Provide feedback on minis so they learn your preferred style and formats.
- Combine with existing Workspace features such as AI Inbox and Skills for stronger workflows.

Early customers including Deloitte, Logitech, and AirAsia Next already automate multi-day processes into minutes using these capabilities.

For developers building with related Gemini models, see [5 Developer Tips for Working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xgYDSQbY9n4"
    title="Inside the Gemini Agent: Desktop, Workspace, Mobile & CLI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Gemini agent and minis shift Workspace from assistance to outcome-driven collaboration. You assign objectives, review results, and keep control over data and external actions.

Check your Workspace account for the new options. Start with a simple hand-off from AI Inbox or a personal mini for a repeating task. Official documentation and the Google Workspace blog provide the latest rollout details and admin controls.

**Sources**

- Google blog: Bringing the Gemini agent to businesses everywhere (December 9, 2026)
- Google Workspace blog: Introducing the Gemini agent and minis in Google Workspace
- Google Cloud blog: What’s new with the Gemini agent
- Google Workspace YouTube: Inside the Gemini Agent demo
