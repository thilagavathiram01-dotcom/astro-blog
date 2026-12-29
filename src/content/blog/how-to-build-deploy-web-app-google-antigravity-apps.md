---
title: "How to Build and Deploy a Live Web App with Google Antigravity Apps"
description: "Step-by-step guide to use Google Antigravity Apps to build and deploy a full-stack web app to Cloud Run with Firestore and Google Sign-In from a prompt."
pubDate: 2026-12-29T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "developer", "ai", "productivity"]
noindex: false
---

Google Antigravity Apps lets you turn a plain-language prompt into a live full-stack web app. The feature works inside Remote Agents and handles Google Cloud Run hosting, a custom .cloud.run address, Cloud Firestore, and Firebase Authentication with Google Sign-In. Eligible personal Google AI Pro and Ultra accounts get up to 10 no-cost live apps on the Google Cloud Starter Tier with no credit card required.

This guide shows how to start a Remote Agents session, connect the plugin, use an example prompt, and manage the published app. All steps come from the official Antigravity documentation.

## What Antigravity Apps Provides

Antigravity Apps deploys web apps, sites, and APIs from Remote Agents. The agent provisions hosting on Google Cloud Run, a persistent database with scoped security rules in Cloud Firestore, and Google Sign-In through Firebase Authentication. You receive a live HTTPS URL at the end of the conversation.

The feature supports Node.js, Python, and Go runtimes. Apps must listen on 0.0.0.0 and the port provided by the PORT environment variable. Eligible accounts receive one Google-managed no-cost Starter Tier project shared across tools such as Google AI Studio. The project allows up to 10 live apps, scales to zero, and runs in a single supported region.

If you need more capacity, multi-region deployment, or additional Google Cloud APIs, you can upgrade the project in place by linking a billing account without redeploying.

![Programmer coding at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Start a Remote Agents Conversation

Antigravity Apps only works in Remote Agents, which run in a Google-managed cloud environment. Local sessions on your computer cannot publish apps.

Open the Antigravity App and switch the runtime picker under the composer from This Computer to Remote. On the web at antigravity.google.com every conversation already runs as Remote Agents. In the Antigravity CLI run `agy --remote-agent`. On Antigravity Mobile make sure Remote is selected before you start.

You do not need an empty GitHub repository. You can start a standalone run or connect a repository later if you want version control.

## Connect Google Cloud: Antigravity Apps

No manual plugin install is required. When you ask the agent to build and deploy a web app, it pauses and shows an in-chat card for Google Cloud: Antigravity Apps.

In the Antigravity App or on the web click Add or Sign in on the card. On mobile tap Connect. In the CLI run /plugin and sign in. Use the same personal Google Account that is signed in to Antigravity.

Accept the Terms of Service if prompted and confirm your project. Eligible accounts receive a no-cost Starter Tier project automatically. After the connection the agent continues with the build and deployment.

You can also connect ahead of time. In the Antigravity App or on the web open Apps in the right side panel and click Connect Google Cloud.

## Use an Example Prompt

The documentation provides ready-made prompts. One simple option requires no sign-in or database:

Build an interactive quote and invoice builder for freelancers with editable line items, quantities, tax and discount controls, a live formatted preview, and a print-ready layout, with no sign-in or database required. Deploy it live to Google Cloud Run and share the HTTPS URL.

Paste the prompt into a new Remote Agents conversation and send it. The agent generates the code, provisions the Cloud Run service, and returns the live URL. For apps that need user accounts and data the agent also creates Firestore rules and enables Google Sign-In.

Custom .cloud.run subdomains must be globally unique, 6 to 63 characters, and start and end with a letter or number. The agent will suggest available names.

![Developer typing code on a laptop](https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=800&q=80)

## Manage the Live App

Where the Apps sidecar is available in a Remote conversation you can open Apps in the right side panel. The panel shows your project, the list of live services, status, the .cloud.run URL, and remaining quota. You can rename the display name or the subdomain, open the Cloud Run metrics, or click Upgrade to link billing.

To change an app ask the agent in the same or a new conversation to update the code and redeploy to the same service. To remove an app ask the agent to delete the service and any mapped domain, or delete them in the Google Cloud console.

If you map a new .cloud.run domain and the app uses Google Sign-In, ask the agent to authorize the new domain so authentication continues to work.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ooHyVrYY_2U"
    title="Stop coding, start architecting: Google Antigravity + Cloud Run"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Results

Start with a clear, self-contained prompt. Include the visual style, layout requirements, and whether the app needs authentication or a database. The agent handles the Cloud setup, but precise requirements reduce revision cycles.

Review the generated code and the live preview before sharing the URL. You can ask for changes in the same conversation and the agent will redeploy.

Keep the Starter Tier quota in mind. The 10-app limit is shared with other Google tools that use the same project. Delete unused apps to free slots.

If you already manage agents from your phone, the same Remote Agents workflow works in Antigravity Mobile. See the related guide on [setting up Google Antigravity Mobile](/blog/google-antigravity-mobile-app-guide/).

## Conclusion

Google Antigravity Apps removes the manual steps of provisioning Cloud Run, Firestore, and Firebase Authentication. Start a Remote Agents conversation, connect the Google Cloud plugin when prompted, and describe the app you want. The agent returns a live .cloud.run URL that you can share immediately. Check the official Antigravity documentation for the latest eligibility rules and example prompts.

**Sources**
- Google Antigravity Docs: Deploy and host apps (https://antigravity.google/docs/apps/)
- Google Antigravity announcement and changelog (December 2026)
