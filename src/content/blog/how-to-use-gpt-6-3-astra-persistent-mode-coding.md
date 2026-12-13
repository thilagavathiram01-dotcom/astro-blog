---
title: "Use GPT-6.3 Astra Persistent Mode for Long Coding Tasks"
description: "Step-by-step guide to GPT-6.3 Astra persistent mode for complex coding projects in ChatGPT, Codex, and the API."
pubDate: 2026-12-13T16:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "chatgpt", "tutorials"]
noindex: false
---

Long coding tasks often stall when an AI model hits a limit or needs a new prompt. GPT-6.3 Astra changes that with persistent mode. It lets the model keep working on one request for hours, up to a full day, while checking its own progress.

OpenAI released GPT-6.3 Astra on December 11, 2026. The model scores higher on Terminal-Bench 4.1 than Gemini 4 Neon and Claude Fable 5.2 while costing less per task. Persistent mode is available in Codex and the Responses API. Plus, Pro, and Business users get three times the usage of the previous Astra model.

This guide shows how to start a long-running coding session, what to expect, and how to get better results.

## What persistent mode actually does

Persistent mode gives Astra extra time on a single task. The model questions its own assumptions and uses results from one attempt to improve the next. OpenAI says it can work for up to 24 hours.

In practice this helps with:

- Multi-file refactors that need repeated testing
- Debugging sessions that require several approaches
- Building features that involve design, code, and verification
- Game or simulation work where the model must play through levels

It does not run forever. You still review the output and can interrupt or steer the session. For general setup of GPT-6.3 Astra, see our earlier guide on [using GPT-6.3 Astra in ChatGPT and the API](/blog/how-to-use-gpt-6-3-astra-in-chatgpt-and-api/).

![Developer working at a multi-monitor desk](https://images.unsplash.com/photo-1756946565798-382eb6bfeda2?auto=format&fit=crop&w=800&q=80)

## How to start a persistent session in Codex

1. Open the Codex app or the ChatGPT desktop app and select GPT-6.3 Astra as the model.
2. Choose a project folder that already contains your code.
3. Write a clear goal that includes success criteria. Example: “Refactor the authentication module to use the new token format, add tests, and confirm the app still builds and the existing tests pass.”
4. Enable persistent mode if the interface shows the option. In the API you pass the appropriate parameter documented for the Responses API.
5. Let the session run. Check progress periodically. You can add context or change direction without starting over.

OpenAI notes that Astra follows project conventions better and is more likely to investigate and fix failing tests on its own.

## Using persistent mode through the Responses API

Developers call the model as `gpt-6.3-astra`. Pricing stays the same as GPT-6.2 Astra: $8 per million input tokens and $40 per million output tokens. Cached input is cheaper.

A typical flow:

- Send the initial request with the coding task and any relevant files or tool definitions.
- Indicate that the interaction should continue for an extended period.
- Poll or stream updates as the model works.
- Supply additional context if the model asks for it or if you want to adjust the goal.

The official docs describe persistent reasoning as giving the model more time than a normal max-effort call so it can iterate. Native audio and video understanding also arrived with this release, so the same model can later inspect screen recordings or audio logs from the build process if you provide them.

## Practical tips for better long-running results

Keep the first prompt specific. Include the programming language, key libraries, and what “done” looks like. Attach or point to existing tests and style guides.

Break very large goals into stages even when using persistent mode. Ask the model to finish and verify one module before moving to the next. This reduces wasted work if the direction needs to change.

Monitor token use. Extended sessions consume more tokens. The 3× usage increase for ChatGPT subscribers helps, but API users still pay per token.

Review intermediate results. Persistent mode reduces the need for constant prompting, yet human review still catches architectural issues the model may not flag.

![Close-up of code on a laptop screen at night](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Limits and safety notes

Persistent mode has a hard ceiling around 24 hours. Complex tasks that need human judgment or external systems outside the tools you provide will still stop and ask for input.

OpenAI’s system card rates the model at the Critical threshold for cybersecurity capabilities. Treat generated code the same way you treat any other third-party contribution: review it, run tests, and do not grant unnecessary permissions.

Audio and video understanding is new. Supply only recordings you have the right to use. The model can pick up tone and motion details that transcripts miss, which is useful for debugging user-reported issues that include screen recordings.

## When to choose persistent mode over a normal session

Use a normal call for quick fixes, explanations, or single-file edits. Switch to persistent mode when the work involves:

- Iterative testing across many files
- Exploring several implementation approaches
- Tasks that historically required multiple follow-up prompts

Early users reported that Astra reaches usable results with fewer tokens and less elapsed time than previous frontier models on similar work.

## Conclusion

GPT-6.3 Astra’s persistent mode lets developers hand off longer coding tasks and return to more complete results. Select the model in Codex or the API, write a clear goal with success criteria, and let the session run while you check in. Combine it with the model’s stronger coding benchmarks and native audio/video support for end-to-end project work.

Check the official OpenAI announcement and API docs for the latest parameter names and any usage updates.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/DqJv5m-Tr6s"
    title="Introducing GPT-6.3 Astra"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) — OpenAI, December 11, 2026
- [Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model) — OpenAI API documentation
- [GPT-6.3 Astra in ChatGPT, Codex, and the API](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra) — ChatGPT Learn
