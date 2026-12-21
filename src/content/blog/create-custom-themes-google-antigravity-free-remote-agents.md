---
title: "Create Custom Themes in Google Antigravity with Free Remote Agents"
description: "Use the /theme command in Antigravity 2.42.0 to build custom UI themes, and run Remote Agents on the free tier for cloud coding."
pubDate: 2026-12-21T15:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "ai"]
noindex: false
---

Google Antigravity 2.42.0 adds a /theme slash command that lets the agent build, preview, and package custom UI themes as plugins. At the same time, Remote Agents are now available on every individual plan, including the free tier.

This update makes the agent-first desktop app and CLI more personal and more flexible. You can style the Home and Chat views with animated wallpapers, then hand long-running coding tasks to a Google-managed cloud environment that keeps working after you close the laptop.

![Developer coding on a laptop with code on screen](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## What changed in Antigravity 2.42.0

The desktop app (version 2.42.0 or later) loads custom UI themes from global plugins stored under ~/.gemini/config/plugins/. Each theme plugin can include light and dark color palettes, Prism syntax highlighting overrides, and optional wallpapers for the Home and Chat views. Wallpapers support SVG, WebP, PNG, and JPEG files placed in the plugin’s assets folder.

The CLI (version 1.6.1 or later) supports a similar /theme command for terminal color schemes. It can import Base16, Ghostty, Windows Terminal, and iTerm2 themes, or generate native JSON schemes.

Remote Agents previously required a paid Google AI Pro or Ultra plan. Official documentation now lists them as available on all individual plans: Free, Google AI Plus, Google AI Pro, and Google AI Ultra for personal Google Accounts. You can start a remote project linked to a Google Drive folder or GitHub repository. The cloud environment continues running when your computer is off, and you can control it from antigravity.google.com/remote on a phone or browser.

Google also noted that the Helium model in Antigravity consumes up to 30% less quota per task and has a 40% lower cancellation rate than Hydrogen.

## How to create a custom theme with /theme

Update the Antigravity App to version 2.42.0 or later from antigravity.google. Sign in with your Google account.

Open a chat and type /theme followed by a description. Specify the mood, color palette, light or dark mode, and whether you want wallpapers for Home, Chat, or both.

Example prompts from the official docs include:

- Create a cozy rainy-night dark theme inspired by midnight Kyoto shrines, with warm amber lantern accents, soft sakura highlights, and a CSS-animated SVG wallpaper of falling rain, puddle ripples, flickering lanterns, and drifting petals for Home and Chat while keeping the reading column clear.

- Design a deep-sea bioluminescent dark theme with aqua, coral-pink, and violet accents and a CSS-animated SVG wallpaper of glowing swimming jellyfish, swaying caustic rays, and drifting marine snow for Home and Chat, keeping the reading column clear and legible.

The agent scaffolds the plugin files, shows a preview, and packages everything. After it finishes, click the plugin link in chat or open Plugins > Installed, then click Apply on the theme card under Themes.

You can switch back to Default or other presets anytime under Settings > Appearance > Preset. To edit later, run /theme again with adjustment instructions or edit the JSONC files directly. Antigravity reloads plugin updates automatically.

Themes created this way are standard global plugins, so you can share the plugin folder with teammates.

## How to start a Remote Agent on the free tier

Sign in with a personal Google Account on any individual plan. No paid subscription is required.

In the Antigravity App, create a new remote project and attach a Google Drive folder or GitHub repository. On the web, go to antigravity.google.com, sign in, and start a remote session. From the CLI, use the appropriate remote-agent flag after confirming your plan supports it.

The agent runs in an isolated Google-managed cloud environment. It keeps working on long-running tasks such as refactors, test generation, or documentation even if you close the laptop, lose network, or switch devices. Check progress or approve permissions from your phone via the browser.

Note that scheduled cloud Automations still require a paid plan (Google AI Pro, Ultra, or eligible business plans). Basic Remote Agent sessions do not.

For more details on earlier Remote Agent workflows, see the existing guide on [how to use Remote Agents in Google Antigravity](/blog/how-to-use-remote-agents-google-antigravity/).

![Server racks in a data center](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

## Practical tips for themes and remote sessions

Start with one of the official example prompts if you want animated wallpapers. The reading column stays clear so code remains legible.

Test contrast and syntax highlighting after applying a theme. You can ask /theme to adjust colors or WCAG contrast in a follow-up message.

For Remote Agents, attach a GitHub repo for code tasks so changes can be committed and reviewed. Use a Drive folder for document or data work. Monitor quota usage, especially on the free tier, since Helium is more efficient but limits still apply.

Keep the desktop app updated. Theme plugins require 2.42.0 or later. Remote Agents work across the app, CLI, and web for eligible accounts.

## Conclusion

Antigravity 2.42.0 turns theme creation into a prompt-driven agent task and opens Remote Agents to free users. You can now generate shareable custom UI plugins with wallpapers and run cloud coding sessions that survive laptop sleep.

Update the app, try /theme with a clear description of mood and palette, then start a remote project on any individual plan. The combination makes the platform more personal and more usable for long-horizon work.

### Sources

- Google Antigravity Docs: Custom themes (https://antigravity.google/docs/themes/)
- Google Antigravity Docs: Remote Agents (https://antigravity.google/docs/remote-agents/)
- 9to5Google coverage of the 2.42.0 release

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_YIAcXZg9Yk"
    title="Remote Agents in Google Antigravity"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
