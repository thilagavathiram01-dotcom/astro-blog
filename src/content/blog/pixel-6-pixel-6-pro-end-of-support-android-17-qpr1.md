---
title: "Pixel 6 and 6 Pro End of Support: What Owners Need to Know"
description: "Google ends software support for Pixel 6 and Pixel 6 Pro on Android 17 QPR1. Check your patch level, security risks, and upgrade options."
pubDate: 2026-12-08T14:00:00
heroImage: "https://images.unsplash.com/photo-1760483144305-7c04a6cec114?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "pixel", "security", "google", "how-to"]
noindex: false
---

Google has moved the Pixel 6 and Pixel 6 Pro to its list of phones that no longer receive Android version updates or security updates. Both devices stay on Android 17 QPR1 after a final surprise build last week.

The phones launched in October 2021 as the first Tensor models. Google originally promised three years of OS updates and five years of security patches, then extended full OS support to five years in 2024. That window closed with the official support-page change on December 7–8, 2026.

Your phone keeps working. Calls, apps, and the camera still run. What ends is the stream of monthly security patches and Pixel Drops from Google.

![Hand holding a blue Google Pixel phone](https://images.unsplash.com/photo-1760483144305-7c04a6cec114?auto=format&fit=crop&w=800&q=80)

## Support timeline and the final build

Google counts the five-year window from the first US Google Store availability date. For the Pixel 6 and Pixel 6 Pro that date is October 2021, so the guarantee ran through October 2026.

Android 17 QPR1, released in September 2026, was the last major platform update. The phones received the October 2026 security patch (build CP3A.261005.002.A1). Google then posted a second October-level build (CP3A.261005.002.A2) around December 2 alongside the December Pixel update for supported models. That build kept the October patch level and is the last one.

The December 2026 Pixel Update Bulletin and the official support page now exclude both phones. They never received Android 17 QPR2, which rolled out to remaining supported Pixels earlier this month. Pixel 6a remains on the five-year list and is still eligible for updates until roughly July 2027.

## What changes after end of support

No new Android versions arrive. No monthly security patches fix newly discovered vulnerabilities. Pixel Drop feature packages stop. Google Play Services and Play Store app updates continue, which can still close some gaps for Google apps.

Banking and payment apps may eventually flag the device as unsupported. Custom ROMs such as GrapheneOS can deliver partial security fixes because of shared hardware with newer Pixels, but they cannot replace every official patch. GrapheneOS has already advised owners to stop relying on these phones for sensitive use.

The phone does not brick or lose its existing software. It simply stops receiving Google’s maintenance stream.

![Smartphone showing the Google logo on a light background](https://images.unsplash.com/photo-1711027466888-4b09fb9e994f?auto=format&fit=crop&w=800&q=80)

## Check your current build and patch level

Open **Settings → About phone → Android version**. Confirm you are on Android 17 and note the security patch level and build number.

Expected final values for Pixel 6 / Pixel 6 Pro:

- Android version: 17 (QPR1)
- Security patch level: 2026-10-05 (or the October 2026 level)
- Build: CP3A.261005.002.A1 or CP3A.261005.002.A2

If your phone shows an earlier patch, connect to Wi-Fi, open **Settings → System → Software update**, and check for the last available package. Carrier and region can delay OTAs even on the final build.

You can also compare the build against Google’s factory images page for the oriole (Pixel 6) and raven (Pixel 6 Pro) devices if you need to verify the last official file.

## Practical steps for remaining owners

1. Install the final build if it has not arrived yet.
2. Back up photos, contacts, and app data to Google One or another service before you consider any change.
3. Review app permissions and remove unused apps that request broad access.
4. Enable a strong screen lock and, if available, the remaining Advanced Protection controls that still function on Android 17. See our [Android 17 OS verification guide](/blog/android-17-os-verification-pixel/) if you want to confirm the image is still an official GMS build.
5. Monitor critical apps (banking, password managers, work tools) for any “unsupported OS” warnings.

If you plan to keep the phone as a secondary device, treat it as higher-risk for sensitive accounts. Prefer newer hardware for banking, work email, or anything that stores credentials.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/s05obV-Qt4Y"
    title="Pixel Update and Android Drop for December 2026 IS HERE!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Upgrade paths and what still works

Pixel 7, 7 Pro, 7a, and Pixel Fold remain on the five-year schedule and will continue receiving updates into 2027. Pixel 8 and later models carry a seven-year promise. Pixel 6a stays supported until mid-2027, though it was left out of the first Android 18 beta.

Trade-in values for a five-year-old Pixel 6 are modest. If the hardware is still healthy (battery, screen, cameras), many owners keep it as a dedicated camera or media device while moving primary accounts to a newer phone. Check Google Store or carrier trade-in pages for current offers on Pixel 9/10/11 series.

Hardware features such as the Tensor G1, camera bar, and display continue to function. Software features tied to newer Pixel Drops or Android 18 will not appear.

## Security considerations going forward

Without monthly patches, newly disclosed Android or Tensor-related vulnerabilities stay open. Critical issues in the December 2026 Android Security Bulletin (including System elevation-of-privilege flaws) are fixed only on devices that receive the 2026-12-05 patch level. Pixel 6 and 6 Pro do not.

Continue to use Play Protect and keep Google apps updated. Avoid sideloading unknown packages. For higher assurance, move sensitive logins to a supported device. Custom ROM communities can mitigate some kernel and platform issues, but they introduce their own update and compatibility risks.

## Conclusion

Pixel 6 and Pixel 6 Pro owners have received the full five-year support window Google ultimately promised, ending on Android 17 QPR1. Confirm you have the final October-level build, back up your data, and decide whether the phone stays in secondary use or moves to a supported model.

The devices remain usable for everyday tasks. The difference is that Google will no longer ship security or feature updates. Check the official support page if you need the current list of models that still receive updates.

## Sources

- [Learn when you'll get software updates on Google Pixel phones](https://support.google.com/pixelphone/answer/4457705) — Google Pixel Help
- [Find when your Pixel device became available](https://support.google.com/pixelphone/answer/15738422) — Google Pixel Help
- [Pixel Update Bulletin—December 2026](https://source.android.com/docs/security/bulletin/pixel/2026/2026-12-01) — Android Open Source Project
- [Android Security Bulletin—December 2026](https://source.android.com/docs/security/bulletin/2026/2026-12-01) — Android Open Source Project
- [Pixel Update and Android Drop for December 2026 IS HERE!](https://www.youtube.com/watch?v=s05obV-Qt4Y) — YouTube
