---
title: "Create Custom Claude Widgets for iPhone & Android"
description: "Step-by-step guide to building custom home screen widgets with Claude on iOS and Android. Requires Pro, Max or Ultra plan."
pubDate: 2026-12-16T12:00:00
heroImage: "https://images.unsplash.com/photo-1510557880182-3d4d3cba35a5?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "android"]
noindex: false
---

Anthropic launched custom home screen widgets in the Claude app on December 14, 2026. You describe what you want in a chat, and Claude builds a personal widget that appears on your iPhone or Android home screen.

These widgets update in the background and can pull data from one connected app or approved websites. They work only on Pro, Max, and Ultra plans.

This guide shows the exact requirements, how to create your first widget, and how to add it on both platforms.

## Requirements before you start

You need the latest Claude app. On iPhone or iPad, the device must run iOS 26.4 or iPadOS 26.4 or later. On Android, you need Android 12 or later plus Android System WebView 140 or later.

Claude produces the best results with the newest Opus or Sonnet model. Free accounts cannot create widgets. Widgets do not work in incognito chats.

Open the Claude app once after updating so your device registers the widget support.

![Person holding a smartphone showing home screen app icons](https://images.unsplash.com/photo-1598327105666-5b89351aff97?auto=format&fit=crop&w=800&q=80)

## Create your first widget

Start a normal chat in the Claude app. Type a clear request. Examples from Anthropic include:

- Make me a Home Screen widget with my next meeting, what I need to know for it, and a button to join.
- Make me a Home Screen widget that counts down to our January 14 launch and lists what's left: QA, the pricing page, and the press kit.
- Make me a home screen widget that tracks my water.

You can also open Settings > Widgets and pick a template to start.

Claude generates the widget and shows a preview card in the chat. Tap Allow if it requests permission to access a connected app, location, or website. Grant only the access you need.

To refine it, reply in the same chat. Say "Set the goal to 10" or "Change the color to blue." You can also open the widget in Artifacts and edit it there.

## Add the widget on iPhone or iPad

1. Open the Claude app once so the device receives the widget.
2. Touch and hold an empty area on the Home Screen until the icons jiggle.
3. Tap Edit in the top-left corner.
4. Tap Add Widget.
5. Select Claude.
6. Swipe to the Widgets size you want and tap Add Widget.
7. In the sheet that appears, tap Choose and select your widget.
8. Tap outside the sheet to finish.

A small widget can also appear in StandBy, CarPlay, or on an iPad Lock Screen. The extra-large size requires iOS 27.

If your phone requires Face ID or Touch ID to open the Claude app, iOS may hide the widgets until you unlock it.

## Add the widget on Android

The fastest way is from the chat:

1. On the widget card, tap Allow if prompted.
2. Choose a size.
3. Tap Add to home screen.
4. Confirm the placement when your launcher asks.

You can also add it manually:

1. Touch and hold an empty spot on the home screen.
2. Tap Widgets.
3. Find Claude and select Widget in the size you need.
4. Choose your widget from the list.

Android widgets support scrolling lists, direct text input, and color matching to your wallpaper. They work only in the default home app and are not designed for the lock screen.

![Modern smartphone displaying colorful app icons and widgets](https://images.unsplash.com/photo-1758770478125-4850521fd941?auto=format&fit=crop&w=800&q=80)

## What the widget can access

Each widget can use one connected app or websites you approve. Connected apps stay off by default. Turn them on in Claude settings or mention them with @ in the chat.

Widgets refresh automatically. Anthropic states they typically update every 15 to 60 minutes. If you do not open the connected app for seven days, the widget pauses until you open it again.

Data you enter stays on your device. The widget can send updates to Claude, a connected app, or an approved site.

## Tips for better results

Start simple. A countdown or checklist needs no connectors and works immediately. Once that succeeds, add one read-only connector such as your calendar.

Describe the outcome and layout. "Medium widget showing next three calendar events with times" produces clearer results than a vague request.

Use the newest Opus or Sonnet model. Older models generate less reliable layouts.

Test on both platforms if you switch devices. Android supports more interactive elements such as scrolling lists.

If a widget fails to load, look for the "Fix with Claude" option or reply in the original chat.

## Limits to know

Widgets are in beta. They count toward your plan's usage. You cannot create them on the free plan.

They do not appear on the lock screen on Android. Extra-large sizes on iPhone require iOS 27.

Google has announced similar custom widget tools for Pixel devices on Android 17, but Claude works across more Android versions today.

For related Claude features on other platforms, see our guide to [accessing Claude Opus 5.5 in Google Antigravity](/blog/access-claude-opus-5-5-google-antigravity/).

## Watch the official walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_T-8fcJO9K8"
    title="Introducing widgets on Android"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Custom Claude widgets let you place the exact information you need on your home screen without building an app or waiting for a developer. Describe the widget, approve any access, and add it in under a minute on both iPhone and Android.

Start with a simple tracker or countdown today. Once it works, connect one app and expand from there.

## Sources

- Anthropic: Make your own phone widgets with Claude — https://claude.com/resources/articles/make-widgets
- Claude Help Center: Make your own Home Screen widgets with Claude for iOS — https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios
- Claude Help Center: Make your own home screen widgets with Claude for Android — https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android
