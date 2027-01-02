---
title: "Migrate GPT-4o and GPT-4.1 to gpt-6-luna Before Jan 14"
description: "OpenAI shuts down GPT-4o, GPT-4.1 and their mini models on 14 January 2027. Migrate to gpt-6-luna with this 8-step developer checklist."
pubDate: 2027-01-02T12:00:00
heroImage: "https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "chatgpt", "tutorials", "developer"]
noindex: false
---

OpenAI will stop accepting API requests for GPT-4o, GPT-4o mini, GPT-4.1 and GPT-4.1 mini on 14 January 2027. The listed replacement for all four is `gpt-6-luna`. Fine-tuned versions of these models shut down the same day. Self-serve fine-tuning already closed on 15 December 2026.

You still have time. Requests continue to work until the shutdown date. After that the models return errors. Treat 13 January as the last safe production day.

This guide lists every affected model ID, shows the main differences in price, context and behaviour, and gives an 8-step checklist you can run this week.

## Models that shut down on 14 January 2027

OpenAI’s [deprecations page](https://developers.openai.com/api/docs/deprecations) lists these IDs with status Deprecated and recommended replacement `gpt-6-luna`:

| Affected model IDs | Shutdown | Replacement |
| --- | --- | --- |
| `gpt-4o`, `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20` | 14 Jan 2027 | `gpt-6-luna` |
| `gpt-4o-mini`, `gpt-4o-mini-2024-07-18` | 14 Jan 2027 | `gpt-6-luna` |
| `gpt-4.1`, `gpt-4.1-2025-04-14` | 14 Jan 2027 | `gpt-6-luna` |
| `gpt-4.1-mini`, `gpt-4.1-mini-2025-04-14` | 14 Jan 2027 | `gpt-6-luna` |

Fine-tuned models built on any of the above follow the same date. The older snapshot `gpt-4o-2024-05-13` already shut down in October 2026.

Notice went out on 14 October 2026. That is shorter than the usual six-month window for generally available models, so many teams still have work left.

![Developer reviewing code on dual monitors](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## How gpt-6-luna differs from the retiring models

`gpt-6-luna` is not a drop-in replacement. OpenAI positions it as the most efficient model for focused, high-volume tasks. It reasons by default.

Key differences drawn from the official model pages:

| | GPT-4o | gpt-6-luna |
| --- | --- | --- |
| Context window | 128,000 | 1,050,000 |
| Max output | 16,384 | 128,000 |
| Input / output price (per 1M tokens) | $2.50 / $10.00 | $0.10 / $0.50 |
| Cached input | $1.25 | $0.01 |
| Knowledge cutoff | Oct 2023 | May 18, 2026 |
| Fine-tuning | Supported (until shutdown) | Not supported |
| Reasoning | No | Yes (`reasoning_effort` none / low / medium default / high / xhigh / max) |

GPT-4.1 and its mini have larger context windows (about 1M) but still cost more than Luna and lack the same reasoning controls. Luna’s list price is lower than every retiring model, including the mini versions. Long prompts above 272K input tokens are priced at 2x input and 1.5x output for the whole request.

Behaviour changes matter more than price. When `reasoning_effort` is anything above `none`, you must remove `temperature`, `top_p` and `top_logprobs`. Chat Completions supports function calling only when effort is set to `none`. For tools plus reasoning, move to the Responses API.

## Watch a breakdown of GPT-6 Luna pricing and behaviour

This video covers the Sol and Luna launch numbers, pricing cuts and early benchmarks that still apply to the migration target.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/5erdLzHdgCg"
    title="GPT-6 Sol & Luna Model Card: Price Cuts, Benchmarks & Safety"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## 8-step migration checklist

Work through these steps in order. Most teams finish the code changes in a day and the evaluation work in a few more.

1. **Inventory every model ID.** Search your repositories, config files, environment variables and agent definitions for `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini` and the dated snapshots listed above. Include fine-tuned model names that start with `ft:`.

2. **Export any fine-tuning assets you still need.** Self-serve fine-tuning closed on 15 December 2026. Job history is gone. If you saved file IDs, download the training and result files now. Inference on existing fine-tunes continues until 14 January.

3. **Switch the model string.** Change the ID to `gpt-6-luna`. Start with a canary percentage or a staging environment. Do not flip production traffic all at once.

4. **Set reasoning effort.** For behaviour closest to the old non-reasoning models, pass `reasoning_effort: "none"`. Leave it at the default `medium` only after you confirm quality and cost on your evals. Higher effort increases output tokens and therefore cost.

5. **Fix parameters.** When effort is above `none`, drop `temperature`, `top_p` and `top_logprobs`. Use `max_completion_tokens` instead of the older max-tokens field if your client still sends it. Test structured outputs and JSON mode on the new model.

6. **Move tools to the Responses API if needed.** If your calls include tools and you want reasoning, switch the endpoint. Chat Completions will reject tool calls unless effort is `none`. The [gpt-6-luna model page](https://developers.openai.com/api/docs/models/gpt-6-luna) documents the supported tools.

7. **Re-run your evals.** Compare quality, latency and cost per successful task against saved GPT-4o or GPT-4.1 outputs. Include retries. Measure end-to-end cost, not just list price. Luna’s lower token price can be offset by extra reasoning tokens if you leave effort high.

8. **Monitor and cut over.** Watch error rates, cache hit rate and spend for 24–48 hours on the canary. Once metrics look good, move the rest of traffic. Update any documentation or dashboards that still name the old models.

![Code editor showing API configuration on a laptop](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Practical tips for a smooth cutover

- Keep a stable system-prompt prefix so prompt caching stays effective. Cached reads on Luna are billed at $0.01 per million tokens.
- For high-volume classification or extraction jobs, `reasoning_effort: "none"` usually preserves the latency you had with GPT-4o mini while still cutting cost.
- If a task needs multi-step reasoning or tool use, prefer the Responses API and a moderate effort setting. Test both.
- Azure OpenAI has its own retirement dates for some of these models (often later). Check the Microsoft page if you call through Azure.
- After you finish, review our earlier guide on [how to set up GPT-6 Sol and Luna for work](/blog/chatgpt-gpt-6-sol-luna-work-setup/) for effort-level tips that also apply to API calls.

## Conclusion

The 14 January 2027 shutdown is fixed. `gpt-6-luna` is cheaper, has a much larger context window and a more recent knowledge cutoff, but it reasons by default and does not support fine-tuning. Change the model ID, adjust parameters and effort, re-run evals, and move traffic before the date. Teams that finish this week avoid last-minute errors and start capturing the cost savings immediately.

## Sources

- [Deprecations | OpenAI API](https://developers.openai.com/api/docs/deprecations) — shutdown dates and replacements
- [GPT-6 Luna Model | OpenAI API](https://developers.openai.com/api/docs/models/gpt-6-luna) — pricing, context, reasoning controls
- [GPT-4o Model | OpenAI API](https://developers.openai.com/api/docs/models/gpt-4o) — retiring model specs
- [Introducing GPT-6 Sol and Luna](https://openai.com/index/introducing-gpt-6-sol-and-luna/) — original launch and pricing cut
- [GPT-6 Sol & Luna Model Card: Price Cuts, Benchmarks & Safety](https://www.youtube.com/watch?v=5erdLzHdgCg) — overview video
