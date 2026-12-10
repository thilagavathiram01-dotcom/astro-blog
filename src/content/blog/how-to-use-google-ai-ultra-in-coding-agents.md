---
title: "How to Use Google AI Ultra in Coding Agents"
description: "Connect your Google AI Ultra plan to Amp, OpenCode, Pi and more. Use Gemini 4 Neon, Carbon and Hydrogen with a separate monthly allowance."
pubDate: 2026-12-10T23:00:00
heroImage: "https://images.unsplash.com/photo-1774901128276-1eab48f1fb9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Google AI Ultra subscribers can now run Gemini 4 models inside third-party coding agents. The 30-day pilot started on 9 December 2026 and runs through 9 January 2027. It gives you a separate monthly allowance that does not touch your limits in Google Antigravity, the Gemini app, or Google AI Studio.

You connect your personal Ultra plan directly inside the agent. The connection is inference-only. It does not open your Gmail, Drive, Chat, or API keys.

## Who can use the pilot

Only individual Google AI Ultra subscribers and family plan managers on a personal @gmail.com account qualify. Shared family members, Google AI Pro, Plus, Workspace, Education, and Ultra for Business accounts are excluded during the pilot.

Check the official list of available regions on the Gemini API docs. The feature works only where both Google AI Ultra and the Gemini API are supported.

For commercial or work code, or if you are on another plan, use a paid Gemini API key instead.

![Computer screen showing code and terminal output](https://images.unsplash.com/photo-1774901128276-1eab48f1fb9c?auto=format&fit=crop&w=800&q=80)

## Eligible coding agents

Google lists seven agents at launch:

- Amp
- fx from Vercel
- Hermes Agent
- omp
- OpenClaw
- OpenCode
- Pi

Supported apps, models, and limits can change. Always confirm the current list on the official Google post or the AI Studio docs page for Google AI plan in other apps.

## How to connect your Ultra plan

The flow is the same in every eligible agent.

1. Open the agent’s model provider or settings menu.
2. Select **Google AI Ultra plan**. Some terminal tools call it “Sign in with Google (AI Ultra)” or “Continue with Google.”
3. Your system browser opens. Choose the personal Google Account that holds the Ultra subscription.
4. Confirm the consent screen shows the partner app’s name and logo, then click **Connect**.
5. Return to the agent and pick a Gemini 4 model.

You can disconnect any time in the agent’s settings or in your Google Account connections page. On a remote machine or container, run the sign-in step on that same machine.

The connection grants only inference permissions. Prompts and responses may still be used to improve Google products under the unpaid-services terms, so avoid pasting proprietary client code.

## Available Gemini models

Connecting unlocks four models:

- **Gemini 4 Neon**: Deep reasoning with fast end-to-end completion for software engineering, knowledge work, and science.
- **Gemini 4 Carbon**: The strongest reasoning model for long-horizon projects, deep debugging, and complex research.
- **Gemini 4 Hydrogen**: Speed and efficiency for everyday interactive coding and agent workflows.
- **Gemini 3.5 Flash-Lite**: Low-latency option for fast searches and lightweight background tasks.

Pick the model that matches the task. Use Neon or Carbon for hard multi-step work and Hydrogen or Flash-Lite for quicker turns.

If you exhaust the monthly third-party allowance, you can still fall back to a Gemini API key and claim the monthly API credits included in your Ultra plan.

## Practical tips for better results

Start with a clear goal and success criteria before you hand the agent a large task. Gemini 4 models run longer autonomous sessions when the target is explicit.

Provide a verification path. Point the agent at your test suite, ask it to write a check script, or have it capture screenshots for visual work. Concrete pass/fail signals reduce wasted iterations.

For UI or design tasks, drop reference images early. The models handle multimodal input well and can turn those references into concrete style or component guides.

Keep Antigravity as your main workspace for the heaviest daily coding. The third-party allowance is a bonus pool, not a replacement for the highest weekly limits and deepest integration inside Antigravity.

If you already use Gemini 4 inside Antigravity or AI Studio, the same habits apply. See the earlier guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) for alignment, verification, and skill-capture patterns.

![Terminal window with code and test output](https://images.unsplash.com/photo-1774901128275-dcba96786383?auto=format&fit=crop&w=800&q=80)

## What happens after the pilot

The pilot ends on 9 January 2027. Google will use the data from the first month to decide whether to extend it, expand the list of partners, or change eligibility. Supported apps and models may shift.

Watch the official Google blog and the AI Studio documentation for updates. Until then, treat the separate allowance as a temporary way to try Gemini 4 inside the agents you already use.

## Conclusion

If you hold a personal Google AI Ultra plan, you can now run Gemini 4 Neon, Carbon, Hydrogen, and Flash-Lite inside Amp, OpenCode, Pi, and the other listed agents without burning your main Antigravity or Gemini app limits. The connection takes a few clicks and stays inference-only.

Confirm your account type, pick an eligible agent, connect the personal Google Account, and choose the model that fits the job. Start with smaller tasks while you learn how the separate allowance behaves, then move to longer autonomous runs once you have a clear verification loop.

Official details live on the Google blog post from 9 December 2026 and the linked AI Studio docs.

**Sources**

- Google Blog: Try your Google AI Ultra plan in eligible coding agents (9 December 2026)
- Google AI Studio: Google AI plan in other apps documentation
- Eligible regions list for the Gemini API

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/cm4mMwVGdhs"
    title="Deep Dive: Google AI Ultra in OpenCode — Quota, Setup & Catch"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
