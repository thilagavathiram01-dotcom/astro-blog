---
title: "Android 18 Beta: Number Badges and Lock Screen Shortcuts"
description: "Enable notification number badges and custom lock screen shortcuts on Pixel with Android 18 Beta. Step-by-step for Beta 2."
pubDate: 2026-12-22T17:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "pixel", "tutorials", "how-to"]
noindex: false
---

Pixel owners on the Android 18 Beta can now choose number badges on app icons and place any app or shortcut on the lock screen corners. These options rolled out more widely with Beta 2 on 17 December 2026 and appear via server-side flags on supported devices.

The changes sit in Pixel Launcher and Settings. They do not require root. Features may not show on every enrolled phone at the same time because Google is staging the rollout.

## What the new options do

Notification badges have used a plain dot on Pixel for years. The Android 18 option adds a count so you can see how many notifications wait for an app without opening the shade. You can keep the dot, switch to numbers, or turn badges off.

Lock screen shortcuts previously offered a short list such as camera or flashlight. In the beta you can assign any installed app or one of its long-press actions to the bottom-left or bottom-right corner. Tapping the shortcut unlocks the phone and opens that target.

These UI pieces complement deeper platform work in Android 18, including soft memory limits for background services. For earlier Pixel lock controls, see our [Android 17 App Lock guide](/blog/android-17-app-lock-pixel/).

![Close-up of a smartphone screen showing app icons](https://images.unsplash.com/photo-1592899677977-9c10ca588bbd?auto=format&fit=crop&w=800&q=80)

## Requirements

You need a supported Pixel on Android 18 Beta 1 or later. Beta 2 (build DP21.261204.009) expanded availability. Eligible devices start at Pixel 7. Enroll through the Android Beta for Pixel program if you are not already on the track.

A screen lock must be set. The shortcuts and badges work with your existing PIN, pattern, password, fingerprint, or face unlock.

Features are still in beta. Expect occasional bugs and server-side delays before both options appear on your device.

## Turn on number badges

1. Open **Settings**.
2. Tap **Notifications**.
3. Scroll to **Notification badges** (or **Notification icons** in some builds).
4. Choose **Number** to show counts, **Dot** for the classic marker, or **None** to hide them.

Numbers appear on home-screen icons for apps that have active notifications. The count reflects items visible in the notification shade for that app. Apps that group messages may show 1 even when multiple items sit inside the group.

Test by sending yourself a message from another device. Confirm the badge updates after the notification arrives.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xByzLD5vRHY"
    title="Android 18 FINALLY Has Notification Numbers!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Add custom lock screen shortcuts

1. Long-press the home screen and choose **Wallpaper & style**, or open **Settings → Wallpaper & style**.
2. Tap **Lock screen**.
3. Select **Shortcuts**.
4. Tap **Add new** (or the plus on an empty corner).
5. Pick an app from the list, or expand an app and choose one of its shortcuts (the same actions that appear on a long-press of the icon).
6. Confirm. The chosen target appears in the bottom corner.

You can assign different targets to each corner. To remove one, return to the same menu and delete the entry. Unlocking and opening the shortcut behaves like launching the app from the home screen after authentication.

![Android phone resting on a desk](https://images.unsplash.com/photo-1556656793-08538906a9f8?auto=format&fit=crop&w=800&q=80)

## Tips for daily use

Place frequently used actions on the lock screen: a messaging app shortcut to reply quickly, a notes app shortcut to capture ideas, or a calculator for quick math. Avoid placing banking apps if you share the phone, because the shortcut launches after unlock.

Number badges help prioritize which apps need attention. Switch back to dots if the counts feel noisy. Combine badges with Do Not Disturb so high-priority alerts still surface while routine ones stay quiet.

Because the options roll out by flag, check the Settings paths after each beta update. Restart the phone if the menus stay missing.

## Limits in the beta

- Not every Pixel on Beta 2 shows both features immediately. Server flags control availability.
- Counts reflect shade notifications, not every unread item inside an app.
- Third-party launchers may ignore the badge style or lock-screen shortcut changes that Pixel Launcher implements.
- Beta builds can introduce launcher crashes or delayed badge updates. Back up before enrolling.
- These are Pixel Launcher features. Other Android skins already offer similar controls; stock Pixel is catching up.

## Conclusion

Android 18 Beta brings two practical Pixel improvements that users have requested for years: countable notification badges and freely chosen lock-screen shortcuts. The settings are straightforward once the options appear.

Enroll in the beta if you want them early, then check Notifications and Wallpaper & style after each drop. Stable Android 18 is targeted for later in 2027 after platform stability in February. Until then the beta path is the fastest way to try the new badge and shortcut controls on a Pixel.

## Sources

- [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) — Android Developers Blog, 4 December 2026
- [Android 18 Beta features get server-side rollouts: Lockscreen app shortcuts, notification badges](https://9to5google.com/2026/12/15/android-18-beta-features-rollout/) — 9to5Google, 15 December 2026
- [Android 18 Beta 2 adds app badges with counts](https://www.heise.de/en/news/Android-18-Beta-2-adds-app-badges-with-counts-and-bug-fixes-11565659.html) — heise online, 18 December 2026
- [Get Android 18](https://developer.android.com/about/versions/18/get) — Android Developers
- [Android Beta Program](https://www.android.com/beta/) — Google
