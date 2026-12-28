---
title: "Deploy Apps Free from External Coding Agents to Google AI Studio"
description: "Guide to the upcoming free deploys from Claude Code, Codex and more to Google AI Studio, plus current Starter Tier publishing."
pubDate: 2026-12-28T14:00:00
heroImage: "https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google"]
noindex: false
---

Google AI Studio is about to let you ship apps from the coding agent you already use. On 27 December 2026, Logan Kilpatrick announced that external agents such as Antigravity, Codex, Claude Code and Open Code will soon deploy apps to AI Studio completely free. The feature is in early access testing.

This builds on the existing free publishing path. Eligible accounts can already keep up to 10 live apps on Cloud Run under the Google Cloud Starter Tier with no billing account.

![Laptop screen filled with Python source code](https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=800&q=80)

## What the announcement covers

Kilpatrick posted on X that users will soon deploy to Google AI Studio from the agent of their choice. Named tools include Antigravity, Codex, Claude Code and Open Code. The post said the capability is in early access testing now.

Today, publishing happens inside AI Studio Build mode. You describe an app, the agent generates the code, you click Publish, and Cloud Run hosts it. The new route extends that same free hosting to code written outside the studio.

The December 15 update already raised the Starter Tier limit from two apps to ten. Eligible personal accounts get an ai.studio subdomain, one instance per app that scales to zero when idle, and no payment method required.

## Current free publishing steps

While the external-agent path lands, you can publish today from inside AI Studio:

1. Open [Google AI Studio](https://aistudio.google.com/apps) and go to Build mode.
2. Describe the app and click Build. Iterate until the preview works.
3. Click Publish in the top-right corner.
4. Choose the Starter Tier option if available. Confirm the project.
5. Wait for the deploy to finish. Copy the live URL.

The same steps appear in our earlier guide on [how to publish and manage apps in Google AI Studio](/blog/how-to-publish-manage-apps-google-ai-studio-firestore-analytics/).

![Developer workspace with multiple monitors and code](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## What to expect from external agents

When the feature rolls out more widely, the flow should let an agent you already run (Claude Code in your terminal, Codex in an editor, or Antigravity) hand the finished app to AI Studio for hosting. Kilpatrick’s post listed those exact agents and confirmed the hosting remains free under the same Starter Tier rules.

You will still need a Google account that qualifies for the Starter Tier. Workspace accounts or accounts that already have Cloud billing attached may fall outside the free limit.

Custom domains and environment variables were confirmed as planned in follow-up replies on the same thread. Full IAM and Secret Manager access stay on the paid tier.

## Practical preparation tips

Keep your agent’s output as a clean web app (React + Node or similar) so it matches what AI Studio already deploys. Test the same code locally first.

Check eligibility for the Starter Tier before you rely on the free URL. If the Publish panel does not offer the free option, you will need a billed project.

Watch the shared daily Firestore quota if your app uses a database. All apps in one project share the free-tier limits (1 GiB storage, 40,000 writes, 50,000 reads per day).

Export or sync to GitHub early. Once the external-agent path is live you can move code in either direction.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/mx0xFpVjxHE"
    title="How to publish an app in Google AI Studio"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The external-agent deploy is still in early access, so the reliable free path today remains inside AI Studio Build mode. The December limit increase to ten apps already removes most of the friction for experiments and demos.

When the agent route lands, you will be able to stay in Claude Code or Codex and still land the finished app on free Cloud Run hosting. Until then, publish from the studio, track usage in the Analytics tab, and keep an eye on the Starter Tier quota.

## Sources

- Logan Kilpatrick post on X, 27 December 2026
- [Google AI Studio: Publish more, see your data, track usage](https://developers.googleblog.com/publish-more-apps-google-ai-studio/) — Google Developers Blog, 15 December 2026
- [Deploying from Google AI Studio](https://ai.google.dev/gemini-api/docs/aistudio-deploying) — Google AI for Developers
- Official Google for Developers video: How to publish an app in Google AI Studio
