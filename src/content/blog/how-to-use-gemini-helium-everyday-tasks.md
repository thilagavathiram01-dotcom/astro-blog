---
title: "How to Use Gemini Helium for Faster Everyday Tasks"
description: "Step-by-step guide to Gemini Helium in the app and AI Studio. Set thinking levels, access free via Auto, and speed up daily work."
pubDate: 2027-01-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Gemini Helium on 18 December 2026 as its new fast model for high-volume work and everyday tasks. It matches or exceeds previous models like Hydrogen on key scores while using fewer output tokens and finishing turns faster.

Helium powers the default Auto mode in the Gemini app for free users and serves as the default for the new Gemini agent. Paid plans can select it directly.

This guide shows how to access it, adjust thinking levels, and apply it to common jobs.

## What Gemini Helium Offers

Helium uses a 1-million-token context window. Official pricing is $1.50 per million input tokens and $7.50 per million output tokens in the API. It runs in Google AI Studio, the Gemini API, Antigravity, the Gemini app, and AI Mode in Search for Pro and Ultra subscribers.

Compared with Hydrogen, it scores higher on the Artificial Analysis Intelligence Index at higher thinking levels, completes coding tasks quicker in internal tests, and handles multi-step workflows more reliably. Google notes over 40% fewer output tokens at default settings while matching top intelligence scores.

It also serves as a strong parallel subagent when paired with larger models for complex planning.

![Person working on a laptop with digital interface overlays](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=800&q=80)

## Access Helium in the Gemini App

Open the Gemini app on Android, iOS, or the web at gemini.google.com. Sign in with a personal Google Account.

For free accounts, leave the model selector on Auto. Gemini routes many multi-step or agent tasks to Helium automatically. You cannot always force Helium by name on free plans.

On Google AI Plus, Pro, or Ultra plans:

1. Start a new chat.
2. Tap or click the model name near the prompt box.
3. Select Helium from the list.
4. If available, open the thinking level control and choose Medium or High for factual or multi-step work. Low works for quick rewrites.

The selection sticks for that conversation. Helium also underpins the Agent tab for continuous task handling. See our guide on [setting the Gemini Agent as default](/blog/how-to-set-gemini-agent-as-default-startup/) for related setup if you use that feature often.

## Use Helium in Google AI Studio

AI Studio gives full control over thinking levels and is free to test.

1. Go to aistudio.google.com and sign in.
2. Create a new prompt.
3. Open the model picker and choose Gemini Helium (gemini-helium).
4. Set the thinking level: minimal or low for speed-critical classification, medium for everyday writing, high or xhigh for complex analysis or coding.
5. Attach files, PDFs, or short videos if needed, then run the prompt.

You can iterate in the same session. Export results or switch to the API for production use. The same model ID works with the Google Gen AI SDK.

![Close-up of a smartphone screen showing app icons and notifications](https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80)

## Match Thinking Level to the Task

Thinking levels control how much reasoning the model applies before answering. Higher levels improve accuracy on hard questions but increase latency and token use.

- Minimal or low: extract names, rewrite short text, or route simple queries.
- Medium (often default): planning, summaries, and standard knowledge work.
- High or xhigh: debugging, long-document analysis, research trade-offs, or agent steps that must stay on track.

Google reports Helium outperforms Hydrogen across levels on the Intelligence Index and finishes many agent tasks faster. Test a prompt at two levels if the first answer misses details.

## Practical Everyday Workflows

**Turn notes into a structured plan.** Paste meeting notes and ask Helium (medium thinking) to list action items, owners, and deadlines, then add them to Calendar via connected apps.

**Compare options quickly.** Upload product pages or specs and request a side-by-side table of pros, cons, and price. Helium’s efficiency keeps the response tight.

**Code a small fix.** In AI Studio or Antigravity, describe a bug and the file. Helium tends to make targeted edits rather than rewriting large sections, according to Google’s internal coding evaluations.

**Handle multi-step errands.** In the Agent tab, ask it to check Gmail for a confirmation, add the event to Calendar, and draft a reply. It works in the background and asks for approval on sends or purchases.

These patterns match the use cases Google highlighted at launch, including converting portfolios to slides and gathering quotes.

## Tips for Better Results

Keep prompts specific. Name the output format (table, bullet list, draft email) and any constraints (“use only the attached file”).

Enable History if you want continuity across chats. Connect relevant Google apps through Personal Intelligence for agent tasks.

Monitor token use in AI Studio when testing high thinking levels. For production, the lower output volume of Helium helps control costs versus larger models.

If Auto does not route as expected on free plans, try rephrasing as a multi-step request or switch to a paid plan for explicit selection.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium brings faster, more efficient performance to everyday and high-volume tasks without a price increase over Hydrogen. Free users benefit through Auto and the Agent tab. Paid users and developers gain explicit selection and thinking controls in the app and AI Studio.

Start with a simple multi-step request in Auto or select Helium on a paid plan and adjust the thinking level. Test it on your next notes-to-plan or comparison job.

## Sources

- Google, Introducing Gemini Helium, 18 December 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- Google AI Studio documentation and model availability notes
- Official Gemini app rollout details from the Helium announcement
