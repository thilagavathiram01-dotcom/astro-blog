---
title: "How to Use Firestore Viewer and Analytics in AI Studio"
description: "Step-by-step guide to the Firestore Database Viewer and Published App Analytics in Google AI Studio. Inspect data and track visits without leaving the editor."
pubDate: 2026-12-18T14:30:00
heroImage: "https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "firebase", "google"]
noindex: false
---

Google AI Studio now includes a live Firestore Database Viewer and Published App Analytics directly in the Build workspace. You can inspect collections, edit records, and track visits, errors, and referrers without switching to the Firebase console or another analytics tool.

These updates arrived on 15 December 2026 alongside the ability to publish up to 10 free apps. They remove the context switch that previously slowed debugging of form submissions or traffic checks on vibe-coded apps.

## Open the Database view

For any app that uses Cloud Firestore, the Database tab appears in the Build workspace once the agent has provisioned storage.

1. Open your project in Google AI Studio at aistudio.google.com/apps.
2. Select the app that has Firestore enabled.
3. Switch to the Build workspace.
4. Click the Database tab or view in the side panel.

The viewer loads root collections in a dropdown. Breadcrumbs let you navigate subcollections. Documents load with pagination so large collections stay responsive.

Documents open in view-only mode by default. This prevents accidental changes while you inspect live data.

![Dashboard view of analytics charts on a laptop](https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=800&q=80)

## Edit records inline

Click any field to edit it. The viewer supplies typed controls for common Firestore types: timestamps, geopoints, booleans, maps, and arrays.

Edits apply immediately to the live database. Confirm changes carefully on production data.

You can create or delete documents. Deletion requires confirmation. The viewer supports nesting up to three levels deep. For deeper structures, use the link to the Firebase console.

The Optimize prompt lets you tighten queries without sending full database rows to the model. This keeps token use low while you refine security rules or indexes.

## Track traffic with Analytics

Every published app gains an Analytics tab automatically. Tracking starts as soon as the app goes live. No extra setup is required.

Dashboards cover 24-hour, 7-day, 14-day, and 30-day windows. Available metrics include:

- Total visits and period-over-period trends
- Busiest period and peak traffic times
- Error rates and health timelines
- Top referrers
- Device breakdown (desktop, mobile, tablet)
- Country-level location insights

Use the error timeline to catch regressions after a publish. Check referrers to see which posts or messages drive opens. Device split helps you decide whether to prioritize mobile layout tweaks.

![Developer reviewing code and data on multiple screens](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Publish more apps for free

Eligible Google Cloud Starter Tier accounts can now keep up to 10 live apps on Cloud Run at no cost, up from 2. Click Publish in AI Studio to deploy and receive a live link.

All apps in a project share the same AI shared Firestore quota:

- 1 GiB stored data
- 10 GiB network egress per month
- 40,000 writes per day
- 50,000 reads per day
- 50,000 real-time updates per day

Monitor usage inside the Database and Analytics views so you stay within free limits. When you need more capacity, link a billing account and move to paid quotas.

For a full walkthrough of publishing itself, see [How to Publish Apps and View Data in AI Studio](/blog/how-to-publish-apps-and-view-data-in-ai-studio/).

## Practical workflow tips

Start a session by checking the Analytics tab for the last 24 hours. Note any error spikes before you open the Database view.

Seed test documents directly in the viewer instead of writing temporary admin screens. Delete them after verification.

Keep security rules tight. The viewer shows the data your rules allow the app to read and write. If a form fails, compare the submitted document shape against the rule.

Use the Stop or pause options on long agent runs if token use climbs while you debug. Clear termination criteria in prompts prevent unbounded loops.

Rotate any credentials the agent uses. The Network & Credentials area (for managed agents) and Firebase rules together control what the app can reach.

## Conclusion

The Firestore Database Viewer and Published App Analytics turn Google AI Studio into a tighter loop for full-stack apps. You inspect live data, fix records, and read traffic metrics without leaving the editor.

Open an existing Build project or start a new one, enable Firestore if needed, and try the Database and Analytics tabs today. The free publishing limit of 10 apps gives room to experiment while the shared quota keeps costs predictable.

## Sources

- [Google AI Studio: Publish more, see your data, track usage](https://developers.googleblog.com/publish-more-apps-google-ai-studio/) (Google Developers Blog, 15 December 2026)
- [Firebase post on Database view](https://x.com/Firebase/status/2132946277021233212)
- [Google AI Studio Apps](https://aistudio.google.com/apps)
- [AI Studio deploying documentation](https://aistudio.google.com/docs/aistudio-deploying)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Xl271wWblkY"
    title="Google AI Studio Now Builds Your Backend FOR You (Firebase + Firestore Setup)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
