---
title: "Turn a Sketch into a Working App with Gemini Canvas"
description: "Step-by-step guide to upload a hand-drawn sketch photo to Gemini Canvas and generate a live, interactive app preview. No coding required."
pubDate: 2026-12-21T17:45:00
heroImage: "https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "ai", "google"]
noindex: false
---

You sketched an app idea on paper. Gemini Canvas turns that drawing into a working preview you can click through and refine. Google documented the workflow on November 5, 2026. You upload a photo, select Canvas, and ask Gemini to code the app. The result appears as an interactive prototype next to your chat.

This guide walks through the exact steps. You need a Google account signed into Gemini. The feature works on the web and in the Gemini app. Related agent features appear in our post on [using the new Gemini agent for daily productivity](/blog/how-to-use-gemini-agent-for-daily-productivity/).

## Draw and photograph your sketch

Start with a clear drawing on paper or a tablet. Google lists examples such as an app mock-up, a habit tracker, or a game board. Keep labels readable and layout simple. Draw boxes for screens, buttons, and lists. Avoid heavy shading that confuses the vision model.

Use a dark pen on light paper. Label each element: “Login button,” “Task list,” “Summary card.” Leave enough space between components so Gemini can distinguish them. A single screen works best for the first attempt. Multi-screen flows can be refined later.

Take a photo from directly above so lines stay straight. Your phone camera works fine. Save the image so you can upload it later. A well-lit, high-contrast sketch produces cleaner results. Avoid glare and cropped edges.

![Laptop and phone workspace for coding and prototyping](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Open Gemini and select Canvas

Go to gemini.google.com or open the Gemini app. Sign in with your personal Google account. On the web, click the Canvas option below the prompt bar. On mobile, tap the plus icon and choose Canvas. This switches the conversation into the interactive workspace where code and previews appear side by side.

Upload your sketch photo using the add files control. Attach it before or with your first prompt. Gemini reads the image as visual input and maps drawn shapes to interface elements. The model recognizes rectangles as containers, circles as buttons, and text as labels.

## Prompt Gemini to code the app

Type a clear request. Google’s example is “Can you code this app?” You can add detail: “Turn this sketch into a mobile-friendly habit tracker with checkboxes and a daily summary.” Send the message.

Gemini writes the code and opens a live preview. The Canvas panel shows Code and Preview tabs. Click through the preview to test buttons and navigation. The process usually finishes in under a minute for simple layouts. For more complex sketches, allow extra time and follow up if elements are missing.

![Smartphone showing AI app icons including Gemini](https://images.unsplash.com/photo-1757310998309-87a97e562ee5?auto=format&fit=crop&w=800&q=80)

## Review and refine the prototype

Inspect the preview carefully. Check that labels match your sketch and that controls respond. Switch to the Code tab if you want to see or edit the generated HTML and React. Changes auto-save.

Ask for adjustments in plain language. “Make the header blue.” “Add a fourth button labeled Pricing.” “Switch to a two-column layout.” Gemini updates the preview in real time. Select text or elements and use “Select & ask” for targeted edits. Open the console if you need to debug errors.

You can export the result or share a link. Recipients open it on gemini.google.com and can copy the Canvas to continue editing. Shared links work only on the web version. The mobile app does not open shared Canvas content directly.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/G3NwQuXgF54"
    title="Go from simple doodle to slick code with Canvas in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Common refinements and next steps

After the first preview, most users request style and layout changes. Ask Gemini to match Material Design spacing or to increase button size for touch targets. You can also request sample data so lists and cards show realistic content.

Once the visual matches your intent, add light logic. “When I check a box, update the progress bar.” “Show a confirmation message after the form submits.” Test each change in the preview. If the console reports an error, paste the message back to Gemini and ask it to fix the issue.

Export options include downloading the code or sending the document to Google Drive. You can continue iterating in the same Canvas session or start a new one with the exported files as context.

## Tips for better results

- Use simple, high-contrast sketches. Thick lines and clear labels help the vision model.
- Start with a short prompt, then refine. Complex first requests sometimes produce incomplete layouts.
- Test every interactive element in the preview before you share.
- Connect Google apps if you want the prototype to pull real data later, though the initial sketch-to-app flow stays visual.
- The feature requires a signed-in Gemini account. Availability follows Gemini Apps regions and languages.
- Keep sketches to one primary screen for the first generation. Add secondary screens in follow-up prompts.

## Conclusion

Gemini Canvas lets you move from a paper sketch to a clickable app preview in a few minutes. Upload the photo, select Canvas, ask for code, and iterate with follow-up prompts. You stay in control of the final design without writing code yourself.

Try it with one of your existing sketches this week. Official steps are on the Google blog.

## Sources

- [Turn sketches into apps with Gemini](https://blog.google/innovation-and-ai/products/gemini-app/turn-drawings-into-apps-gemini/) — blog.google, November 5, 2026
- [Create docs, apps & more with Canvas](https://support.google.com/gemini/answer/16047321) — Gemini Apps Help
- Official Google video: Go from simple doodle to slick code with Canvas in Gemini
