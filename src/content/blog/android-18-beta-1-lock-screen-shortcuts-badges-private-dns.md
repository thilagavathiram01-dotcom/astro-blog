---
title: "Android 18 Beta 1: Lock Screen Shortcuts & Badges"
description: "Android 18 Beta 1 adds lock screen app shortcuts, numbered notification badges, and a dedicated Private DNS screen for Pixel phones."
pubDate: 2026-12-06T18:00:00
heroImage: "https://images.unsplash.com/photo-1760483144305-7c04a6cec114?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "pixel", "how-to"]
noindex: false
---

Google released Android 18 Beta 1 on December 4, 2026, as build DP21.261120.006 (API level 38, codename Daifuku). The official release notes focus on developer changes such as soft memory limits and Photo Picker updates. Teardowns from Android Authority and 9to5Google uncovered three user-facing features still hidden behind flags: expanded lock screen shortcuts, numbered notification badges, and a dedicated Private DNS settings screen.

These features are not enabled by default in Beta 1, even on a clean factory image install. 9to5Google confirmed this across multiple devices. Android Authority initially reported them as live but later updated the post. Google has not officially announced them yet. They are expected to surface in later beta builds under the new biweekly release cadence.

This post covers what each feature does, how it compares to current Android behavior, and what Pixel owners can expect.

## Lock Screen App Shortcuts

Pixel lock screens currently offer limited shortcuts, mainly flashlight and camera. Android 18 Beta 1 contains code that expands these slots to support any installed app, including deep-link shortcuts from the Pixel Launcher.

When the feature is active, an “Add new” option with a plus icon appears in the lock screen shortcut picker. Users select an app or a specific action inside that app. The chosen shortcut appears as a button in the bottom-left or bottom-right corner of the lock screen, in the same position as the existing flashlight control. Tapping the button launches the app or deep link without unlocking the phone first.

This matches the behavior spotted earlier in 2026 during APK teardowns. It reduces steps for high-frequency actions such as opening a messaging app, a note-taking app, or a transit tracker. Deep links let the shortcut jump straight to a specific screen rather than the app’s main view.

![Hand holding smartphone showing lock screen with time and icons](https://images.unsplash.com/photo-1782908423699-112c1d740242?auto=format&fit=crop&w=800&q=80)

9to5Google activated the feature for testing and published screenshots. The interface shows a full app picker after selecting “Add new.” Google has not provided an official timeline for when this will ship enabled by default.

## Numbered Notification Badges

Android has long used a small dot on home-screen app icons to indicate unread notifications. The dot does not show how many notifications are waiting. Android 18 Beta 1 includes a new badge style setting with three options:

- **Dot**: the existing indicator
- **Number**: a count of pending notifications on the icon
- **None**: badges turned off

The Number style works similarly to the numeric badges on iOS and some Samsung One UI versions. It helps users distinguish between an app with one notification and an app with dozens. The setting appears in the home screen or notification preferences once activated.

Work on numbered badges was first identified in Android 17 QPR3 Beta 2. The Android 18 Beta 1 build completes the implementation. As with the lock screen shortcuts, the option remains off by default. Testers who force-enabled it reported the numbers appearing correctly on app icons.

![Smartphone home screen showing app icons with numbered notification badges](https://images.unsplash.com/photo-1787834564754-5983ffb1d103?auto=format&fit=crop&w=800&q=80)

Users who prefer a cleaner home screen can choose None. Those who want more information can switch to Number. The Dot option preserves the current experience for anyone who does not want change.

## Dedicated Private DNS Screen

Private DNS (DNS-over-TLS) has been available since Android 9. In Android 17 the configuration lives in a pop-up panel. Android 18 Beta 1 moves it to its own full Settings screen.

The new screen replaces the dialog with a dedicated page that lists options more clearly. Users can still choose Automatic, Off, or a custom hostname. The standalone layout reduces accidental taps and makes the feature easier to find under Network & internet or the top-level Settings search.

Android Authority documented the change with side-by-side screenshots comparing the Android 17 pop-up to the Android 18 page. The feature is prepared in the code but not live by default in Beta 1. When it ships, it will give users a clearer place to manage encrypted DNS without digging through menus.

This change is smaller than the other two, yet it improves an existing privacy tool. Private DNS encrypts DNS queries so network operators see less of a user’s browsing activity. A dedicated screen makes the option more approachable for people who want to use providers such as Cloudflare or Google.

## Current Status and How to Test

None of the three features is enabled on a standard Android 18 Beta 1 install. Conflicting early reports created confusion, but follow-up testing by 9to5Google on both OTA and factory-image devices confirmed they stay off. Google’s official Beta 1 post and release notes do not mention them.

Pixel 7 and newer devices can join the Android Beta Program to receive the build. Factory images and OTAs are available from the Android developer site. Installing a beta carries the usual risks of instability and potential data issues, so a backup is required. For the full install process, see our [Android 18 Beta 1 install guide](/blog/android-18-beta-1-install-guide/).

Because the features sit behind flags, ordinary users cannot turn them on without additional tools or root access. Developers and advanced testers who want to preview them can explore the system UI code, but Google has not published official enablement steps. The biweekly beta schedule means later builds may activate them without further intervention.

## What Comes Next

Android 18 is the first major version that drops support for the Pixel 6a. Eligible devices start at Pixel 7. The beta program runs every two weeks until Platform Stability in February 2027. The stable release is targeted for the second quarter of 2027.

Early betas traditionally contain more under-the-hood work than polished user features. Soft memory limits, ART changes, and Photo Picker improvements are the focus of the official notes. The lock screen, badge, and Private DNS changes show that Google is also preparing smaller quality-of-life updates for Pixel owners.

These three features address long-standing requests: faster access to apps from the lock screen, clearer notification counts, and a better Private DNS interface. When they leave the flags and become default options, they should require no extra apps or launchers.

Until then, Pixel users on the beta can watch for the next builds. The code is already present. The remaining step is for Google to flip the switches.

## Sources

- [Android 18 Beta 1 official release notes](https://developer.android.com/about/versions/18/release-notes)
- [The first beta of Android 18 (Android Developers Blog)](https://developer.android.com/blog/posts/the-first-beta-of-android-18)
- [9to5Google: Android 18 Beta 1 prepares lock screen and notification upgrades](https://9to5google.com/2026/12/04/android-18-pixel-lock-screen-shortcut-notification-badge-prep/)
- [Android Authority: Android 18 Beta 1 factory images](https://www.androidauthority.com/android-18-beta-1-3743142/)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xVcMW5HE5wg"
    title="Android 18 Beta 1 Released EARLY! Everything New & First Impressions"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
