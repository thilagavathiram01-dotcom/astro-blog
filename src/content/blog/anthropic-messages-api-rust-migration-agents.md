---
title: "How Anthropic Migrated Claude Messages API to Rust With Agents"
description: "Step-by-step look at how Anthropic verified the Rust rewrite of Claude's Messages API using production traffic and agents, cutting CPU by 70%."
pubDate: 2026-11-30T09:00:00
heroImage: "https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai"]
noindex: false
---

Anthropic moved the Messages API that powers Claude from Python to Rust. Claude agents wrote much of the code, but the real work was proving the new version matched the old one on live traffic.

The Messages API is the main path customers and Anthropic’s own tools such as Claude Code and Cowork use to reach the models. Traffic grew roughly 1,800 times from early 2024 to fall 2026. The original Python service, built in 2023, started as a simple request forwarder. By late 2025 every request needed validation, prompt building, tokenization and safety checks. Python object creation and memory handling added overhead at every step.



![Laptop screen showing programming code](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)



## Why a full rewrite

In 2024 an engineer suggested moving to Go or Rust. A colleague replied that the team would not rewrite the API in either language. Standard advice is to rewrite only the slow parts, so Anthropic first ported the model-output parser to Rust and called it from Python. CPU use dropped about 8% to 10%. Each token then crossed the language boundary three times, adding complexity that outweighed the gain.

By May 2026 Claude was writing more than 80% of the code Anthropic merged. Generation became fast. Verification stayed hard. The Python service kept changing as new models and features shipped. Claude can answer the same request in different ways. Customer requests could not be read, so teams could not simply inspect differences.

## Defining correct

Correctness can come from fixed rules, from tests, or from the existing system acting as an oracle. The Messages API had about 700 integration tests. Those tests ran the Python code in-process and mocked services in memory. When the tests were ported, more than 100 assertions had been weakened. A passing test no longer guaranteed the code was right.

Tests also miss combinations. Twenty binary options already create more than a million cases. Production traffic surfaces the cases that matter most because frequent bugs appear often.

## Shadowing production traffic

Anthropic turned the live Python API into the verifier. Requests ran once through the model. The model output was then replayed to the Rust service so both sides worked from the same tokens. The team compared every stage before and after the model call.

Because replies are nondeterministic, simply running a request twice would hide real differences. Privacy rules meant the team could not read the text of requests or replies. Instead they recorded the shape of each difference: which step, which piece of the prompt, the lengths, and where the first mismatch appeared. These fingerprints let them group the same bug across many requests.

In April the Rust version passed about 98% of its tests yet matched Python on only about a quarter of the production inputs that were compared. One concrete mismatch was JSON tool calls. Python escaped certain characters such as emoji. Rust wrote them as-is. The prompts differed by a few bytes and the model could answer differently.

## Agents closed the gaps

Once fingerprints grouped the mismatches, agents received reproducing cases. They edited the Rust code, added tests, and submitted pull requests. Humans reviewed the important merges. Over time engineers moved from chasing individual diffs to writing the rules and checks that agents followed.

Public traffic moved to the Rust service in September 2026. The service never went offline and feature work continued.

## Results

The Rust API uses about 70% less CPU per request and more than 80% less memory per request. Median time to first token on Claude Code requests fell about 20%. These numbers come from production measurements during the cutover window.

For developers the Messages API contract stayed the same. The visible change is lower latency and lower cost for Anthropic. The method is the useful part: treat the running system as the oracle, compare at checkpoints without reading user data, group differences by fingerprint, and let agents fix the gaps under human review.



![Circuit board close-up representing systems engineering](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)



## Lessons for teams using coding agents

Start with a partial rewrite if the boundary is cheap. Measure the cross-language cost. When generation is fast, invest in an independent verifier that does not depend on the code under test. Keep a human in the loop for merges that touch billing, safety or customer-visible behavior. Expect the first production comparison to show far more gaps than the test suite.

If you are building agents that call external services, the same pattern applies. Capture the shape of differences rather than the raw content when privacy matters. Replay deterministic parts of the pipeline. Group failures so one fix covers many requests.

For more on working with Claude in other tools, see our guide to [accessing Claude Opus 5.5 in Google Antigravity](/blog/access-claude-opus-5-5-google-antigravity/).

## Watch the full story

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/7hrIM1UKqSo"
    title="Why Claude Is Rewriting their API in Rust (The Full Story)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Anthropic, “Migrating our Messages API to Rust,” 25 November 2026: https://www.anthropic.com/research/migrating-api-to-rust
- Anthropic Messages API documentation: https://platform.claude.com/docs/en/build-with-claude/working-with-messages
