---
title: "How to Use OpenAI Skydive for Fast Mac Computer Control"
description: "Step-by-step guide to OpenAI Skydive in the ChatGPT Mac app. Set up permissions, start voice or text sessions, and control your desktop faster."
pubDate: 2026-12-15T10:30:00
heroImage: "https://images.unsplash.com/photo-1690384058153-09d5cfe13690?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "chatgpt", "tutorials"]
noindex: false
---

OpenAI launched Skydive on 14 December 2026. It lets eligible ChatGPT users control a Mac by speaking or typing, with the model watching a continuous video feed of the desktop and acting in real time.

Unlike earlier computer-use features that relied on sequential screenshots, Skydive streams the full screen and audio tokens together. OpenAI states this produces response times over 10 times faster than the previous approach, and up to 26 times faster on the Fastest tier.

This guide covers eligibility, setup, daily use, limits, and safety controls, all drawn from OpenAI’s official pages and help documentation.

## Who can use Skydive right now

Skydive is available only in the ChatGPT desktop app for macOS. It is rolling out to:

- ChatGPT Pro subscribers outside the European Economic Area, the United Kingdom, and Switzerland.
- ChatGPT Business Premium seat holders worldwide.

Plus and Business Standard plans do not include it. OpenAI says Windows support and expanded Pro availability in the excluded regions are planned.

The feature uses GPT-6.1 Terra. There is no model picker.

## Set up Skydive on your Mac

1. Update the ChatGPT desktop app. Open the app menu and choose Check for Updates if needed.
2. Sign in with an eligible Pro or Business Premium account.
3. Look for the new Skydive icon in the bottom-left corner of the app window, next to your profile. Click it to start the first session.
4. Grant Screen Recording permission so Skydive can see the desktop and locate controls.
5. Follow the prompt to enable Accessibility or Device Control and Data Access (the label depends on your macOS version). This lets Skydive click and type.
6. Optionally allow microphone access for voice input. You can still type without it.

macOS asks for each permission separately. If the icon does not appear, confirm your plan and that the app is fully updated.

![Person working at a desk with a laptop and external monitor](https://images.unsplash.com/photo-1732310964074-2d425d1f8e78?auto=format&fit=crop&w=800&q=80)

## Start a session and give instructions

Once permissions are granted, you can launch Skydive in three ways:

- Click the Skydive icon in the ChatGPT app.
- Use the default keyboard shortcut Control + Space.
- Later, from the Dock icon.

The interface appears at the top center of the screen. Drag it to either top corner if you prefer. Press the shortcut again to minimize it.

Tell Skydive what you want in plain language. You can type or speak. With the microphone enabled, press Command + D to switch between voice and text in the same session. Skydive can begin the first step while you are still describing the rest of the task.

Examples that match OpenAI’s documented capabilities:

- “Open my calendar and summarise Thursday’s meetings.”
- “Find the newest unread email from Alex and draft a short reply saying I’ll review it tomorrow.”
- “Point to the button that changes this chart type, but do not change it yet.”

You can interrupt, refine, or redirect at any moment. On-screen annotations (circles, arrows, text) help when you want to learn a control rather than have it performed.

## Control speed, stop, and take over

OpenAI provides two speed settings. Action speed controls how quickly the pointer moves (Deliberate is easier to follow). Model speed affects how fast the underlying model responds and how quickly your weekly allowance is used. Pro 500 users can choose Fastest mode, which consumes the allowance roughly nine times faster than Default.

To stop or exit immediately:

- Click the on-screen stop button.
- Press Escape twice in quick succession.
- Use the same keyboard shortcut that started the session.
- Move your mouse — your input takes priority.

Some background actions may continue briefly after you intervene. OpenAI notes that Skydive pauses and asks for confirmation before high-impact steps such as sending messages or permanently deleting files.

![MacBook Pro open on a wooden desk showing a presentation](https://images.unsplash.com/photo-1590098563575-a82d9dcd7696?auto=format&fit=crop&w=800&q=80)

## Weekly usage limits

Skydive is compute-intensive. Approximate weekly allowances (as listed in early coverage of the launch) are:

- Pro 100: about 5 hours
- Pro 200: about 10 hours
- Pro 500 Default: about 25 hours
- Pro 500 Fastest: about 2.7 hours
- Business Premium: about 5 hours

These figures come from OpenAI’s statements around the launch. Exact remaining time appears inside the app. Plan usage accordingly, especially on the Fastest tier.

## Practical tips for better results

Start with read-only tasks while you learn the controls. Summarise a calendar day or locate a file before asking for edits. Use the annotation feature to learn unfamiliar software instead of letting it act immediately.

Slow the action speed to Deliberate for the first few sessions so you can follow every click. Once comfortable, raise it.

Keep the Skydive panel visible but out of the way of the content you care about. Because it streams the entire desktop, avoid sensitive windows or switch to a clean desktop if needed.

For developers exploring related agent capabilities, see our earlier guide on [using GPT-6.1 Terra computer use in the OpenAI API](/blog/how-to-use-gpt-6-1-terra-computer-use-in-the-openai-api/).

## Watch the official introduction

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PTuBIC_1tmc"
    title="Meet Skydive in ChatGPT"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Skydive turns spoken or typed instructions into real-time desktop actions on a Mac. After a short permission setup, eligible users can hand off multi-step tasks, watch progress, and intervene at any moment. The speed improvement comes from continuous video and audio streaming rather than screenshot loops.

Availability remains limited to specific plans and regions, with Windows support still forthcoming. Check the ChatGPT desktop app for the icon and review the official help article for the latest permission labels and limits.

## Sources

- [Meet Skydive](https://openai.com/index/meet-skydive/) — OpenAI, 14 December 2026
- [Using Skydive on your Mac](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) — OpenAI Help Center
- [Meet Skydive in ChatGPT](https://www.youtube.com/watch?v=PTuBIC_1tmc) — OpenAI YouTube channel
