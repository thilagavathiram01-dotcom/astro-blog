---
title: "How to Use Gemini Helium in GitHub Copilot"
description: "Step-by-step guide to select and use Gemini Helium in GitHub Copilot for agentic coding, tool-assisted workflows, and lower costs on usage-based plans."
pubDate: 2026-12-23T14:00:00
heroImage: "https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Google released Gemini Helium on December 18, 2026 as its new fast model for high-volume workloads. The same day, GitHub made it generally available in Copilot for agentic coding that chains tool calls.

Helium matches the top intelligence score of its predecessor Gemini Hydrogen while using over 40% fewer output tokens at the default thinking level. It scores 55 on the Artificial Analysis Intelligence Index v5.1 at xhigh thinking. Pricing stays at $1.50 per million input tokens and $7.50 per million output tokens with a 1 million token context window.<grok type="render_inline_citation" citation_id="15" />

If you already use Hydrogen in Copilot, switching to Helium often lowers cost and speeds up multi-step tasks. This guide shows exactly how to select it, where it appears, and how to start productive agentic workflows.

## Check Your Plan and Billing

Gemini Helium is available on Copilot Pro, Pro+, Max, Business, and Enterprise plans. It requires usage-based billing. Annual subscriptions that still use premium requests do not include the model.<grok type="render_inline_citation" citation_id="50" />

Business and Enterprise administrators control access through Copilot policy settings. Under default model enablement, new models turn on automatically unless an admin disables the global default or this specific model.

Rollout is gradual. If Helium does not appear in your model picker yet, wait and check again later. Minimum client versions for accurate usage-based billing include VS Code 1.120 and Copilot CLI 1.0.48, though older versions still work.

![Developer workspace with multiple code screens](https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=800&q=80)

## Select Gemini Helium in the Model Picker

Open any supported Copilot surface and locate the model picker. In Visual Studio Code, click the Copilot chat icon, then open the model dropdown at the bottom of the chat panel. Choose Gemini Helium.

You can select it in these places:

- Visual Studio Code and Visual Studio
- Copilot CLI
- Copilot cloud agent
- GitHub Copilot app
- github.com
- GitHub Mobile on iOS and Android
- JetBrains IDEs
- Xcode
- Eclipse
- Copilot SDK

Once selected, the model stays for that session. For agent mode or multi-step tasks, keep Helium active so it can issue sequential tool calls without switching mid-workflow.

If you previously followed our guide on [using Gemini 4 Hydrogen in GitHub Copilot](/blog/how-to-use-gemini-4-hydrogen-in-github-copilot/), the picker location is identical. Helium simply replaces Hydrogen as the recommended fast option for most coding agents.

## Run Agentic Coding Workflows

Helium is built for agentic coding. Give it a clear goal and let it use tools in sequence. It excels at scoped edits, bug fixes, backend pull requests, UI iteration, and codebase investigations.

Start with a concrete prompt in agent mode:

1. Describe the end goal in one sentence.
2. Point to relevant files or test output.
3. Ask it to run tests or commands as needed.
4. Request the smallest change that solves the problem.

Example prompt for a failing test:

"Investigate the failing availability test. Start with the test output and the service file. Explain the root cause, then propose and apply the minimal fix. Run the test again to confirm."

Helium can act as a parallel subagent while a larger model such as Gemini Neon handles planning. In Copilot this shows up as faster turns and fewer unrequested edits. Google reports up to 2x faster coding turns at xhigh thinking and 20-30% lower estimated costs at medium thinking compared with Hydrogen.<grok type="render_inline_citation" citation_id="15" />

![Colorful programming code on a dark screen](https://images.unsplash.com/photo-1791486531215-54a15bf1bc17?auto=format&fit=crop&w=800&q=80)

## Watch a Quick Overview

This short video covers the key points of Gemini Helium and where developers can try it.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/uuG2Jw5yYAg"
    title="Gemini Helium: All You Need to Know"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Best Results

Use Helium for high-volume, tool-heavy work. Reserve larger frontier models for long-horizon research or complex architecture decisions.

- Keep prompts specific about which tools to use (read files, run tests, edit code).
- Monitor token usage in your Copilot dashboard because billing is per token at list price.
- For Business or Enterprise accounts, confirm the model is enabled in policy settings before asking the team to switch.
- Compare a few identical tasks on Helium versus your previous model to measure speed and credit consumption.

On Arena’s Code Arena WebDev leaderboard, Helium climbs 56 points over Hydrogen and becomes the fastest model in the top 10.<grok type="render_inline_citation" citation_id="15" />

![Computer screen showing lines of code in an editor](https://images.unsplash.com/photo-1763568258752-fe55f4ab7267?auto=format&fit=crop&w=800&q=80)

## Conclusion

Gemini Helium brings faster, cheaper agentic coding to GitHub Copilot on the same day Google launched the model. Select it from the model picker on any usage-based plan, then give it clear multi-step goals that involve tools.

Most developers who already run Hydrogen workflows can switch immediately and expect lower token use on similar tasks. Check your plan, pick Helium, and start with a small bug fix or test investigation to see the difference.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) - Google Blog, December 18, 2026
- [Gemini Helium in GitHub Copilot](https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/) - GitHub Changelog, December 18, 2026
- [How we got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) - Google Blog, December 22, 2026
