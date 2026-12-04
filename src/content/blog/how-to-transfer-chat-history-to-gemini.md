---
title: "How to Transfer Chat History to Gemini from Other AIs"
description: "Import preferences and chat history from ChatGPT or other AI apps into Gemini. Follow these official steps to keep your context when you switch."
pubDate: 2026-12-04T14:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "productivity"]
noindex: false
---

Switching AI assistants often means losing months of conversation history and personal preferences. Google added a way to bring that context into Gemini. You can import a summary of your preferences and upload a full export of past chats. The process takes only a few minutes and works with most major AI apps.

This guide follows the official steps published by Google on November 19, 2026. You generate a preference summary in your old tool, paste it into Gemini, then upload a ZIP of your chat history. Gemini uses the imported data to continue conversations with your existing context.

## Why Transfer Your History

Long chat histories contain useful details: coding preferences, writing style, project background, and personal facts you have already explained. Starting over forces you to re-teach the model. The import feature lets Gemini pick up where the other assistant left off.

You do not need to move every message. A preference summary plus selected conversations is usually enough. The rest of the history remains available in the original app if you need it later.

![Person working on a laptop with multiple screens](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Step 1: Generate a Preference Summary

Open the Gemini import page at gemini.google/import-memory. Google provides a ready-made prompt. Copy that prompt.

Paste the prompt into your previous AI assistant (ChatGPT, Claude, or another tool). The prompt asks the model to summarize your preferences, communication style, ongoing projects, and any facts it has learned about you. Wait for the response.

Copy the full summary the other AI produces. Keep it concise; Gemini will use it as memory.

## Step 2: Paste the Summary into Gemini

Open the Gemini app or gemini.google.com. Start a new chat. Paste the summary you just copied. Gemini stores the information as part of your personal context.

You can refine the summary later by telling Gemini to remember or forget specific details. The initial paste gives it an immediate head start.

## Step 3: Export Chat History from Your Old Assistant

Most AI providers let you download your data. In ChatGPT, go to Settings → Data Controls → Export data. Claude and other services offer similar export options under account or privacy settings.

Request the export. The provider usually emails a link or makes a ZIP file available for download. The ZIP contains your past conversations in a structured format Gemini can read.

Download the ZIP to your computer or phone. Do not extract it; Gemini accepts the archive directly.

## Step 4: Upload the ZIP to Gemini

Return to Gemini settings. Look for the import or history section (the same area that offered the preference prompt). Choose the option to upload a chat-history ZIP.

Select the file you downloaded. Gemini processes the archive in the background. Once complete, relevant past conversations appear in your Gemini history or become available as context for new chats.

You can choose which conversations to keep active. Gemini does not force every old message into every new reply; it uses them when they are relevant.

![Laptop screen showing code and notes](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Tips for a Smooth Transfer

Clean the preference summary before you paste it. Remove any sensitive details you do not want Gemini to remember. You can always add them later.

Export only the conversations you care about if the provider lets you filter. A smaller ZIP uploads faster and keeps your Gemini history tidy.

After the import, test with a follow-up question that relies on old context. Ask Gemini to continue a project you discussed in the other app. Adjust the memory if the response misses key facts.

You can repeat the process later if you continue using both tools. The preference prompt works anytime.

## Watch a Gemini App Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/T8ndPFCZyTU"
    title="How to Use Google Gemini | Google Gemini AI App Tutorial"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Transferring your AI history into Gemini removes the biggest friction of switching assistants. Generate the preference summary, paste it, export your chats, and upload the ZIP. The official tools handle the rest.

Once the import finishes, Gemini can continue your projects with the context you already built. For more ways to work with Gemini models, see our guide on [mid-conversation instructions in the Gemini API](/blog/gemini-api-mid-conversation-instructions-guide/).

## Sources

- [ICYMI: Transfer your history from other AI apps into Gemini](https://blog.google/innovation-and-ai/products/gemini-app/switch-ai-assistants-transfer-history/) (Google Blog, November 19, 2026)
- Gemini import settings: https://gemini.google/import-memory/
