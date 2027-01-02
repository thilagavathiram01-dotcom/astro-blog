---
title: "Support App Bubbles in Your Android App for Android 17"
description: "Developer guide to enable App Bubbles on Android 17. Set resizeableActivity and documentLaunchMode so users can float your app."
pubDate: 2027-01-02T14:00:00
heroImage: "https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Android 17 introduces App Bubbles as a formal windowing mode. Users long-press any app icon and choose Bubble to float it over the current screen. On phones the bubbles stack at the edge. On foldables and tablets they sit in a Bubble Bar on the taskbar.

Your app appears in that menu only if it already supports multi-window. Google’s adaptive apps guide lists two manifest attributes that make this possible. Setting them correctly lets users multitask with your app without extra code for the bubble UI itself.

If you have not tried the feature yet, the user-facing walkthrough covers creation, switching, and the Bubble Bar. See our guide on [multitasking with App Bubbles on Android 17](/blog/android-17-app-bubbles-multitasking-guide/).

## Why bubbles matter for your app

Bubbles give users a lightweight way to keep your app available while they stay in another task. A notes app, calculator, messaging client, or reference tool benefits when it can float instead of forcing a full switch.

The system creates the floating window. You do not draw a custom overlay or request special permissions. You only declare that your activities can resize and that a new instance should not replace an existing task.

Apps that set resizeableActivity to false, or that lock orientation and size, simply omit the Bubble option. Users then fall back to Developer options to force resizability, which is a poor experience.

## Manifest requirements

Open your AndroidManifest.xml. On the activity that should support bubbles (usually the main activity), add or confirm these attributes:

```xml
<activity
    android:name=".MainActivity"
    android:resizeableActivity="true"
    android:documentLaunchMode="always"
    android:exported="true">
    <!-- intent filters -->
</activity>
```

resizeableActivity="true" is the required flag. It tells the system the activity can run in multi-window, split-screen, and free-form modes, including bubbles.

documentLaunchMode="always" is recommended. It starts each bubble in its own document task. Without it, bubbling the app can replace or interfere with the user’s existing task of the same activity.

These attributes have been part of multi-window support for years. Android 17 simply reuses them for the new bubble windowing mode. No new permission or library is required.

![Laptop showing code on a desk with glasses nearby](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Handle configuration changes

When a user creates a bubble, the activity receives a configuration change. Window size, density, and insets can differ from the full-screen case. Handle this cleanly so the UI does not break or restart unnecessarily.

In the activity, override onConfigurationChanged or use a Compose WindowSizeClass / adaptive layout. Declare the configChanges you handle in the manifest if you want to avoid recreation:

```xml
android:configChanges="screenSize|smallestScreenSize|screenLayout|orientation"
```

Test with the bubble expanded and collapsed. Content should reflow. Avoid hard-coded pixel sizes or assumptions that the window always matches the full display.

Use the Activity context for WindowManager or layout inflation inside the bubble. The Application context is tied to the primary display and can report incorrect metrics for the floating window.

## Adaptive layouts for small windows

Bubbles start small. Design for a compact viewport the same way you design for a phone in multi-window.

- Prefer Jetpack Compose adaptive APIs or ConstraintLayout that responds to available width.
- Hide secondary panes or move them to navigation drawers when space is tight.
- Keep primary actions reachable without horizontal scrolling.
- Avoid locking the activity to a fixed orientation or minimum width that exceeds typical bubble sizes.

On large screens the Bubble Bar lets users dock and switch more easily, but the activity still runs in a constrained window until the user expands it.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Utmu5Sk3G54"
    title="Android 17 Deep Dive: Bubbles, Gaming Upgrades, & Privacy Features"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Testing on device and emulator

1. Install the build on a Pixel or emulator running Android 17 (API 37).
2. Long-press the app icon on the home screen or in the app drawer.
3. Confirm the Bubble option appears.
4. Tap it. The activity should launch in a floating window that can be collapsed to an edge icon.
5. Open another app full-screen and confirm the bubble stays available.
6. Expand, interact, collapse, and close the bubble. Check that state is preserved and that the original task is not disrupted.

On foldables and tablets, also verify the Bubble Bar workflow: drag from the taskbar or create the bubble and confirm it appears in the bar.

If the option is missing, double-check the manifest attributes and that the activity is exported. Force-resizable in Developer options can help isolate whether the issue is your declaration or a device-specific rollout.

## Common pitfalls

Setting resizeableActivity to false anywhere in the activity tree blocks bubbles. Review all activities the user might launch.

Games, camera apps, or full-screen media players that lock orientation may still omit the option even with the flag. Decide whether those activities should support multi-window or stay restricted.

Ignoring configuration changes leads to crashes or blank screens when the bubble resizes. Always test the smallest window size you expect.

Document launch mode set to something other than “always” can cause the bubble to hijack the user’s main task. Use “always” unless you have a specific reason not to.

![Developer workspace with multiple screens and a phone](https://images.unsplash.com/photo-1607252650355-f7fd0460ccdb?auto=format&fit=crop&w=800&q=80)

## Tips for a polished experience

- Support multi-window broadly so your app also works well in split-screen on large devices.
- Persist important state so collapsing and expanding the bubble does not lose the user’s place.
- Provide a clear way inside the app to open related content in a new task if needed.
- Measure performance. Floating windows still consume memory; avoid heavy background work that assumes full-screen resources.
- Follow the official multi-window best practices for density, keyboard, and picture-in-picture if you also support those modes.

## Conclusion

Enabling App Bubbles on Android 17 is mostly a manifest change plus solid adaptive layout work. Set android:resizeableActivity="true" and android:documentLaunchMode="always" on the relevant activities. Handle configuration changes and design for small windows.

Users then gain a fast way to keep your app nearby without leaving their primary task. Test on a real Android 17 device, confirm the Bubble option appears, and verify the activity behaves correctly when floated.

Start with your main activity. Once it bubbles cleanly, the same flags and layout practices cover the rest of the app.

## Sources

- [Bubbles | Adaptive Apps](https://developer.android.com/develop/adaptive-apps/guides/support-bubbles) — Android Developers
- [Multi-window mode configuration](https://developer.android.com/develop/ui/compose/layouts/adaptive/support-multi-window-mode) — Android Developers
- [Android 17 is here](https://android-developers.googleblog.com/2026/06/Android-17.html) — Android Developers Blog
