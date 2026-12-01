---
title: "What Humanity’s First Exam Reveals About Gemini"
description: "Understand DeepMind’s Humanity’s First Exam. See Gemini 4 Neon reliability scores, visual error patterns, and how to join the Kaggle competition."
pubDate: 2026-12-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1756908992154-c8a89f5e517f?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai", "tutorials", "how-to"]
noindex: false
---

Frontier models solve hard math and coding problems with high accuracy. They still miss simple everyday questions some of the time. Google DeepMind launched Humanity’s First Exam on 24 November 2026 to measure that gap.

The benchmark asks whether a model can answer straightforward text and image prompts correctly every time, including slight variations of the same task. Gemini models appear on the leaderboard. Here is what the results show and how you can explore them.

![Neon-lit computer screens with code](https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=800&q=80)

## What Humanity’s First Exam measures

Humanity’s First Exam (HFE) contains 544 elementary prompts across 20 foundational capabilities. Prompts cover counting objects, reading colours in an image, basic arithmetic, following formatting rules, and similar everyday skills.

Prompts are grouped into 136 families of four related items. Each family starts with a seed prompt and adds three logic-preserving variants. Scoring focuses on consistency rather than a single lucky answer.

The strictest metric is family pass⁴. A family scores only if the model answers every prompt correctly across multiple samples. A single slip zeros the family. This differs from most benchmarks that reward peak performance on hard tasks solved once.

An example from the public set asks a model to list the colour of the third letter of each word in a neon sign, in order, separated by semicolons. The expected answer is green; yellow; white; blue; blue.

## Key findings from the technical report

DeepMind evaluated 18 models. The top five reached 96–98% on single-attempt accuracy (pass@1). On the strict family pass⁴ metric they averaged about 85.6%, with a range of roughly 80.5–92.4%.

Visual perception accounts for the large majority of errors—around 73–74%. Counting mistakes and positional or directional errors are common. Extra thinking time improves text performance more than image performance.

In many failed cases the answer is off by only one element. Models have improved on HFE over the previous six months, according to the announcement.

## How Gemini models scored

Gemini 4 Neon ranks near the top. In the technical report it scored 96.8% pass@1 and 85.8% on family pass⁴ at high/xhigh effort. On the live Kaggle leaderboard (different configuration) it placed third at 85.6% (high effort) behind two OpenAI models.

Gemini 4 Neon outperformed Gemini 4 Carbon on the reliability metric in the reported numbers. Other Gemini 4 variants (Argon, Hydrogen) and earlier Flash models appear lower on the board. Scores vary by thinking level and evaluation setup, so treat leaderboard and report figures as related but not identical snapshots.

These results matter if you rely on Gemini for repeated, low-complexity steps inside agents or workflows. High single-shot accuracy does not guarantee the same answer on every close variant.

![Abstract blue curved shapes](https://images.unsplash.com/photo-1778481413946-89d98d0a8170?auto=format&fit=crop&w=800&q=80)

## How to view the leaderboard and public data

1. Open the official announcement on the Google blog for the overview and links.
2. Go to the HFE page on Kaggle (linked from the announcement) to see the live leaderboard.
3. Download the public subset of 112 prompts (28 complete families). It is released under CC-BY-4.0 so you can inspect the questions and run your own checks.
4. Read the technical report for the full methodology, error analysis, and limitations.

The remaining prompts stay private to reduce the chance of training on the answers. Official evaluations run without internet access.

## How to contribute questions to the Kaggle competition

DeepMind opened a three-week competition on Kaggle that closes on 15 December 2026. The goal is to collect everyday questions that people can answer quickly but that current frontier models still get wrong.

Steps to participate:

1. Create or sign in to a Kaggle account.
2. Navigate to the Humanity’s First Exam competition page (linked from the Google blog post).
3. Review the public examples and submission guidelines.
4. Submit clear, simple tasks that a person can solve in a minute or two without external tools, yet that models fail consistently.
5. Follow the rules on originality and format. Prizes include $50,000 in Kaggle merchandise.

Submissions help keep the benchmark current as models improve.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MZqTebOeviI"
    title="Humanity's First Exam: What It Means for You (DeepMind Benchmark, AI Update)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for Gemini users

- Treat high pass@1 numbers as a capability signal, not a reliability guarantee. Test important repeated tasks yourself.
- Image-based or counting steps remain a weaker area for many models, including strong Gemini variants.
- Higher thinking levels help on text but show smaller gains on visual prompts in the reported results.
- For agent workflows, add verification steps or human checks on high-stakes simple actions.
- Compare models on the tasks you actually run. Neon’s relative strength on this reliability floor is useful context when choosing among Gemini 4 options. See our related guide on [using Gemini 4 Neon for coding and analysis](/blog/how-to-use-gemini-4-neon-for-coding-and-analysis/).

## Conclusion

Humanity’s First Exam shifts attention from peak hard-task performance to consistent answers on simple ones. Gemini 4 Neon places competitively on the reliability metrics published so far. The public data, leaderboard, and open competition let you inspect the questions and contribute new ones before the 15 December deadline.

Check the official Google blog post and Kaggle pages for the latest numbers and submission details, as both the leaderboard and models continue to update.

## Sources

- Google Blog: Humanity’s First Exam: Testing LLM reliability (Oran Kelly, 24 November 2026)
- Google DeepMind technical report: Humanity’s First Exam: Measuring the Reliability Floor of LLMs
- Kaggle: Humanity’s First Exam benchmark and competition pages (live leaderboard and public subset)
- Related coverage confirming scores and competition details from the official release
