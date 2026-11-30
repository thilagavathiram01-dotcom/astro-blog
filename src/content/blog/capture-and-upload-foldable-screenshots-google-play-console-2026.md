---
title: "How to Capture Foldable Screenshots for Google Play in 2026"
description: "Step-by-step guide to capture 1:1, 4:3, and 10:16 foldable screenshots using Android CLI and emulator for Google Play Console."
pubDate: 2026-11-30T12:00:00
heroImage: "https://images.unsplash.com/photo-1784969330482-edd995d4edec?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer", "google"]
noindex: false
---

Google Play requires dedicated foldable screenshots starting April 2027. New apps and updates must include at least one 1:1 unfolded, one 4:3 unfolded, and one 10:16 folded portrait image alongside standard phone shots.

You can capture compliant assets with the Android CLI and emulator profiles. No physical foldable is required. Google’s official guide, updated 18 November 2026, maps each Play Console section to specific AVD profiles and output resolutions.

This walkthrough follows that guide exactly. It covers setup, capture commands, verification, and upload.

## Why foldable screenshots matter

Foldable users check the store listing for proof that your app uses the large inner screen. Phone-only screenshots can suggest letterboxing or stretched UI. Play Console rejects incomplete sets with the message “Upload at least 1 screenshot in each of the 1:1, 4:3, and 10:16 aspect ratios.”

Upload slots opened on 18 November 2026 under Grow > Store presence > Store listings. Screenshots appear in listings in the following weeks.

Pair this work with the adaptive quality baseline. See our guide on [meeting Google Play foldable rules by April 2027](/blog/how-to-meet-google-play-foldable-rules-by-april-2027/).

