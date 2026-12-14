---
title: "How to Use Google AI Ultra in Coding Agents"
description: "Step-by-step guide to connect your personal Google AI Ultra plan to OpenCode, Amp, and other agents for Gemini 4 access in the pilot."
pubDate: 2026-12-14T22:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer", "google", "ai"]
noindex: false
---

Google AI Ultra subscribers can now run Gemini 4 models inside third-party coding agents. The pilot, announced on December 9, 2026, gives a separate monthly allowance for tools such as OpenCode, Amp, and Pi. It runs through January 9, 2027, and leaves your main Antigravity and Gemini app limits untouched.<grok type="render_inline_citation" citation_id="40" />

This guide shows exactly how to connect your plan, which models you unlock, who qualifies, and the practical limits to watch. For more on Gemini 4 in developer workflows, see our [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## What the pilot covers

The pilot lets personal Google AI Ultra subscribers sign in with their plan instead of a Gemini API key. Eligible apps are Amp, fx from Vercel, Hermes Agent, omp, OpenClaw, OpenCode, and Pi. Once connected, you get inference access to four models:

- Gemini 4 Neon for deep reasoning and end-to-end task completion.
- Gemini 4 Carbon for the hardest long-horizon projects and complex research.
- Gemini 4 Hydrogen for fast everyday coding and agentic work.
- Gemini 3.5 Flash-Lite for low-latency background tasks.

The allowance is pooled across all seven apps and is separate from your existing usage in Google Antigravity, the Gemini app, and Google AI Studio. Google has not published the exact size of the third-party bucket. If you exhaust it, you can still fall back to a Gemini API key and claim the monthly API credits included with Ultra.<grok type="render_inline_citation" citation_id="50" />

![Developer working at a multi-monitor coding workstation at night](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Who can use it

Eligibility is limited during the pilot. You need a personal Google Account ending in @gmail.com that holds an individual Google AI Ultra subscription or that belongs to the paying manager of a family plan. Shared family group members do not qualify. Google AI Pro, Google AI Plus, Workspace, Education, and Ultra for Business accounts are also excluded.

Availability is global in regions where both Google AI Ultra and the Gemini API are supported. The connection grants only inference permissions. It does not open access to Gmail, Drive, Chat, Gemini app history, billing, or your API keys.

For commercial or confidential code, Google recommends using a paid Gemini API key instead. Prompts and code sent through the pilot may fall under unpaid-services terms and can be used to improve models.

## Step-by-step: connect your Ultra plan

The process is the same across the listed agents.

1. Open the coding agent and go to its model provider or settings menu.
2. Select the option labeled Google AI Ultra plan (some CLI tools call it Sign in with Google or Continue with Google).
3. Your system browser opens. Choose the personal Google Account linked to your Ultra subscription.
4. Review the consent screen. Confirm that it shows the partner app’s name, then click Connect.
5. Return to the agent. Choose one of the four Gemini models (Neon, Carbon, Hydrogen, or Flash-Lite).
6. Start a session. The agent now routes inference requests through your Ultra plan.

You can disconnect at any time from the agent’s settings or from your Google Account connections page. Access may require renewal every seven days in some tools.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Pa6kHQ3jR4M"
    title="Gemini 4 in Third-Party Coding Agents: Google AI Ultra Pilot"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Choosing the right model

Pick the model that matches the task:

- Use Gemini 4 Neon when you need strong reasoning on software engineering or knowledge work without waiting for slower systems.
- Switch to Gemini 4 Carbon for deep debugging, multi-step research, or projects that span many files and long context.
- Choose Gemini 4 Hydrogen for interactive coding sessions where speed matters more than maximum capability.
- Reserve Gemini 3.5 Flash-Lite for quick searches, summarization, or lightweight background jobs that should not burn the allowance quickly.

Larger models consume the shared monthly allowance faster. Google notes that Antigravity still offers the highest weekly limits and deepest integration for heavy daily coding.

![Laptop and phone on a desk with coding software visible](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Practical tips and caveats

Test the connection on a side project first. Because the third-party allowance size is unpublished, monitor usage carefully. Some early reports indicate the bucket can be exhausted in a single focused evening of heavy agent use.

Do not route proprietary or client code through the pilot if data retention is a concern. The connection is officially supported only for the listed apps via their built-in Ultra option. Unofficial plugins or reusing an Antigravity login violate terms.

If the pilot ends on January 9, 2027, or if Google extends it, check the official AI Studio documentation for updates. In the meantime, keep a Gemini API key ready as a fallback. You can also claim the monthly API credits that come with your Ultra plan inside Google AI Studio.

For Android-focused agent work, the same Gemini 4 models are available through other Google pathways, but this pilot specifically targets the seven listed coding agents.

## Conclusion

The Google AI Ultra pilot gives personal subscribers a clean way to try Gemini 4 inside OpenCode, Amp, Hermes Agent, and the other eligible tools without touching main plan limits. Connect in a few steps, choose the model that fits the job, and treat the separate allowance as a limited trial pool. For the heaviest workflows, Antigravity remains the primary home. Stay aware of the January 9, 2027 cutoff and the data terms before you send production code.

## Sources

- Google Blog: Try your Google AI Ultra plan in eligible coding agents (December 9, 2026)
- Google AI Studio documentation on available regions and plan connections
- Partner app sites for Amp, OpenCode, Pi, and the other listed agents
