---
title: "How to Use Claude Design in Any Claude Conversation"
description: "Step-by-step guide to Claude Design in Claude chats after the standalone site closed. Create prototypes and one-pagers on Free and Pro."
pubDate: 2026-12-15T14:00:00
heroImage: "https://images.unsplash.com/photo-1758626099012-2904337e9c60?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai"]
noindex: false
---

Anthropic closed the separate Claude Design site at claude.ai/design on 14 December 2026. Going to that address now opens Claude. Design work continues inside any conversation, Claude Code, or the Artifacts tab.<grok type="render_inline_citation" citation_id="259" />

You no longer switch tools to turn a brief into a visual. Claude builds the design on a canvas beside your chat. You refine it with more prompts, direct canvas edits, or comments. The feature is available on Free, Pro, Max, Ultra, Team, and Enterprise plans and is on by default.<grok type="render_inline_citation" citation_id="262" />

This guide shows exactly how to start, iterate, and export designs from a normal Claude conversation.

## What changed on 14 December 2026

Claude Design has been an artifact type inside Claude since earlier in 2026. The December change finished the move. The standalone site is gone. Projects and design systems can still be moved or downloaded from the Artifacts page in Claude, but chats and comments from the old site do not transfer and can no longer be read.<grok type="render_inline_citation" citation_id="259" />

New designs open on a full canvas. You can start one from any chat, from Claude Code with the `/design` command, or from the Artifacts tab. On-canvas editing and design-system support travel with the feature.<grok type="render_inline_citation" citation_id="271" />

If you had work on the old site, move or download it from the Artifacts page before Anthropic deletes remaining files. A moved project becomes an artifact. A download is a ZIP of the project files only.

![Laptop showing an AI workspace interface on a wooden desk](https://images.unsplash.com/photo-1758626099012-2904337e9c60?auto=format&fit=crop&w=800&q=80)

## Where you can start a design

You have three main entry points:

- **Any conversation.** Type a request such as “Make a one-pager from this proposal” or select Output > Design in the message box. Claude places the canvas next to the chat.
- **Artifacts tab.** Open the Artifacts tab (or Library on some plans) and choose a Design template, then click New.
- **Claude Code.** Ask Claude to turn an idea into a design or type `/design`. You can also hand a finished design off to Claude Code later.

The same design system, if one is set up, applies across these entry points. Free users can create designs; paid plans add fuller design-system features.<grok type="render_inline_citation" citation_id="271" />

## Step-by-step: create your first design

1. Open a new chat at claude.ai or in the desktop app.
2. Choose Output > Design or simply describe what you need. Example prompt: “Create a mobile onboarding flow with four screens that explains our core features to new users. Use a clean layout with clear calls to action.”
3. Attach context if you have it—screenshots, an existing document, or a link to a codebase. Claude uses this to match style and structure.
4. Review the canvas that appears beside the conversation. Claude generates a working version you can click through.
5. Refine. Reply in chat (“Make the headline larger and change the primary color to teal”), edit directly on the canvas, or leave an inline comment on a specific element.
6. Export or share when ready. Options include PDF, PowerPoint-style decks, or a handoff to Claude Code.

The flow stays in one place. You do not leave the conversation to open a separate design tool.<grok type="render_inline_citation" citation_id="271" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_0fvC-9TjIk"
    title="How to Use Claude Design (Beginner to Pro in 20 Mins)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Set up or attach a design system

A design system keeps colors, typography, and components consistent. Claude can import one from a GitHub repository, uploaded design files, or your local codebase via the `/design-sync` command in Claude Code.

Once attached, Claude builds with your real components and checks its output against the system before you see it. Teams on Team and Enterprise plans can share a default system; an Owner or Primary Owner controls the setting.<grok type="render_inline_citation" citation_id="271" />

If you previously created design systems on the standalone site, you can move them from the Artifacts page. Free plans do not include full design-system support inside Claude, but you can still download owned systems.<grok type="render_inline_citation" citation_id="262" />

![Modern desk setup with computer, lamps, and keyboard ready for design work](https://images.unsplash.com/photo-1755720233957-2f4a35057d06?auto=format&fit=crop&w=800&q=80)

## Hand off to Claude Code

When a design is ready to become working software, open the menu under the design name and choose Hand off to Claude Code. Claude Code continues from the existing files instead of starting from a screenshot.

In the other direction, use `/design-sync` in Claude Code to pull components into Claude Design so new work stays on brand. This loop shortens the path from concept to code for small teams and individual builders.<grok type="render_inline_citation" citation_id="271" />

For related Claude workflow details, see our earlier post on [Claude Cowork and chat unification](/blog/claude-cowork-chat-unified/).

## Tips for better results

Be specific in the first prompt. Include the goal, the layout you prefer, the content that must appear, and the audience. Claude will ask clarifying questions if details are missing.<grok type="render_inline_citation" citation_id="271" />

Upload reference images early. A screenshot of a preferred style or a competitor page gives Claude a clearer target than a text description alone.

Edit on the canvas for small tweaks. Drag elements, adjust spacing, or type changes directly instead of describing every pixel in chat.

Watch usage. Design generation counts toward your normal Claude limits. Paid plans give more headroom for longer sessions.

Start simple. A one-pager or three-screen flow is easier to iterate than a full multi-page site on the first try.

## Conclusion

Claude Design now lives where you already work. The December 14 closure of the standalone site removed the extra tab without removing the capability. Open a chat, describe the visual you need, and refine the canvas until it matches your brief. Design systems and Claude Code handoff keep the output consistent and usable downstream.

Try it on your next one-pager or prototype. The same conversation that clarifies the idea can produce the first visual version.

## Sources

- [Claude Design is now built into Claude](https://claude.com/changelog/claude-design-built-into-claude) — Claude changelog, 14 December 2026
- [Get started with Claude Design](https://support.claude.com/en/articles/14604416-get-started-with-claude-design) — Claude Help Center
- [Claude Design product page](https://claude.com/product/design) — Anthropic
- [Move from standalone Claude Design to Claude](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude) — Claude Help Center
