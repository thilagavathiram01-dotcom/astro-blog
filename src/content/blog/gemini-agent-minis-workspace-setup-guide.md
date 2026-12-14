---
title: "How to Set Up Gemini Agent and Minis in Workspace"
description: "Step-by-step guide to Gemini Agent and specialized Minis in Google Workspace. Learn setup, personal vs team agents, approvals, and admin controls."
pubDate: 2026-12-14T14:00:00
heroImage: "https://images.unsplash.com/photo-1758691737124-05c5bffe46f0?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "productivity", "google", "tutorials"]
noindex: false
---

Google rolled out the Gemini agent across Workspace on 9 December 2026, along with specialized coworker agents called minis. You hand it an objective instead of step-by-step instructions. It works across Gmail, Docs, Sheets, Slides, Chat, and Drive, then pauses for your approval before anything external goes out.

This guide shows how to check eligibility, enable the features, create your first mini, assign work safely, and use the admin console. It draws only from Google’s official announcements.

## Who can use the Gemini agent and minis

New self-serve customers on Business Standard and Business Plus receive the agent inside Workspace apps plus the standalone experience on web and mobile. Business Starter gets the standalone agent only. Eligible Enterprise plans phase in over the following weeks. You can join the Gemini Beta program for faster access on Plus plans and above.

The initial rollout excludes Enterprise Starter, Workspace for Education, and personal Google One accounts. Minis start in preview, with team minis first. Personal minis and fuller multi-user collaboration across Chat, Docs, and email follow in waves.

![Team collaborating around a laptop in a modern office](https://images.unsplash.com/photo-1758691737124-05c5bffe46f0?auto=format&fit=crop&w=800&q=80)

## How the Gemini agent works in Workspace

You give the agent an objective. It draws on your business context, memory, and reusable skills to complete multi-step work. Gmail’s AI Inbox surfaces priority items so you can hand them off with one click. Docs, Sheets, and Slides become shared canvases where the agent drafts proposals, trackers, or decks that teammates can inspect and edit in real time.

Drive stores the artifacts. Connected tools via MCP let the agent reach Jira, Microsoft 365, Salesforce, ServiceNow, or Slack under governance rules. Work continues in the cloud even after you close your laptop.

The agent is tuned for Gemini 4 Neon and routes routine steps to faster Gemini models. Administrators can opt in to Anthropic’s Claude Opus 5.5 and Claude Sonnet 5.5 today. OpenAI models enter preview the following week.

## Personal minis versus team minis

Minis are specialized agents for one focused function, role, or ongoing project. Google uses a dual-identity model so agents do not mix private and shared data.

- **Personal minis** run under your own Workspace identity. They keep persistent memory and access only the tools and files you grant. They cannot send external communications without your explicit approval. Use one for a brand-voice specialist grounded in your style guide, for example.
- **Team minis** receive their own verified Workspace account, email address (typically name@agents.yourcompany.com), Drive storage, Calendar, and cloud computer. A new team mini starts with zero access to private data. You onboard it like a new hire: share specific folders, forward relevant threads, or invite it into a Chat space. Everyone sees only the context you choose to give it.

Both types inherit the same security and governance controls as the main Gemini agent. Every action is auditable. Team mini creation is off by default for Enterprise organizations; administrators turn it on for specific groups.

![Collaborative workspace with people reviewing design materials](https://images.unsplash.com/photo-1787647559651-feeb17fb13d1?auto=format&fit=crop&w=800&q=80)

## Step-by-step: enable and create your first mini

1. Confirm your plan meets the eligibility rules above. Sign in to the Google Admin console if you manage the organization.
2. Go to Menu > AI and agents > Settings > Gemini in Workspace. Enable the Gemini agent and, if desired, Gemini Beta features for a pilot group or organizational unit.
3. For team minis on Enterprise, turn on agent creation for the target group under Gemini agents settings. The unified admin console at gemini.admin.google.com centralizes these controls, usage monitoring, and spending limits.
4. Open the Gemini agent (standalone or inside a Workspace app). Describe the mini you want in plain language: role, standing responsibilities, tools, and any skills. Gemini sets it up and assigns the dedicated email for a team mini.
5. Onboard the team mini by sharing only the necessary Drive folders, forwarding relevant email threads, or adding it to a Chat space. Personal minis stay inside your personal boundary.
6. Assign work. In Gmail’s AI Inbox, click to hand off a priority item. In Chat, @mention the mini. In a Doc, highlight text and @mention it in a comment so it proposes edits under its own identity.
7. Review every external action at the confirmation gate before approving. Check the activity log for the mini.

Test with a narrow, low-risk task first, such as summarizing a shared Drive folder into a Sheet or drafting a weekly status note.

## Tips for safe and effective use

Keep human-in-the-loop gates active for any external send or sensitive change. Start with a small pilot group rather than the whole organization. Share the minimum context a team mini needs—least privilege still applies.

Teach the mini reusable skills in plain language so the same workflow can run safely under different people’s permissions. Monitor usage and spend from the admin console. Because content is not used to train foundational models without explicit permission, your data stays under Workspace controls.

If you already work with Gemini models in other contexts, the same grounding principles apply. See our guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) for model selection and prompt patterns that transfer.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xgYDSQbY9n4"
    title="Inside the Gemini Agent: Desktop, Workspace, Mobile & CLI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Gemini agent and minis move Workspace from in-app assistance to outcome-driven collaboration. You keep final approval, team minis start with no private data access, and admins retain governance through a single console. Begin with eligibility checks and a small pilot, create one focused mini, and expand only after you verify the approval flow and audit trail.

## Sources

- Google Workspace Blog: Welcome to the agentic workspace: introducing the Gemini agent and minis in Google Workspace (9 December 2026) — https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace
- Google Cloud Blog: What’s new with the Gemini agent (9 December 2026) — https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent
- Official demo from Gemini at Work 2026: Inside the Gemini Agent — https://www.youtube.com/watch?v=xgYDSQbY9n4
