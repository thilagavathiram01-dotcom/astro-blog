---
title: "How to Use Gemini Minis in Google Workspace"
description: "Step-by-step guide to creating and using Gemini Minis, Google's specialized AI coworkers in Workspace, with privacy controls and eligibility details."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1781246212288-7fa538344718?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "productivity", "google"]
noindex: false
---

Google expanded the Gemini agent into Workspace on December 9, 2026, and introduced specialized coworker agents called Minis. These focused agents handle repeatable tasks without requiring custom code. Teams can now delegate multi-step work directly inside Gmail, Docs, Chat, and other apps.

Minis come in two forms. Personal Minis act under your own Workspace identity for private tasks. Team Minis receive their own verified account, email address, Drive storage, Calendar, and cloud computer. Both are rolling out in preview.

## What Gemini Minis do

The main Gemini agent takes a high-level objective and executes multi-step work across Workspace apps. Minis specialize in one function, role, or ongoing project. Examples include weekly pipeline reports, onboarding checklists, or brand-voice checks grounded in a style guide.

Team Minis start with zero access to private data. You onboard them the same way you would a new teammate: share specific Drive folders, forward relevant email threads, or invite them into a Chat space. They only see the context you provide.

Personal Minis stay inside your personal boundary and cannot send external communications without your explicit approval. Both types carry a visible agent badge and have a designated human owner.

![Team collaborating around laptops in a modern office](https://images.unsplash.com/photo-1758691737124-05c5bffe46f0?auto=format&fit=crop&w=800&q=80)

## Eligibility and rollout

New self-service customers on Business Standard and Business Plus receive the Gemini agent inside Workspace apps and as a standalone experience. Business Starter customers get the standalone agent on web and mobile only. Existing customers phase in over the coming weeks. Enterprise Starter, Workspace for Education, and personal Google One accounts are excluded from this initial rollout.

Creating Team Minis is off by default for enterprise organizations. Administrators enable it for specific groups in the unified console at gemini.admin.google.com. Organizations can also join the Gemini Beta program for earlier access, starting with Plus plans.

The agent and Minis are optimized for Gemini 4 Neon. Administrators can additionally allow Claude Opus 5.5 and Claude Sonnet 5.5, with OpenAI models expected next.

## Step-by-step: create a Team Mini

1. Confirm your organization has access and that an administrator has enabled Team Mini creation for your group.
2. Open Gemini in Workspace or the standalone agent experience.
3. Describe the Mini in plain language. Include its role, standing responsibilities, and any tools or skills it needs. Example: "Create a Team Mini that prepares a weekly sales pipeline summary from the shared Sales folder every Monday and drafts it for my review."
4. Gemini provisions the Mini with its own Workspace account and an email address in the format name@agents.yourcompany.com.
5. Onboard it with the minimum necessary context. Share only the required Drive folders. Forward specific email threads. Invite it to the relevant Chat space.
6. Assign a human owner who reviews outputs and provides feedback.
7. Test a small task. @mention the Mini in Chat or highlight text and mention it in a Docs comment. It proposes edits under its own identity, with changes tracked in version history.

Personal Minis follow a similar flow but operate under your credentials and remain private.

## Collaborate with Minis in apps

In Google Chat, teammates can @mention a Team Mini to draft checklists, triage issues, or post finished files. Everyone in the space sees the progress.

In Google Docs, highlight a passage and @mention the Mini in a comment. Its cursor appears live as it suggests edits and replies in the margin. Every change is attributable and versioned.

Gmail’s AI Inbox surfaces priority work and lets you hand off multi-step tasks with one click. External actions, such as sending an email outside the company, pause for your approval.

Workflows continue in the cloud even after you close your laptop. Drive serves as shared memory for artifacts and context.

![Laptop showing code on a wooden desk](https://images.unsplash.com/photo-1763568258187-a0d90864ed66?auto=format&fit=crop&w=800&q=80)

## Privacy and governance controls

Minis inherit the governance of the Gemini agent. Workspace content is not reviewed by humans or used to train foundational models without explicit permission. Built-in sensitive-data detectors protect content at launch. Administrators configure granular human-in-the-loop rules, view usage and spending, and apply compliance controls with full audit trails.

Code execution and web browsing run inside isolated sandboxes. External tool traffic routes through an agent gateway. IT teams manage Minis, policies, and spending from the unified admin console.

A new Team Mini always begins with zero private data access. You decide what to share. This separation reduces the risk of accidental leaks compared with an agent that can see everything.

## Practical tips for better results

Define a narrow, repeatable job. "Prepare the Monday pipeline report" works better than a general assistant prompt.

Share the smallest set of files and threads required. Review the first few outputs closely and give feedback so the Mini improves.

Turn a proven process into a reusable skill in plain language. Colleagues can then run the same workflow under their own permissions.

Set clear approval gates for any external communication or sensitive action. Monitor activity in the admin console during the first weeks.

If you work with Gemini 4 models for coding or long-running tasks, the same principles of clear intent and verification apply. See the guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PuNNzJUFQGs"
    title="Meet the Gemini agent in Google Workspace"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Minis turn specialized, repeatable work into delegated tasks inside the apps teams already use. Personal Minis stay private. Team Minis act as coworkers with their own identity and zero default access. Administrators control creation and governance from a single console.

The preview is rolling out now for eligible Business and Enterprise plans. Start with one focused Mini, share only what it needs, and expand once the workflow proves reliable.

**Sources**

- Google Workspace Blog: Welcome to the agentic workspace: introducing the Gemini agent and minis in Google Workspace (December 9, 2026)
- Google Blog: Bringing the Gemini agent to businesses everywhere (December 9, 2026)
- Google Workspace YouTube: Meet the Gemini agent in Google Workspace
- Google Cloud Blog on Gemini agent updates
