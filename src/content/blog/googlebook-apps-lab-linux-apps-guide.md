---
title: "Run Linux Desktop Apps on Googlebook with Apps Lab Preview"
description: "Enable Apps Lab on Googlebook to install and run native Debian 13 Linux GUI apps like GIMP and LibreOffice in resizable windows."
pubDate: 2026-12-19T09:00:00
heroImage: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "google", "developer"]
noindex: false
---

Googlebook owners can now run full desktop Linux apps in their own resizable windows next to Android apps. Apps Lab, the first experiment in Googlebook Labs, launched as an opt-in preview on December 17, 2026.

It handles Debian 13 setup automatically and ships with a catalog of more than 100 apps. You can also install .deb packages or use apt. This guide shows the exact steps to turn it on, what it supports, and how it differs from the existing Linux Terminal.

## What Apps Lab is

Apps Lab runs graphical Linux apps natively for Wayland and X11. It uses hardware GPU acceleration on both Intel (x86_64) and Qualcomm Snapdragon (ARM64) Googlebooks with no CPU translation layer.

Popular apps in the catalog include GIMP, Blender, Inkscape, Krita, LibreOffice, and Android Studio (on x86 models). Categories cover Development, Graphics & Design, Office & Productivity, Engineering & CAD, and 3D Printing.

Linux apps open in independent windows. They share the clipboard for text and images, support drag-and-drop with Android apps, and integrate with the Files app. Additional support covers audio, microphone, webcam up to 1080p, screen sharing, printing, notifications, and browser link handoff.

![Laptop workspace with multiple screens for development](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Requirements and limitations

You need the December Googlebook OS update, build CL3B.260622.301.R2. Check under Settings > System > System update.

Apps Lab does not work with managed or supervised accounts signed in. Turning the feature off uninstalls it and deletes the Linux apps and local files inside it.

Packages must match your processor architecture. x86_64 packages run on Intel models; ARM64 packages run on Snapdragon models. There is no translation layer.

Docker and KVM are not supported. Use the separate Linux Terminal VM for those workloads. Google advises against relying on Apps Lab for critical work while it remains an early preview.

## Enable Apps Lab

1. Confirm you are on build CL3B.260622.301.R2. Restart the device if Googlebook Labs does not appear after the update.
2. Open Settings > System > Advanced > Googlebook Labs.
3. Switch on Apps Lab and confirm the installation.
4. Launch Apps Lab from the app list. Leave it open and stay online while the one-click Debian 13 setup runs. Google estimates 5–10 minutes (roughly 230 MB download reported on some devices).
5. Review optional permissions, then open the Discover tab to browse the catalog.

You can also install a downloaded .deb file by placing it in the Apps Lab section of the Files app and opening it there. The built-in tabbed terminal provides full apt and sudo access for packages outside the catalog.

## Apps Lab vs Linux Terminal

Apps Lab targets everyday GUI desktop apps. It keeps overhead low and integrates them into the launcher with per-app sandboxing based on Android’s app sandbox plus basic process isolation.

The Linux Terminal remains a hardware-backed virtual machine (via Android Virtualization Framework) for developers, heavy CLI work, and agentic workflows. It supports Docker, KVM, and selective folder sharing. Apps Lab does not replace it.

For adaptive Android app development on the same device, see our earlier guide on [adapting Android apps for Googlebook with adaptive layouts](/blog/adapt-android-apps-googlebook-adaptive-guide/).

![Developer coding on a multi-monitor desk setup](https://images.unsplash.com/photo-1486312338219-ce68d2c6f44d?auto=format&fit=crop&w=800&q=80)

## Practical tips

Start with catalog apps such as GIMP or LibreOffice to confirm GPU acceleration and window resizing. Match any sideloaded .deb to your architecture before installing.

Desktop Chrome is installable via its official .deb. Copy the package into the Apps Lab Files section and open it. Profiles, extensions, and the desktop tab bar work as expected on tested devices.

Expect known issues on some listings. USB device passthrough for microcontrollers and 3D printers is announced but not yet available.

Test clipboard sharing and drag-and-drop early. They reduce friction when moving files or text between Android and Linux windows.

## Conclusion

Apps Lab gives Googlebook owners a straightforward path to native Linux desktop apps without manual VM setup. Enable it on the December OS build, browse the 100+ app catalog, and install extras via .deb or apt. Keep the Linux Terminal for full-VM developer tasks.

The preview is early and limited to non-managed accounts, but it already closes a major gap for desktop browsers and creative tools. Check Settings > System > Advanced > Googlebook Labs after confirming your build.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/vvdSgB0GRvg"
    title="A Deep Dive Into Googlebook and Googlebook OS"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Introducing Apps Lab](https://www.reddit.com/r/Googlebook/comments/1ynacag/introducing_apps_lab_run_linux_apps_alongside/) — Mishaal Rahman on r/Googlebook, 17 December 2026
- [Googlebooks are getting a new Apps Lab for running Linux apps](https://www.theverge.com/tech/1058677/googlebooks-linux-apps-lab) — The Verge, 17 December 2026
- [Googlebooks get an experimental Linux app store with over 100 apps](https://www.androidauthority.com/googlebooks-apps-lab-linux-3747898/) — Android Authority, 18 December 2026
- [Linux app support fixes one of the Googlebooks’ biggest problems](https://www.theverge.com/gadgets/1059753/googlebooks-linux-chrome-apps-lab) — The Verge, 18 December 2026
- [A Deep Dive Into Googlebook and Googlebook OS](https://www.youtube.com/watch?v=vvdSgB0GRvg) — Android Digest, 4 October 2026
