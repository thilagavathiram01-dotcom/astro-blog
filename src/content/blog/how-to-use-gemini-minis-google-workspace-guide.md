---
title: "How to Use Gemini Minis in Google Workspace: Complete Guide"
description: "Step-by-step guide to setting up and using Gemini Minis in Google Workspace for personal and team tasks with official tips."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1758691737217-77302c5f988f?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "productivity", "google"]
noindex: false
---

Google rolled out the Gemini agent and specialized minis to Google Workspace on December 9, 2026. These tools shift AI from writing suggestions to handling multi-step work across Gmail, Docs, Sheets, Chat, and Drive.

Minis act as focused agents for one role or project. Personal minis stay private to you. Team minis work like new coworkers with their own accounts. This guide covers setup, daily use, and practical tips based on Google’s official announcement.

## What Gemini Minis are

The main Gemini agent handles objectives across your entire Workspace. Minis specialize in one function, role, or ongoing project. Google optimized them for Gemini 4 Neon.

Personal minis run under your Workspace identity. They access only the files and tools you grant them. They cannot send external messages without your approval.

Team minis receive a verified Workspace account, an email address like name@agents.yourcompany.com, Drive storage, a Calendar, and a cloud computer. A new team mini starts with zero access to private data. You share specific folders, forward threads, or add it to a Chat space so it sees only what its role needs.

Google started the preview with team minis. Personal minis and fuller multi-user collaboration arrive in waves over the following weeks.

![Team collaborating around laptops in a modern office](https://images.unsplash.com/photo-1758691737060-3814f16d5aba?auto=format&fit=crop&w=800&q=80)

## Who can access them

New self-service customers on Business Standard and Business Plus receive the Gemini agent inside Workspace apps plus a standalone experience. Business Starter customers get the standalone agent on web and mobile only.

Existing eligible Business and Enterprise customers phase in over the coming weeks. Organizations can join the Gemini Beta program for earlier access. The rollout excludes Enterprise Starter, Workspace for Education, and personal Google One accounts.

Admins manage everything from the unified console at gemini.admin.google.com. Team mini creation is off by default for enterprise plans. Admins turn it on for specific groups.

## How to set up a mini

An admin first enables Gemini in the Admin console under AI and agents settings. Users then create minis in plain language inside Workspace Studio or through the agent interface.

Describe the job clearly. For example, tell it to prepare a weekly pipeline report from a shared Sheets file every Monday and post the summary in a Chat space. Gemini sets up the mini and, for a team mini, assigns the agents subdomain email address.

Onboard a team mini the way you would a new hire. Share only the Drive folders it needs. Forward relevant email threads. Invite it into the correct Chat space. Wait a short time after creation before emailing it directly.

Every mini carries a visible agent badge and a designated human owner. Sensitive actions require human approval before they proceed.

## Using minis inside Workspace apps

Gmail’s AI Inbox surfaces priority items. You can hand off multi-step follow-ups in one click. The agent pulls context from Drive, drafts a reply, and waits for your review before anything sends.

In Google Chat, @mention a team mini to draft a checklist, triage issues, answer questions, or post finished files. The whole team sees the progress in the thread.

In Google Docs, highlight text and @mention the mini in a comment. Its cursor moves through the document in real time while it proposes edits. Changes appear under its own identity in version history.

Scheduled and long-running work continues in the cloud even after you close your laptop. Teams can also turn a proven process into a reusable skill described in plain language.

![Colleagues working on laptops together in an office](https://images.unsplash.com/photo-1742440710136-1976b1cad864?auto=format&fit=crop&w=800&q=80)

## Practical tips for better results

Treat a team mini like a new employee. Give it one clear job, a single owner, and the smallest set of files it needs. Review its early output closely and provide feedback. Logitech’s early testers manage agents this way.

Start with a narrow scope. A mini that summarizes one shared folder and posts weekly updates succeeds faster than a general assistant. Expand access only after you verify the results.

Use the confirmation gates. The agent drafts external emails or calendar invites and pauses for your approval. This keeps control with people while the agent handles the coordination steps.

Connect enterprise tools through Model Context Protocol where available. The agent can coordinate governed work across systems such as Jira, Salesforce, ServiceNow, Slack, and Microsoft 365 without moving files.

For developers building with related Gemini models, see the [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/). Those practices on intent alignment and verification loops also help when you design skills for minis.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PuNNzJUFQGs"
    title="Meet the Gemini agent in Google Workspace"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Security and governance controls

Human-in-the-loop gates require user approval for sensitive actions. Human-over-the-loop tools let IT supervise the full fleet from the admin console. Policies enforce access and grounding before context reaches the model.

Code execution and web browsing run in isolated sandboxes. Built-in detectors help protect sensitive data at launch. Workspace content is not used to train foundational models without explicit permission.

Admins monitor usage and spending, set granular rules, and view audit trails. Organizations can also manage agent identities with Google Cloud Identity or Microsoft Entra ID.

## Conclusion

Gemini Minis turn specialized, repeatable work into delegated tasks inside the apps teams already use. Personal minis stay private. Team minis start with no data access and gain context only through deliberate sharing.

Set up a narrow first mini, onboard it carefully, and use the approval gates. The preview continues rolling out in phases. Check your Admin console or the official Workspace blog for the latest availability in your organization.

**Sources**

- Google Workspace Blog: Welcome to the agentic workspace: introducing the Gemini agent and minis in Google Workspace (December 9, 2026)
- Google Workspace YouTube: Meet the Gemini agent in Google Workspace
- Google Admin console documentation for Gemini settings and the unified gemini.admin.google.com console
