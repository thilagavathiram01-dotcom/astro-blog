---
title: "How to Build Mini-Apps with Google Sheets Canvas in 28 Languages"
description: "Step-by-step guide to creating interactive dashboards and mini-apps in Google Sheets Canvas using Gemini prompts in 28 languages."
pubDate: 2026-12-08T14:00:00
heroImage: "https://images.unsplash.com/photo-1759752393975-7ca7b302fcc6?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["google", "gemini", "tutorials", "productivity", "how-to"]
noindex: false
---

Google Sheets Canvas turns ordinary spreadsheet data into interactive mini-apps with a single natural-language prompt. On December 7, 2026, Google expanded the feature from English only to 28 additional languages.

Sales teams in Brazil, project managers in Tokyo, and analysts in Berlin can now describe dashboards, kanban boards, and calendars in their own language. The generated canvas appears fully localized while the underlying data stays untouched.

![Person working with a spreadsheet on a laptop](https://images.unsplash.com/photo-1783113938335-ba83ccde7f5f?auto=format&fit=crop&w=800&q=80)

## What Sheets Canvas Does

Sheets Canvas is a Gemini-powered layer that sits on top of your spreadsheet. You describe the view you want. Gemini builds an interactive interface that stays in sync with the source data.

Changes made in the canvas update the sheet. Edits in the sheet update the canvas. No formulas or coding required for basic layouts.

Supported examples include kanban boards with drag-and-drop status updates, gallery views of records, calendar layouts for dates, and metric dashboards with filters.

The feature requires an eligible plan: Business Standard or Plus, Enterprise Standard or Plus, Google AI Pro or Ultra, or the Google AI Pro for Education add-on. Creating and editing canvases is subject to per-user usage limits.

## How to Create a Canvas

Open a standard Google Sheets file stored in Google Drive. Excel files must be saved as Google Sheets first.

Choose one of three entry points:

1. Click **Insert** > **Create a canvas**.
2. Click **Tools** > **Create canvas**.
3. Click the Canvas icon in the bottom bar and select **Create a canvas**.

A prompt box appears. Describe the mini-app in your preferred language. Example prompts:

- English: “Build a kanban board that groups tasks by status. Allow drag and drop to update progress.”
- Portuguese: “Crie um painel de pipeline de vendas interativo com filtros por região e estágio.”
- Japanese: “ステータス別にタスクをグループ化したカンバンボードを作成してください。”
- German: “Erstelle ein Dashboard mit Umsatz nach Region und offenen Bestellungen.”

Gemini generates the canvas in the language of your prompt. Titles, labels, and controls match the prompt language. Dates, numbers, and currencies follow the spreadsheet’s locale settings. The raw data itself is not translated.

The canvas opens as a new tab. Click **View data** at any time to see the source rows.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Uecn4GQ8Sag"
    title="How to create interactive dashboards and apps in Google Sheets"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Refine and Manage the Canvas

After the first generation, refine with follow-up prompts. Examples:

- “Convert this dashboard into dark mode.”
- “Add a filter for priority and sort by due date.”
- “Change the color scheme to match our brand.”

Rename the canvas from the toolbar. Delete it if needed. Access remains the same as the parent spreadsheet.

You can also publish the canvas as a standalone link. Viewers interact with the mini-app without opening the full sheet. Publishing options depend on your Workspace policies.

Canvas works only on the web version of Sheets. Mobile apps do not support it yet. The combined data across source tabs must stay under 1 million cells.

## Language Support Details

The 28 languages are: Spanish, Portuguese, Japanese, Korean, Italian, French, German, Chinese Simplified, Dutch, Hebrew, Polish, Turkish, Czech, Indonesian, Malay, Swedish, Danish, Norwegian, Arabic, Finnish, Vietnamese, Ukrainian, Greek, Thai, Romanian, Russian, Catalan, and Hungarian.

Rollout began on December 2, 2026, for both Rapid Release and Scheduled Release domains. Visibility can take up to 15 days.

Admins do not need to enable anything extra if Gemini in Sheets is already active for the user. Smart features must remain on.

For teams that already use Gemini inside Sheets for formula help or chart generation, Canvas adds a visual layer on the same data. See our earlier guide on [analyzing data with Gemini in BigQuery and Sheets](/blog/analyze-data-gemini-bigquery-step-by-step/) for complementary techniques.

![Woman working at an office desk with a laptop](https://images.unsplash.com/photo-1762341116319-05a8355fcfc9?auto=format&fit=crop&w=800&q=80)

## Practical Tips

Keep source data clean and on a single tab for best results. Canvas reads from one tab only.

Start with a clear, specific prompt that names the columns or categories you care about. Vague requests produce generic layouts.

Iterate in small steps. Generate a basic board, then add filters, then adjust colors or layout.

Check usage limits before large projects. Personal accounts may be restricted to a few generations per month.

Test locale settings if numbers or dates look wrong. The canvas respects the spreadsheet’s region, not the browser language.

## Conclusion

Sheets Canvas removes the friction of building visual tools from spreadsheet data. The December 2026 language expansion makes the capability practical for non-English teams worldwide.

Open any eligible sheet, describe the view you need in your language, and Gemini builds the interactive layer in seconds. The result stays synced and editable by anyone with access to the file.

## Sources

- Google Workspace Updates: Sheets canvas is now available in 28 additional languages (December 7, 2026)
- Google Docs Editors Help: Create a Sheets canvas
- Google Workspace Blog: Create data visualizations with Sheets canvas feature
