---
title: "How to Create Gemini Minis in Google Workspace"
description: "Step-by-step guide to creating personal and team Gemini Minis in Google Workspace for recurring tasks like onboarding and reports."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1748345952129-3bdd7d39f155?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "productivity", "google", "ai-tools"]
noindex: false
---

Google introduced Gemini Minis on 9 December 2026 as specialized coworker agents inside the Gemini agent for Google Workspace. These minis handle focused, repeatable work such as onboarding, weekly pipeline reports, or launch readiness without custom code.

This guide explains the difference between personal and team minis, who can access them, and how to create and use one. It draws only from official Google announcements. For personal background automation outside Workspace, see our earlier guide on [how to use free Gemini Tasks](/blog/how-to-use-free-gemini-tasks-for-background-work/).

## What Gemini Minis do

The main Gemini agent works across your entire Workspace. Minis are narrower specialists built for one function, role, or ongoing project. You describe the job in plain language. Gemini sets it up.

Personal minis act as private extensions of your own Gemini agent. They run under your Workspace identity, access only the tools and files you grant, and interact only with you. They cannot send external communications without your explicit approval.

Team minis function as shared digital coworkers. Each receives its own verified Workspace account, email address in the form name@agents.yourcompany.com, Drive storage, Calendar, and cloud computer. A new team mini starts with zero access to private data. You onboard it by sharing specific folders, forwarding relevant threads, or inviting it into a Chat space.

Both types require human approval before sensitive actions. Google designed the dual identity model so agents stay within clear data boundaries.

![Modern office desk setup with computer and decor](https://images.unsplash.com/photo-1746021535489-00edc5efb203?auto=format&fit=crop&w=800&q=80)

## Who can create and use them

Minis are rolling out in preview. The broader Gemini agent is available first to new self-service customers on Business Standard and Business Plus plans, both inside Workspace apps and as a standalone experience. Business Starter receives the standalone agent on web and mobile only.

Existing Business and Enterprise customers phase in over the coming weeks. Enterprise Starter, Google Workspace for Education, and personal Google One accounts are excluded from this initial wave. Organizations can join the Gemini Beta program for earlier access on eligible Plus plans.

On Enterprise editions, the ability for users to create team minis is off by default. Administrators control creation for specific groups through the unified admin console at gemini.admin.google.com. Personal minis and fuller multi-user collaboration features follow in waves.

## How to enable access (admin steps)

A super administrator signs in to the Google Admin console. Navigate to Menu > AI and agents > Settings > Gemini in Workspace. Confirm the relevant organizational units or groups have the feature enabled.

For faster access, turn on Gemini Beta features for the pilot group. In the dedicated Gemini admin console, review policies for agent creation, model choice, and spending. Team mini creation stays disabled until an admin with the proper privileges turns it on.

These controls inherit existing Workspace security settings. Content is not used to train foundational models without explicit permission.

## How to create a mini

Open the Gemini agent interface inside Workspace or the standalone experience. Describe the role in plain language. For example: “Create a brand-voice specialist that checks drafts against our style guide and past campaigns.”

Give the mini a clear name. For a team mini, Google assigns the agents subdomain email. Choose an avatar if prompted. Review the generated instructions and connected tools, then create it. Setup takes a few minutes.

After creation, grant only the necessary access. Share one Drive folder, forward specific email threads, or add the mini to one Chat space. Wait about ten minutes before emailing a new team mini so its account is fully ready.

You can create up to 25 personal minis and up to 8 team minis per user according to current limits reported in official materials.

![Team collaborating around computers in a modern office](https://images.unsplash.com/photo-1727857934741-93f20b9ffe71?auto=format&fit=crop&w=800&q=80)

## How to use minis day to day

In Gmail’s AI Inbox, hand off multi-step work with one click. Gemini pulls context from Drive or other apps and stages a reply or file for your review.

In Google Chat, @mention the team mini to draft a checklist, triage issues, or post a finished file. Everyone in the space sees the progress.

In Google Docs, highlight text and @mention the mini in a comment. Its cursor moves in real time as it proposes edits under its own identity. Changes appear in version history.

You can also assign standing routines, such as a Monday pipeline summary. The mini works in the cloud even when your laptop is closed and notifies you when it needs a decision.

For related agent patterns in the consumer Gemini app, the Tasks toggle offers a simpler background workflow on personal accounts.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PuNNzJUFQGs"
    title="Meet the Gemini agent in Google Workspace"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for better results

Write the job in one clear line that names the output and the schedule. “Prepare the Monday sales pipeline report from the shared sheet and post it to the sales Chat space” works better than a vague request.

Start narrow. Share one folder and one space first. Review the first few outputs closely and give feedback so the mini improves.

Set approval rules for anything external, any deletion, or any spend. Leave “always ask” on until you trust the pattern.

Designate a human owner for each team mini. That person answers questions and reviews results.

Monitor usage and cost in the Gemini admin console during the first weeks.

## Conclusion

Gemini Minis turn repeatable Workspace work into focused agents that run under clear identity and approval boundaries. Personal minis stay private to you. Team minis act as onboarded coworkers with their own accounts and only the data you share.

Check your plan and admin settings, describe the role in plain language, grant minimal access, and start with a small recurring report or checklist. Official rollout continues in phases, so confirm availability in your Admin console.

## Sources

- [Bringing the Gemini agent to businesses everywhere](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/) — Google Blog, December 9, 2026
- [Welcome to the agentic workspace: introducing the Gemini agent and minis in Google Workspace](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) — Google Workspace Blog, December 9, 2026
- [What’s new with the Gemini agent](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent) — Google Cloud Blog, December 9, 2026
