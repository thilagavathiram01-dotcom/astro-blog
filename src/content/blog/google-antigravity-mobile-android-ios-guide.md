---
title: "Google Antigravity Mobile: Setup Guide for Android & iOS"
description: "Install and use Google Antigravity on Android and iOS to manage AI coding agents from your phone. Step-by-step guide with Remote Agents and Remote Control."
pubDate: 2026-12-24T10:00:00
heroImage: "https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "android", "how-to", "tutorials", "google", "developer", "ai", "productivity"]
noindex: false
---

Google Antigravity now runs as a native app on Android phones, foldables, tablets, iPhone, and iPad. You can start agent tasks, watch live progress, review code diffs, and approve actions without sitting at a desk. The app opens straight to a dashboard of your active runs.

This guide shows how to install the app, sign in, start Remote Agents in the cloud, and pair a local machine with Remote Control. All steps come from Google’s official Antigravity documentation and launch post.

## What Google Antigravity Mobile Does

Antigravity is Google’s agent-first development platform. Agents plan, write code, run tests, and work with tools such as browsers and terminals. The mobile app acts as mission control. It replaces the older web remote interface.

You get two main modes:

- **Remote Agents**: Start tasks in a Google-managed cloud sandbox. No laptop needs to stay on.
- **Remote Control**: Pair the phone with a desktop Antigravity app, CLI, or Googlebook over an encrypted connection and steer local work.

The dashboard groups runs by status (Pinned, Unread, Running, Idle) or by project. A “Needs you” filter surfaces items waiting for input or approval. Native push notifications fire only when an agent is blocked or finished.

![Person holding a smartphone that displays lines of code](https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=800&q=80)

## Device, Account, and Region Requirements

**Android**: Android 14 (API 34) or later on phones, foldables, and tablets. The same Google Play package also serves Googlebook.

**iOS and iPadOS**: iOS 26 or iPadOS 26 or later on iPhone, iPhone Duo, and iPad.

**Accounts**: Personal Google Accounts work on both platforms. Eligible Gemini Team and Google Workspace pay-as-you-go accounts also work when an admin enables remote features. Gemini Enterprise accounts are not supported on mobile.

**Regions**: Available wherever Google Antigravity is supported, except the European Economic Area (including the EU), the United Kingdom, and Switzerland. In those regions the desktop, web, IDE, and CLI versions remain available.

Remote Agents and Remote Control are available across Free, AI Plus, AI Pro, and AI Ultra personal plans, with higher limits and more models on paid tiers. GitHub connections and certain marketplace plugins on Remote Agents require a personal Google Account.

## Install the App and Sign In

1. On Android, open Google Play and search for Google Antigravity, or visit the Play Store listing for `com.google.android.apps.antigravity`. Install it on a device running Android 14 or later.
2. On iOS or iPadOS, open the App Store and search for Google Antigravity. Install the app that requires iOS 26 or later.
3. Open the app and sign in with your personal Google Account or an eligible Workspace account.
4. Allow notifications when prompted. You can also turn them on later in Settings. Notifications alert you only when an agent needs input or has finished.

The app opens to the unified dashboard. Pinned threads appear at the top. Status labels show what needs your attention, what is running, and what has finished.

![Laptop and smartphone on a desk with coding tools nearby](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Start a Remote Agent from Your Phone

Remote Agents run in an isolated Google-managed cloud environment. You can close your laptop.

1. On the Home dashboard, tap the bottom composer (“Ask anything, or start a run”).
2. Make sure **Remote** is selected in the devices or environment picker.
3. Choose a project. Connect a GitHub repository via in-app OAuth (personal accounts only) and pick a branch, or start a standalone run without a project.
4. Enter your task and send it. The agent begins work in the cloud sandbox.
5. Follow live tool calls, test results, and previews. On larger screens the layout splits so you can keep the conversation next to a code diff or artifact.

You can switch models, leave inline comments on plans, and approve or deny terminal commands one-handed. The same conversation continues when you return to the desktop app, CLI, or web dashboard.

## Pair a Machine with Remote Control

Remote Control keeps heavier builds on a workstation while you steer from the phone.

1. On the desktop Antigravity app (version 2.11.0 or later, or 2.40.0+ for work accounts), Googlebook (2026.11.30+), or CLI (1.1.18+), enable Remote Control in settings.
2. On the mobile app, open the devices switcher and choose to pair a machine. Scan the QR code or use the link shown on the desktop.
3. Confirm the pairing. Sessions use encrypted WebRTC. Biometric or screen-lock authentication is enabled by default on the host.
4. Once paired, select that machine from the devices switcher and start or continue runs. You can browse local repositories, switch branches, and create worktrees from the phone.

Live browser streaming and localhost previews are available. You can take over the browser on Remote Control sessions.

## Review Changes, Approve Actions, and Use Plugins

Open any run to see step-by-step updates. Tap into Review Changes for syntax-highlighted line-by-line diffs, file edits, and test results. Highlight passages in a plan or document to leave inline comments.

Approve or deny terminal commands and other high-impact actions directly from the phone. The “Needs you” filter keeps these items easy to find.

The plugin marketplace lets you connect tools such as Gmail, Google Docs, Sheets, and Slides for both Remote Agents and paired machines. On eligible personal plans you can also use the Google Cloud: Antigravity Apps plugin to deploy and manage apps.

File tree, full terminal, and advanced Git UI stay on the desktop and CLI. Mobile focuses on starting runs, reviewing deliverables, and unblocking agents.

## Tips for Productive Mobile Sessions

- Keep notifications enabled so you respond only when needed. The app does not spam you with every intermediate step.
- On foldables and tablets, use the two-pane layout to keep chat next to diffs or previews.
- Start long-running Remote Agents before you leave the desk. Check progress and approve steps later from the phone.
- Use the model switcher during a running turn if you need a different balance of speed and capability.
- For Android development specifically, pair Remote Control with a machine that already has the Android CLI and tools configured. See our guide on [Android CLI skills for any agent](/blog/android-cli-skills-any-agent/) for related setup tips.

## Watch the Official Walkthrough

Google published a short overview video showing the mobile app on Android and iOS.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/v0kLMAiyvWk"
    title="Antigravity Mobile available on Android and iOS"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Google Antigravity Mobile puts agent management in your pocket. Install the app from Google Play or the App Store, sign in, and choose Remote Agents for cloud work or Remote Control for local machines. The dashboard, notifications, and review tools keep you in control even when you step away from the desk.

Availability depends on your device OS, account type, and region. Check the official Antigravity Mobile docs for the latest supported configurations and plan limits before you start.

## Sources

- Google Antigravity blog: Introducing Google Antigravity on Android and iOS (December 21, 2026)
- Google Antigravity Docs: Antigravity Mobile overview and Get started with Antigravity Mobile
- Google Play and Apple App Store listings for Google Antigravity
