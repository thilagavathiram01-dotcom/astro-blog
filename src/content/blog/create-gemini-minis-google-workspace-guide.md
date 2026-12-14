---
title: "How to Create Gemini Minis in Google Workspace"
description: "Step-by-step guide to creating personal and team Gemini Minis in Google Workspace with official access controls and daily use tips."
pubDate: 2026-12-14T14:00:00
heroImage: "https://images.unsplash.com/photo-1758691737124-05c5bffe46f0?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "google", "productivity", "how-to"]
noindex: false
---

Google expanded the Gemini agent across Workspace on 9 December 2026 and introduced specialized agents called minis. These agents handle focused roles or standing tasks while you keep control of data and approvals.

Minis come in two forms. Personal minis run under your identity for private work. Team minis receive their own verified Workspace account, email address, Drive storage, and Calendar so they can collaborate with a group.

This guide shows how to get access, create a mini, share only the data it needs, and use it inside Gmail, Chat, and Docs. All steps come from Google’s official announcements.

## What Gemini Minis do

The main Gemini agent takes an objective and completes multi-step work across Gmail, Drive, Docs, Sheets, and Chat. Minis sit alongside it as specialized coworkers for one role or project.

A personal mini stays inside your boundary. It accesses only the tools and files you grant and cannot send external messages without your approval. A team mini starts with zero access to private data. You onboard it the same way you would a new teammate by sharing specific folders, email threads, or Chat spaces.

Both types carry a visible agent badge, a designated human owner, and human approval checkpoints before sensitive actions. They inherit the same governance controls as the Gemini agent.

![Team collaborating around a laptop in a modern office](https://images.unsplash.com/photo-1758691737124-05c5bffe46f0?auto=format&fit=crop&w=800&q=80)

## Who can create Minis right now

Access is rolling out in preview to eligible Google Workspace Business and Enterprise plans. Existing customers phase in over the coming weeks. Organizations can join the Gemini Beta program for earlier access, starting with Plus plans.

The initial rollout excludes Enterprise Starter, Google Workspace for Education, and personal Google One accounts. For enterprise organizations, the ability for users to create team minis is off by default. An administrator must turn it on for specific groups.

Admins manage everything from the unified console at gemini.admin.google.com. There they govern agents, owners, access policies, and usage.

## Create your first Mini

Start inside Google Workspace Studio or the Gemini agent interface once the feature appears for your account.

1. Open Agents and choose New agent.
2. Describe the role in plain language. Include the standing responsibilities, the tools it should use, and the outcome you want.
3. Select Personal or Coworker (team mini).
4. Give it a unique name in your organization. A team mini automatically receives an email address in the form name@agents.yourcompany.com.
5. Choose an avatar, review the settings, and create the agent. Setup takes a few minutes.

A new team mini has no access until you share context. Forward relevant email threads to its address, share specific Drive folders, or invite it into a Chat space. Grant only the permission level required: Viewer for reference material, Commenter for suggestions, or Editor for direct edits.

Personal minis operate under your credentials and see only what you explicitly allow.

## Use Minis inside Workspace apps

You interact with minis in the same places you already work.

In Google Chat, @mention a team mini to draft a checklist, triage issues, answer questions, or post finished files. The whole thread sees the progress.

In Google Docs, highlight text and @mention the mini in a comment. Its cursor moves through the document in real time while it proposes suggested edits. Every change is tracked under its verified identity in version history.

In Gmail’s AI Inbox you can hand off multi-step work to the main Gemini agent with one click. For a team mini, email its dedicated address. Drafts appear for your review and are never sent without approval.

The main Gemini agent also handles complex external scheduling. You can ask it to set up a client visit, review the draft outreach, and approve before any message leaves your account.

![Modern desk setup with laptop and workspace tools](https://images.unsplash.com/photo-1754379657900-962db3a86873?auto=format&fit=crop&w=800&q=80)

## Governance and approval controls

Every mini carries a visible agent badge and a designated human owner. Sensitive actions require human approval before they proceed. Administrators enforce access and collaboration policies before any context reaches the model.

Workspace content is not used to train foundational Gemini models without explicit permission. Admins can view usage, set spending limits, and apply compliance controls from the unified console. Additional residency and compliance features for regulated organizations continue to roll out through early 2027.

## Tips for better results

Write clear standing instructions when you create the mini. State the exact files or folders it should read and the format of the output you expect. Review the first few runs and give feedback so it improves.

Keep permissions minimal. Share only the Drive folders and email threads required for the current task. Remove access when the project ends.

Schedule recurring jobs only after you have tested the mini on a single run. The agent continues working in the cloud even after you close your laptop.

For developers building longer agent workflows, see the practical tips in our guide on [working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-RuXtqLT0Cc"
    title="What's new with the Gemini agent: live demos from Google team"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Minis turn the agentic workspace into a practical tool for both individual and team work. Personal minis keep private tasks inside your boundary. Team minis join the group with their own identity and zero default access until you share context.

Start by confirming the feature is enabled for your plan, create one mini with a clear role, and share only the data it needs. Approval gates and admin controls stay in place so you decide what happens next.

Check the Google Cloud and Workspace blogs for the latest rollout status, as access continues to expand over the coming weeks.

**Sources**

- Google Cloud Blog: Scaling the Gemini agent for every business (9 December 2026)
- Google Workspace Blog: Welcome to the agentic workspace: introducing the Gemini agent and minis in Google Workspace (9 December 2026)
- Google Workspace admin console: gemini.admin.google.com
