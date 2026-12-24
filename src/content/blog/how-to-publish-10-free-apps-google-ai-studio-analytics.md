---
title: "How to Publish 10 Free Apps in Google AI Studio"
description: "Step-by-step guide to publish up to 10 free apps in Google AI Studio, use the Firestore viewer, and track analytics with no billing account."
pubDate: 2026-12-24T17:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "firebase", "developer"]
noindex: false
---

Google AI Studio now lets eligible accounts publish and keep up to 10 live apps running on Cloud Run at no cost. The update also adds a built-in Firestore database viewer and automatic analytics for published apps.

This change helps builders keep multiple experiments, demos, and small tools online at the same time. You no longer need to unpublish one app to free a slot for the next idea. All three features rolled out on December 15, 2026.

## What changed in Google AI Studio

Eligible Google Cloud Starter Tier accounts can now deploy up to 10 apps without a billing account. Each app runs as its own Cloud Run service and receives a free subdomain on ai.studio.

A new Database view appears in the Build workspace for any app that uses Cloud Firestore. You can browse collections, open documents in read-only mode, and edit fields inline.

The Analytics tab tracks visits, error rates, referrers, devices, and countries. Metrics appear automatically once an app goes live, with views for 24 hours, 7 days, 14 days, and 30 days.

![Laptop screen showing code and development tools](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## How to publish your first free app

Open [Google AI Studio Apps](https://aistudio.google.com/apps) and sign in with a personal Google account. Workspace accounts and accounts that already have a paid Google Cloud billing history are usually ineligible.

1. Start a new build or open an existing project.
2. Describe the app you want. Mention data storage or user sign-in if you need a backend.
3. Accept the Firebase prompt when it appears. The agent provisions Cloud Firestore and Authentication on the free Spark plan.
4. Test the preview, then click Publish.
5. Confirm the Cloud Run deployment. You receive a live link under the ai.studio domain.

Repeat the process for additional ideas. You can keep all ten live at once.

## Use the Firestore Database Viewer

After Firebase is enabled, the Database view appears inside the Build workspace.

- Browse root collections from a dropdown and open subcollections via breadcrumbs.
- Documents open in view-only mode by default so you can inspect live data safely.
- Click a field to edit it inline. Controls match the data type: timestamps, booleans, maps, and arrays.
- Create or delete documents with a confirmation step.

This removes the need to switch to the Firebase Console while you iterate. You can seed test data, fix a broken form submission, or verify that security rules behave as expected without leaving the editor.

For Android apps that need the same backend, see our guide on [adding Firebase to Android apps in Google AI Studio](/blog/add-firebase-to-android-apps-google-ai-studio/).

![Analytics dashboard with charts and metrics](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)

## Track usage with Published App Analytics

Open any published app and switch to the Analytics tab. Tracking starts the moment the app goes live. No extra code or tracking tags are required.

Available metrics include:

- Total visits and period-over-period trends
- Peak traffic windows
- Error rates and timelines
- Top referrers
- Device breakdown (desktop, mobile, tablet)
- Country-level location data

Dashboards cover 24-hour, 7-day, 14-day, and 30-day windows. Use the error timeline to catch regressions after a publish. Check referrers to see which shared links drive traffic.

## Practical tips and limits

Starter Tier eligibility is limited. Google Workspace accounts (including free, Education, and Nonprofit editions) and accounts with any past paid Google Cloud billing are typically excluded. Support cannot override these rules.

All apps in a project share one Firestore quota. Stored data is capped at 1 GiB, writes at 40,000 per day, and reads at 50,000 per day. Plan accordingly if you run several data-heavy prototypes.

Custom domains require a paid Google Cloud project. Free publishes stay on the ai.studio subdomain. Filesystem storage on Cloud Run is ephemeral, so store persistent data in Firestore from the start.

When an app is ready for real users, review security rules, authentication flows, and backup strategy before sharing the link widely.

## Conclusion

The December 2026 updates turn Google AI Studio into a stronger free environment for full-stack prototypes. You can now keep ten apps live, inspect and edit their data in place, and watch real usage without extra setup.

Start with one simple idea that needs a database, publish it, and explore the new Database and Analytics views. The same workflow scales to multiple experiments while you stay on the free Starter Tier.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kK-ClQ5qCME"
    title="Google AI Studio: publish more, see your data, track usage"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Google AI Studio: Publish more, see your data, track usage](https://developers.googleblog.com/publish-more-apps-google-ai-studio/) — Google Developers Blog, December 15, 2026
- [Add Firebase to your Google AI Studio app](https://firebase.google.com/docs/ai-assistance/ai-studio-integration) — Firebase documentation
- [Google AI Studio Apps](https://aistudio.google.com/apps) — Official product surface
