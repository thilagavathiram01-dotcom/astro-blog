---
title: "Custom Vocabulary & Word Timestamps in Gemini Transcribe 1"
description: "Add up to 1,000 custom terms and enable word-level timestamps in Gemini Transcribe 1 for accurate domain-specific transcription and synced captions."
pubDate: 2026-12-14T14:00:00
heroImage: "https://images.unsplash.com/photo-1715785891719-7eaaa70a2996?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Transcribe 1 on December 10, 2026. The batch model handles pre-recorded audio up to 8 hours long across 93 languages. Two practical features stand out for developers: custom vocabulary biasing of up to 1,000 terms and word-level timestamps.

These solve everyday transcription problems. Product names, drug names, ticker symbols, and legal citations get spelled correctly. Timestamps enable synced captions, searchable transcripts, and click-to-seek players without extra alignment work.

This guide shows how to enable both in the Interactions API and test them in Google AI Studio. You will see working Python examples, configuration notes, and tips for production use. For long-form basics, see our [guide to 8-hour audio with Gemini Transcribe 1](/blog/how-to-transcribe-8-hour-audio-with-gemini-transcribe-1/).

## Why custom vocabulary and timestamps matter

Standard speech models often mangle domain terms. A medication name or acronym can change the meaning of a medical or financial record. Gemini Transcribe 1 accepts a list of up to 1,000 uncommon terms, acronyms, brand names, or proper nouns. The model biases recognition toward those terms when they are spoken and leaves them out when they are not.<grok type="render_inline_citation" citation_id="400" />

Word-level timestamps return a start and end offset for every recognized word on recordings up to 8 hours. Teams use them for subtitle alignment, compliance review, and audio navigation. Both features work in the default verbatim mode.<grok type="render_inline_citation" citation_id="406" />

![Professional microphone in a recording studio](https://images.unsplash.com/photo-1779223372803-c700b06c1086?auto=format&fit=crop&w=800&q=80)

## How to add custom vocabulary

Upload your audio file with the Files API, then pass the vocabulary list inside `generation_config.transcription_config`. Keep the list focused on distinctive terms. Google recommends avoiding common words.<grok type="render_inline_citation" citation_id="406" />

Here is a Python example using the official client:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

audio_file = client.files.upload(file="path/to/sample.mp3")

response = client.interactions.create(
    model="gemini-transcribe-1",
    input=[
        {
            "type": "audio",
            "uri": audio_file.uri,
            "mime_type": audio_file.mime_type,
        }
    ],
    generation_config={
        "transcription_config": {
            "custom_vocabulary": ["Gemini", "Kubernetes", "BigQuery", "Amlodipine"],
        }
    },
)

print(response.output_text)
```

The same structure works in JavaScript and REST. You can combine the vocabulary list with language hints by adding a `language_codes` array (for example `"en-US"`). Custom vocabulary is supported on both the batch model and Gemini Transcribe Live 1.<grok type="render_inline_citation" citation_id="400" />

## How to enable word-level timestamps

Set `timestamp_granularities` to `["word"]` inside a `mode` object of type `verbatim`. This returns force-aligned start and end offsets for each word.

```python
generation_config = {
    "transcription_config": {
        "mode": {
            "type": "verbatim",
            "timestamp_granularities": ["word"],
        }
    }
}
```

Pass this config in the same `client.interactions.create` call as above. The response includes the plain transcript in `output_text` and detailed word information in annotations. Each word entry contains the text, start offset, end offset, and language code.

Timestamps work on audio up to 8 hours. Speaker diarization (up to 8 speakers) is limited to recordings under 15 minutes and can be combined with timestamps on those shorter files by also setting `diarization_mode: "speaker"`.<grok type="render_inline_citation" citation_id="405" />

![Studio microphone on a blue background](https://images.unsplash.com/photo-1718664485599-eca091b42a69?auto=format&fit=crop&w=800&q=80)

## Test both features in Google AI Studio

You do not need code to try the features. Open [Google AI Studio](https://aistudio.google.com/), select the Gemini Transcribe 1 model, and upload an audio file or record directly.

1. In the model settings, turn on word timestamps if they are not already enabled.
2. Add terms to the custom vocabulary field (up to 1,000).
3. Optionally enable speaker labels for files under 15 minutes.
4. Run the transcription and inspect the output.

The playground returns the transcript quickly. One tester transcribed a 3-minute-24-second narration in under a minute and confirmed custom terms such as product names appeared correctly. Free-tier limits apply (documented rate limits of roughly 30 requests per minute and 300 per day).<grok type="render_inline_citation" citation_id="466" />

## Practical tips for better results

- Use only distinctive domain terms in the vocabulary list. Common words add little value and can dilute the bias.
- Prefer verbatim mode when you need timestamps or speaker labels. Smart mode cleans filler words and formats output but does not return word timestamps.
- For files longer than 15 minutes that need speaker separation, split the audio or skip diarization and keep timestamps.
- Supported formats include MP3, WAV, and others listed in the docs. Upload via the Files API for files larger than the inline limit.
- Pricing on the paid tier is approximately $0.19 per hour of audio for Gemini Transcribe 1 (about 37% lower than the previous model).<grok type="render_inline_citation" citation_id="400" />

Early partners are already using these capabilities for multilingual speech therapy, audiobook quality control, contact-center logs, and real-time voice-agent captions.<grok type="render_inline_citation" citation_id="400" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/5TMnQIAfLsM"
    title="Gemini Transcribe 1: How to Transcribe Audio Free (Tested)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Custom vocabulary of up to 1,000 terms and word-level timestamps make Gemini Transcribe 1 useful for specialized domains and media workflows. You can enable both with a few lines of configuration in the Interactions API or test them immediately in AI Studio. Start with a short sample that contains the terms you care about, verify the output, then scale to longer recordings.

Official sources:
- [Google blog announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)
- [Gemini API transcription docs](https://ai.google.dev/gemini-api/docs/transcribe)
- [Google Cloud model page](https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1)
