---
title: "Publish Up to 10 Free Apps in Google AI Studio"
description: "Learn how to publish up to 10 free apps in Google AI Studio with the new Starter Tier limit, use the Firestore Database Viewer, and track analytics."
pubDate: 2026-12-17T18:00:00
heroImage: "https://images.unsplash.com/photo-1690627931320-16ac56eb2588?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "firebase", "google", "developer"]
noindex: false
---

Google AI Studio now lets eligible accounts publish and keep up to 10 live apps running on Cloud Run at no cost. The previous limit was two. The same December 15, 2026 update added a built-in Cloud Firestore Database Viewer inside the Build workspace and automatic analytics for every published app.

These changes help builders move from a single prototype to multiple live experiments without a billing account. You can inspect and edit Firestore data next to your code, then watch visits, errors, and referrers without leaving AI Studio.

## Who can publish up to 10 apps

The higher limit applies to eligible Google Cloud Starter Tier accounts. You do not need a billing account or a payment card. Google manages the underlying Cloud project for you.

Eligibility is limited. Accounts that sign in with any Google Workspace edition (including free, Education, or Nonprofit) are generally not eligible. Accounts that have ever had a paid Google Cloud billing account attached are also excluded, as are accounts that lack sufficient activity history. Google’s support team cannot override these checks.

If your account does not qualify, you can still publish by linking a paid Google Cloud project with billing enabled. All Starter Tier apps run in a single Cloud Run region and scale to zero when idle. Each service is limited to one instance.

When you already have 10 apps published, unpublish one before adding another, or upgrade the project in place to a paid Cloud project.

## How to publish an app on the Starter Tier

Open Google AI Studio and start or open a project in Build mode. Build mode turns a written request into full-stack code, including optional Firestore and Firebase Authentication when you ask the agent to add a database or sign-in.

1. Finish the features you need in the chat and code editor.
2. Click Publish.
3. Choose the Starter Tier option if it appears.
4. Wait for deployment to Cloud Run.
5. Copy the public URL (usually in the form your-app.ai.studio).

The app goes live immediately. Tracking for analytics starts automatically. You can keep multiple tools, demos, and small production experiments online at the same time.

For Android apps built the same way, the Firebase integration also provisions Firebase AI Logic and App Check when you request them. See our earlier guide on [adding Firebase to Android apps in Google AI Studio](/blog/add-firebase-to-android-apps-google-ai-studio/) for more on that flow.

![Person coding on a laptop next to a plant](https://images.unsplash.com/photo-1618477388954-7852f32655ec?auto=format&fit=crop&w=800&q=80)

## Inspect and edit data with the Firestore Database Viewer

Any app that uses Cloud Firestore now has a Database view inside the Build workspace. Open it to browse collections and subcollections without switching to the Firebase console.

Documents open in view-only mode by default. This prevents accidental changes while you inspect live data. Click any field to edit it inline. Supported types include timestamps, geopoints, booleans, maps, and arrays.

Use the viewer to:
- Verify form submissions and user-created records
- Seed test data or correct a value while the code is open
- Traverse nested subcollections quickly

All databases created by the AI Studio agent for your Starter Tier apps share one quota pool (for example, 1 GiB storage and daily read/write limits). Spreading usage across more apps reduces the allowance available to each one. Monitor usage if you run several data-heavy prototypes.

## Track traffic with Published App Analytics

Every app you share or publish receives an Analytics tab. No extra tracking code is required. Metrics appear as soon as the app goes live and cover 24-hour, 7-day, 14-day, and 30-day windows.

You can see:
- Total visits and period-over-period trends
- Busiest periods
- Error rates and timelines
- Top referrers
- Device breakdown (desktop, mobile, tablet)
- Country-level location data

These dashboards help you spot broken features, measure interest in a demo, or decide which experiment to keep online. Because the data stays inside AI Studio, you avoid setting up a separate analytics property for early prototypes.

![Code displayed on a computer screen](https://images.unsplash.com/photo-1753998943619-b9cd910887e5?auto=format&fit=crop&w=800&q=80)

## Practical tips for the free tier

Keep the shared Firestore quota in mind. Ten apps do not multiply storage or daily operations; they divide the same pool. Prefer lightweight data models while you stay on the Starter Tier.

Unpublish unused apps promptly so you free a slot for the next idea. If an app needs higher scale, more instances, or larger quotas, upgrade the managed project by attaching a billing account. Existing URLs and data stay in place.

Test the Firestore viewer on a fresh collection first. Confirm that inline edits of different field types behave as expected before you rely on it for production data.

Watch the Analytics tab after the first day. Early traffic and error spikes often reveal issues that only appear once real users (or you, on another device) hit the live URL.

## Conclusion

The December 2026 Google AI Studio updates remove the two-app ceiling for eligible Starter Tier accounts, surface Firestore data inside the editor, and add zero-setup analytics. You can now keep more experiments live, inspect and correct records next to the code that writes them, and measure results without leaving the tool.

Open AI Studio, publish a second (or tenth) app, and use the new Database and Analytics views on the next prototype you ship.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kK-ClQ5qCME"
    title="Google AI Studio: Publish more, see your data, track usage"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Google AI Studio: Publish more, see your data, track usage](https://developers.googleblog.com/publish-more-apps-google-ai-studio/) (Google Developers Blog, 15 December 2026)
- [Publish your app in Google AI Studio](https://aistudio.google.com/docs/aistudio-deploying) (official documentation)
