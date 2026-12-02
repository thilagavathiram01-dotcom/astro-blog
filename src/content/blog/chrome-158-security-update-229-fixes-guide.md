---
title: "Chrome 158 Security Update: Patch 229 Vulnerabilities"
description: "Google's Chrome 158 update fixes 229 security flaws including 21 critical ones. Learn the details and how to update your browser on any device."
pubDate: 2026-12-02T22:15:00
heroImage: "https://images.unsplash.com/photo-FnA5pAzqhMM?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["security", "google", "tutorials"]
noindex: false
---

Google released a major security update for Chrome 158 on December 1, 2026. The Stable channel update addresses 229 vulnerabilities, including 21 rated critical. No evidence of active exploits appears in the official notes, yet the volume of fixes makes a prompt update essential for every user.

This refresh builds on earlier Chrome 158 releases that already patched large numbers of issues. The latest builds are 158.0.8127.107/.108 for Windows and macOS, and 158.0.8127.107 for Linux. Android receives the matching security fixes in the same version number through the Play Store. Rollout takes place over the coming days and weeks.

![Golden padlock on a computer keyboard representing browser security](https://images.unsplash.com/photo-FnA5pAzqhMM?auto=format&fit=crop&w=800&q=80)

## What the Chrome 158 Update Includes

The Chrome Releases blog states that this update includes 229 security fixes. Use-after-free bugs form the largest category. Reports indicate 101 such issues were resolved, 14 of them critical. Other common types include out-of-bounds read or write (30), type confusion (20), buffer overflow (15), and uninitialized resource (14).

Google paid $44,000 across eight of the external reports. The highest awards of $10,000 each went to a critical use-after-free in Writing Assistance and two buffer overflows in ANGLE. ANGLE is the graphics component Chrome uses to render 3D content and WebGL. Several critical fixes also touch SVG, Skia, IndexedDB, Canvas, Fonts, Layout, Navigation, and Preload.

Researchers from Anthropic and OpenAI contributed many of the findings. Google discovered 107 of the issues internally. Access to full bug details remains restricted until a majority of users receive the update, a standard practice that limits the window for attackers.

## Key Critical Issues Addressed

The 21 critical vulnerabilities include:

- CVE-2026-141751: Use after free in Writing Assistance ($10,000)
- CVE-2026-141729 and CVE-2026-141885: Buffer overflows in ANGLE ($10,000 each)
- CVE-2026-141809: Improper input validation in GPU ($2,000)
- Multiple use-after-free issues in ANGLE, Editing, SVG, Animation, Auth, IndexedDB, Canvas, Skia, Fonts, Layout, Navigation, and Preload
- Out-of-bounds write and improper state validation in ANGLE
- Integer overflow in Skia
- Out-of-bounds read in Blink

These classes of bugs can allow a malicious webpage to crash the browser or, in severe cases, execute code outside the intended sandbox. Chrome's multi-process architecture and site isolation reduce the practical impact of many such flaws, but applying the patches removes the risk entirely.

![Open padlock surrounded by keyboard keys illustrating digital security concepts](https://images.unsplash.com/photo-zAhAUSdRLJ8?auto=format&fit=crop&w=800&q=80)

## How to Update Chrome on Windows and macOS

Chrome normally downloads updates in the background. You still need to restart the browser for them to take effect. Follow these steps to apply the update immediately:

1. Open Google Chrome.
2. Click the three-dot menu in the top-right corner.
3. Select Help, then About Google Chrome.
4. Chrome checks for updates automatically and downloads the new version if one is available.
5. Click Relaunch when the button appears.

Your open tabs reopen after the restart in most cases. If the About page already shows version 158.0.8127.107 or .108, you are up to date. On Mac, you can also choose the Chrome menu in the menu bar and select About Google Chrome.

A colored badge on the three-dot menu indicates a pending update. Green means the update has been waiting about two days, orange about four days, and red about a week. Closing and reopening Chrome regularly prevents long delays.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/AjrjrhNO-yc"
    title="Keeping Chrome updated"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Update Chrome on Linux, Android, and Chromebook

On Linux, update through your distribution's package manager or the official Google repository. Commands vary by distro, but most package managers surface the new Chrome package once it is published.

Android users receive the update through the Google Play Store. Open the Play Store, tap your profile icon, choose Manage apps & device, and update Chrome when it appears. The Android build is 158.0.8127.107 and contains the same security fixes as the desktop release.

iPhone and iPad users update Chrome from the App Store. Chromebooks update Chrome as part of the ChromeOS system update under Settings > About ChromeOS.

## Why This Update Matters

Large security drops are common in Chrome because the browser processes untrusted content from the web every day. Memory-safety bugs such as use-after-free and buffer overflows remain the most frequent vectors. ANGLE and Skia receive particular attention because they handle complex graphics that many sites rely on.

Prompt updates close the gap between the time a bug is fixed in the Chromium source and the time every user has the patch. Google does not list any of these 229 issues as exploited in the wild. Still, the presence of 21 critical fixes justifies checking your version today rather than waiting for the automatic background process.

For additional device-level protections, review the Advanced Protection features available on Android 17. Those controls add layers such as intrusion logging and stricter USB handling that complement browser updates. See the guide on [Set Up 6 New Advanced Protection Features on Android](/blog/android-17-advanced-protection-six-features/).

## Tips for Staying Current

- Enable automatic updates where available and restart the browser every few days.
- Avoid third-party sites that claim to offer "Chrome updates" as downloads; use only the built-in About page or official stores.
- Keep other browsers and extensions updated as well, since many share underlying components.
- On managed devices, confirm with your administrator that update policies allow the Stable channel to advance.
- Check chrome://version after relaunching to verify the exact build number.

If an update fails, close every Chrome window, restart the computer, and try the About page again. Corporate proxies or antivirus tools sometimes block the update domains tools.google.com and dl.google.com; whitelist those addresses if needed.

## Conclusion

The Chrome 158 update of December 1, 2026, delivers 229 security fixes, 21 of them critical. Use-after-free and buffer-overflow issues dominate the list, with significant rewards paid to external researchers. Updating takes less than a minute on most devices and restores the full set of current protections.

Open the three-dot menu, go to Help > About Google Chrome, and relaunch if prompted. On mobile, check the respective app store. Doing so keeps your browsing session protected against the classes of vulnerabilities that this release specifically addresses.

## Sources

- [Stable Channel Update for Desktop](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html) — Chrome Releases, December 1, 2026
- [Chrome Security](https://www.chromium.org/Home/chromium-security/) — Chromium Project
- [How to update Google Chrome](https://support.google.com/chrome/answer/95414) — Google Support
