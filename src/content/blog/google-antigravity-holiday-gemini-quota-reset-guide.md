---
title: "Google Antigravity Holiday Gemini Quota Reset Guide"
description: "Google reset Gemini quotas in Antigravity on Dec 24, 2026 as a holiday gift. Learn how the weekly refresh stays unchanged and how to check your usage."
pubDate: 2026-12-26T14:00:00
heroImage: "https://images.unsplash.com/photo-1765805912939-a961dabd3bf3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google", "developer"]
noindex: false
---

Google Antigravity users received a Christmas Eve gift on December 24, 2026. The team reset Gemini quotas across the platform so developers could keep building over the holidays without waiting for their next regular refresh.

Antigravity head Varun Mohan announced the reset on X, noting that Santa was “resetting Gemini quota on Antigravity.” The official Antigravity account followed with a short video confirming a holiday surprise waited in the app. The key detail was the change to the reset system itself.

## What the holiday quota reset actually does

The reset restores used Gemini quota for eligible Antigravity accounts. It applies to the Gemini models available in the Antigravity app, CLI, and related surfaces. Google has not published the exact amount restored or the full list of plans that receive it. What the team did publish is the change in how resets interact with the normal schedule.

Mohan wrote: “We’ve changed the reset system so your weekly refresh time is unchanged. So if your quota was supposed to reset in a couple days, it still will. Resets should only be positive.”

In practice this means the holiday gift is additive. A user whose weekly window was set to refresh two days later still receives that scheduled refresh on the original date. The bonus does not push the cycle forward. Previous one-time resets sometimes shifted the weekly timer; this one does not.

![Developer coding on a laptop at night with city lights in the background](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## How to spot the reset in the app

Once the reset reaches your account, a small Santa hat appears in the top-left corner of the Antigravity prompt box. Tapping or clicking the hat opens a holiday card that reads “holiday reset, on us.” The visual is temporary and only shows after the backend has applied the reset to that specific account.

The rollout was not instantaneous for every user. Some accounts saw the hat and the refreshed quota within minutes; others waited longer as the change propagated. If you opened the app shortly after the announcement and still saw your previous remaining percentage, that did not mean you were excluded. Check again after a few hours.

The same indication is not present in the CLI. Command-line users can confirm the reset by running the usage command and comparing the remaining percentage and reset timestamp with what they saw before December 24.

## Step-by-step: check your current quota and reset times

Google documents several places to view remaining quota. Use the method that matches the surface you work in.

1. Desktop or web app: Open Settings, then Usage. You will see per-model-group quota cards, remaining percentages, and reset timers. You can also open the model selector and choose View Usage for a quick look inside a conversation.

2. Antigravity CLI: Type `/usage` (or the alias `/quota`) inside an interactive session, or run `agy usage` from the shell. Both print remaining weekly and five-hour limits along with the exact reset timestamp. Add `--json` if you need machine-readable output.

3. IDE extensions: In VS Code, Visual Studio, or Eclipse, open the model selector and choose View Usage. JetBrains, Android Studio, Zed, and Xcode users can type `/usage` in the chat panel.

4. Mobile app: Open Settings, then Usage. Eligible personal accounts also see their active plan on the Plan card. Note that the native Android and iOS apps were released earlier in December and remain limited in some regions.

After you note the current reset time, compare it with any screenshot or memory of the timer before the holiday announcement. If the weekly refresh date stayed the same, the system change worked as described.

![Multiple computer screens showing code in a neon-lit developer workspace](https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=800&q=80)

## How quotas differ by plan

Quota behavior depends on your plan. Free and Google AI Plus accounts receive a weekly rate limit. Google AI Pro refreshes every five hours up to a higher weekly limit. Ultra plans (the $100 and $200 tiers) refresh every five hours with higher token multiples relative to Pro. Exact remaining amounts appear only in your account’s Usage view; Google does not publish fixed token numbers for each tier in public documentation.

The holiday reset applies to Gemini model groups inside Antigravity. It does not reset quotas in the Gemini app, Gemini API, or Google AI Studio. Those products keep their own independent limits and refresh schedules.

Paid Pro and Ultra users who have enabled AI credit overages should review that setting after the reset. Once free quota is restored, leaving overages enabled can still draw from purchased credits if you continue heavy use. Turning overages off temporarily avoids unexpected credit spend while the gift quota is available.

## Tips for using the extra quota

Treat the restored allowance as temporary headroom rather than a permanent increase. The weekly timer continues on its original schedule, so any quota you do not use before the next regular refresh simply expires under the normal rules.

If you run long agent sessions or parallel subagents, check the five-hour window as well as the weekly cap. The holiday reset primarily affects the longer window; the shorter rolling window still advances based on first use.

CLI users who rely on status-line tools or scripts can re-query `agy usage` after the reset to update any local dashboards. The backend change does not require a client update, but the Santa hat and the refreshed numbers only appear after the account-level update lands.

If you also use the new Antigravity mobile app, the same Usage screen is available on Android and iOS for eligible accounts. See the earlier guide on [how to use the Google Antigravity mobile app](/blog/how-to-use-google-antigravity-mobile-app/) for setup steps and current regional availability.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/djXOuzD8-kI"
    title="Antigravity Christmas quota reset explained"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The December 24, 2026 holiday quota reset gave Antigravity users extra Gemini capacity over the break while preserving each account’s existing weekly refresh date. Look for the Santa hat in the prompt box, open Settings > Usage or run `/usage` in the CLI, and confirm your original timer is unchanged. The gift is additive by design, so you can keep building without shifting the cycle you already planned around.

## Sources

- Varun Mohan announcement on X, December 24, 2026: Santa is in town with gifts, resetting Gemini quota on Antigravity
- Google Antigravity official post, December 24, 2026: A holiday surprise is waiting in the Antigravity app
- Google Antigravity plans documentation: Check your usage and quota
- Google Antigravity CLI documentation: Model quotas (/usage)
- 9to5Google coverage, December 24, 2026
