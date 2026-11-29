---
title: "How Samsung SPAC Private Cloud Works for Galaxy AI"
description: "Samsung’s unannounced SPAC private cloud in One UI 9.5 beta lets Galaxy AI process requests anonymously using models like Qwen 3.6 and Gemma 4."
pubDate: 2026-11-29T12:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["samsung", "android", "ai", "security"]
noindex: false
---

Galaxy AI users have long faced a clear choice. Keep data on the phone and limit features, or send photos and text to Samsung servers for stronger results. Code in the One UI 9.5 beta points to a third path. Samsung is testing a private cloud framework called SPAC that aims to process heavier AI tasks without revealing who sent the request.

Android Authority first reported the framework in late November 2026 after examining One UI 9.5 Beta 1 on a Galaxy S26 Ultra. The code is unfinished. Samsung has not announced SPAC. Features found in teardowns can change or never ship. Still, the early test results and design details show how the system could work if it reaches stable software.

![Samsung Galaxy phones on display](https://images.unsplash.com/photo-1778010955388-d9e59633bb26?auto=format&fit=crop&w=800&q=80)

## What the One UI 9.5 Code Shows

The SPAC software development kit appears in four system apps: Photo Editor, IntelliVoiceService (Samsung’s speech and language service), Smart Capture, and PhotoRemasterService. These apps did not contain the SDK in earlier One UI versions.

Code references list open-weight models that SPAC can call. Smart Capture lists Google’s Gemma 4 and Alibaba’s Qwen 3.6. PhotoRemasterService references Black Forest Labs’ FLUX.2 klein 4B and a Stable Diffusion model. IntelliVoiceService points to Gemma 4. The phone sends only the model name with the request, so the exact model that answers is not visible to the user.

A server gateway named Arcane appears in the code, along with separate services for tokens, identity checks, and fraud detection. Public certificate records show Samsung maintains SPAC server addresses and US relays. The backend looks close to ready, even if the user-facing toggle is missing.

## How the Privacy Layers Work

SPAC follows a design close to Apple’s Private Cloud Compute. Three safeguards stand out in the code.

First, a third-party relay sits between the phone and Samsung’s AI servers. The phone sends the encrypted request to the relay. The relay forwards it. Samsung’s servers see the content of the request but not the origin or user identity.

Second, the phone and the server authenticate each other. The phone checks that the server runs genuine software before it sends data. This reduces the risk of sending a request to a fake endpoint.

Third, a public-style record of the server software exists. The design aims for a tamper-resistant log that outside parties can inspect. Android Authority notes that when AI select used SPAC in a controlled test, the phone did not contact Samsung’s AI server directly. The request traveled through the relay path as the code describes.

These layers do not make the system invisible. They aim to separate the request content from the identity of the person who sent it.

## Early Hands-On with AI Select

Android Authority activated SPAC for AI select on a Galaxy S26 Ultra running One UI 9.5 Beta 1. AI select, part of the Samsung Capture app, can read text on screen and suggest actions such as adding a calendar event.

In the standard path, selecting a Google search result that listed Lollapalooza dates produced a messy calendar entry. The title became “Course Reservation.” Dates came from one city, but the location field mixed multiple venues. Context from the page was lost.

With SPAC enabled, the same selection took several seconds longer. Samsung Capture then showed its own “Add event” sheet. The entry read “Lollapalooza India,” January 23, 2027, at Mahalaxmi Race Course, Mumbai. Title, date, and venue were correct without manual edits.

The result was not perfect. The page listed five events. SPAC returned only the first. Samsung’s code supports multi-event extraction, so the limit may change. The test used Qwen 3.6 according to the request metadata. The improvement came from the private cloud path rather than the usual on-device or standard cloud route.

## Features That Could Move to SPAC

Code and the early test suggest several Galaxy AI tools could adopt the framework:

- AI select for reading screen content and filling calendar events or other actions
- Cloud photo eraser and photo upscaling in Photo Editor, including zoomed camera shots
- Live translation and writing tools that currently leave the device
- Note assist and related text features

It is not clear whether these would stay free or move to a paid Galaxy AI Premium tier. Samsung has not confirmed any timeline or pricing.

Users who prefer maximum privacy today can open Galaxy AI settings and turn on “Process data only on device.” That switch disables the cloud-powered features entirely. SPAC, if it ships, would offer a middle option: cloud capability with stronger anonymity controls.

![Close-up of a smartphone showing security-related interface](https://images.unsplash.com/photo-1614064641938-3bbee52942c7?auto=format&fit=crop&w=800&q=80)

## How This Compares to On-Device Options

Galaxy phones already keep many AI tasks on the device. Writing assist, some translation, and basic image tools can run locally. The heavier generative work still goes to Samsung servers under a policy that states the data is processed but not stored.

SPAC does not replace on-device processing. It targets the cases where local models are not strong enough. For users who want both capability and reduced identity exposure, the relay-plus-authentication design is the practical difference.

Samsung phones also offer Secure Folder for isolating apps and files. That container is separate from SPAC. Secure Folder locks apps behind an extra lock. SPAC focuses on how AI requests leave the phone. For a stock-Android approach to hiding apps, see our guide on [setting up Private Space](/blog/android-private-space/).

## What to Watch Next

One UI 9.5 beta opened on November 18, 2026, for Galaxy S26 series owners in several markets. The official notes covered camera controls, health features, accessibility tools, and App Lock. They did not mention a private AI cloud.

Android Authority has asked Samsung for comment. Until an official statement appears, treat SPAC as experimental. Beta software can change. Models listed in code can be swapped. The multi-event support shown in the code may or may not reach the final version.

If you are on the One UI 9.5 beta, you cannot enable SPAC through normal settings yet. The feature requires internal flags that testers used. Average users should wait for a stable release or an official announcement before granting new AI permissions.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/zrToJG5msk8"
    title="OneUI 9.5: The Biggest Samsung Update of 2026!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

SPAC represents Samsung’s attempt to close the privacy gap that has limited Galaxy AI cloud features. The One UI 9.5 beta code and the early AI select test show a working path that improves accuracy while routing requests through a relay that hides the user. Whether the framework ships, which models it keeps, and whether it stays free remain open questions.

For now, the practical steps are simple. Keep the “Process data only on device” toggle available if you prefer local processing. Follow official One UI release notes for any mention of private cloud processing. And remember that unreleased code is not a product guarantee.

## Sources

- Android Authority: We tested Samsung’s private Galaxy AI cloud on One UI 9.5 beta (27 November 2026)
- Android Authority: Exclusive: Samsung is working on a private cloud for Galaxy AI (26 November 2026)
- GSMArena and related coverage of the same One UI 9.5 beta findings
