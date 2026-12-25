---
title: "How to Use the Antigravity Holiday Gemini Quota Reset"
description: "Google reset Gemini quotas in Antigravity on Dec 24, 2026 as a holiday gift. Learn how to check the extra capacity and keep your weekly refresh schedule."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "developer"]
noindex: false
---

Google Antigravity gave every user a fresh Gemini quota on Christmas Eve. Varun Mohan, who leads the product at Google DeepMind, posted the news on December 24, 2026. The reset acts as a holiday gift. It leaves your existing weekly refresh date unchanged.

If your quota was due to reset in a few days, that scheduled refresh still happens on time. You receive the extra capacity now and keep the original weekly clock. The change applies across Free, Google AI Pro, and Ultra plans.

This guide shows what the holiday reset covers, how to confirm it in the app, and how to use the extra capacity for coding tasks.

## What the December 24 Quota Reset Covers

Mohan announced the reset on X with the message: “Santa is in town with gifts, resetting Gemini quota on Antigravity.” He noted that the team changed the reset system so the weekly refresh time stays the same. Resets should only be positive.

Antigravity meters usage by compute work rather than raw prompt count. Free and Google AI Plus users refresh weekly. Pro and Ultra users refresh every five hours until they hit a broader weekly limit. One-off resets like this one refill the current window for everyone.

The holiday reset is separate from earlier December resets on December 1 and December 5. It does not affect Gemini app limits or the Gemini API. Only Antigravity and Antigravity CLI share this quota pool.

![Person coding on a laptop at night with city lights in the background](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## How to Check the Reset in the App

1. Open the Antigravity desktop app on macOS or Windows, or visit antigravity.google.com in a browser.
2. Sign in with the same Google account you use for Antigravity.
3. Look for a Santa hat icon in the top-left corner of the prompt box. Tapping it shows a holiday card that confirms the reset.
4. Open Settings and check the Usage or model selector panel. The remaining quota should reflect a full or near-full allotment for your plan.
5. If you use the CLI, run the usage command to see current limits. The display updates after the reset posts.

The Santa hat appears once the reset reaches your account. Rollout can take a short time across regions.

## Step-by-Step: Use the Extra Capacity

1. Start a new conversation or resume an existing project. Select a Gemini model from the picker. Helium works well for high-volume tasks; Neon or Carbon suit longer reasoning.
2. Describe a coding task in plain language. Include file references or drag relevant files into the composer if the UI supports it.
3. Let the agent plan and execute. Monitor the Overview panel for artifacts, terminal output, and browser checks.
4. If you hit a temporary limit mid-session, wait for the five-hour window on Pro or Ultra, or continue after the weekly refresh on Free.
5. Review generated code in the editor or Review Changes panel before committing. The extra quota gives room for multiple iterations on the same task.

For multi-agent work, try the /swarm command if available on your account. Parallel workers consume more quota, so the holiday refill helps larger experiments.

## Tips for the Holiday Window

Check your next scheduled refresh in Settings. The holiday reset does not move that date. Use the extra capacity for tasks you postponed earlier in the week.

Pair the reset with remote agents if you have Pro or Ultra. Cloud sessions continue even when you close the laptop. Store API keys as network secrets rather than pasting them into prompts.

Earlier coverage of the December 5 reset and remote agent upgrades appears in our guide on [Google Antigravity reaching 5 million users](/blog/google-antigravity-5-million-users-remote-agents-guide/). The same quota pool applies here.

![Laptop screen showing lines of code next to a plant](https://images.unsplash.com/photo-1618477388954-7852f32655ec?auto=format&fit=crop&w=800&q=80)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/SVCBA-pBgt0"
    title="Welcome to Google Antigravity"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The December 24 reset gives every Antigravity user additional Gemini capacity without shifting their weekly schedule. Open the app, confirm the Santa hat or usage numbers, and start a task you wanted to finish before the holidays. The extra room lasts until your next normal refresh.

Test a small repository change or a multi-file refactor while the reset is fresh. The same agent tools, model selector, and remote options remain available.

## Sources

- [Varun Mohan announcement on X](https://x.com/_mohansolo/status/2136233307503525904) — December 24, 2026
- [Google Antigravity resets Gemini quota as holiday surprise](https://9to5google.com/2026/12/24/google-antigravity-holiday-quota-reset/) — 9to5Google, December 24, 2026
- [Gemini & Antigravity Reset History](https://geminireset.com/) — tracked announcements
- [Google Antigravity product overview](https://antigravity.google/) — Google
