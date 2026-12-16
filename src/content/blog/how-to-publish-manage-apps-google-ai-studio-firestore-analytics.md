---
title: "How to Publish and Manage Apps in Google AI Studio"
description: "Step-by-step guide to publish up to 10 free apps, use the new Firestore viewer, and track analytics in Google AI Studio."
pubDate: 2026-12-16T10:00:00
heroImage: "https://images.unsplash.com/photo-1790614108104-337c880ec536?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "firebase", "google"]
noindex: false
---

Google AI Studio updated its Build mode on December 15, 2026. Eligible accounts can now publish up to 10 live apps at no cost, inspect and edit Cloud Firestore data inside the editor, and view automatic analytics for visits, errors, and referrers.

These changes let you move from prototype to shared link without leaving the tool or opening extra consoles. The apps still run on Cloud Run with Firestore and Firebase Authentication underneath.

![Laptop and smartphone showing analytics dashboards on a wooden desk](https://images.unsplash.com/photo-1790614108104-337c880ec536?auto=format&fit=crop&w=800&q=80)

## What the December updates add

Three features rolled out together:

- Publish limit raised from 2 to 10 apps on the Google Cloud Starter Tier, no billing account required.
- Database view in the Build workspace for any app that uses Cloud Firestore. Browse collections, open documents in read-only mode, and edit fields inline.
- Analytics tab that starts automatically when you publish. It shows visits, runtime errors, referrers, device breakdowns, and country data across 24-hour, 7-day, 14-day, and 30-day windows.

All agent-provisioned Firestore databases in a project share one daily quota. The free tier covers 1 GiB stored data, 40,000 writes, and 50,000 reads per day.

## Publish up to 10 free apps

1. Open [Google AI Studio](https://aistudio.google.com/apps) and switch to Build mode.
2. Create or open an app. Confirm it is ready for users.
3. Click Publish in the top-right corner.
4. If this is your first publish, click Get started and confirm the project.
5. Select the Starter Tier option. The system deploys the app to Cloud Run and gives you a shareable URL (including an ai.studio subdomain if you want one).
6. Repeat for additional apps. You can keep up to 10 live at once.

The quota is per project. All apps in that project use the same Cloud Run region. Workspace accounts or accounts that already have billing may not qualify for the Starter Tier; check the publishing documentation if the option is missing.

If you later need custom domains or higher capacity, switch the project to a paid Google Cloud account from the Publish panel.

## Inspect and edit data with the Firestore viewer

For any app that has Cloud Firestore enabled, a Database tab appears inside the Build workspace.

1. Open the app in Build mode.
2. Select the Database view from the left navigation or the new icons.
3. Browse root collections from the dropdown. Use breadcrumbs to move into subcollections.
4. Documents open in view-only mode by default. Click a field to edit it inline. Supported types include timestamps, geopoints, booleans, maps, and arrays (up to three levels deep).
5. Create or delete documents with a confirmation dialog. You can also run an Optimize prompt that suggests tighter queries without sending full database rows to the model.
6. For deeper nesting or advanced rules, open the link to the Firebase console.

This keeps debugging form submissions and seed data inside the same window as your code. Always review the generated Security Rules before sharing the app widely.

Related setup steps appear in our guide on [adding Firebase to Android apps in Google AI Studio](/blog/add-firebase-to-android-apps-google-ai-studio/).

![Laptop screen showing code alongside data charts and memory graphs](https://images.unsplash.com/photo-1763568258367-1c52beb60be7?auto=format&fit=crop&w=800&q=80)

## Track live traffic with Published App Analytics

Once an app is published, an Analytics tab appears automatically. No extra tracking code is required.

Open the published app in AI Studio and select Analytics. The dashboard covers:

- Visits and traffic trends
- Runtime errors from generated code or unexpected input
- Referrers (external sites, social posts, or direct visits)
- Device categories and country breakdowns

Switch between 24-hour, 7-day, 14-day, and 30-day windows. Use the data to see whether a shared link is receiving traffic and whether the latest deploy introduced failures.

Because tracking starts only after publish, test the app yourself or with a small group first, then check the numbers.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/YUmB-BnNs18"
    title="Add databases to your app with AI Studio | Vibe Coding Guide"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips

Keep the first prompt focused on one main flow and the data it needs. Enable Firebase when the setup card appears, then iterate.

Watch the shared daily quota. Heavy testing or multiple active apps can exhaust the 40,000-write limit quickly. Upgrade a specific database in the Firebase console once you add a billing account.

Use the Database viewer to seed realistic test records before you share the link. Confirm that Security Rules block access to other users’ documents.

Check Analytics after the first day of public traffic. Runtime errors often point to edge cases the agent did not see during generation.

Export the project or sync to GitHub when you need custom domains, more complex backends, or features beyond the Starter Tier.

## Conclusion

The December 2026 updates turn Google AI Studio into a tighter loop for builders. You can publish more experiments for free, inspect live Firestore data without leaving the editor, and see who is using each app.

Start with a clear prompt, enable Firebase if the app needs persistence, publish under the Starter Tier, then use the Database and Analytics tabs to refine. Stay inside the shared quota while you prototype, and move to a paid project when the app grows.

## Sources

- [Google AI Studio: Publish more, see your data, track usage](https://developers.googleblog.com/publish-more-apps-google-ai-studio/) — Google Developers Blog, 15 December 2026
- [Add Firebase to your Google AI Studio app](https://firebase.google.com/docs/ai-assistance/ai-studio-integration) — Firebase documentation
- [Publish your app in Google AI Studio](https://ai.google.dev/gemini-api/docs/aistudio-deploying.md.txt) — Google AI for Developers
- Official Google for Developers video: Add databases to your app with AI Studio
