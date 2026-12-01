---
title: "Fix Google Authenticator Crash on iOS 27"
description: "Google Authenticator 5.2.2 crashes on launch on iOS 27. Learn safe steps to access 2FA codes without deleting the app."
pubDate: 2026-12-01T10:00:00
heroImage: "https://images.unsplash.com/photo-1754494977432-425fb917df70?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["security", "tutorials", "how-to", "google"]
noindex: false
---

Google Authenticator version 5.2.2, released on November 30, 2026, crashes immediately after launch on iPhones running iOS 27. The app shows its logo briefly, then returns to the home screen. Users cannot open their two-factor authentication codes.

Reports cover iOS 27.0, 27.2.1, and the 27.3 beta. BleepingComputer confirmed the same build works on iOS 26 but fails after an upgrade to iOS 27. More than 300 people reported the issue in one Google support thread. Google has not issued a public fix or timeline.

Do not delete the app. Locally stored codes that are not synced to a Google Account can be lost permanently.

![Person holding a smartphone near a security access point](https://images.unsplash.com/photo-1754494977432-425fb917df70?auto=format&fit=crop&w=800&q=80)

## What is affected

The crash hits iPhones on iOS 27 and later versions. Some users also see it on iPadOS 27 devices. Older iOS versions appear unaffected. The problem is limited to the 5.2.2 update. Previous versions open normally.

One analysis of crash logs points to a possible UIScene lifecycle issue. Apple requires scene-based lifecycle support for apps built with the iOS 27 SDK. Google has not confirmed the cause.

## Immediate steps if the app already crashes

Follow these steps in order. Each one preserves your codes.

1. Restart the iPhone. Hold the side button and volume button, then slide to power off. Wait 30 seconds and turn it back on.
2. Try launching the app while the phone is in Airplane Mode. Some users tested this; it did not resolve the crash for most.
3. Offload the app instead of deleting it. Go to Settings > General > iPhone Storage > Google Authenticator > Offload App. This removes the app binary but keeps documents and data. Reinstall from the App Store later if needed.
4. Do not reinstall over the current version yet. Wait for a Google update that replaces 5.2.2.

If you have backup codes saved for the accounts that use Authenticator, use those now. Most services offer them when you first enable 2FA.

## Prevent the update if you have not installed it

Turn off automatic app updates until Google releases a fixed version.

1. Open the Settings app.
2. Tap Apps.
3. Tap App Store.
4. Turn off App Updates.

iOS does not offer per-app update controls. Disabling all automatic updates is the safest short-term option. You can re-enable them after the next Authenticator release.

Check the App Store page for Google Authenticator manually. Install only when the version number is higher than 5.2.2 and community reports confirm it launches on iOS 27.

![Close-up of a smartphone screen showing app icons](https://images.unsplash.com/photo-1744900647430-965ccc7a6078?auto=format&fit=crop&w=800&q=80)

## Use backup codes and other methods

Most accounts that use Google Authenticator also provide one-time backup codes. Log in to the service on a computer or another device and enter a backup code.

If the account is a Google Account and you previously signed in to Authenticator, the codes may already be synced. Open Authenticator on a different phone or tablet that has not updated to 5.2.2. Sign in with the same Google Account. Synced codes should appear.

Other options while you wait:

- Use a different authenticator app (Microsoft Authenticator, Authy, or 1Password) if you exported or added the same secrets earlier.
- Switch to Google prompts or a security key for Google Accounts if those methods are already enabled.
- Contact the service’s support team with proof of ownership if no backup method exists.

For guidance on moving codes to a new device safely, see our earlier guide on [transferring Google Authenticator to a new phone](/blog/google-authenticator-transfer-new-phone/).

## What not to do

- Do not delete Google Authenticator. Unsynced secrets are gone once the app data is removed.
- Do not force-reinstall the same 5.2.2 version from the App Store. It will crash again.
- Do not share screenshots of your codes or backup codes with anyone.
- Do not factory-reset the iPhone in an attempt to clear the crash. Your local data will be wiped.

## When a fix arrives

Watch the App Store listing and Google’s support forums. Once a new version appears, install it on a test device first if possible. Confirm it launches, then update your main phone.

After the fix, open the app and verify every account still generates codes. If any are missing, restore from backup codes or re-add the account using the original setup key or QR code.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_ArHUwI9uC4"
    title="How To Set Up Google Authenticator!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Extra tips

Keep a printed or offline copy of backup codes in a safe place. Enable cloud sync in Authenticator when it is available so a single device failure does not lock you out.

Test your second-factor methods once a month. Open the app and confirm codes appear for critical accounts.

If you manage devices for others, warn them about the 5.2.2 update before they install it.

## Conclusion

The Google Authenticator 5.2.2 crash on iOS 27 blocks access to time-based codes until Google ships a fix. Avoid deleting the app, turn off automatic updates if you have not updated yet, and rely on saved backup codes or another device in the meantime. Once a corrected version is available, update and verify your accounts.

## Sources

- MacRumors report on the launch crash: https://www.macrumors.com/2026/11/30/google-authenticator-crashing-ios-27/
- 9to5Mac coverage and user reports: https://9to5mac.com/2026/11/30/if-you-use-google-authenticator-on-iphone-or-ipad-skip-the-latest-update/
- BleepingComputer confirmation across iOS versions: https://www.bleepingcomputer.com/news/security/google-authenticator-app-crashes-on-ios-blocks-access-to-2fa-codes/
- Google Account help on Authenticator: https://support.google.com/accounts/answer/1066447
