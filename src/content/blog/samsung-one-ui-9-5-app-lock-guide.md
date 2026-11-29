---
title: "How to Lock Apps on Samsung Galaxy in One UI 9.5"
description: "Step-by-step guide to native App Lock in Samsung One UI 9.5. Lock apps with biometrics or PIN, hide notifications, and see how it compares to Secure Folder."
pubDate: 2026-11-29T15:00:00
heroImage: "https://images.unsplash.com/photo-1782908423699-112c1d740242?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["samsung", "android", "tutorials", "how-to", "security"]
noindex: false
---

Galaxy users have asked for a simple way to lock individual apps for years. One UI 9.5 finally delivers native App Lock. You protect WhatsApp, Gallery, banking apps, or any other app with the same fingerprint, face, or screen lock you already use. No third-party locker and no trip into Secure Folder.

This guide walks through both ways to turn it on, what changes after you lock an app, and when Secure Folder still makes more sense. The feature is available now on Galaxy S26 series devices running the One UI 9.5 beta. Wider rollout is expected with the stable release in 2027.

## What App Lock does in One UI 9.5

App Lock sits at the system level. It does not create a second PIN inside the app. When you open a locked app, the phone shows the normal authentication sheet.

Once locked:

- Opening the app requires biometrics or your screen lock (PIN, pattern, or password).
- Notification content from that app is hidden.
- Widgets and shortcuts for the app are removed from the home screen.
- Recent apps previews are redacted.

On the Galaxy S26 Ultra, you can also set Privacy Display to activate automatically when you open a locked app. The lock targets casual snooping when you hand over an unlocked phone. It does not encrypt the app’s files.

![Hand holding a smartphone near a security door reader](https://images.unsplash.com/photo-1754494977432-425fb917df70?auto=format&fit=crop&w=800&q=80)

## Requirements

You need a Galaxy phone running One UI 9.5 or later. Right now that means the Galaxy S26, S26+, or S26 Ultra on the One UI 9.5 beta. Enroll through the Samsung Members app if the beta is open in your market.

A screen lock must already be set. App Lock reuses that credential. No separate app PIN is created.

Some system apps cannot be locked. Phone, Contacts, and Galaxy Store are among the exceptions.

## Lock one app from the home screen

This is the fastest method.

1. Long-press the app icon on the home screen or in the app drawer. It also works if the icon sits inside a folder.
2. Tap the padlock icon next to App info.
3. Tap Lock.
4. Review which other apps can still access the locked app’s data, then tap Continue.
5. Authenticate with fingerprint, face, PIN, pattern, or password.

Open the app once to confirm the authentication sheet appears. To remove the lock, long-press the same icon and tap the padlock again. That step also requires authentication.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/rYxqE2CijBU"
    title="One UI 9.5 Beta is HERE - Samsung FINALLY Adds App Lock!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Lock multiple apps in Settings

Long-pressing many icons is slow. Use the central list instead.

1. Open the Settings app.
2. Go to Security and privacy > More privacy settings > App Lock.
3. Authenticate to enter the page.
4. Enable the toggle next to each app you want to lock.

Locked apps appear at the top of the list. Toggle them off to remove the lock. Changes take effect immediately.

Once you unlock an app it stays open while it is in the foreground. Leaving the app and returning usually triggers a fresh authentication. Locking the phone screen re-locks every protected app right away.

![Smartphone showing a collection of app icons](https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80)

## App Lock versus Secure Folder

Both features exist, and they solve different problems.

**App Lock** protects an existing app in your main profile. The app stays on the home screen. Its icon does not change. Notifications still arrive, but their content is stripped. Widgets disappear. Apps that already have permission can still reach the data.

**Secure Folder** creates a separate, hardware-backed Knox container. Apps moved there are fully isolated. Their data never appears in the main profile. Access requires a separate unlock. It is stronger when you want a second account, a fully hidden photo library, or a clean cut from the primary profile.

Use App Lock for everyday borrowed-phone moments. Use Secure Folder when you need stronger isolation. You can run both at the same time.

Pixel owners have a similar native feature in Android 17 QPR3. See our [Android 17 QPR3 App Lock guide](/blog/android-17-qpr3-app-lock-guide/) for the Pixel steps and how it compares to Private Space.

## Practical tips

- Start with the apps that hold sensitive data: banking, messaging, Gallery, and any authenticator that does not already prompt for biometrics.
- Review permissions. App Lock does not revoke access you previously granted to other apps or AI agents.
- Plan for missing widgets. A locked banking widget will not stay on the home screen.
- Test a notification. Send yourself a message from a locked app and confirm the lock-screen preview hides the body text.
- On the Galaxy S26 Ultra, pair App Lock with Privacy Display for extra protection when the phone is in someone else’s hands.
- Some third-party photo apps can still see Gallery content if they already have media permission. Check those permissions if Gallery is locked.

A five-minute routine works well: lock Messages, Gallery, and one finance app from the home screen, then open Settings to audit the full list.

## Conclusion

Native App Lock in One UI 9.5 closes a long-standing gap for Galaxy users. Long-press an icon, confirm with the credential you already use, and sensitive apps stay closed when the phone is unlocked but in someone else’s hands. Notifications lose their text, widgets vanish, and recent-app cards are blanked.

The feature is live in the One UI 9.5 beta on the Galaxy S26 series and is expected to reach more devices with the stable release in 2027. Use it for everyday privacy. Pair it with Secure Folder when you need stronger separation. Review permissions so a locked icon is not still readable by another app you already trusted.

## Sources

- [How to use App Lock on your Samsung phone with One UI 9.5](https://www.androidauthority.com/app-lock-samsung-how-to-use-3737328/) — Android Authority, 20 November 2026
- [Samsung brings native app lock to Galaxy phones with One UI 9.5](https://www.androidauthority.com/samsung-one-ui-9-5-native-app-lock-3736482/) — Android Authority, 18 November 2026
- [Samsung App Lock: How to lock and unlock apps on Galaxy phones](https://www.sammobile.com/news/samsung-galaxy-app-lock-explained/) — SamMobile
- [Here’s everything new in Samsung One UI 9.5 beta](https://www.androidauthority.com/samsung-one-ui-9-5-changelog-3736494/) — Android Authority, 18 November 2026
