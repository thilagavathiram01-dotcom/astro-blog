---
title: "How to Use GPT-5.4 in ChatGPT, API and Codex"
description: "Step-by-step guide to GPT-5.4 Thinking and Pro in ChatGPT, the API, and Codex. Learn computer use, 1M context, tool search, and reasoning levels."
pubDate: 2026-12-04T14:00:00
heroImage: "https://images.unsplash.com/photo-1763568258239-d3b5c95019af?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "chatgpt", "tutorials", "how-to"]
noindex: false
---

OpenAI released GPT-5.4 on 5 March 2026 as its most capable frontier model for professional work. It appears in ChatGPT as GPT-5.4 Thinking, in the API as `gpt-5.4`, and in Codex. A higher-performance variant, GPT-5.4 Pro, is available for the hardest tasks.

The model combines strong coding (building on GPT-5.3-Codex), better reasoning, native computer-use abilities, a 1-million-token context window in the API and Codex, and a new tool-search system that cuts token use. It also reduces factual errors compared with GPT-5.2. This guide shows practical ways to access and use it.

## Access GPT-5.4 in ChatGPT

GPT-5.4 Thinking rolled out to ChatGPT Plus, Team, and Pro users, replacing GPT-5.2 Thinking. Legacy access to GPT-5.2 Thinking remains available for three months under Legacy Models before retirement on 5 June 2026. GPT-5.4 Pro is limited to higher-tier plans.

Open ChatGPT and select the model picker. Choose GPT-5.4 Thinking for most work. For maximum performance on complex multi-step tasks, switch to GPT-5.4 Pro if your plan includes it. The model can show an upfront plan of its thinking so you can adjust course mid-response.

It improves deep web research on specific queries and maintains context better across longer thinking. For spreadsheet or presentation work, try it with the ChatGPT for Excel add-in or the updated spreadsheet and presentation skills available in Codex.

![Person typing code on a laptop](https://images.unsplash.com/photo-1653392110793-3e9fbf6b4d5d?auto=format&fit=crop&w=800&q=80)

## Use GPT-5.4 in the API

In the OpenAI API, call the model as `gpt-5.4` (or `gpt-5.4-pro` for the higher variant). It supports up to 1 million tokens of context, letting agents plan and verify long tasks.

Set reasoning effort with the `reasoning_effort` parameter. Valid levels are none, low, medium, high, and xhigh. Higher effort improves multi-step reliability at the cost of more tokens and latency. Start with medium for balanced work and raise it only when the task needs deeper analysis.

The model is the first general-purpose OpenAI model with native computer-use capabilities in the API. It can write Playwright code, read screenshots, and issue mouse and keyboard actions. Use the updated computer tool. Developers can steer behavior with messages and set custom confirmation policies for different risk levels.

Tool search is another key addition. Instead of sending every tool definition in the prompt, the model receives a lightweight list and looks up definitions only when needed. On 250 MCP Atlas tasks this cut total token usage by 47 percent at the same accuracy. Enable it for large tool ecosystems to keep requests faster and cheaper while preserving cache.

Pricing at launch listed `gpt-5.4` input at $2.50 per million tokens (cached $0.25) and output at $15 per million. Check the current pricing page for updates.

## Computer use and vision features

GPT-5.4 operates computers in two ways: by writing automation code (Playwright and similar) and by issuing direct mouse/keyboard commands from screenshots. On OSWorld-Verified it scored 75.0 percent, exceeding GPT-5.2’s 47.3 percent and reported human performance of 72.4 percent. On WebArena-Verified it reached 67.3 percent with mixed DOM and screenshot interaction.

Visual understanding also improved. An `original` image detail level supports full fidelity up to 10.24 million pixels or a 6,000-pixel maximum dimension. The high detail level now supports larger images as well. These changes improve localization, click accuracy, and document parsing.

For browser-heavy agent work, compare this native capability with the hosted browser approach in the [Agents API computer use guide](/blog/agents-api-computer-use-browser-tasks/).

![AI interface on a glowing keyboard](https://images.unsplash.com/photo-1762340277219-17cba0c9bca0?auto=format&fit=crop&w=800&q=80)

## Use GPT-5.4 in Codex

Codex receives GPT-5.4 with the same coding strengths plus native computer use and experimental 1-million-token context. Configure `model_context_window` and `model_auto_compact_token_limit` to try the long context.

The model excels at complex frontend tasks, producing more aesthetic and functional results. An experimental Playwright (Interactive) skill lets Codex visually debug web and Electron apps, including testing an app while building it. Fast mode in Codex delivers up to 1.5	imes faster token velocity with the same intelligence.

Start a session, give a clear task that bounds the allowed actions, and review intermediate plans. Because the model can both write code and operate the computer, it reduces the number of manual hand-offs on longer workflows.

## Watch a computer-use demo

OpenAI released a short video showing GPT-5.4 Thinking’s persistent computer-use capabilities and stronger image understanding for frontend UI work.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/YICiHiU2GBU"
    title="Computer Use & Frontend UI with GPT-5.4 Thinking"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for better results

- Match reasoning effort to the task. Use none or low for simple lookups; high or xhigh for multi-step analysis, spreadsheets, or research.
- Enable tool search when you have many tools or MCP servers. The token savings are large and accuracy stays the same.
- For computer use, write clear instructions that define allowed actions and risk tolerance. The model is steerable; vague prompts produce more exploratory clicks.
- Prefer the 1-million-token context for long agent runs that need to plan, execute, and verify across many steps. Monitor compaction settings in Codex.
- Test spreadsheet and presentation skills on real documents. Internal benchmarks showed large gains on modeling tasks (87.3 percent versus 68.4 percent for GPT-5.2) and better human preference for slides.
- Check factual claims on high-stakes work. The model is more accurate than GPT-5.2, but verification still matters.
- Watch token usage. The model is more efficient, yet high reasoning effort and large contexts still increase cost.

## Conclusion

GPT-5.4 brings practical gains for knowledge work, coding, and computer use in one model. Select it in ChatGPT for everyday professional tasks, call `gpt-5.4` (or Pro) in the API with appropriate reasoning effort and tool search, and use it in Codex for agentic coding sessions that can operate a computer.

Start with a narrow task, review the model’s plan, and raise reasoning effort only when needed. The combination of longer context, native computer use, and lower token overhead makes longer workflows more reliable than previous generations.

## Sources

- [Introducing GPT-5.4](https://openai.com/index/introducing-gpt-5-4/) — OpenAI, 5 March 2026
- [Computer Use & Frontend UI with GPT-5.4 Thinking](https://www.youtube.com/watch?v=YICiHiU2GBU) — OpenAI
- OpenAI API documentation for models, computer tool, tool search, and reasoning effort parameters
