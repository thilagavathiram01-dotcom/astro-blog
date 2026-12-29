---
title: "How to Deploy Live Web Apps with Google Antigravity Apps"
description: "Step-by-step guide to deploy full-stack web apps to Google Cloud Run from Antigravity Remote Agents with no-cost Starter Tier hosting."
pubDate: 2026-12-29T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "google", "developer"]
noindex: false
---

Google Antigravity Apps lets you turn a prompt into a live web app on Google Cloud Run. You get a custom `.cloud.run` URL, optional Firestore database, and Google Sign-In without opening the Cloud console. Eligible Google AI Pro and Ultra accounts receive up to 10 no-cost live apps on the Starter Tier.

This guide walks through starting a Remote Agents session, connecting the plugin, writing an effective prompt, deploying, and managing the result. The process works from the desktop app, web, CLI, or mobile app.

![Developer workspace with multiple monitors showing code](https://images.unsplash.com/photo-1780253256175-ce82148d44b3?auto=format&fit=crop&w=800&q=80)

## Start a Remote Agents Conversation

Antigravity Apps runs inside Remote Agents. These cloud environments keep working even if you close your laptop.

1. Open the Antigravity App and switch the composer from This Computer to Remote. Or visit antigravity.google.com and start a remote session. On mobile, open the Antigravity app and begin a remote task.
2. In the CLI, run `agy --remote-agent`.
3. Describe the app you want. Ask the agent to build and deploy it to Cloud Run.

The agent prompts you to connect Google Cloud: Antigravity Apps. Click Add or Sign in (tap Connect on mobile) with the same personal Google Account. Accept the Terms of Service if asked. Eligible accounts receive a no-cost Starter Tier project automatically.

If you prefer to prepare first, open the Apps sidecar in the Antigravity App or on the web and click Connect Google Cloud.

## Write a Clear Deployment Prompt

Good prompts specify the user interface, data needs, authentication, and hosting. The agent handles Cloud Run, Firestore rules, and Firebase Auth.

Here is a simple starter that needs no database:

```
Build an interactive quote and invoice builder for freelancers with editable line items, quantities, tax and discount controls, a live formatted preview, and a print-ready layout. Deploy it live to Google Cloud Run and share the HTTPS URL.
```

For a fuller app, include sign-in and persistence:

```
Build a room booking web app for an independent music rehearsal studio with a daily schedule grid, filters, and live availability. Visitors can browse without signing in. Google Sign-In is required to reserve or cancel. Give the owner a management view. Use Cloud Firestore with scoped rules. Deploy to Google Cloud Run and suggest a custom .cloud.run domain.
```

The agent proposes a subdomain. Confirm one that is globally unique, 6–63 characters, and follows the naming rules (no region names, no reserved words like admin or staging).

## What the Starter Tier Includes

On the no-cost Starter Tier you get:

- Up to 10 live Cloud Run apps per project (shared with other Google tools such as AI Studio)
- HTTPS URLs and free `.cloud.run` domains
- Single-region scaling that goes to zero
- Cloud Firestore, Firebase Auth (Google Sign-In), and Firebase SQL Connect
- No credit card required

If you need more than 10 apps, multi-region scaling, or third-party domains, ask the agent to upgrade the project in place. Linking billing does not force a redeploy. You can also deploy directly to an existing billed Google Cloud project.

Standard Cloud Run quotas and billing apply once you leave the Starter Tier.

![Person coding on a laptop at a desk](https://images.unsplash.com/photo-1753613648242-6b6c5b88e4d1?auto=format&fit=crop&w=800&q=80)

## Deploy and Review

After you confirm the project and subdomain, the agent builds the app and deploys it. It returns a live HTTPS URL. Open it to verify the interface and any authentication flow.

Where the Apps sidecar is available (desktop app or web in a remote conversation), you can:

- Switch projects
- Rename the display name or edit the `.cloud.run` URL
- Copy or open the live link
- View quota usage
- Click Upgrade or open the Cloud console

On mobile, CLI, or sessions without the sidecar, manage everything through chat. Ask the agent to update the code and redeploy to the same service. To remove an app, request deletion of the service and its mapped domain.

Custom domain changes take about 8–10 seconds. If the app uses Google Sign-In and you remap the domain in the sidecar, ask the agent to re-authorize the new domain.

## Tips for Better Results

- Start with a simple prompt (quote builder, portfolio, or static site) before adding a database.
- Specify visual style, layout constraints, and what should remain public versus authenticated.
- Mention “deploy to Google Cloud Run” and “suggest a .cloud.run domain” so the agent completes the hosting steps.
- Test the live URL immediately. Ask for a follow-up if authentication or data rules need adjustment.
- Eligible accounts can run up to 10 apps, so experiment freely on the Starter Tier.

You can also build from the official holiday fireplace example or other starter prompts on the Antigravity site. Those prompts already include the deployment instructions.

## Watch a Related Demo

Google Cloud published a walkthrough that shows Antigravity agents building and deploying a full-stack app to Cloud Run. The same principles apply to Antigravity Apps.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ooHyVrYY_2U"
    title="Stop coding, start architecting: Google Antigravity + Cloud Run"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Antigravity Apps removes the usual friction of spinning up Cloud Run, Firestore, and Firebase Auth. You describe the product, connect once, and receive a shareable live URL. Eligible Pro and Ultra users can publish up to ten apps at no cost on the Starter Tier, then upgrade in place when traffic grows.

If you already manage agents from your phone, the same Remote Agents flow works in the [Google Antigravity mobile app guide](/blog/google-antigravity-mobile-app-guide/). Start a remote conversation, ask for a live deployment, and share the `.cloud.run` link.

## Sources

- Google Antigravity Docs: Deploy and host apps (https://antigravity.google/docs/apps/)
- Google Antigravity Blog: Build a holiday virtual fireplace with Antigravity Apps (https://antigravity.google/blog/holiday-virtual-fireplace-with-antigravity-apps/)
- Google Antigravity Blog: Introducing Google Antigravity on Android and iOS (https://antigravity.google/blog/antigravity-mobile/)
- Google Cloud Tech: Stop coding, start architecting (YouTube ooHyVrYY_2U)
