---
title: "How to Switch Antigravity Desktop to 30 Languages"
description: "Guide to auto-match or manually switch Google Antigravity desktop app UI to 30 languages including Chinese, Japanese, Spanish, and Hindi."
pubDate: 2026-12-27T09:00:00
heroImage: "https://images.unsplash.com/photo-1770723965117-cffbc9e307a2?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "ai"]
noindex: false
---

Google Antigravity now ships with a localized interface in 30 languages. The desktop app checks your operating system language on startup and switches the menus, buttons, and prompts automatically.

This update arrived on December 25, 2026, as part of desktop versions 2.43.0 and 2.43.1. It removes the need for community language packs that developers previously used for non-English interfaces.

![Earth from space showing continents](https://images.unsplash.com/photo-1770723965117-cffbc9e307a2?auto=format&fit=crop&w=800&q=80)

## Automatic system language matching

When you launch the updated Antigravity desktop app, it reads the locale set in your operating system. If that language is among the 30 supported ones, the entire UI updates to match before the main window appears.

Supported languages named in the announcement include Japanese, Korean, Spanish, Portuguese, Simplified Chinese, Traditional Chinese, French, German, Hindi, and Vietnamese. The full set of 30 covers major developer markets worldwide.

No extra steps are required for matching. Update the app, restart it once, and the interface follows your system language. Code editors, terminals, and AI response text stay in the language you use for prompts.

## Manual language switch without restart

You can override the automatic match at any time. Open Settings, go to Appearance, and select Language. The change applies immediately. You do not need to close and reopen the app.

Version 2.43.1, released December 24, fixes a bug that hid the Language menu for some returning signed-in users. If the option is missing after the update, sign out and sign back in, or confirm you are on 2.43.1 or later.

This manual control helps teams that share machines or developers who prefer a different language from the OS default for agent workflows.

![Developer workspace with multiple monitors](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## What is translated and what is not

Localization covers menus, settings labels, model selectors, and agent prompt placeholders. Community reports for Simplified Chinese note roughly 97.9 percent of UI strings translated in early packs.

Source code, file contents, terminal output, and the AI agent's actual replies remain untranslated. The model responds in the language of your prompt. This keeps code and logs readable while the surrounding interface feels native.

Official Chinese support arrived 217 days after the standalone desktop launch on May 19. Earlier unofficial packs are no longer needed once you update to the current release.

## Tips for multilingual teams and setups

- Update to v2.43.1 or later so the Language menu is visible for all signed-in accounts.
- Set the OS language first if you want automatic matching on every launch across devices.
- Switch languages mid-session when reviewing work from teammates who prefer a different UI locale.
- Pair the localized desktop app with the mobile app for the same account. The mobile experience follows similar patterns for remote agents.

For model selection across languages, see the existing guide on [Access Claude Opus 5.5 in Google Antigravity](/blog/access-claude-opus-5-5-google-antigravity/). The model picker remains available regardless of the UI language.

## Conclusion

Antigravity's 30-language desktop localization makes the agent workspace usable for developers outside English-first markets. The app matches your system language on launch and lets you switch manually under Settings > Appearance > Language without a restart. Update to the latest version, confirm the menu appears, and work in the interface language that matches your daily tools.

## Sources

- [Official announcement](https://x.com/antigravity/status/2136339492994711864) — Google Antigravity on X, December 25, 2026
- [Product changelog](https://antigravity.google) — Google Antigravity
- Community coverage of v2.43.0/2.43.1 rollout and Chinese pack coverage

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/6C0FjHoN3qE"
    title="Google Antigravity 2.0 Beginner's Guide"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
