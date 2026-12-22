---
title: "How to Use Live Updates on Wear OS 7 Watches"
description: "Track real-time delivery, sports, and activity progress on your wrist with Live Updates on Wear OS 7. Step-by-step for users."
pubDate: 2026-12-22T14:00:00
heroImage: "https://images.unsplash.com/photo-1722153105551-cfea928e80de?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "google"]
noindex: false
---

Wear OS 7 puts real-time information from your apps right on your wrist. Live Updates show progress for deliveries, sports scores, workouts, and other ongoing tasks without pulling out your phone.

Google rolled the feature out with Wear OS 7. Eligible Pixel Watch models and other supported devices receive it through system updates. The same Live Updates that appear on your Android phone can bridge to the watch, or apps can post them locally.

This guide shows how to view and manage them on a compatible watch.

## What Live Updates Look Like on the Watch

Live Updates appear as glanceable cards. They can show as status chips on the watch face or in the notification tray. Examples include a countdown for a food order, a live sports score, or a timer for an active workout.

The Just Eat app demonstrates this for delivery tracking. You see the remaining time and a progress bar at a glance. Tapping the update often opens more detail or jumps to the app.

![Person checking a smartwatch on their wrist](https://images.unsplash.com/photo-1722153105551-cfea928e80de?auto=format&fit=crop&w=800&q=80)

## Check If Your Watch Supports Them

1. Open the Settings app on your watch.
2. Go to System > About or System update.
3. Confirm you are on Wear OS 7 or later.

Pixel Watch 2, 3, 4, and later models that received the June 2026 update and subsequent patches include the feature. Other Wear OS 7 devices follow as OEMs roll it out. Battery life also improves by up to 10 percent for users upgrading from Wear OS 6, according to Google.

If your watch is still on an older version, check for system updates or wait for your manufacturer’s rollout.

## View Live Updates Day to Day

Once your watch is updated, Live Updates appear automatically for supported apps.

- Open the notification tray by swiping down from the top of the watch face. Active Live Updates sit near the top.
- Look for status chips on the watch face itself. These show short text or icons such as an ETA or remaining time.
- Tap a Live Update to expand it or open the linked app.

Apps that support Live Updates on the phone often bridge the same information to the watch. Bridging is not guaranteed on every OEM, and very frequent updates may be limited to save battery. Local updates posted directly by a watch app always appear on Wear OS 7 devices.

## Practical Examples You Can Try

Food delivery apps that already use Live Updates on Android will show the same progress on your watch. Order from a supported service, then glance at your wrist for the arrival estimate.

Sports apps can push live scores. Start a game or match in the app, then check the watch for score changes without unlocking your phone.

Fitness apps that track workouts can post ongoing progress. Start a run or ride, and the Live Update keeps the timer or distance visible even when the screen dims.

![Fitness tracking display on a smartwatch](https://images.unsplash.com/photo-1787834963970-0ca617742a6b?auto=format&fit=crop&w=800&q=80)

## Tips for Better Use

Keep the watch charged. Live Updates are designed to be lightweight, but continuous bridging still uses power. The overall Wear OS 7 battery improvements help offset this.

Use the when field for countdowns and ETAs when you build or configure apps. This avoids constant updates and conserves battery. Metric-style progress bars are not supported on Wear OS; the update still shows, just without the metrics style.

If an update does not appear, confirm the app has Live Updates enabled on the phone and that notification bridging is allowed in the Wear OS companion app settings on your phone.

For developers, the Live Updates API is the same as the phone version. Prefer Live Updates over the older Ongoing Activities API for new watch apps. See the official Wear OS notifications documentation for the exact implementation.

If you also use Gemini features on Android, Live Updates pair well with glanceable widgets. Our earlier guide on [creating custom widgets with Gemini Intelligence](/blog/create-my-widget-pixel-gemini-intelligence-guide/) covers a related way to surface useful information on the home screen.

## Watch a Short Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/3m6pwobzEPE"
    title="Wear OS 7 Is Here: Everything NEW!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Live Updates on Wear OS 7 bring phone-style real-time tracking to the wrist. Check that your watch is on Wear OS 7, then use supported delivery, sports, or fitness apps to see the updates appear as chips or notifications. The feature reduces the need to pull out your phone for status checks while the system’s power improvements keep battery impact modest.

Update your watch, try one active task today, and note which apps surface the most useful information for you.

## Sources

- Google Android Developers Blog: What’s New in Wear OS 7 (May 2026)
- Google Blog: Wear OS 7 helps your smartwatch keep up with you (June 2026)
- Android Developers documentation: Live Updates on Wear OS
- Android Developers documentation: Display ongoing activities
