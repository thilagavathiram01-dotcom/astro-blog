---
title: "How to Use Gemini Decision 2 for Fast Document Checks"
description: "Step-by-step guide to Gemini Decision 2: evaluate PDFs, contracts, images, and video with calibrated answers and zero output token cost."
pubDate: 2026-12-26T14:00:00
heroImage: "https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "developer"]
noindex: false
---

Reviewing a stack of contracts or support tickets used to mean reading every page. Gemini Decision 2 changes that. The model returns calibrated yes/no, multiple-choice, or scored answers across up to 1,000 questions in one call, with no output tokens to pay for.

Google released Gemini Decision 2 on 15 December 2026. It scores 79 on the Artificial Analysis Decision Index, up 13 points from the prior version, and runs faster. You can try it free in Google AI Studio or use the paid API at $0.10 per million input tokens.

This guide shows how to check documents and media with the Decisions API Playground and a short Python script.

## What Gemini Decision 2 does differently

Most language models generate text. Decision 2 skips generation. You supply one shared input (text, PDF, image, audio, video, or a mix) and a list of questions. It returns probabilities, the winning choice, or a score for each question.

Key points from the official announcement:

- Frontier score of 79 on the Artificial Analysis Decision Index.
- Native support for text, images, audio, video, and PDFs in the same request.
- End-to-end latency typically 120–170 ms.
- Pricing of $0.10 per 1M input tokens and $0 for output tokens.
- Available in Google AI Studio (no-cost tier for prototyping) and in public preview for Gemini for business.

The model never sees your question key names. Put the full question and criteria in the instructions field. For choice questions, include an “other” option so the model has a clear place for edge cases.

![Laptop showing analytics charts and data visualizations](https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=800&q=80)

## Try it in Google AI Studio

The fastest way to start is the Decisions API Playground inside Google AI Studio.

1. Open [Google AI Studio](https://aistudio.google.com) and sign in.
2. Create or copy an API key if you plan to call the API later.
3. Navigate to the Decisions API Playground (linked from the Gemini Decision 2 announcement).
4. Select the model **gemini-decision-2**.
5. Paste or upload your input. For a PDF contract, use the file upload or a public URL.
6. Add questions. Choose noul (yes/no), choice (pick one), or score (ordered scale).
7. Run the request and inspect the probabilities and confidence scores.

Example questions for a supplier agreement PDF:

- Noul: “Is the signature block on the final page signed by both parties?”
- Choice: “Is this agreement a sale, a lease, a service deal, or other?”
- Score: “Rate the completeness of the payment terms from 1 (missing) to 5 (clear and complete).”

The playground shows results immediately. Use it to refine question wording before you write code. Free-tier usage may be used to improve Google’s products; switch to a paid key for private data.

## Call the API with Python

Install the SDK and set your key:

```bash
pip install -U google-genai
export GEMINI_API_KEY="your-key-here"
```

A minimal script that checks one customer message for two questions looks like this:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input="The blue mug I ordered on Monday arrived cracked on Wednesday.",
    questions={
        "damaged": {
            "type": "noul",
            "instructions": "Did the item arrive damaged?",
        },
        "needs_reply": {
            "type": "noul",
            "instructions": "Should support reply to this message?",
        },
    },
)

print(result)
```

For a PDF or image, change the input to a list of content blocks with type, uri or inline data, and mime_type. Set resolution to low, medium, or high to control token use. The same input is billed once even if you ask dozens of questions.

Google’s codelab and documentation list the full schema. Existing Decision 1 users should check the migration guide: noul probabilities now cover the full 0–1 range, so remove any client-side clamps that rejected extreme values.

![Person reviewing documents on a laptop in a modern workspace](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Practical checks for contracts and tickets

Decision 2 fits high-volume review tasks where you need structured answers rather than free-form summaries.

Contract scan example: upload or link 100 signed PDFs. Ask one noul question per file about the presence of both signatures, and one choice question about agreement type. The call returns results in under a second for many files when using low resolution. Flag the three unsigned contracts for human review.

Support ticket triage: feed the latest message plus attachment. Ask whether the issue is a refund request, a technical bug, or other, and score urgency from 1 to 5. Route high-score items first.

Video or image review: point the model at a product photo or short clip and ask whether packaging is damaged or whether required labels appear. Because output tokens cost nothing, you can ask many clarifying questions without extra charges.

Always review the confidence scores. Low confidence or an “other” choice is a signal to escalate to a person. The model is designed for closed-set decisions, not open-ended writing.

## Tips for better results

- Write each question so it stands alone. The model does not see other questions or your variable names.
- Describe every choice option clearly and include “other”.
- Start with low or medium resolution on images and PDFs, then raise it only if accuracy drops.
- Test thresholds on a labeled sample before production. Calibrate what probability means “yes” for your use case.
- Keep private or customer data on a paid key. Free-tier content can be used to improve Google products.
- For multi-step agent workflows, combine Decision 2 calls with the agentic features in Gemini Live. See our guide to [agentic Gemini Live](/blog/agentic-gemini-live-android-ios-guide/).

Availability is in preview. Check the latest notes in Google AI Studio and the Decisions API docs for region and quota details.

## Watch the official overview

Google for Developers published a short video that shows the Decisions API evaluating text, images, and video in one request.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Decision 2 turns document and media review into a fast, low-cost scoring step. Supply the file once, ask focused questions, and receive calibrated answers without paying for generated text. Start in the AI Studio playground with a sample contract or ticket, then move the working questions into a short script.

Open Google AI Studio today, load one PDF, and run three questions. Compare the results with a manual check. Most teams find the time savings appear on the second or third document.

## Sources

- [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) — Google, 15 December 2026
- [Getting Started with the Gemini Decisions API](https://codelabs.developers.google.com/getting-started-with-gemini-decisions-api) — Google Codelabs
- [Multimodal snap decisions with Gemini Decision 2](https://www.youtube.com/watch?v=UEAH--23bSs) — Google for Developers, YouTube
- [Decisions API overview](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions) — Google Cloud Documentation
