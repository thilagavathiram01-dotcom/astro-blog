---
title: "How to Bring Your Android Game to the Car Screen"
description: "Adapt existing Android games for Android Auto and Android Automotive OS. Manifest setup, parked state handling, aspect ratios, and publishing steps."
pubDate: 2026-11-29T15:00:00
heroImage: "https://images.unsplash.com/photo-1781401119597-ac67384aa00a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Games on car screens are now generally available for Android Auto and Android Automotive OS with Google built-in. Early access partners already shipped titles, and developers can publish to open testing and production tracks on Google Play. Users play during downtime while parked, such as at a charging station or waiting for pickup.

This guide shows how to adapt an existing Android game. If you already build adaptive layouts, the main work is manifest configuration and respecting the parked-only rule. Pair it with techniques from our [adaptive layouts with mediaQuery guide](/blog/adaptive-layouts-mediaquery-jetpack-compose-guide/).

## Mark your app as a game

Declare the category so the app appears in the games section. Add the attribute to the application element in AndroidManifest.xml:

```xml
<application
    ...
    android:appCategory="game">
    ...
</application>
```

This is required for distribution in the games category on both platforms.

![Car dashboard showing a digital game interface](https://images.unsplash.com/photo-1652509059638-1784b02c40b4?auto=format&fit=crop&w=800&q=80)

## Declare Android Auto support

Games run on Android Auto for devices with Android 15 or higher. Add the CAR_LAUNCHER category to an activity intent filter:

```xml
<activity ...>
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        ...
        <category android:name="android.intent.category.CAR_LAUNCHER" />
    </intent-filter>
</activity>
```

Place it in the same filter as LAUNCHER, or in a different activity if you launch a dedicated car entry point. Android Auto projects the phone app to the head unit.

## Declare Android Automotive OS support

Add the automotive feature flag:

```xml
<manifest ...>
    ...
    <uses-feature
        android:name="android.hardware.type.automotive"
        android:required="false" />
    ...
</manifest>
```

On the mobile track, required must be false. On the dedicated Android Automotive OS track you can set it true or leave it unset (treated as true). The app then runs natively on the vehicle hardware.

## Handle the parked state

Games are parked apps. They cannot run while the vehicle is in motion. Android Auto and Android Automotive OS block activities when UX restrictions are active. Do not add the distractionOptimized metadata to any activity. Stop game audio when the user starts driving and prevent unpausing while in motion.

When the user returns from the home screen, restore the previous game state as closely as possible. Test for responsiveness so the UI does not freeze or stutter.

![Modern car infotainment screen displaying navigation and media apps](https://images.unsplash.com/photo-1756195343491-edaf2df4499b?auto=format&fit=crop&w=800&q=80)

## Support controllers and screen sizes

Many drivers prefer a gamepad. If your game handles controller input, declare the feature:

```xml
<uses-feature
    android:name="android.hardware.gamepad"
    android:required="false" />
```

Required false means controllers are optional. This improves visibility in Play for users looking for controller games.

Make the game fully adaptive. Avoid letterboxing or pillarboxing. Target these ratios:

- Android Auto landscape: 16:9 anchor; portrait 9:16.
- Android Automotive OS landscape: 4:3 anchor; portrait 10:16.

Use Desktop Head Unit configurations for Auto testing and bundled hardware profiles on the Automotive OS emulator. Follow the car app quality guidelines for the games category before submitting.

## Publish on Google Play

Opt in to the Android Auto and Android Automotive OS form factors in Play Console. Test with the Desktop Head Unit and the Automotive OS emulator. Reviewers check against the quality guidelines. After approval the game can go to open testing or production.

## Tips for a smooth launch

- Start with an existing adaptive game. Hard-coded phone layouts will fail on car aspect ratios.
- Keep touch targets large enough for the car display distance.
- Test audio pause behavior thoroughly; it is a hard requirement.
- Use the Android for Cars parked apps skill if you work with agents: `android skills add android-for-cars-parked-apps`.
- Monitor the official collections of games for Android Auto and Automotive OS to see what already ships.

## Conclusion

The games category is open. Configure the manifest, respect the parked-only rule, adapt to common car aspect ratios, and submit through Play Console. Users gain a way to pass time while parked, and you reach them in a new context without building a separate app from scratch.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/HQ5uBEKap1U"
    title="Park and play with GameSnacks on Android Auto."
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Bring your Android game to the car screen today](https://developer.android.com/blog/posts/bring-your-android-game-to-the-car-screen-today) — Android Developers Blog, 21 September 2026
- [Build games for cars](https://developer.android.com/training/cars/parked/games) — Android Developers
- [Car app quality guidelines](https://developer.android.com/docs/quality-guidelines/car-app-quality?category=games)
- [Park and play with GameSnacks on Android Auto](https://www.youtube.com/watch?v=HQ5uBEKap1U) — Android
