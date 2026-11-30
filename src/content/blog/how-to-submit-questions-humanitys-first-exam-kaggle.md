---
title: "Submit Questions to Humanity’s First Exam on Kaggle"
description: "Step-by-step guide to join the HFE Kaggle competition and submit simple everyday questions that current AI models still get wrong. Deadline Dec 15."
pubDate: 2026-11-30T13:00:00
heroImage: "https://images.unsplash.com/photo-1559744231-64700b63709e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "ai", "google"]
noindex: false
---

Google DeepMind launched Humanity’s First Exam (HFE) on November 24, 2026. The benchmark tests whether frontier models answer straightforward everyday questions reliably every time, not just once.<grok type="render_inline_citation" citation_id="557" />

Most existing tests measure what models can do on hard math, coding, or science problems. HFE flips that. It uses 544 elementary text and image prompts across 20 basic capabilities. These are grouped into 136 families of four related variants each.<grok type="render_inline_citation" citation_id="598" />

A model must succeed consistently across repeated samples and slight variations. Even strong models show gaps here. On early leaderboard numbers, top models reached the mid-to-high 80s or low 90s on the strictest family reliability metric while scoring higher on single-shot accuracy.

The public dataset includes a clear example: list the color of the third letter of each word in a neon sign, in order, separated by semicolons. The expected answer is green; yellow; white; blue; blue.<grok type="render_inline_citation" citation_id="557" />

To keep the set current, DeepMind opened a three-week Kaggle competition. You can submit everyday questions that a careful person answers quickly but current models still miss. The deadline is December 15, 2026. Accepted questions can enter the benchmark, and contributors are credited in later research. The prize pool is $50,000 in Kaggle merchandise.<grok type="render_inline_citation" citation_id="621" />

![Neon Blue Moon sign at night](https://images.unsplash.com/photo-1559744231-64700b63709e?auto=format&fit=crop&w=800&q=80)

## What Makes a Good Submission

Good questions share a few traits drawn from the official materials and competition setup.

An attentive person should be able to answer correctly in roughly one to two minutes without external tools. The answer must be short, unique, and easy to verify (a count, an ordered list, a color sequence, a true/false with clear grounding, or similar). Avoid open-ended or subjective items.

Include natural variants. HFE families use a seed prompt plus three logic-preserving changes (different image, altered detail, or rewording that keeps the same skill). Prepare those variations so the family stays coherent.

Test it yourself against strong models first. If GPT-6.2, Gemini 4 Neon, or Claude variants answer it correctly on every try, it is unlikely to help the benchmark. Visual counting, color/symbol identification, spatial tracking, strict formatting, and spotting false premises are common failure areas. About 73 percent of observed errors in early analysis involved visual perception.<grok type="render_inline_citation" citation_id="602" />

Do not publicly share candidate questions, images, or answers on Discord, forums, or social media before acceptance. That risks contamination and duplicate submissions.

## Step-by-Step: Join and Submit

Follow these steps on the official Kaggle page.

1. Create or sign in to a free Kaggle account at kaggle.com. Verify your phone number if prompted.
2. Open the HFE benchmark page: kaggle.com/benchmarks/deepmind/hfe. Read the rules and submission format there.
3. Study the public split. Download the hfe-public dataset (112 prompts / 28 families) to see the style and difficulty that counts. The rest of the set stays private to reduce contamination.<grok type="render_inline_citation" citation_id="603" />
4. Click Submit a task. Write a clear text or image prompt with a unique, verifiable answer.
5. Test it in the interactive sandbox. The page lets you run it against models such as Gemini 4 Hydrogen, Claude Sonnet 5.5, and GPT-6.2 Sol. Confirm the models fail consistently.
6. Add your variants and scoring rules, then submit. Follow any additional fields shown on the form.
7. Monitor the competition page and your email. Accepted items may appear in future dataset updates, and your name can be listed in related papers.

The process is designed so you submit the question itself rather than a model or notebook. This is the first Kaggle Benchmarks competition built around community-sourced tasks.<grok type="render_inline_citation" citation_id="621" />

![Developer workspace with multiple code screens under neon lighting](https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=800&q=80)

## Tips for Stronger Questions

Start with something you noticed models get wrong in real use. Counting objects in a cluttered photo, reading a specific letter color sequence, applying a rigid output format, or spotting an inconsistent detail all fit the pattern.

Keep the seed and variants tightly related. Change one surface detail (image content, numbers, or wording) while preserving the underlying capability being tested.

Prefer image-based items if you have clear photos. Visual errors dominate the current failure distribution. Text-only questions still work if they demand exact formatting or multi-step tracking that models drop inconsistently.

Run multiple samples yourself before submitting. Single lucky answers do not count; the benchmark cares about reliability across draws.

If you already work with Gemini models, see how reliability gaps show up in production agents in our related overview of the [Humanity’s First Exam benchmark](/blog/humanitys-first-exam-llm-reliability-kaggle/).

## What Happens After Submission

The competition runs through December 15, 2026. DeepMind and Kaggle will review submissions. Selected questions help update the live dataset and leaderboard. Contributors receive credit, and the merchandise prize pool is distributed among qualifying participants according to the rules on the Kaggle page.

The live leaderboard and technical report remain available throughout. Scores use family-level reliability (pass^4 style metrics) rather than simple pass@1. This makes the gaps between “can do it once” and “does it every time” visible.<grok type="render_inline_citation" citation_id="602" />

## Sources

- [Humanity’s First Exam: Testing LLM reliability](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/) — Google DeepMind blog, 24 November 2026
- [Humanity’s First Exam technical report](https://storage.googleapis.com/deepmind-media/papers/hfe_tech_paper.pdf) — Google DeepMind
- [HFE Kaggle benchmark and competition](https://www.kaggle.com/benchmarks/deepmind/hfe) — Kaggle
- [HFE public dataset](https://www.kaggle.com/datasets/deepmind/hfe-public) — Kaggle

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MZqTebOeviI"
    title="Humanity's First Exam: What It Means for You (DeepMind Benchmark, AI Update)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

![Orange neon AI sign on circuit board background](https://images.unsplash.com/photo-1695144244472-a4543101ef35?auto=format&fit=crop&w=800&q=80)

Submit before the December 15 cutoff if you want your everyday observation to help measure and improve model reliability. The sandbox and public examples make it straightforward to check whether your question still trips current systems.
