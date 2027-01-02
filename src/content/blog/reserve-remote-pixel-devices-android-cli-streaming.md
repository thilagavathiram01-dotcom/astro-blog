---
title: "Reserve Remote Pixel Devices with Android CLI Streaming"
description: "Step-by-step guide to authenticate, list models, reserve and connect real Pixel devices via Android CLI Device Streaming for agent and terminal testing."
pubDate: 2027-01-02T10:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to"]
noindex: false
---

Testing Android apps on physical hardware catches issues that emulators miss. Android Device Streaming, powered by Firebase, gives you remote access to real Pixel devices in Google data centers. With Android CLI you reserve those devices from the terminal and connect them over a secure ADB-over-SSL link so agents or scripts treat them like local hardware.

This guide walks through authentication, listing available models, creating a reservation, connecting the device, and running basic tests. It draws only from official Android Developers documentation and the October 2026 Android CLI announcement.

## Why Use Device Streaming from the CLI

Physical devices expose sensor behavior, thermal limits, and network conditions that virtual images cannot reproduce. Device Streaming provisions a real handset, wipes it after your session, and exposes it to ADB. The CLI path means any agent that can run shell commands—Claude, Codex, Antigravity, or a plain script—can reserve hardware without opening Android Studio.

For context on combining this with Android skills, see our earlier article on [testing Android apps on real devices with AI agents via CLI](/blog/agentic-real-device-testing-android-cli-skills/).

![Laptop and smartphone on a desk](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Prerequisites and Authentication

Install the latest Android CLI from the official tools page and ensure the binary is on your PATH. Sign in with a Google account that has access to a Google Cloud project where Device Streaming is enabled:

```bash
android auth login
```

Confirm available projects:

```bash
android device remote projects
```

Note the project ID you will pass to later commands. Remote device usage is billed to that Cloud project.

## List Available Device Models

Before reserving, see which codenames and API levels are currently offered:

```bash
android device remote models --project=YOUR_PROJECT_ID
```

Typical entries look like `tokay/34` or similar Pixel codenames with their API level. Pick the combination that matches the hardware and OS version you need to test.

## Reserve and Connect a Device

Create a reservation and connect it in one step (the default behavior):

```bash
android device remote create tokay/34 --project=YOUR_PROJECT_ID
```

The command prints a reservation ID and connects the device to ADB. Verify it appears:

```bash
adb devices -l
```

If you prefer to reserve first and connect later, pass `--connect=false` and then run:

```bash
android device remote connect RESERVATION_ID --project=YOUR_PROJECT_ID
```

Once the serial appears, you can install, run, and debug exactly as you would with a USB-attached phone.

![Developer looking at code on a screen](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Deploy and Test Your App

With the remote device listed in `adb devices`, use standard commands or Android CLI helpers:

```bash
android run --device=REMOTE_SERIAL
```

Or fall back to Gradle and `adb install`. Capture logs, screenshots, or traces the same way you would locally. Sessions have time limits; extend an active reservation with:

```bash
android device remote extend RESERVATION_ID --project=YOUR_PROJECT_ID
```

When finished, disconnect:

```bash
android device remote disconnect RESERVATION_ID --project=YOUR_PROJECT_ID
```

Google wipes the device before returning it to the pool.

## Tips for Agent-Driven Workflows

Instruct your agent to run the `projects` and `models` commands first so it selects a valid target. Install relevant Android skills (`android skills add --all` or specific ones) so the agent uses current best practices when it generates test commands.

Keep CLI updated with `android update`. Review agent output before trusting results on remote hardware—the device confirms runtime behavior, but the agent can still misinterpret requirements.

Device Streaming is also available inside Android Studio via the Device Manager Firebase button; the CLI path is useful when you work primarily in the terminal or through agents.

## Conclusion

Android CLI Device Streaming removes the need to own every Pixel variant you must support. Authenticate once, list models, reserve a device with `android device remote create`, and treat the remote handset as a local ADB target. Combine it with Android skills for more reliable agent-driven testing loops.

Start with `android auth login` and `android device remote models` to see what is available in your project today.

## Sources

- Android Developers Blog: Device Streaming and Android skills - available in Android CLI (2 October 2026)
- Official documentation: android device remote command reference
- Official documentation: android device remote create
- Android Device Streaming overview (Android Studio and CLI)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/gQswwgjX6n8"
    title="Test on real hardware through Android CLI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
