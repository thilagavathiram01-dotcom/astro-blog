---
title: "How to Use Fill with Gemini in Google Sheets"
description: "Practical steps for Fill with Gemini and the =AI function in Google Sheets to populate, categorize, and research data with cell-level web citations."
pubDate: 2026-12-22T14:00:00
heroImage: "https://images.unsplash.com/photo-1762558978967-709b17a00415?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["google", "tutorials", "how-to", "ai-tools", "productivity"]
noindex: false
---

Google Sheets now includes Fill with Gemini and the =AI function so you can generate, summarize, categorize, or research text across thousands of cells. One request can handle up to 3,000 cells and attach web source citations to individual answers. The feature requires an eligible Google Workspace or Google AI plan.

This guide shows the exact steps to set up the function, run batch fills, check sources, and avoid common limits. You will see working formula examples and production tips that match the official documentation.

## Prerequisites

You need a Google account with access to Gemini in Sheets. Eligible plans include Workspace Business Standard, Business Plus, Enterprise Standard, Enterprise Plus, and personal Google AI Pro or Ultra. Free personal accounts do not include the feature.

Open a spreadsheet in the browser version of Google Sheets. The AI tools work on the web; the mobile apps have limited or no support for these functions at the time of writing.

## Use the =AI function

Type either `=AI()` or `=Gemini()` in a cell. The syntax is simple:

```
=AI("your prompt here", optional_range)
```

The prompt is required and must sit inside quotes. The range is optional but strongly recommended when you want the model to use data from other cells. After you enter the formula, select the cell (or cells) and click **Generate and Insert**. To regenerate later, click **Refresh and Insert**.

Here is a basic example that creates a short slogan from an event name in cell A2:

```
=AI("Generate a slogan for this event in 10 words or less", A2)
```

You can also reference multiple columns. This formula writes a one-sentence product summary from columns A through C:

```
=AI("Write a formal one-sentence product description based on the name, features, and target audience", A2:C2)
```

![Person working at a laptop in an office](https://images.unsplash.com/photo-1681184024273-4bed17871e54?auto=format&fit=crop&w=800&q=80)

## Fill with Gemini for batch work

Fill with Gemini is the batch interface that sits on top of the same AI capability. Google lists two main ways to use it.

**Drag and drop.** Fill at least one cell in a column with the desired result. Select the filled cell, drag the fill handle down, and Gemini uses the existing pattern plus column headers to complete the rest.

**Prompt-based fill.** Select a block of empty cells. A Fill option appears. Click it and type a natural-language instruction. Gemini populates the selection according to your prompt and the surrounding table context.

In tables (the structured Table format in Sheets), you can also click the plus icon on the right edge of a table and choose **Insert AI column right**. The first data row receives an `=AI()` formula that you can then fill down.

Recent updates raised the limit to 3,000 cells per request and added cell-level web citations. After generation, click a cell, hover over the content, and open the Sources chip to see the web pages Gemini used. Sources appear only in the browser version of Sheets.

## Practical examples

**Categorize customer feedback.** Place reviews in column A. In B2 enter:

```
=AI("Categorize this feedback as Positive, Negative, or Neutral. Return only the category.", A2)
```

Select B2 and the empty cells below, then click Generate and Insert (or drag to fill). The model returns one of the three labels.

**Research with citations.** For a list of company names in column A, use:

```
=AI("Return the current headquarters city and main product line for this company. Keep the answer short.", A2)
```

After generation, open Sources on each cell to verify the links before you rely on the data.

**Summarize long text.** When column D contains lengthy customer comments:

```
=AI("Summarize this feedback in one sentence of 15 words or fewer.", D2)
```

![Laptop screen showing data charts and analysis](https://images.unsplash.com/photo-1753613648137-602c669cbe07?auto=format&fit=crop&w=800&q=80)

## Limitations you must know

Responses are text only. The function cannot return numbers, dates, or images by itself.

It sees only the range you pass. It does not automatically read the entire spreadsheet or files in Drive. Always include the relevant cells in the range argument.

You cannot nest the function inside other formulas such as IF or SWITCH. Generate the AI result first, then reference that cell with ordinary formulas if needed.

Undo and redo do not reverse AI generation. Use Refresh and Insert or clear the cells and regenerate.

Batch size has practical limits. While Fill with Gemini supports up to 3,000 cells per request, selecting and generating via the formula method is capped at the first 350 selected cells in one pass according to the help documentation. Large jobs may take several minutes.

## Tips for reliable results

Write specific prompts. Tell the model the exact format you want (one word, one sentence, a fixed list of categories). Vague instructions produce inconsistent output.

Include column headers or a short description of the table so Gemini understands context during drag-and-drop fills.

Always review sources on research or factual answers. The citations let you confirm the underlying pages quickly.

Test on a small sample first. Run the formula on 10–20 rows, check quality and confidence, then expand to the full column.

For hybrid workflows, pair Sheets AI with other Gemini tools. You can export the categorized results and feed them into a larger analysis, or use them as input for the Gemini app. See our earlier guide on [using Gemini Decision 2 for fast multimodal scoring](/blog/how-to-use-gemini-decision-2-fast-multimodal-scoring/) if you need probability scores instead of free text.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fZyT6ahajHg"
    title="Meet the =AI() function in Sheets. Generate copy, summarize, and categorize data in seconds."
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Fill with Gemini and the =AI function turn repetitive text work into a single prompt. You can categorize feedback, draft short descriptions, or pull research with citations across thousands of rows. Stick to eligible plans, write precise instructions, verify sources, and respect the batch limits. Start with a small test range, then scale once the output matches your needs.

Official help pages and the Workspace updates blog remain the best places to confirm the latest availability and quotas.

## Sources

- [Use the AI function in Google Sheets](https://support.google.com/docs/answer/15877199) — Google Docs Editors Help
- [70 of our most helpful tips and prompts of 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/) — Google Blog, December 21, 2026
- Workspace updates on Fill with Gemini source citations and 3,000-cell limit (October 2026)
- Google Workspace plan eligibility for Gemini features
