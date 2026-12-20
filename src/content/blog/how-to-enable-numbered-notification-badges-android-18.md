---
title: "How to Enable Numbered Notification Badges on Android 18"
description: "Enable numbered notification badges on Android 18 Beta for Pixel phones. Switch from dots to exact counts in Settings."
pubDate: 2026-12-20T09:00:00
heroImage: "https://images.unsplash.com/photo-1760900051041-90417b9c110e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "pixel", "how-to", "tutorials"]
noindex: false
---

Android 18 Beta 2 brings numbered notification badges to Pixel phones. You can now choose to show an exact count on home screen app icons instead of a simple dot. The option appears under Settings > Notifications > Notification badges for users who have received the server-side rollout.

This change addresses a long request from Pixel owners. Other Android skins have offered numbered badges for years. The feature was prepared in Android 18 Beta 1 but stayed off by default. Beta 2 and server flags have made it available to more devices.

If your Pixel runs Android 18 Beta and the setting is missing, a restart after the update often surfaces it. No extra apps or launchers are required once the option appears.

## Check If the Feature Is Available

Open the Settings app. Tap Notifications. Scroll to the bottom and look for Notification badges. If the menu shows three choices—Number, Dot, and None—the feature has rolled out to your device.

Some testers report the menu only appears after a reboot following the Android 18 Beta 2 OTA. Google is using feature flags, so availability can differ between identical builds. If the option is absent, check again after the next biweekly beta.

You can also reach the same screen by long-pressing an empty area on the home screen, tapping Home settings, then Notification badges.

![Smartphone showing social media app icons with notification indicators](https://images.unsplash.com/photo-1787834564376-baaeaa7e44d5?auto=format&fit=crop&w=800&q=80)

## Enable Numbered Badges

Once the Notification badges screen is open, select Number under Badge style. The change applies immediately. App icons on the home screen will display a count for pending notifications instead of a small dot.

Choose Dot to keep the previous indicator. Select None to hide badges entirely. The choice is global and does not require per-app configuration for the style itself.

Numbers reflect the count of active notifications for each app. For messaging apps that group messages, the badge uses the value set by the app via the notification API. Clearing a notification removes its contribution to the count.

## Lock Screen Shortcuts (Related Feature)

Android 18 Beta also expands lock screen shortcuts. Go to Wallpaper & style > Lock screen > Shortcuts. Tap Add new on the left or right slot. You can place any installed app or a long-press shortcut (such as New note or Compose message) in the bottom corners.

This works alongside the badge setting. Both features were prepared in Beta 1 and are now reaching more testers through the same server-side mechanism. For background on the earlier hidden state, see our [Android 18 Beta 1: Lock Screen Shortcuts & Badges](/blog/android-18-beta-1-lock-screen-shortcuts-badges-private-dns/) post.

## Developer Notes

Apps control the number shown on the badge through NotificationCompat.Builder.setNumber(). When a notification represents multiple items (for example, 4 unread messages in one grouped notification), calling setNumber(4) supplies that value to the launcher.

The launcher decides the final display based on the user’s Badge style preference. Selecting Dot ignores the number and shows a simple indicator. Selecting Number renders the supplied count. Apps should still post valid notifications and respect notification channels.

```kotlin
val notification = NotificationCompat.Builder(context, CHANNEL_ID)
    .setContentTitle("New messages")
    .setContentText("You have 4 unread messages")
    .setSmallIcon(R.drawable.ic_notification)
    .setNumber(4)
    .build()
notificationManager.notify(NOTIFICATION_ID, notification)
```

Updating the same notification ID with a new setNumber() value refreshes the badge. Dismissing the notification clears the badge contribution for that item.

![Clean smartphone mockup on a white surface](https://images.unsplash.com/photo-1627542557169-5ed71c66ed85?auto=format&fit=crop&w=800&q=80)

## Tips and Limitations

- Restart the phone after installing Android 18 Beta 2 if the Notification badges menu is missing.
- The feature is Pixel-specific in the current beta. Other devices continue to use their OEM launcher badge settings.
- Large counts (hundreds) still appear, matching behavior on other platforms. Users who prefer minimalism can stay on Dot or None.
- Badges respect Do Not Disturb and per-app notification settings. If an app has notifications disabled, no badge appears.
- Server-side rollout means two phones on the same build may differ. Wait for the next OTA if the option does not appear.

## What Happens Next

Google has not listed numbered badges in the official Android 18 Beta 2 release notes. The notes focus on bug fixes such as Pixel Launcher crashes and notification shade issues. The badge and lock screen shortcut options continue to arrive via flags.

Platform Stability for Android 18 is targeted for February 2027. The stable release is expected in the second quarter of 2027. Until then, beta testers on Pixel 7 and newer devices can use the Number style once it reaches their phone.

If you are not yet on the beta, enroll through the Android Beta for Pixel program. Back up your data first. Factory images and OTAs are available from the Android developer site.

## Sources

- [Android 18 release notes](https://developer.android.com/about/versions/18/release-notes)
- [9to5Google: Android 18 Beta features get server-side rollouts](https://9to5google.com/2026/12/15/android-18-beta-features-rollout/)
- [Android Authority: Google releases Android 18 Beta 2](https://www.androidauthority.com/android-18-beta-2-3747909/)
- [Droid Life: Android 18 Adds Notification Option You've Wanted](https://www.droid-life.com/2026/12/18/android-18-adds-notification-option-youve-wanted/)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/l8g9GZj_xXs"
    title="Android 18 is DIFFERENT.."
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
