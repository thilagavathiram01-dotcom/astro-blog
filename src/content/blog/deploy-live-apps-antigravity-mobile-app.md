---
title: "How to Deploy Live Apps from the Antigravity Mobile App"
description: "Practical steps to start Remote Agents and deploy full-stack web apps to Cloud Run from the Google Antigravity Android and iOS app."
pubDate: 2026-12-29T17:00:00
heroImage: "https://images.unsplash.com/photo-1763568258257-1e70fcf7b629?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "developer"]
noindex: false
---

Google Antigravity's mobile app turns your phone into a control center for cloud agents. You can start a Remote Agents session, ask for a live web app, and receive a shareable `.cloud.run` URL without sitting at a desk. The feature, Antigravity Apps, handles Cloud Run hosting, optional Firestore, and Google Sign-In inside the chat.

This guide shows the exact flow on Android and iOS. It assumes you have the native Antigravity app installed and a Google AI Pro or Ultra personal account. Free accounts can run Remote Agents but cannot use the no-cost Starter Tier deployment yet.

![Laptop and phone on a desk with coding software open](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Install and Open the Mobile App

Search for Google Antigravity in the Play Store or App Store. Install it and sign in with the same Google account that holds your AI Pro or Ultra plan. The app shows a dashboard of running tasks, pending approvals, and completed work.

Tap the plus button or the prompt field to start a new conversation. Switch the runtime to Remote if the option appears. On mobile the default for new tasks is often already remote. Confirm you see a cloud indicator before you type.

If the app is not yet available in your country, open antigravity.google.com in the mobile browser and install it as a progressive web app. The Remote Agents flow works the same way.

## Start a Remote Agents Session for Deployment

Type a clear request that includes both the product description and the deployment instruction. Example:

```
Build a simple personal portfolio site with a hero section, project cards, and a contact form. Deploy it live to Google Cloud Run and give me the HTTPS URL.
```

For an app that needs data:

```
Create a shared grocery list web app. Anyone can view the list. Google Sign-In is required to add or check off items. Use Cloud Firestore with rules that limit writes to signed-in users. Deploy to Google Cloud Run and suggest a custom .cloud.run domain.
```

Send the message. The agent pauses and asks you to connect Google Cloud: Antigravity Apps. Tap Connect. Sign in with the same personal Google Account if prompted. Accept the Terms of Service. Eligible accounts receive a no-cost Starter Tier project automatically.

The connection happens once. Later sessions reuse it.

## Confirm the Project and Domain

After the connection succeeds, the agent proposes a project and a `.cloud.run` subdomain. Review the suggestion. Subdomains must be globally unique, 6 to 63 characters, and avoid reserved words such as admin, staging, or region names.

Approve the domain or ask for another. The agent then builds the app and deploys it. This can take a few minutes. You receive a live HTTPS link in the chat. Tap it to open the site in the mobile browser and verify the interface and any sign-in flow.

On the Starter Tier you can publish up to ten live apps per project with no credit card. The limit is shared with other Google tools such as AI Studio. Scaling is limited to a single region and one instance that scales to zero.

![Person using smartphone next to laptop and tools](https://images.unsplash.com/photo-1778146448308-149ff6244135?auto=format&fit=crop&w=800&q=80)

## Manage the App from the Phone

The mobile app does not show the full Apps sidecar that appears on desktop. You manage everything through chat.

- Ask the agent to update the code and redeploy to the same service.
- Request a domain change. Custom `.cloud.run` mappings take about eight to ten seconds.
- Ask to delete the service and its mapped domain when you no longer need it.
- Check remaining quota by asking “How many Starter Tier apps do I have left?”

If you later open the same conversation on the desktop app, the Apps sidecar becomes available for visual management. You can rename the display name, copy the URL, or trigger an in-place upgrade to a billed project.

## Tips That Improve Mobile Results

Keep the first prompt short. A static site or single-page tool deploys faster and lets you confirm the flow before you add a database.

Specify what should be public versus authenticated. The agent generates Firestore rules that match your description.

Mention “deploy to Google Cloud Run” and “suggest a .cloud.run domain” so the agent does not stop at local preview code.

Test the live URL immediately. If sign-in fails after a domain change, ask the agent to re-authorize the new domain for Firebase Auth.

You can also start from official example prompts such as the holiday virtual fireplace. Those prompts already contain the deployment instructions.

For the full desktop and CLI flow, see our earlier guide on [how to deploy apps with Google Antigravity Apps](/blog/how-to-deploy-apps-google-antigravity-apps/).

## Watch the Official Mobile Walkthrough

Google published a short walkthrough of the Antigravity mobile app on Android and iOS. It shows the dashboard, remote task controls, and how the phone stays connected to cloud agents.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/KTVEPLptLH0"
    title="Google Antigravity Mobile Walkthrough"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Antigravity mobile app lets you start a Remote Agents session, connect the deployment plugin, and receive a live Cloud Run URL while you are away from a laptop. Eligible Pro and Ultra users get up to ten no-cost apps on the Starter Tier. Manage updates and deletions through chat, then open the same conversation on desktop when you want the full sidecar controls.

Start with a simple portfolio or list app today. Once the URL loads in your phone browser, you have a shareable live site that did not require the Cloud console.

## Sources

- Google Antigravity Docs: Deploy and host apps (https://antigravity.google/docs/apps/)
- Google Antigravity Blog: Introducing Google Antigravity on Android and iOS (https://antigravity.google/blog/antigravity-mobile/)
- Google Antigravity Docs: Mobile overview (https://antigravity.google/docs/mobile/overview)
- YouTube: Google Antigravity Mobile Walkthrough (KTVEPLptLH0)
