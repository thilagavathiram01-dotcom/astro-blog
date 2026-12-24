---
title: "How to Use OpenAI Skydive for Voice Computer Control"
description: "Practical guide to OpenAI Skydive in the ChatGPT desktop app: setup steps, voice and text control, usage limits, speed tips, and safety notes from the official launch."
pubDate: 2026-12-24T14:00:00
heroImage: "https://images.unsplash.com/photo-1758626099012-2904337e9c60?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "chatgpt", "productivity"]
noindex: false
---

OpenAI launched Skydive on 14 December 2026 as a new interface inside the ChatGPT desktop app. It turns spoken or typed instructions into real-time mouse clicks, typing, and app navigation on your computer. OpenAI says it runs more than 10 times faster than the existing ChatGPT computer-use feature.

This guide shows how to access it, start a session, control tasks, and stay within the published limits. All details come from OpenAI’s announcement and related coverage.

## What Skydive does

Skydive streams a live video feed of your entire desktop to the model along with your voice. The model sees the screen continuously, including while it acts. Your voice goes in as a stream of audio tokens. This parallel setup replaces the older loop of taking a screenshot, waiting, then taking another.

It can start working on the first part of a request while you are still speaking. You can switch between voice and text in the same session. Skydive can also draw overlays, circle buttons, or write text on the screen to explain what it is doing.

It runs on GPT-6.1 Terra. Accuracy on OSWorld 2.1 desktop tasks is similar to the prior computer-use feature with the same model, but average task time drops from about 11 minutes to about 2 minutes.

![Person sitting at a desk with a computer and a microphone](https://images.unsplash.com/photo-1659079631822-9611457b1ac5?auto=format&fit=crop&w=800&q=80)

## Who can use it and on which plans

At launch, Skydive is available in the ChatGPT desktop app for macOS to:

- ChatGPT Pro subscribers outside the European Economic Area, the United Kingdom, and Switzerland.
- All Business Premium users worldwide.

An update on 18 December 2026 added Windows support in the ChatGPT desktop app.

There is no separate charge. Skydive draws from your existing ChatGPT and Codex usage allowance whenever it is acting or listening. Approximate weekly limits if you use the entire allowance on Skydive:

- Pro 100: 5 hours/week
- Pro 200: 10 hours/week
- Pro 500 (Default): 25 hours/week
- Pro 500 (Fastest): 2.7 hours/week
- Business Premium: 5 hours/week

Pro 500 users can choose Fastest mode for higher speed at higher cost. All eligible users start with Default speed.

## How to start a Skydive session

1. Update the ChatGPT desktop app to the latest version from the official download page.
2. Open the app and sign in with a qualifying plan.
3. Look for the new Skydive icon in the bottom-left area of the ChatGPT window, next to your profile. Click it to start.
4. You can also launch it from the dock icon or a keyboard shortcut once it is set up.
5. Speak or type your request. For example: “Open the browser, go to the project folder, and create a new document titled meeting notes.”

Skydive begins acting as soon as it understands the first step. You can interrupt at any time by moving the mouse, pressing Escape twice, or clicking the on-screen stop button. User input always takes priority.

You can adjust mouse speed in settings so the cursor moves slowly enough to follow or as fast as possible.

## Practical tasks and tips

Skydive handles routine desktop work such as filling forms, switching apps, writing short emails, or walking through unfamiliar software by circling the right buttons. It still waits for apps and websites to load, just as you would. Some apps also limit how quickly inputs can arrive.

Tips from the launch materials:

- Give clear, sequential instructions when the task has many steps.
- Use overlays: ask it to circle the next button or write the current step on screen.
- Slow the cursor if you want to watch every click.
- Stay in the session and correct mid-task instead of restarting.
- Remember the weekly hour caps. Heavy use can exhaust the shared ChatGPT/Codex allowance quickly.

For browser-only agent work that stays inside an OpenAI-hosted environment, the Agents API computer-use tool offers a different pattern with origin approvals. See the earlier guide on [running browser tasks with Agents API computer use](/blog/agents-api-computer-use-browser-tasks/).

![Programmer coding at a desk with several monitors](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Safety, privacy, and limits

OpenAI redesigned the safety stack so checks run in real time. A safeguard can block a response or stop an action before it happens. Skydive pauses and asks for review before certain actions such as sending a message or permanently deleting files.

Privacy notes from the announcement:

- Screen images, video, and microphone audio from the Skydive app are not stored or retained.
- OpenAI may keep a transcript of what you said, a text summary of what was on screen, and a record of actions if a safety check flags a concern.

More detail appears in the Skydive appendix of the GPT-6.1 Terra system card.

Limitations include waiting for slow apps and the fact that some software restricts input speed. The feature is still rolling out; Windows support arrived a few days after the macOS launch, and broader Pro access in restricted regions is planned.

## Watch the official introduction

OpenAI published a short video that shows Skydive in action.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PTuBIC_1tmc"
    title="Meet Skydive in ChatGPT"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Skydive brings real-time voice and text control of your desktop into the ChatGPT app, with measured speed gains on the same model used for earlier computer-use features. Eligible Pro and Business Premium users can start a session from the desktop app, speak or type instructions, and interrupt at any moment.

Check your plan and weekly limits before heavy use. Confirm the latest availability and system-card notes on OpenAI’s site, because rollout details can expand.

## Sources

- OpenAI: Meet Skydive (14 December 2026, with 18 December Windows update)
- OpenAI Help Center article on Skydive usage and limits
- GPT-6.1 Terra system card, Skydive appendix
- Official OpenAI YouTube video: Meet Skydive in ChatGPT
