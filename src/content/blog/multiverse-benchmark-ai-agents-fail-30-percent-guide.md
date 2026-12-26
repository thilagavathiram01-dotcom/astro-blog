---
title: "MultiVerse Benchmark: Why AI Agents Fail 30% of Tasks"
description: "Google DeepMind's MultiVerse shows top AI agents complete only 70% of everyday tasks across 35 services. Key findings for developers."
pubDate: 2026-12-26T14:00:00
heroImage: "https://images.unsplash.com/photo-1763568258557-515962e11f38?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "ai-tools", "tutorials"]
noindex: false
---

Google DeepMind's new MultiVerse benchmark tests how well AI agents handle real-world tasks that span multiple services. The results show clear limits: the strongest combination reaches only a 70.0% mean success rate.

This matters because users now delegate multi-step work involving email, chat, calendars, and other apps to agents. When an agent fails nearly one-third of the time, the gap between demo and production becomes obvious.

![Laptop screen showing lines of code next to a coffee mug](https://images.unsplash.com/photo-1763568258557-515962e11f38?auto=format&fit=crop&w=800&q=80)

## What MultiVerse Actually Tests

MultiVerse is a tool-use benchmark from researchers at Google DeepMind, Google, University College London, Tel Aviv University, and MLCommons. It runs inside a self-contained sandbox that simulates 35 real-world services.

These services include Gmail, Slack, WhatsApp, Instagram, Spotify, Google Calendar, Drive, Stripe, Salesforce, and others. Agents call 809 tools built from the services' documentation. Each task starts with the same database state, so results stay comparable across runs.

The benchmark includes four settings:

- Single-turn execution (ST): one user request the agent completes with tools.
- Instruction-following (IF): single-turn tasks plus developer instructions the agent must also obey.
- Multi-turn clarification (MT): the agent must seek missing information from a reticent user simulator.
- Multi-turn with instructions (MTIF): both clarification and behavioral constraints.

The public validation set holds 400 tasks. A hidden test set is held by MLCommons to prevent training-data leakage. The design separates agent failures from errors caused by the infrastructure, harness, user simulator, or verifier.

## Key Results From the Benchmark

Researchers evaluated 12 models—nine proprietary and three open-weight—under five harnesses. A harness is the software layer that connects a model to tools, manages context, and runs the agent loop. The harnesses tested were a bare loop plus four end-user options: Hermes, OpenCode, OpenHands, and OpenClaw.

The strongest model-harness pair was GPT-6 Astra with OpenHands, which reached a mean success rate of 70.0%. The strongest open-weight result was 52.4% (Kimi K3 with OpenClaw). Open-weight models trailed the top proprietary result by at least 17.6 points.

No single harness performed best across all models. A harness that improved one model could reduce performance for another. On average, the end-user harnesses scored nearly the same as the bare harness.

![Abstract digital code and glitch texture representing complex agent workflows](https://images.unsplash.com/photo-1765445665883-085301570c87?auto=format&fit=crop&w=800&q=80)

## Why Agents Fail on Ordinary Tasks

The most striking finding appears in multi-turn settings. In 29.5% of attempts, agents finished without asking the simulated user for information they needed. Only a small fraction of those non-asking attempts succeeded.

One example task involves rescheduling a dinner via email when the new time does not appear in the inbox or calendar. A careful agent asks the user. Many instead default to the time from a recurring calendar event and fail the task.

Instruction-following also varies. Agents sometimes meet the outcome requirements yet violate the added behavioral constraints. The paper notes that these weaknesses differ across constraints and models.

These patterns point to judgment gaps rather than pure tool-calling errors. Agents can call the right tools yet still make the wrong decision when information is incomplete.

## What This Means for Developers

If you build agents that act across services, MultiVerse offers a practical signal. Success rates near 70% on the strongest setups show that reliability still requires human oversight for many everyday workflows.

Developers can use the public validation set and evaluation code from the official GitHub repository to test their own agents or harness changes. Because the sandbox is self-contained, runs stay reproducible and free of external account risks.

The results also highlight the value of prompting agents to ask clarifying questions when key details are missing. Pairing models with different harnesses can shift outcomes, so testing multiple combinations is useful.

For related agent work on browser and computer-use tasks, see our guide on [running browser tasks with the Agents API computer use](/blog/agents-api-computer-use-browser-tasks/).

## Practical Tips for More Reliable Agents

Start by measuring your agent on tasks that require clarification. Track how often it asks versus assumes. Small prompt changes that encourage seeking missing information can close part of the gap shown in MultiVerse.

Test under more than one harness. The benchmark shows that harness effects are model-specific, so a change that helps one model may not transfer.

Keep the evaluation trustworthy. Separate agent mistakes from infrastructure or verifier issues, as MultiVerse does. This makes improvements clearer.

Finally, treat 70% as a current ceiling on these multi-service tasks rather than a permanent limit. The open evaluation framework lets teams iterate on both models and the surrounding harness.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/5WjbWLH5qW4"
    title="MultiVerse: LLM Agents Skip Asking Users for Info"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

MultiVerse provides a clearer picture of where AI agents succeed and where they still fall short on everyday multi-service work. The top result of 70.0% and the frequent failure to ask for needed information highlight specific areas for improvement.

Teams building production agents can use the public data, evaluation code, and these findings to measure progress more reliably. Better clarification behavior and harness-aware testing are practical next steps.

## Sources

- Google DeepMind MultiVerse paper on arXiv (2611.37957)
- Official MultiVerse GitHub repository and Hugging Face dataset
- Project documentation and leaderboard details from the research team
