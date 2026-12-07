---
title: "Android 18 NFC Permissions: Stop Relay Phishing"
description: "Update apps for Android 18 NFC_PAYMENT_AID permissions to block contactless payment relay phishing. Step-by-step manifest changes and testing tips."
pubDate: 2026-12-07T16:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "security", "developer", "how-to"]
noindex: false
---

Android 18 Beta 1 introduces granular NFC permissions that separate card-reading apps from card-emulation services. The change targets relay phishing attacks that can trigger fraudulent transactions at payment terminals and NFC-enabled ATMs.

If your app reads payment cards or emulates them via Host Card Emulation, you must update your manifest before targeting API level 38. Most other NFC use cases continue under the existing NFC permission.

## What Changed for NFC Payments

Android previously treated all NFC activity under one broad permission. Relay attacks abused this by intercepting legitimate card taps and replaying them elsewhere.

Starting with Android 18, the platform gates financial Application Identifiers (AIDs) behind two new normal permissions:

- `android.permission.NFC_PAYMENT_AID_CE` for Host Card Emulation payment services
- `android.permission.NFC_PAYMENT_AID_READER` for reader-mode apps that interact with external payment cards

The general `android.permission.NFC` permission remains for non-financial tags and other NFC features. Apps that only scan transit cards or loyalty tags do not need the new permissions.

Google documents the restriction under Protection against NFC phishing attacks in the Android 18 features and behavior changes page. The change applies when your app targets Android 18 or higher.

![Person holding a smartphone showing NFC payment screen](https://images.unsplash.com/photo-1556656793-08538906a9f8?auto=format&fit=crop&w=800&q=80)

## How to Declare the New Permissions

Open your AndroidManifest.xml and add the appropriate permission next to your existing NFC declaration.

For a mobile wallet or HCE service that emulates payment cards:

```xml
<uses-permission android:name="android.permission.NFC" />
<uses-permission android:name="android.permission.NFC_PAYMENT_AID_CE" />
```

For a point-of-sale or merchant app that reads external payment cards:

```xml
<uses-permission android:name="android.permission.NFC" />
<uses-permission android:name="android.permission.NFC_PAYMENT_AID_READER" />
```

These are normal permissions, so the system grants them at install time without a runtime dialog. You still need the base NFC permission and must declare the NFC hardware feature if your app requires it.

If your app both reads and emulates payment AIDs, declare both new permissions. NfcAdapter.getAidsForPaymentPermission() lets you query which AIDs fall under the payment category at runtime.

## Step-by-Step Migration for Existing Apps

1. Identify whether your app uses payment AIDs. Common examples include Visa, Mastercard, or 2PAY.SYS.DDF01 selectors. Check calls to NfcAdapter.enableReaderMode(), IsoDep.transceive() with SELECT APDUs, or HostApduService registrations that list financial AIDs.

2. Add the matching permission(s) to the manifest. Keep the original NFC permission.

3. Update your targetSdkVersion to 38 once you are ready. The restriction applies only when the app targets Android 18 or higher.

4. Test on an Android 18 Beta 1 device or emulator. Enroll a supported Pixel via the Android Beta Program if needed. See our [Android 18 Beta 1 install guide](/blog/android-18-beta-1-install-guide/) for enrollment steps.

5. Verify that non-payment NFC flows still work without the new permissions. Transit and access-control tags should continue as before.

If you skip the declaration and target API 38, payment-related NFC operations will fail. The system blocks the financial AID traffic while allowing other NFC activity.

![Close-up of a smartphone screen with payment interface](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Testing on Android 18 Beta 1

Install Android 18 Beta 1 on a Pixel 7 or newer device through the official Android Beta Program at g.co/androidbeta. Factory images and OTA files are also available on the Android Developers download page.

Once the beta is running:

- Enable Developer options and USB debugging.
- Install a debug build of your app that targets API 38.
- Attempt a payment-card read or HCE session.
- Confirm the operation succeeds only after the correct permission is declared.
- Check Logcat for any permission-related denials.

You can also use the Android Emulator with the Android 18 system image. NFC simulation is limited, so physical testing on a Pixel remains the most reliable path for payment AIDs.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xVcMW5HE5wg"
    title="Android 18 Beta 1 Released EARLY! Everything New & First Impressions"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Developers

- Declare only the permission your app actually needs. Requesting both when you use only one is unnecessary.
- Review your HostApduService AID lists and remove any non-financial AIDs that do not require the new permission.
- Monitor the biweekly Android 18 Beta updates. Google is iterating quickly toward Platform Stability in February 2027.
- Pair this change with other Android 18 privacy updates such as the Photo Picker location-sharing toggle and implicit URI grant restrictions.
- Document the new permissions in your release notes so enterprise customers understand the security improvement.

## Conclusion

Android 18's split NFC payment permissions close a practical attack path used in relay phishing. Adding one or two lines to your manifest is the main code change required for most apps.

Test early on Beta 1 builds, keep non-payment NFC flows intact, and ship the update before you raise your target SDK. The protection benefits users without adding friction for legitimate wallets and merchant apps.

## Sources

- [New features and behavior changes](https://developer.android.com/about/versions/18/features-and-changes) — Android Developers
- [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) — Android Developers Blog, 4 December 2026
- [Android 18 release notes](https://developer.android.com/about/versions/18/release-notes) — Android Developers
- [Android Beta Program](https://www.google.com/android/beta) — Google
