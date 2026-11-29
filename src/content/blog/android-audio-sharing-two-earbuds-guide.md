---
title: "How to Share Audio to Two Earbuds on Android"
description: "Step-by-step guide to Android Audio Sharing and Auracast on Pixel and Samsung. Compatible devices, setup steps, and troubleshooting."
pubDate: 2026-11-29T14:00:00
heroImage: "https://images.unsplash.com/photo-1754142654807-1dfcdc3f7f22?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "pixel", "samsung", "how-to", "tutorials"]
noindex: false
---

Sharing one pair of earbuds with a friend has always meant awkward cable splits or one person hearing only half the sound. Android Audio Sharing, powered by Bluetooth LE Audio and Auracast, lets one phone broadcast media to multiple compatible earbuds or headphones at once.

The feature arrived widely on supported Pixel phones with Android 16 and Google Play Services updates, and Samsung has offered similar Auracast tools under One UI for longer. Both the phone and the audio accessories must support LE Audio. Older earbuds that only use classic Bluetooth will not work.

## Compatible phones and earbuds

Google documents LE Audio Auracast support on Pixel 8 series and newer phones, excluding the Pixel 8a and Pixel 9a in many reports. Samsung flagships from the Galaxy S23 series onward (S23, S24, S25, Z Fold5 and later) support it. Specific Xiaomi and POCO models also appear on Google’s compatibility notes.

For earbuds, look for explicit LE Audio or Auracast support. Examples that work include Pixel Buds Pro 2, Galaxy Buds 3 Pro and later, Sony WF-1000XM5, and certain JBL or EarFun models. First-generation Pixel Buds Pro and many older flagships do not. Update earbud firmware through the manufacturer app before testing.

Check your phone’s Android version under Settings > About phone. Android 16 or higher is the practical baseline for the polished Audio Sharing interface on Pixel. Samsung users should be on a recent One UI build that includes Audio broadcast (renamed from Auracast in later versions).

![Black and white photo of wireless earbuds and case](https://images.unsplash.com/photo-1723970577656-c6ce16a8da1c?auto=format&fit=crop&w=800&q=80)

## Enable Audio Sharing on Pixel

Start by pairing at least one LE Audio compatible pair of earbuds to your Pixel.

1. Open the Settings app.
2. Tap Connected devices, then Connection preferences.
3. Select Audio sharing.
4. Toggle Share audio on. A QR code and optional password appear for your broadcast.

You can also reach it from Quick Settings: swipe down, tap Bluetooth, then tap Share audio at the bottom left. The option only appears after compatible LE Audio headphones are connected.

If you already have a second pair of LE Audio earbuds paired to the same phone, a notification offers to share audio to that pair. You can adjust volume for each set independently in the Audio sharing page.

## Share or join a stream

To add another pair directly:

1. With Share audio active, tap Pair new device.
2. Put the second earbuds in pairing mode and select them.
3. Confirm the connection. Play a test sound if available to verify both hear the same stream.

For a friend on another phone:

1. Keep Share audio running on your device so the QR code is visible.
2. On the other phone (also connected to its own LE Audio earbuds), open the Camera app and scan the QR code.
3. Tap the playlist button that appears, then tap Listen.

You can set a password on the broadcast for privacy. Turn off Share audio from the notification or the settings page when finished.

On Samsung phones the path differs slightly. Go to Settings > Connections > Bluetooth, tap the three-dot menu, and choose Broadcast sound using Auracast (or Audio broadcast in newer One UI). Start the broadcast, note the name and password, and let others join via their Listen option or QR code.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_5Shgl18bxU"
    title="Android 16 DP1 Audio Sharing (In Action) + More"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips and common fixes

Update both the phone system and earbud firmware. LE Audio support often arrives through Play Services or manufacturer patches rather than a full OS upgrade.

If the Share audio option is missing, confirm the earbuds support LE Audio, restart Bluetooth, and try pairing them again. Some users need to toggle LE Audio in the individual device details page under Bluetooth settings.

Audio quality drops if you enable compatibility modes intended for hearing aids. Leave those off for regular music or video sharing.

Range is limited to typical Bluetooth distances. Stay within a few meters for reliable streams. Public Auracast broadcasts (for example in venues) follow the same join flow via QR or nearby stream search.

Pixel Buds Pro 2 and some third-party models do not support enabling Audio Sharing through Fast Pair. Use the Settings path instead.

![White wireless earbuds next to charging case](https://images.unsplash.com/photo-1600294037681-c80b4cb5b434?auto=format&fit=crop&w=800&q=80)

## Troubleshooting LE Audio issues

Users report occasional bugs with certain earbud pairings or after software updates. Clear the Bluetooth cache under Settings > Apps > Bluetooth > Storage if streams fail to start. Unpair and re-pair both sets of earbuds.

Confirm the second device is also on a supported phone and has LE Audio headphones connected before attempting to join. Android 17 continues refining the feature, including voice broadcast previews on some Pixel builds, but media sharing remains the core experience today.

If your specific model is not listed in Google or Samsung support pages, the feature will not appear. Check manufacturer documentation rather than relying only on Bluetooth version numbers.

## Conclusion

Android Audio Sharing removes the need to split a single pair of earbuds. With a supported Pixel or Galaxy phone and LE Audio accessories, you can play the same music, podcast, or video for two people from one device, or join a friend’s stream by scanning a QR code.

Start with one pair of confirmed LE Audio earbuds, enable the toggle in Connection preferences or Quick Settings, then add a second pair or invite others. Keep firmware updated and use a password for private sessions. The same tools also help hearing aid users join public broadcasts.

For more Pixel and Android tips, see our guide on [locking apps with Android 17 App Lock](/blog/android-17-app-lock-pixel/).

## Sources

- [Use multiple Bluetooth audio accessories at once with a Pixel device](https://support.google.com/pixelphone/answer/16483797) — Google Pixel Help
- [Use multiple Bluetooth audio accessories at once on an Android device](https://support.google.com/android/answer/16550669) — Android Help
- Android Police and 9to5Google coverage of Auracast rollout on Pixel and Samsung, 2025–2026
