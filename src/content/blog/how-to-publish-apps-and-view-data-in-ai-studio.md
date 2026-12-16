---
title: "How to Publish Apps and View Data in AI Studio"
description: "Step-by-step guide to publish up to 10 free apps on Cloud Run, inspect Firestore data, and track analytics in Google AI Studio."
pubDate: 2026-12-16T08:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "google", "firebase", "developer"]
noindex: false
---

Google AI Studio added three updates on December 15, 2026 that move apps from prompt to live production faster. Eligible accounts can now publish up to 10 apps on Cloud Run at no cost. A built-in Database view lets you inspect and edit Cloud Firestore records inside the Build workspace. A new Analytics tab tracks visits, errors, referrers, devices, and locations automatically.

These changes help you keep more experiments online and check real usage without switching to the Firebase console or Cloud console.

![Developer reviewing code and data on multiple screens](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Publish up to 10 apps for free

Previously, Google Cloud Starter Tier accounts could publish two live apps from AI Studio to Cloud Run with no billing account required. The limit is now 10. You can keep demos, tools, and side projects running side by side while you test new ideas.

To publish:

1. Open your app in Google AI Studio Build mode.
2. Click Publish in the top right.
3. Confirm or select a Google Cloud project. New users get a Starter Tier project set up automatically.
4. Add a short description if prompted.
5. Click Publish. AI Studio deploys the app to Cloud Run and returns a live URL.

The deployment uses the free tier of Cloud Run. No billing account is needed for the Starter Tier allowance. When you need more capacity later, you can add billing from the Projects page in AI Studio.

Apps that store data should use Firestore from the start. Cloud Run containers have ephemeral disks, so local files reset on restart.

## Inspect and edit data with the Firestore Database Viewer

Any app that uses Cloud Firestore now has a Database view inside the Build workspace. You no longer leave the editor to check form submissions or update a record.

Open the Database tab or view in the Build workspace. You can:

- Browse root collections from a dropdown.
- Navigate subcollections with breadcrumbs.
- View documents with lazy-loaded pagination.
- Open a document in read-only mode by default.
- Click a field to edit it inline. Controls match the field type: timestamps, geopoints, booleans, maps, and arrays.
- Create or delete documents after confirmation.
- Use the Optimize prompt to improve queries without sending full database rows to the model.

Editing is limited to three levels deep. Deeper nesting opens a link to the Firebase console. Always review Security Rules before sharing an app. The agent generates default-deny rules that restrict access to each user’s own data. Prefer asking the agent to update rules so changes stay in the project.

For Android apps built in AI Studio, see the related guide on [adding Firebase to Android apps in Google AI Studio](/blog/add-firebase-to-android-apps-google-ai-studio/). The same shared quota applies.

![Laptop showing code and analytics charts](https://images.unsplash.com/photo-1763568258367-1c52beb60be7?auto=format&fit=crop&w=800&q=80)

## Track live traffic with Published App Analytics

Every app you share or publish now includes an Analytics tab. Tracking starts automatically when the app goes live. No extra code or tracking tag is required.

The tab offers dashboards for 24-hour, 7-day, 14-day, and 30-day windows. Metrics include:

- Total visits and period-over-period trends, plus the busiest period.
- Error rates and timelines so you can spot broken features.
- Top referrers showing where visitors come from.
- Device breakdown across desktop, mobile, and tablet.
- Location insights by country.

Use these numbers to decide which prototype to keep online and which to iterate. Early traffic is often the author and a few testers. The data still shows whether links work and whether errors appear under real use.

## Shared Firestore quota

All Firestore databases created by the AI Studio agent for your apps share one no-cost quota group:

- 1 GiB stored data
- 40,000 writes per day
- 50,000 reads per day
- 50,000 real-time updates per day
- 10 GiB network egress per month

Limits reset daily or monthly as listed. Monitor usage in the Analytics tab and the Firebase console. When you exceed the free allowance, enable billing on the specific database.

## Practical workflow

Start a new web or Android app in AI Studio. Describe the data it needs so the agent offers to enable Firebase. Accept the setup. Build the first screens, then publish. Open the Database view to confirm records appear. Share the URL and check the Analytics tab after a few visits.

If the agent does not offer Firebase, go to Settings > Integrations and enable Firestore & Auth. You can also prompt the agent directly: “Add a Firestore collection for user notes.”

## Tips

Keep the first prompt focused on one main flow and the data model. Iterate after the initial build.

Test Security Rules with a second Google account before sharing. Confirm users cannot read other people’s documents.

Watch error rates in Analytics after each publish. Fix regressions before inviting more users.

Export the ZIP when you need features outside the generated single-module project. Continue in your local editor or Android Studio.

## Conclusion

The December 15 updates let you publish up to 10 free apps, inspect and edit Firestore data inside AI Studio, and track real usage with zero setup. Open an existing project or start a new one, enable Firestore when needed, publish, then use the Database view and Analytics tab to verify behavior.

These tools keep the loop short from prompt to live URL to measured feedback. Check the official documentation for the latest eligibility details on the Starter Tier.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kK-ClQ5qCME"
    title="Google AI Studio: Publish more, see your data, track usage"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Google AI Studio: Publish more, see your data, track usage](https://developers.googleblog.com/publish-more-apps-google-ai-studio/) — Google Developers Blog, December 15, 2026
- [Add Firebase to your Google AI Studio app](https://firebase.google.com/docs/ai-assistance/ai-studio-integration) — Firebase documentation
- Official video linked from the Google Developers Blog announcement
