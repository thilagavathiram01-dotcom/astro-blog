---
title: "How to Use Gemini Agent in Google Workspace"
description: "Step-by-step guide to using the Gemini agent and minis in Google Workspace. Delegate tasks from Gmail AI Inbox, create team agents, and manage approvals."
pubDate: 2026-12-13T14:00:00
heroImage: "https://images.unsplash.com/photo-1758873268745-dd2cf0d677b5?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "productivity", "google", "tutorials"]
noindex: false
---

Google rolled out the Gemini agent across Workspace on 9 December 2026. You hand it an objective instead of step-by-step instructions. It works across Gmail, Docs, Sheets, Chat and Drive, then pauses for your approval before any external action.

This changes how teams handle recurring work. An urgent email no longer requires you to open five tabs. One click starts the process. For developers already using Gemini 4 models, see our earlier guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## What the Gemini agent does in Workspace

The agent runs in the cloud. You start a task on the web and continue on mobile. It draws on your Workspace data with the same permissions you already hold.

Gmail’s AI Inbox surfaces priority items. You click once and the agent pulls a timeline from Drive, then stages a reply for review. In Chat you ask it to schedule a meeting. In Docs the agent’s cursor moves live as it proposes edits under a verified identity.

External actions stop at a confirmation gate. You review the draft email or calendar invite and approve it.

![Team collaborating around a computer in an office](https://images.unsplash.com/photo-1758873268745-dd2cf0d677b5?auto=format&fit=crop&w=800&q=80)

## Who can use it now

New self-service customers on Business Standard and Business Plus receive the agent inside Workspace apps and as a standalone experience. Business Starter customers get the standalone web and mobile agent only. Existing Business and Enterprise customers phase in over the coming weeks. Admins can join the Gemini Beta program for earlier access.

A unified admin console at gemini.admin.google.com lets IT teams control model choice, agent creation and spend.

## Start with Gmail AI Inbox

Open Gmail and look for the AI Inbox section. Priority messages appear at the top. Click the option to start with Gemini on a relevant thread.

Give a clear objective: “Pull the latest project timeline from Drive and draft a reply confirming the new date.” The agent gathers context and prepares the draft. You edit or approve it before anything sends.

For heavier work, ask it to turn a month of vendor emails into a Sheets tracker or two weeks of project threads into a Slides summary. Tasks continue in the background. Check progress on the Tasks page.

## Create a personal mini

Minis are specialised agents for one role or project. Personal minis run under your identity and see only what you grant them.

Open Workspace Studio or the agent interface. Describe the mini in plain language: “Create a brand-voice specialist that follows our style guide and past campaigns.” Gemini sets it up with persistent memory for that function.

Share specific Drive files or folders. Forward relevant emails. The mini stays inside your personal boundary and cannot send external messages without approval.

## Set up a team mini

Team minis act as coworkers. They receive their own verified Workspace account, email address (name@agents.yourcompany.com), Drive and Calendar. They start with zero access to private data.

An admin must allow coworker agent creation under AI and agents settings. Then describe the role: “Create a project coordinator for the regional launch.” Onboard it by sharing specific folders, adding it to a Chat space, or forwarding threads.

@mention the team mini in Chat or a Docs comment. It drafts checklists, updates trackers or answers questions using only the shared context. Its actions appear in version history with an agent badge.

![Two colleagues collaborating on a project at a laptop](https://images.unsplash.com/photo-1758873268444-73528cd3ec93?auto=format&fit=crop&w=800&q=80)

## Watch a demo

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xgYDSQbY9n4"
    title="Inside the Gemini Agent: Desktop, Workspace, Mobile & CLI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for better results

Give objectives, not scripts. “Set up the client visit for next week with the usual team plus the new vendor” works better than listing every step.

Share the minimum data required. A new team mini sees nothing until you explicitly share folders or threads.

Review every external action. The approval gate exists so drafts never send without you.

Start with one or two recurring jobs. Measure time saved before expanding.

Check the Tasks page regularly. Agents can run multiple jobs; you stay the owner.

## Conclusion

The Gemini agent and minis turn Workspace into a place where you assign outcomes instead of managing every step. Access expands in phases, so confirm your plan and admin settings. Test one workflow this week—an inbox triage or a project summary—and expand from there.

## Sources

- [Google Workspace Blog: Introducing the Gemini agent and minis](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace)
- [Google Cloud Blog: What’s new with the Gemini agent](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent)
- [YouTube: Inside the Gemini Agent demo](https://www.youtube.com/watch?v=xgYDSQbY9n4)
