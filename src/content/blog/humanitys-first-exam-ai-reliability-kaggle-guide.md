---
title: "Humanity’s First Exam: Test AI Reliability on Easy Tasks"
description: "Google DeepMind’s Humanity’s First Exam on Kaggle checks if LLMs answer simple questions consistently every time. Leaderboard tips and how to join the competition."
pubDate: 2026-11-29T14:00:00
heroImage: "https://images.unsplash.com/photo-1504384308090-c894fdcc538d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "gemini", "tutorials", "how-to"]
noindex: false
---

Google DeepMind launched Humanity’s First Exam on 24 November 2026. The benchmark measures whether large language models answer straightforward everyday questions reliably every time, not just once on a hard problem.

Most existing tests check capability ceilings in math, coding, or science. HFE looks at the floor: can the model get a simple task right across slight variations and repeated attempts? The dataset holds 544 elementary text and image prompts across 20 foundational capabilities. Frontier models improved on it over the previous six months, according to the announcement.

This guide explains the design, current results, how to explore the public data, and how to contribute to the Kaggle competition that runs through 15 December 2026.

![Person working on a laptop with code and notes](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Why reliability matters more than peak scores

A model that solves a complex coding task once can still fail a basic counting or colour-identification question when the wording changes slightly. HFE groups prompts into families of related variants. A family only counts as passed under the strict metric when the model answers every variant correctly across multiple independent samples.

The official example asks for the colour of the third letter of each word in a neon sign, listed in order and separated by semicolons. The expected answer is green; yellow; white; blue; blue. Humans answer this in seconds. Top models still miss it consistently under the full evaluation rules.

This gap shows why single-shot accuracy on hard benchmarks does not guarantee dependable behaviour in everyday use. Teams building agents or automated workflows need models that stay correct on the simple steps that make up longer tasks.

## What the benchmark contains

The 544 prompts cover 20 foundational capabilities. They include visual counting, colour and symbol identification, spatial tracking, basic arithmetic, strict formatting, and spotting a false premise. Prompts appear as both text and images.

Kaggle hosts a live leaderboard, a public subset of examples, and the technical report. Most evaluation data stays private to reduce contamination. A public split of 112 prompts (28 complete families) is available under a Creative Commons licence so anyone can re-run numbers.

Early analyses of 18 frontier models showed high single-shot accuracy (96–98 percent for the top five) but lower scores when every variant and every sample had to be correct. Visual perception accounted for a large share of the remaining errors.

![Data charts and analytics on a screen](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)

## Current leaderboard snapshot

Public reports from the launch period listed GPT-6.2 Astra at its highest thinking setting near the top of the strict family reliability metric, followed by GPT-6.2 Sol and Gemini 4 Neon. Exact rankings move as more evaluations run. Check the live Kaggle leaderboard for the latest numbers rather than treating any secondary summary as fixed.

Gemini 4 Neon, Google’s mid-tier model released around the same time, appears among the stronger performers. For practical use of Neon on coding and knowledge work, see our guide on [how to use Gemini 4 Neon](/blog/how-to-use-gemini-4-neon/).

Longer thinking helps more on text tasks than on visual ones, according to the technical details released with the benchmark.

## How to explore the public data

1. Open the Kaggle benchmark page for Humanity’s First Exam.
2. Download the public dataset of 112 prompts.
3. Run the prompts against any model you can access, sampling multiple times per prompt.
4. Compare your results against the published leaderboard methodology in the technical report.

The public examples let you verify claims without waiting for full private evaluation. Because the prompts were chosen in part because they previously tripped models, they are not a random sample of everyday questions. Treat them as a stress test for consistency rather than a complete picture of real-world reliability.

## Join the Kaggle competition

DeepMind invites the community to submit everyday questions that people can answer correctly in a minute or two but that current frontier models still get wrong. The three-week competition runs through 15 December 2026. The prize is Kaggle swag rather than cash.

To participate:

1. Create or sign in to a Kaggle account.
2. Open the Humanity’s First Exam competition page.
3. Study the 112 public examples so your submissions match the style and difficulty.
4. Submit clear, unambiguous everyday tasks that include any required image or exact expected format.
5. Follow the rules on family structure and verification.

Useful submissions help keep the benchmark current as models improve. They also surface failure modes that single hard benchmarks miss.

## Practical tips for developers

- Sample each prompt multiple times. A single correct answer is not enough under HFE-style scoring.
- Test slight rewordings of the same task. Consistency across variants matters more than peak performance on one phrasing.
- Pay extra attention to visual prompts. Perception errors dominate the failure cases reported so far.
- Combine HFE-style checks with your own domain tests. The benchmark targets foundational reliability, not specialised knowledge.
- Track both single-shot and family-level metrics when you evaluate new model versions.

If you already use Gemini models in production agents, add a small set of HFE-style visual and formatting checks to your regression suite. Failures on these simple items often predict problems in longer multi-step workflows.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MZqTebOeviI"
    title="Humanity's First Exam: What It Means for You"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Limitations to keep in mind

The questions were selected because they caused at least one model to fail in earlier testing. They are not a random sample of human tasks. Many images were generated with Gemini. Evaluation containers have no internet access. Humans verified the original questions; variants received less human review. These design choices make the benchmark a useful stress test, not a complete measure of real-world reliability.

## Conclusion

Humanity’s First Exam shifts the evaluation focus from what models can do once on hard problems to what they can do reliably on simple ones. The 544-prompt dataset, live leaderboard, public examples, and open competition give developers a concrete way to measure and improve consistency.

Start by reviewing the public prompts and the technical report. Then decide whether to submit new failure cases before the 15 December deadline. Consistent performance on everyday tasks is the practical requirement for agents that run without constant supervision.

## Sources

- Google blog: Humanity’s First Exam: Testing LLM reliability (Oran Kelly, 24 November 2026)
- Kaggle Humanity’s First Exam benchmark and competition pages
- Technical report linked from the announcement
- Public leaderboard snapshots reported at launch