![Unfolded foldable phones showing app interfaces](https://images.unsplash.com/photo-1784969330482-edd995d4edec?auto=format&fit=crop&w=800&q=80)

## Required ratios and emulator profiles

Play Console accepts three to eight foldable screenshots. Minimum set:

- Exact 1:1 unfolded inner (2106 × 2106 px) from foldable_1_1 unfolded
- Exact 4:3 unfolded landscape (2688 × 2016 px) from foldable_4_3 unfolded
- Exact 10:16 folded portrait (1260 × 2016 px) from foldable_4_3 folded

Optional extras include 16:10 folded landscape (2016 × 1260 px) and 9:16/16:9 outer shots that go into the phone section.

The medium_phone profile covers standard phone shots (1080 × 2400). Emulator version must be 37.3.10 or newer.

## Set up the environment

Update tools and create directories and AVDs. The create command installs missing SDK packages automatically.

```
android sdk update emulator
android update
mkdir -p play_screenshots/phone play_screenshots/foldable play_screenshots/tablet
android emulator create medium_phone
android emulator create foldable_1_1
android emulator create foldable_4_3
```

Build your debug APK first so the path is ready. Adjust the APK path in later commands if your output differs.

## Capture 1:1 unfolded and optional 9:16 folded

Start the 1:1 profile, deploy the app, and capture the inner screen. The folded outer screen of this profile is 9:16 and belongs in the phone section.

```
android emulator start foldable_1_1
android run ./app/build/outputs/apk/debug/app-debug.apk

# Keep screen on when folded
adb shell settings put system fold_lock_behavior_setting stay_awake_on_fold_key

# 1:1 unfolded inner display
adb emu unfold
sleep 2
adb shell screencap -d "$(adb shell dumpsys SurfaceFlinger --display-id | awk 'NR==1 {print $2}')" -p > play_screenshots/foldable/foldable_1_1_unfolded.png

# Optional 9:16 folded outer for phone section
adb emu fold
adb shell input keyevent KEYCODE_WAKEUP
adb shell wm dismiss-keyguard
sleep 2
adb shell screencap -d "$(adb shell dumpsys SurfaceFlinger --display-id | awk 'NR==2 {print $2}')" -p > play_screenshots/phone/phone_9_16_folded_portrait.png

android emulator stop foldable_1_1
```

The SurfaceFlinger display-id command selects the correct screen. NR==1 is typically the inner display when unfolded.

![Developer workspace with laptop and phone for testing](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Capture 4:3 unfolded and 10:16 folded

The 4:3 profile supplies the remaining required foldable shots. Lock rotation for the landscape inner capture.

```
android emulator start foldable_4_3
android run ./app/build/outputs/apk/debug/app-debug.apk

adb shell settings put system fold_lock_behavior_setting stay_awake_on_fold_key

# 4:3 unfolded landscape inner
adb emu unfold
adb shell wm user-rotation lock 0
sleep 2
adb shell screencap -d "$(adb shell dumpsys SurfaceFlinger --display-id | awk 'NR==1 {print $2}')" -p > play_screenshots/foldable/foldable_4_3_unfolded_landscape.png

# 10:16 folded portrait outer
adb emu fold
adb shell input keyevent KEYCODE_WAKEUP
adb shell wm dismiss-keyguard
sleep 2
adb shell screencap -d "$(adb shell dumpsys SurfaceFlinger --display-id | awk 'NR==2 {print $2}')" -p > play_screenshots/foldable/foldable_4_3_folded_portrait.png

# Optional 16:10 folded landscape
adb shell wm user-rotation lock 1
sleep 2
adb shell screencap -d "$(adb shell dumpsys SurfaceFlinger --display-id | awk 'NR==2 {print $2}')" -p > play_screenshots/foldable/foldable_4_3_folded_landscape.png

android emulator stop foldable_4_3
```

Confirm the UI is fully loaded and free of system dialogs before each capture. Use `android screen capture` for non-foldable profiles if preferred; the screencap + display-id approach is required for correct inner/outer selection on foldables.

## Capture standard phone screenshots

For completeness, capture phone assets on medium_phone:

```
android emulator start medium_phone
android run ./app/build/outputs/apk/debug/app-debug.apk

adb shell wm user-rotation lock 0
android screen capture --output=play_screenshots/phone/phone_portrait_1.png

adb shell wm user-rotation lock 1
sleep 2
android screen capture --output=play_screenshots/phone/phone_landscape_1.png

android emulator stop medium_phone
```

Omit the --annotate flag. It adds bounding boxes that Play Console does not want.

## Verify dimensions and file size

Run a quick check:

```
file play_screenshots/*/*.png
```

Confirm:

- foldable/ contains at least one 2106×2106, one 2688×2016, and one 1260×2016 PNG
- Each file is under 8 MB
- Images show clean, fully rendered UI

Common rejections and fixes from the official guide:

- Invalid dimension on foldable section: a 9:16 shot from foldable_1_1 was placed in foldable/. Move it to phone/.
- Missing ratio error: one of the three required sizes is absent.
- Desktop size rejection: use large_desktop (1920×1080) not small_desktop.

If multiple emulators run, pass --device or -s serial to target the correct one.

## Upload to Play Console

1. Open Play Console and select your app.
2. Go to Grow > Store presence > Store listings.
3. Choose the default or a localized listing.
4. In the Foldable section, upload the 1:1, 4:3, and 10:16 images (and optional 16:10).
5. Upload phone screenshots in the Phone section.
6. Save and review the preview.

Google notes that emulator captures from the foldable_1_1 and foldable_4_3 profiles are fully compliant. You may still customize framing or annotations later, but raw captures satisfy the ratio and size rules.

## Tips for clean results

- Set demo mode or lock status bar elements if you want consistent time and battery icons across shots.
- Wait the full sleep interval after fold/unfold and rotation so animations finish.
- Capture multiple states (empty, populated, error) if your listing needs variety within the three-to-eight limit.
- For games, the same ratios apply; April 2027 also requires the three foldable shots for games.
- Keep the emulator updated. Older builds lack the exact foldable profiles or correct resolutions.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/klsQ6877D00"
    title="How to Create an Android Virtual Device (AVD) Without Android Studio | Android Emulator"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Capturing the required foldable screenshots takes a few CLI commands and two emulator profiles. The official Android CLI guide supplies the exact postures, display IDs, and resolutions that Play Console accepts. Follow the steps above, verify the pixel dimensions, and upload under the Foldable section. You will be ready for the April 2027 requirement without buying extra hardware.

## Sources

- Capture app screenshots for Google Play, Android Developers (updated 18 November 2026): https://developer.android.com/google/play/requirements/screenshots-android-cli
- Elevating games: New large screens and foldables quality standards on Google Play, Android Developers Blog (18 November 2026)
- Google Play Console Store listings help pages for screenshot upload requirements
