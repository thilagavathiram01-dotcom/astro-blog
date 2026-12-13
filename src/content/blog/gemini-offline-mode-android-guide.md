---
title: "Gemini Offline Mode on Android: Features Google Is Testing"
description: "Google is testing Gemini offline chat caching, queued voice prompts, auto-created skills, and chat bubbles on Android from the latest APK teardown."
pubDate: 2026-12-13T14:00:00
heroImage: "https://images.unsplash.com/photo-1762330467475-a565d04e1808?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "gemini", "how-to", "ai", "google"]
noindex: false
---

Losing signal mid-conversation with Gemini is frustrating. You cannot review earlier replies or send a new voice note until the connection returns. Google is actively building solutions for that exact problem.

An APK teardown of Google app version 17.80.13 by Android Authority and others uncovered strings and interface elements for several unreleased Gemini features. These include local caching of recent chats and images, offline voice prompt recording with later sending, automatic skill creation from past conversations, and floating chat bubbles for long-running replies. The code is work-in-progress, so none of these are available yet, and some may change or never ship.

![Close-up of a smartphone screen showing an AI chatbot interface with action buttons](https://images.unsplash.com/photo-1762330467475-a565d04e1808?auto=format&fit=crop&w=800&q=80)

## Save recent chats and images for offline viewing

The clearest new setting is a toggle titled "Save recent chats and images for offline use." Its summary reads: "Keeps recent chats and images on this device so you can view them offline."

Testers were able to surface the control on a modified device. When enabled, Gemini would store recent conversation history and any attached or generated images locally. You could reopen those items without an internet connection. The teardown does not specify how many conversations are kept or whether you can start entirely new chats while offline. For now it appears focused on viewing existing content.

This is useful on flights, in basements, or anywhere coverage drops. You can still reference a recipe Gemini generated earlier, a summarized document, or a photo analysis without waiting for signal.

## Queue voice prompts while offline

A second set of strings points to voice prompt recording that works without connectivity. Controls include playback, seeking within the recording, transcription status ("Transcribing voice message"), and a status of "Sending when back online." An "Unsend" button would let you cancel a queued prompt before it goes out.

The flow would work like this:

1. Start a voice prompt in the Gemini app or overlay while offline.
2. Record your question. Playback controls let you review or scrub the audio.
3. The app marks it as pending.
4. When the phone reconnects, Gemini automatically submits the prompt.
5. Tap Unsend at any point before it is sent if you change your mind.

This removes the need to type or wait until you have signal. It is especially practical for short questions you think of while commuting or walking.

## Auto-created skills from past chats

Gemini already supports Skills—reusable instruction sets you create yourself or with Gemini’s help. You can also let Gemini apply a relevant skill automatically. The new strings go further. A disclaimer would appear that reads "Gemini created this skill based on your previous chats."

The exact behavior is still unclear. It is not known whether these auto-generated skills would activate immediately or require your review first. Google introduced Skills in September 2026 as modular Markdown-based instructions that replace the older Gems system. The ability to create them proactively would reduce setup time for repetitive tasks such as summarizing weekly reports or drafting replies in a consistent style.

Official Google support currently documents manual creation paths: from a chat, from the Skills page using templates, or by uploading a SKILL.md file. Any auto-created version would sit alongside those controls.

## Chat bubbles for completed replies

A new "Chat bubbles" toggle appears in Gemini’s notification settings. When Gemini finishes a reply that took time to generate, that conversation could surface as a floating Android chat bubble. Tapping the bubble would open the chat in a floating window so you can read the answer, ask a follow-up, or attach files without returning to the full app.

This builds on Android’s existing bubble system but is specific to Gemini responses. It would be especially handy for longer research or generation tasks that you start and then switch away from. You stay notified without a full-screen interruption.

![Person holding a smartphone that displays multiple AI app icons including Gemini](https://images.unsplash.com/photo-1712002641088-9d76f9080889?auto=format&fit=crop&w=800&q=80)

## How to prepare and what to expect

These features are not live. When (or if) they roll out, look for them in these places:

**Offline caching**

- Open the Gemini app.
- Tap your profile picture.
- Go to Settings.
- Look for the offline caching toggle under chat or general options.

**Voice prompt queue**

- Start a voice interaction while offline.
- Use the playback and Unsend controls that appear on the recording card.

**Skills**

- Check the Skills page under Customise (or More > Skills).
- Review any new skills that carry the auto-created disclaimer.
- You can still create skills manually today by describing the task to Gemini or using a template.

**Chat bubbles**

- Open Gemini settings.
- Go to Notifications.
- Toggle Chat bubbles if it appears.

Update both the Google app and the Gemini app from the Play Store so you receive the changes as soon as they ship. Features can be region- or account-limited, and Google often stages rollouts over days or weeks.

For related hands-free Gemini use that is already available, see our guide to [managing emails with Gemini on Android Auto](/blog/gemini-android-auto-email-management/).

## Tips for using Gemini more reliably today

While waiting for offline improvements, a few current practices help:

- Keep the Google and Gemini apps updated.
- Enable only the Connected Apps you actually need under Gemini settings.
- Use Gemini Live for quick spoken questions when you have a stable connection; you can interrupt and switch topics freely.
- For longer tasks, start them and check the notification when it finishes rather than keeping the app open.
- Review privacy settings regularly. Gemini Activity controls how long chats are kept and whether human reviewers may see samples.

Gemini Live already supports camera and screen sharing on Android 10+ devices with enough RAM. Those tools remain online-only for now, but they show Google’s direction toward more continuous assistance.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/gTEd_Hx1ZeE"
    title="How to Make Videos with Gemini (2026): Step by Step on Your Phone"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The APK evidence shows Google working on practical offline improvements for Gemini on Android. Local chat and image caching, queued voice prompts with playback and cancel options, proactive skill creation, and floating reply bubbles would all reduce the friction of spotty connectivity. None of these are available yet, and APK teardowns only reveal work in progress.

Watch for the offline caching toggle and Chat bubbles setting in future Google app updates. Until then, keep your apps current and use the voice and connected-app tools that already ship. These changes would make Gemini more usable in everyday conditions where signal is imperfect.

## Sources

- [Google is working on offline chat and voice prompts for Gemini](https://www.androidauthority.com/gemini-offline-chats-voice-prompts-apk-teardown-3741996/) — Android Authority, 2 December 2026
- [Gemini could soon work offline, build skills on its own, and reply in a chat bubble](https://www.gsmarena.com/gemini_could_soon_work_offline_build_skills_on_its_own_and_reply_in_a_chat_bubble-news-75736.php) — GSMArena, 2 December 2026
- [Create and manage skills for Gemini Apps](https://support.google.com/gemini/answer/17094296) — Google Support
- [Talk naturally with Gemini Live](https://support.google.com/gemini/answer/15274899) — Google Support
