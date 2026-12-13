---
title: "How to Use Cloudflare Clef 2 Decision Model"
description: "Step-by-step guide to Cloudflare Clef 2 on Workers AI. Multimodal decision model for text, JSON and images with probability scores at $0.24/M tokens."
pubDate: 2026-12-13T18:00:00
heroImage: "https://images.unsplash.com/photo-1752742111841-f490c48aa668?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "developer", "ai"]
noindex: false
---

Cloudflare released Clef 2 on 11 December 2026. The open-weight decision model runs on Workers AI as `@cf/cloudflare/clef-2`. It returns probability scores instead of free-form text, so agents can act on structured answers without parsing prose.

Clef 2 builds on the original Clef from October. It uses a new mixture-of-experts Qwen4 backbone, accepts up to 32 images per request, and responds in about 100 ms on typical workloads. Pricing stays at $0.24 per million input tokens with no charge for output.

If you already route tickets, classify content, or pick tools with a chat model and then extract JSON, Clef 2 removes the parsing step.

![Server racks in a dark room with glowing green lights](https://images.unsplash.com/photo-1680992046626-418f7e910589?auto=format&fit=crop&w=800&q=80)

## What Clef 2 Does

Decision models score every allowed option for a fixed set of questions. You send state (text, JSON, or images) plus typed questions. The model returns a probability for each option in one pass.

Question types stay the same as Clef:

- `noul` for yes/no style scoring
- `choice` for selecting among named options
- `score` for numeric ratings

You can ask up to 64 questions per request. Context is 65,536 tokens. Open weights are on Hugging Face under Apache 2.0.

Clef 2 does not accept audio or video on Workers AI. Use Clef-omni for those inputs.

## Benchmark Gains

Cloudflare scored Clef 2 higher than Jev 1.14 on every benchmark in its shortlist. It leads most competitors on classification and reasoning tasks.

Key results from the official changelog:

- PhishNChips accuracy: 99.8 (up from 79.4 on Clef)
- MMLU-Pro accuracy: 91.0 (up from 66.0)
- When2Call accuracy: 96.7 (up from 72.5)
- Amazon ESCI macro-F1: 72.9 (up from 57.4)

On long inputs it is 1.9x to 2.7x faster than Clef. Median times drop sharply on tool catalogs and retrieval sets.

Scores come from Cloudflare's own measurements on public test sets. Always validate on your data.

## Call Clef 2 from a Worker

Add the Workers AI binding, then switch the model ID. Existing Clef code needs only two changes: the model string and the selector.

```js
const response = await env.AI.run("@cf/cloudflare/clef-2", {
  model: "clef-2",
  state: "A seller listing with photos of the item from several angles.",
  images: [
    "data:image/jpeg;base64,<front>",
    "data:image/jpeg;base64,<back>",
    "data:image/jpeg;base64,<label>",
  ],
  questions: {
    matches_title: {
      type: "noul",
      instructions: "Do the photos show the item described in the listing title?",
    },
    condition: {
      type: "choice",
      instructions: "What condition is the item in?",
      criteria: {
        new: "New, unused, with original packaging",
        like_new: "Used, with no visible wear",
        used: "Used, with visible wear",
        damaged: "Damaged or missing parts",
      },
    },
  },
});

// response.answers.matches_title.noul -> probability
// response.answers.condition.choice -> highest-probability label
```

The REST endpoint works the same way: POST to `/ai/run/@cf/cloudflare/clef-2` with the same body. AI Gateway supports both paths.

For separate answers per image, keep the batch at 12 or fewer.

## Practical Steps

1. Enable Workers AI in your Cloudflare account and create a Worker with the AI binding.
2. Copy an existing Clef request or start from the example above.
3. Change the model ID to `@cf/cloudflare/clef-2` and set `model: "clef-2"`.
4. Add your state text or JSON and any base64 images (up to 32).
5. Define questions with clear instructions and criteria.
6. Deploy and log the `answers` object. Threshold the probabilities in your own code before acting.

Start with one or two questions so you can inspect scores. Expand once the distribution looks stable.

## Tips for Production

Measure latency on your real inputs. Cloudflare's 100 ms figure is for typical requests; long tool catalogs take longer.

Use Clef-flash when cost matters more than peak accuracy. Clef 2 is the right choice when you need the highest classification scores.

Pair Clef 2 with a regular LLM only for the final action. Let the decision model handle routing, triage, or tool selection, then hand the chosen option to a chat model if you need generated text.

If you already use Google's Decisions API, the pattern is similar. See our guide on [Gemini Decisions API for fast multimodal choices](/blog/how-to-use-gemini-decisions-api-fast-multimodal-choices/) for the parallel approach on Google's side.

![Rows of server cabinets under blue network cables](https://images.unsplash.com/photo-1564457461758-8ff96e439e83?auto=format&fit=crop&w=800&q=80)

## Watch a Decision Model in Action

This short demo shows the original Clef family answering live questions about drawings and sounds. The same question-and-probability pattern applies to Clef 2.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/JrFIxFXgCvA"
    title="Clef Doesn't Chat, It Decides: AI Pictionary on Workers AI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Clef 2 gives developers a faster, more accurate open-weight decision model at the same price as Clef. The drop-in API, higher image limit, and strong classification scores make it practical for hot-path routing and multimodal checks.

Switch an existing Worker today or start with a single noul question. The open weights let you run it elsewhere if you prefer self-hosting.

## Sources

- [Introducing Clef 2: our most accurate decision model, now on Workers AI](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/) — Cloudflare Changelog, 11 December 2026
- [Clef 2 model page](https://developers.cloudflare.com/workers-ai/models/clef-2/)
- [Decision models concept](https://developers.cloudflare.com/workers-ai/concepts/decision-models/)
- [Hugging Face: Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2)
