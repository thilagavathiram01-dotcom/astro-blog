---
title: "How to Use Google Antigravity on Android and iOS"
description: "Step-by-step guide to install and run Google Antigravity agents on Android and iOS with Remote Agents and Remote Control."
pubDate: 2026-12-27T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "how-to", "android", "developer", "google"]
noindex: false
---

Google Antigravity launched as a native mobile app on Android and iOS on 21 December 2026. It lets you start, monitor, and steer coding agents from a phone without keeping a laptop open.

The app opens to a live dashboard of your runs. You can launch cloud-based Remote Agents or pair with a desktop session via Remote Control. This guide covers verified steps from official Antigravity documentation so you can set it up and run your first agent task today.

![Developer reviewing code on a laptop and smartphone](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## What Antigravity Mobile Does

Antigravity Mobile is mission control for agent work. It supports Android 14 or later on phones, foldables, and tablets, and iOS 26 or iPadOS 26 or later on iPhone, iPhone Duo, and iPad. Sign in with a personal Google Account or an eligible Google Workspace account (Gemini Team or pay-as-you-go with remote features enabled). Gemini Enterprise accounts are not supported on mobile.

Two modes exist:

- **Remote Agents** run tasks in an isolated Google-managed cloud sandbox. No laptop is required. The agent continues when you lock the phone.
- **Remote Control** pairs the phone with the Antigravity app or CLI on your computer over an encrypted connection. You approve steps from anywhere while work stays on your machine.

The app is not available in the European Economic Area, the United Kingdom, or Switzerland. Desktop, web, IDE, and CLI versions remain available in those regions.

## Install and Sign In

Download Google Antigravity from Google Play or the Apple App Store. On Android, the same listing serves phones, foldables, tablets, and Googlebook desktops by form factor.

Open the app and choose your personal Google Account or eligible Workspace account. Tap Turn on notifications during onboarding. Notifications use two channels:

- **Needs you** when the agent asks a question or waits on approval for a command, file edit, or browser URL.
- **Finished runs** when a background task completes.

Lock-screen alerts redact sensitive details by default. You can enable notifications later in Settings if you skipped the step.

## Start a Remote Agent from Your Phone

On the Home dashboard, tap the bottom composer labeled Ask anything, or start a run. Confirm Remote is selected in the Devices picker.

Tap the project selector. On a personal Google Account you can connect GitHub via in-app OAuth and choose a repository and branch. You can also start a standalone run with No project (or Empty project on Android). GitHub connections are not available on Workspace accounts.

Optionally select a model, thinking effort (Low, Medium, High, Extra, or Max where supported), and a permission preset. New Remote runs default to Turbo under Settings > Permissions. Turbo runs commands inside the cloud sandbox with fewer stops. Request review stops for your approval on sensitive actions.

Attach up to 10 files or photos (up to 8 MiB each) if needed, then tap Send. The agent executes in the managed sandbox. You can switch apps or lock the phone. Native push notifications arrive when input is required or the run finishes. Open the thread to view step checklists, interactive previews, and Review Changes diffs with syntax highlighting.

On larger screens the layout expands to a side-by-side workspace. Keep the conversation next to a code diff or live preview on unfolded foldables, Android tablets (600 dp+), iPad, or unfolded iPhone Duo.

![Code on a smartphone screen next to a laptop](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Pair with Desktop via Remote Control

Update the desktop Antigravity app to version 2.11.0 or later, or use CLI 1.1.18 or later. On the computer, go to Settings > Environments > Remote Control and enable it. CLI users run `agy remote-control start`.

Sign in with the same Google Account on both devices. Your computer appears automatically in the phone’s Devices switcher. Remote Control sessions use encrypted WebRTC. Biometric or screen-lock authentication is required by default on the host and can be toggled under Settings > Connected machines.

From the phone you can follow live progress, answer clarifying questions, leave inline comments, and approve or deny terminal commands one-handed. The same conversation continues when you return to the desktop app, CLI, or web dashboard.

## Review Changes and Approve Actions

Tap any running thread to open the step checklist. Expand it to see progress (for example, 4/5 steps checked). Open Preview for interactive HTML or localhost servers started by the agent. Switch to Code for the raw view. Tap Review Changes for a syntax-highlighted unified diff.

Approve or deny individual actions from the approval card. Choose allow once, allow for the conversation, or deny with a comment. On Android you can reply to clarifying questions directly from the notification shade after unlocking the device.

## Practical Tips

- Start with a small standalone task such as “Build a one-page tip calculator web app” before connecting a real repository.
- Change the Remote permission default from Turbo to Request review in Settings > Permissions if you want stricter control on GitHub projects.
- Use the Needs you filter on the dashboard to surface pending approvals quickly.
- On Android, long-press the app icon for New run or Voice run shortcuts, or add Quick Settings tiles.
- Eligible personal Google AI Pro and Ultra plans include higher usage limits and the Google Cloud: Antigravity Apps plugin for deploying web apps to Cloud Run.

For deeper model and plugin setup, see the related guide on accessing models in Google Antigravity at [/blog/access-claude-opus-5-5-google-antigravity/](/blog/access-claude-opus-5-5-google-antigravity/).

## Watch the Official Walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/v0kLMAiyvWk"
    title="Antigravity Mobile available on Android and iOS"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Google Antigravity Mobile turns a phone into a practical control surface for coding agents. Remote Agents remove the need for an open laptop. Remote Control keeps local tools and files on your machine while you approve steps from anywhere. Install the app, enable notifications, and launch a small cloud run to see the flow in action.

Full setup details, device requirements, and plan eligibility are in the official Antigravity Mobile documentation.

**Sources**

- Google Antigravity Blog: Introducing Google Antigravity on Android and iOS (21 December 2026)
- Antigravity Mobile overview and Get started with Antigravity Mobile documentation
- Android Authority and 9to5Google coverage of the 21 December 2026 launch
- Official YouTube walkthrough from the Google Antigravity channel
