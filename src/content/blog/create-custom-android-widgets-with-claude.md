---
title: "How to Create Custom Android Home Screen Widgets with Claude"
description: "Step-by-step guide to building custom Android home screen widgets with Claude on Pro, Max, or Ultra plans. No coding needed."
pubDate: 2027-01-02T10:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "android", "tutorials", "how-to"]
noindex: false
---

Android home screen widgets keep key information one glance away. Claude now lets you describe the widget you want in plain language and generate it for your phone or tablet. The feature is in beta on Claude Pro, Max, and Ultra plans.

This guide walks through the exact requirements, how to request a widget, how to add it, and what it can and cannot do. All steps come from Anthropic’s official documentation.

![Person holding a smartphone showing app icons](https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80)

## What you need before you start

You need the latest Claude app on a device running Android 12 or later. Android System WebView must be version 140 or later. Check the Play Store and update both if needed.

Widgets are available only on paid Pro, Max, and Ultra plans. Free accounts cannot create them. Claude produces better results when you select the newest Opus or Sonnet model.

You cannot create a widget inside an incognito chat. Use a regular conversation.

## How to make a custom widget

Open the Claude app and start a normal chat. Describe the widget clearly. Include what information it should show, any buttons or actions, and the visual style you prefer.

Anthropic’s own example is “Make me a home screen widget that tracks my water.” You can also open Settings > Widgets in the app and pick a template to start from.

Claude builds the widget and shows a preview card in the chat. If it needs access to a connected app, Claude, or a website, the card asks you to tap Allow. Review the list before you approve.

Each widget can use one connected app (a connector). It can also call Claude or fetch data from an approved website. On Android you can scroll lists inside the widget, type text directly into it, and match its appearance to your wallpaper.

## Add the widget to your home screen

You have two ways to place it.

From the chat card:

1. Tap Allow if prompted.
2. Choose a size: Small, Wide, Tall, or Large.
3. Tap Add to home screen.
4. Confirm the prompt from your launcher.

From the home screen:

1. Touch and hold an empty area, then tap Widgets.
2. Find Claude and select Widget in the size you want.
3. Choose the specific widget from the list.

Widgets work with your default home screen app. They are not designed for the lock screen.

![Close-up of an Android phone home screen](https://images.unsplash.com/photo-1556656793-08538906a9f8?auto=format&fit=crop&w=800&q=80)

## Change, update, or fix a widget

Return to the original chat and ask Claude for adjustments. You can also open the widget’s page and use the “Tell Claude what to change” box.

Most changes install automatically. If the widget shows an Update button, the old version keeps running until you tap it. A new version that needs extra permissions will ask first.

If a widget fails to load, look for the “Fix with Claude” option on its page.

You cannot share a finished widget with someone else. They must ask Claude to build their own copy.

## What widgets can and cannot access

A widget waits for your explicit Allow before it uses a connected app, Claude, or an external site. After you approve, it can continue working even while the Claude app is closed.

It normally refreshes every 15 to 60 minutes. Open the Claude app online at least once a week so the widget keeps receiving updates.

Limits apply:

- Most finance, health, and fitness apps are blocked. You can still feed that data through a connector you add yourself, a website, email, or typed text.
- Sites that require an API key are not supported.
- Location is unavailable. Tell Claude your city instead.
- Timers or reminders on the widget do not ring or send notifications.

Text you type or share (up to 500 characters) can go to Claude, a connected app, or an approved site. Avoid entering passwords or verification codes.

Each widget can request answers from Claude up to 30 times per day on each device. After that it displays “Daily limit reached.” Creating or editing a widget also counts against your plan usage. Beyond the plan limit, activity uses usage credits if you have them enabled.

## Manage permissions and delete a widget

Open the widget’s page, tap the menu, then Permissions, and turn off any switch you no longer want. The widget pauses until you allow it again.

To remove the widget from your home screen, long-press it and drag to Remove. This does not delete the underlying widget or stop any scheduled task.

To delete it completely, open its page, tap the menu, and choose Delete widget. This removes the artifact, copies on other devices, and usually its scheduled task. The action cannot be undone.

Data you enter stays on the device and does not sync or appear in backups. Signing out, uninstalling the app, or switching accounts can remove it.

## Practical tips for better widgets

Be specific in your first prompt. Name the data source, the actions, and the layout. For example: “Make a home screen widget that shows my next Google Calendar event, the meeting title, time, and a button that opens the video link. Use a clean blue design.”

Start with a template in Settings > Widgets if you want a quick example.

Connect the apps you need in Claude’s settings before you request the widget. That reduces permission prompts later.

If you also use Gemini’s Create My Widget feature on Pixel phones, compare the two. Claude works on any Android 12+ device and supports more interactive elements on Android. See our guide on [best prompts for Create My Widget on Pixel](/blog/best-prompts-create-my-widget-pixel-gemini/).

Watch the official overview from Anthropic:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_T-8fcJO9K8"
    title="Introducing widgets on Android"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Claude’s custom widget feature turns a plain-language request into a personal home screen tool. It works on Android 12 or later for Pro, Max, and Ultra subscribers, with extra interactive options on Android. Follow the steps above, grant only the permissions you need, and keep an eye on daily request limits. Your home screen can now show exactly the information you care about without opening another app.

## Sources

- Anthropic Help Center: Make your own home screen widgets with Claude for Android
- Anthropic: Make your own phone widgets with Claude
- Official Claude YouTube channel: Introducing widgets on Android
