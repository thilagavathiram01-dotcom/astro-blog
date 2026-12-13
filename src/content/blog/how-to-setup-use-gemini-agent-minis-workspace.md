---
title: "How to Set Up and Use Gemini Agent and Minis in Workspace"
description: "Step-by-step guide to set up the Gemini agent and create Minis in Google Workspace for multi-step work tasks across apps."
pubDate: 2026-12-13T10:00:00
heroImage: "https://images.unsplash.com/photo-1758873268745-dd2cf0d677b5?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "productivity", "google"]
noindex: false
---

Google expanded the Gemini agent to businesses worldwide on December 9, 2026. The agent handles multi-step work inside Google Workspace. Specialized agents called Minis take on focused, repeatable tasks.

You give the agent an objective. It works across Gmail, Docs, Sheets, Chat, and connected tools. Human approval gates keep control over external actions.

This guide shows how to access the features, create a Mini, and put them to work.

## What the Gemini Agent and Minis Do

The Gemini agent acts as a single universal agent for work. It sits inside Workspace apps and the standalone Gemini experience. It draws on your business context without moving files.

Minis are specialized coworker agents. Personal Minis stay inside your identity and handle private workflows. Team Minis receive their own verified Workspace account, email address in the form name@agents.yourcompany.com, Drive storage, Calendar, and cloud computer. A new team Mini starts with zero access to private data. You onboard it by sharing specific folders or threads.

Both types require approval before sensitive actions such as sending external messages. Administrators control creation of team Minis; the option is off by default for enterprise organizations.

The agent is optimized for Gemini 4 Neon. Administrators can also enable Anthropic Claude models, with OpenAI models entering preview.

![Team collaborating around a computer in an office](https://images.unsplash.com/photo-1758873268745-dd2cf0d677b5?auto=format&fit=crop&w=800&q=80)

## Who Gets Access and When

New self-service Business Standard and Business Plus customers receive the agent inside Workspace apps plus the standalone experience. Business Starter customers get the standalone agent on web and mobile only.

Existing Business and Enterprise customers phase in over the coming weeks. Organizations can join the Gemini Beta program for earlier access, starting with Plus plans. The initial rollout excludes Enterprise Starter, Google Workspace for Education, and personal Google One accounts.

Additional residency and compliance controls for regulated organizations arrive in early 2027.

## Step-by-Step: Get Started with the Agent

1. Confirm your plan in the Google Admin console under Billing. Business Standard or higher unlocks in-app features.

2. Sign in as a super admin and go to AI and agents > Settings > Gemini in Workspace. Enable the relevant options. Some older interfaces label this under Generative AI.

3. Join the Gemini Beta program if you want accelerated access. Existing organizations often need this step.

4. Open Gmail and check the AI Inbox. Priority items surface at the top. One click hands off multi-step work such as drafting a reply that pulls data from Drive.

5. In Chat or Docs, look for agent mentions. The standalone agent is available on web and mobile for eligible plans.

The agent connects to third-party tools through the Model Context Protocol, including Jira, Salesforce, Slack, and Microsoft 365. It also queries BigQuery and, in preview, Databricks and Snowflake in plain language.

## How to Create and Use a Mini

Team Minis are rolling out in preview first. Personal Minis follow in later waves.

To create a team Mini:

1. Ask the Gemini agent for a new Mini. Describe the role, skills, and tools it needs in plain language. Example: a weekly sales pipeline reporter that reads a shared folder and drafts a summary email.

2. Gemini sets up the account and assigns an email address on the agents subdomain.

3. Onboard it like a new hire. Share only the required Drive folders. Forward specific email threads. Invite it to a Chat space. It sees only what you grant.

4. Assign work. Email the Mini directly. In Docs, highlight text, add a comment, type @ followed by the Mini’s name, and give the instruction. In Chat, @mention it in a space.

5. Review outputs. Drafts appear for approval. External sends wait for your confirmation. Every change is tracked under the Mini’s identity in version history.

Personal Minis work under your own account for private tasks and cannot send external messages without approval.

![People working together in a colorful office](https://images.unsplash.com/photo-1787647558589-9ebae495fe18?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Daily Use

Start with one clear, recurring task. Weekly status reports or meeting follow-ups work well as first Minis.

Keep permissions minimal. Share only the folders and threads the Mini needs.

Use the AI Inbox for one-click delegation. It detects actionable emails and stages multi-step responses.

Check the unified admin console at gemini.admin.google.com for usage, spending, and policy controls.

Combine the agent with existing connected apps. See our guide on [Gemini Connected Apps setup](/blog/gemini-connected-apps-setup/) for linking external services.

Scheduled and long-running workflows continue in the cloud even after you close your laptop.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-RuXtqLT0Cc"
    title="What's new with the Gemini agent: live demos from Google team"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Gemini agent and Minis move Workspace from in-app assistance to outcome-driven execution. You set the goal. The agent coordinates across apps under human oversight. Team Minis act as dedicated coworkers with their own accounts once you grant access.

Access is rolling out now for eligible Business plans. Check your Admin console and start with a single focused Mini to see the difference in daily workflows.

## Sources

- Google Blog: Bringing the Gemini agent to businesses everywhere (December 9, 2026)
- Google Workspace Blog: Welcome to the agentic workspace: introducing the Gemini agent and minis in Google Workspace (December 9, 2026)
- Google Cloud Blog: What’s new with the Gemini agent
- Official Gemini agent governance whitepaper
