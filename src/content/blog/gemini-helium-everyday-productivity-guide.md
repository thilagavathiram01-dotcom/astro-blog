---
title: "How to Use Gemini Helium for Faster Everyday Productivity"
description: "Step-by-step guide to Gemini Helium in the app and AI Studio for faster replies, coding, and multi-step tasks at lower cost."
pubDate: 2026-12-26T21:00:00
heroImage: "https://images.unsplash.com/photo-1758626038030-96f813504d15?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "productivity", "google"]
noindex: false
---

Google released Gemini Helium on 18 December 2026. It matches the top intelligence score of the previous Hydrogen model while using more than 40 percent fewer output tokens at the default thinking level. That combination makes everyday chats and coding tasks faster and cheaper.

Helium is now the default model for the new Gemini agent in the Gemini app. Free users reach it through Auto selection. Paid Google AI Pro and Ultra subscribers can pick it directly. Developers access it in Google AI Studio and the API under the model ID gemini-helium.

This guide shows how to select it, adjust thinking levels, and apply it to common productivity tasks.

## Select Gemini Helium in the Gemini app

Open the Gemini app on Android or iOS, or go to gemini.google.com. Start a new chat. Tap the model selector at the top of the input area.

Free accounts usually stay on Auto, which routes multi-step questions and agent work to Helium. Paid plans show Helium as an explicit option alongside larger models such as Neon or Carbon. Choose Helium when you want speed and efficiency for routine work.

Helium powers the continuous Agent tab conversations that rolled out earlier in December. The same model handles morning rundowns, background errands across Gmail and Calendar, and follow-up questions without forcing you to switch modes.

![Person holding a smartphone showing an AI assistant interface](https://images.unsplash.com/photo-1762330465857-07e4c81c0dfa?auto=format&fit=crop&w=800&q=80)

## Use thinking levels for the right balance

Developers and AI Studio users can set one of five thinking levels: minimal, low, medium, high (default), or xhigh. Minimal is intended for low-latency classification or simple routing. High and xhigh give more thorough reasoning for complex analysis.

In the Gemini app the choice is simpler. Auto or the direct Helium selection handles most everyday requests. For a research summary or a multi-step plan, describe the outcome clearly so the model spends its thinking budget where it matters.

Internal tests showed Helium completing coding turns up to twice as fast at xhigh compared with Hydrogen, while estimated costs dropped 20 to 30 percent at medium thinking. Those gains appear in the app as quicker replies on multi-step to-dos.

## Apply Helium to common productivity tasks

Ask Helium to turn a messy set of meeting notes into talking points before a call. Paste the notes and request a short outline with open questions. Because it uses fewer output tokens, the reply arrives faster and stays focused.

For shopping or research, hand off a comparison. Tell it the product category, your budget, and the criteria that matter. It can check the web, summarize options, and stage a list. In markets where the agent is available, it continues the work in the background and notifies you when ready.

Coding and document work benefit from the same efficiency. Paste a short function or a section of a report and ask for a targeted fix or rewrite. Helium tends to make smaller, more precise edits rather than rewriting surrounding text. In live internal coding tests, developers canceled or reverted its changes 40 percent less often than with Hydrogen.

Pair it with the Gemini agent when the task spans several apps. The agent keeps one continuous thread while Helium handles the individual steps across Gmail, Calendar, Drive, and the web. See our earlier guide to the [new Gemini agent](/blog/how-to-use-new-gemini-agent-app/) for setup details on connecting apps and approving actions.

![Laptop screen showing code in a development environment](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Try Helium in Google AI Studio

Open Google AI Studio and create a new prompt. Select gemini-helium from the model list. Set the thinking level in the side panel. Upload a PDF, image, or short video if the task needs it. Helium accepts text, images, audio, video, and Office documents.

Run a test with a real file from your work. Adjust the thinking level and compare the length and quality of the output. Minimal or low works well for quick classification. High or xhigh is better for analysis that must cross-check details.

The API uses the same model ID. Pricing stays at $1.50 per million input tokens and $7.50 per million output tokens, matching Hydrogen. The 1-million-token context window is shared across input, thinking, and output.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for better results

- Give a clear end goal instead of listing every click. Helium plans the steps and uses tools more efficiently.
- Start with Auto or Helium for routine work. Switch to a larger model only when the task needs long-horizon planning.
- Review Connected Apps and revoke any you no longer need. Helium respects the permissions you set.
- For voice work, combine it with Gemini Live. The upgraded Live experience can hand off tasks that continue after you hang up.
- Check token usage on paid plans. The lower output volume helps control cost on high-volume workflows.

## Conclusion

Gemini Helium brings faster, more efficient performance to everyday chats, coding, and agent tasks. Free users benefit through Auto selection. Paid subscribers and developers can select it directly and tune thinking levels. It is already the default engine behind the Gemini agent, so many people are using it without extra steps.

Try it on one recurring task this week—meeting notes, a product comparison, or a short code fix—and note the speed. As availability expands, the same model continues to power more of the Gemini app and developer tools.

## Sources

- Google blog: [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- Google blog: [How we got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)
- Google AI Studio: Gemini Helium model documentation
