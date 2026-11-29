---
title: "ChatGPT Android Assistant: Calls, SMS and Screen Access"
description: "Android Authority teardown of ChatGPT app 1.2026.328 shows code for calls, SMS, media control and screen reading. What it means for users."
pubDate: 2026-11-29T10:00:00
heroImage: "https://images.unsplash.com/photo-1738640679960-58d445857945?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["chatgpt", "android", "ai-tools", "tutorials"]
noindex: false
---

OpenAI is testing deeper phone controls inside the ChatGPT Android app. An APK teardown of version 1.2026.328 by Android Authority uncovered permission strings that point to calls, text messages, media playback and screen context.

These features remain work-in-progress code. They may change or never ship. Until then, ChatGPT already works as a default digital assistant on Android, limited mostly to voice conversations and text replies.

![Smartphone showing AI app icons including ChatGPT](https://images.unsplash.com/photo-1710993011875-38d2f3ecf0be?auto=format&fit=crop&w=800&q=80)

## What the Code Strings Reveal

Android Authority examined the app files and found clear permission prompts. One string asks: "I need access to your phone’s contacts to finish this lookup." Another seeks permission to "read recent calls on this phone, including phone numbers and saved names."

Further prompts cover placing calls ("Allow this workspace to place calls from your phone?") and handling SMS ("Allow this workspace to read and send text messages on your phone?"). Users would need to grant each permission separately.

Media control appears through Android notification access. Strings include "Let ChatGPT find and control media playing on this phone" and "Pause, resume, or skip tracks on this phone." The code indicates ChatGPT could identify the current track and artist, but it would not open a music app or start a new song. It only acts on an existing playback session.

Screen awareness is the other major addition. A toggle called "Use screen and app data" would let ChatGPT "Read what is currently visible on this Android phone's screen." It would refresh that view for every follow-up question about the display, similar to Gemini’s screen-query feature.

Some strings also reference ChatGPT’s Dots agents, including flags for "allowedWhileLocked" and "useDotAsAssistant." This suggests a Dot could be invoked from the lock screen or set as the primary assistant.

## How This Compares to Gemini Today

Gemini already performs most of these actions on Android. It can place calls, send messages, control media and answer questions about on-screen content after the user grants the necessary permissions. Google has also expanded task automation on Pixel devices so Gemini can handle multi-step requests across apps.

ChatGPT users can already choose it as the default digital assistant. The option has been available since a beta update in early 2025. Once selected, a long-press on the home button, a corner swipe (on gesture navigation) or a power-button long-press opens ChatGPT voice mode. It cannot yet wake with a custom hotword the way Gemini responds to "Hey Google."

If the new permissions ship, the practical gap narrows. ChatGPT would move from a conversational overlay to an assistant that can act on contacts, messages and media. OpenAI has not confirmed a release timeline.

![Person holding a smartphone with chat interface](https://images.unsplash.com/photo-1788835363012-bcac6ca7a8f7?auto=format&fit=crop&w=800&q=80)

## How to Set ChatGPT as the Default Assistant Now

You can switch today. Install or update the ChatGPT app from the Play Store first.

1. Open Settings.
2. Tap Apps, then Default apps.
3. Select Digital assistant app.
4. Choose ChatGPT from the list and confirm.

On Samsung phones the path is Settings > Apps > Choose default apps > Digital assistant app. Some manufacturers label it Assist app or Voice input & assistant. Search Settings for "assistant" if the option is hard to find.

After the change, test the gesture your phone uses. ChatGPT opens in voice mode. You can still use Gemini by launching its app directly. Switching the default does not add the new permissions described above; those are not live yet.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Ndeu1sVixRo"
    title="How to make ChatGPT your default assistant on Android 15"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Privacy and Permission Considerations

Every new capability sits behind a standard Android permission prompt. You decide what to allow. Granting contacts and SMS access means the app can read that data when you ask it to. Screen access involves capturing what is currently visible.

Android Authority notes that these are ordinary system permissions, not special privileges. You can revoke them later in Settings > Apps > ChatGPT > Permissions. OpenAI has not published additional details on how the features would handle data or whether requests stay on-device.

If you prefer to keep ChatGPT conversational only, leave the default assistant unchanged and avoid granting extra permissions if they appear in a future update. For users who already rely on Gemini for phone actions, the current setup remains the more complete option until OpenAI ships and documents the new tools.

## What to Watch Next

The teardown covers version 1.2026.328. Future app updates may expand, alter or remove the strings. Android Authority states the features are unannounced and may never reach users. OpenAI has not commented on the findings.

In the meantime, users who want a non-Gemini default can switch to ChatGPT for voice and text. Those who need call, message or media control should stay with Gemini or test the ChatGPT app carefully once any new permissions appear.

For related guidance on Google’s assistant features, see our guide on [using free Gemini Tasks](/blog/how-to-use-free-gemini-tasks-guide/).

The code shows OpenAI exploring the same system-level tools Gemini already offers. Whether those tools become available, and under what privacy controls, remains open. Check the ChatGPT app updates and Android Authority for further teardowns as the version numbers climb.

## Sources

- Android Authority: ChatGPT is eyeing Gemini’s job on Android, with ability to make calls, send texts, and more (27 November 2026)
- GSMArena coverage of the same APK teardown
- YouTube: How to make ChatGPT your default assistant on Android 15
