---
title: "Keep Audio in Headphones: Android 17 Bluetooth Fix"
description: "Android 17 QPR3 Beta 4 adds Keep audio in headphones to stop Bluetooth jumping to cars or speakers. How it works and workarounds."
pubDate: 2026-11-29T15:00:00
heroImage: "https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "how-to", "pixel", "tutorials"]
noindex: false
---

You put on wireless headphones, start a podcast, then get in the car. The phone connects to the stereo and the audio jumps to the speakers. Android 17 is testing a setting that stops this switch.

Android Authority found the toggle labeled “Keep audio in headphones” in Android 17 QPR3 Beta 4. It sits under Settings > Connected devices > Connection preferences. The description reads: “Always play audio in your headphones when other audio devices like speakers and cars connect to this device.”

The feature is not yet visible by default. Testers had to enable it manually in the beta. Google has not confirmed a stable release date. Apple added a similar option called Keep Audio with Headphones in iOS 26.

![Person listening with wireless headphones and smartphone](https://images.unsplash.com/photo-1758598304520-75c10cfaf89a?auto=format&fit=crop&w=800&q=80)

## Why Bluetooth switches audio automatically

Android prioritizes the last connected or preferred audio device. When your car or home speaker pairs, the system routes media output there. Headphones lose the stream unless you switch it back manually.

This happens with most Bluetooth stacks. Cars auto-connect on ignition. Speakers pair when you walk into range. The result is an abrupt change in volume and location of the sound.

Pixel phones running Android 17 already support higher-quality codecs such as LHDC v5. Routing control remains a separate pain point that the new toggle targets.

## How the setting works in the beta

Once enabled, the toggle keeps media playback on the active headphones. New connections for speakers or cars do not steal the stream. Calls can still route according to your existing preferences.

Android Authority enabled the option under Connection preferences after locating it in the QPR3 Beta 4 code. Regular beta users may not see the switch yet. Features found this way can change or stay hidden until a later build.

If the setting reaches stable Android, the path should remain Settings > Connected devices > Connection preferences. Look for the headphones label and flip the toggle.

## Current workarounds while you wait

You do not need the new toggle today. Several methods already reduce unwanted switching.

1. Open Settings > Connected devices > Bluetooth.
2. Tap the gear next to your car or speaker.
3. Turn off Media audio while leaving Phone calls enabled.
4. The device still connects for calls but does not take media.

You can also swipe down, long-press the Bluetooth tile, and pick the active output. Some media apps show a cast or output icon that lets you choose the destination without leaving the player.

For multi-device listening, see our guide on [Android Audio Sharing with two earbuds](/blog/android-audio-sharing-two-earbuds-guide/). That feature uses LE Audio and Auracast on supported phones and headphones.

![Wireless earbuds next to a smartphone](https://images.unsplash.com/photo-1570993492903-ba4c3088f100?auto=format&fit=crop&w=800&q=80)

## Tips for cleaner Bluetooth audio

- Update your phone and headphone firmware. Recent Android builds improved Bluetooth stability.
- Forget and re-pair problematic devices. Old pairings sometimes retain outdated priority rules.
- Disable auto-connect on secondary devices when you prefer headphones only.
- Use Quick Settings media output for one-tap changes during a session.

Absolute volume and LE Audio settings also affect quality. On Pixel phones, Developer options contain Bluetooth codec choices if you need higher bitrates.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/3o3fe8RmZxw"
    title="Android 17 QPR3 Beta 4 Is Here! New Features, Bug Fixes & Performance Improvements"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## What to expect next

QPR3 Beta 4 arrived on 12 November 2026 for Pixel 6a through Pixel 11 series devices. The stable QPR3 is expected in early 2027. The headphones toggle may ship with that release or a later one.

Until then, the media-audio toggle on individual devices remains the reliable workaround. It gives you the same outcome without waiting for the new system-wide switch.

Google has not published official documentation for Keep audio in headphones. All details come from the Android Authority teardown of the beta build. Treat the feature as in development.

## Sources

- Android Authority: Android 17 might soon have a solution for unwanted Bluetooth audio switching
- 9to5Google: Google rolling out Android 17 QPR3 Beta 4 for Pixel
- Android Police coverage of the same beta finding
