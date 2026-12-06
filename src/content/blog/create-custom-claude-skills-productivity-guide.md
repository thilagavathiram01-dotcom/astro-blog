---
title: "How to Create Custom Claude Skills for Productivity"
description: "Step-by-step guide to building, packaging, and uploading custom Claude Skills with SKILL.md to automate repeated workflows."
pubDate: 2026-12-06T15:30:00
heroImage: "https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "productivity"]
noindex: false
---

Repeated tasks waste time when you re-explain the same steps to Claude every session. Custom Skills fix this. A Skill is a folder containing a SKILL.md file that teaches Claude your specific workflow once. Claude then loads it automatically when the task matches.

This guide shows how to create one for the Claude app. You write or record the instructions, package them as a ZIP, and upload them under Customize. The result is consistent output without long prompts.

![Person working on a laptop with code on the screen](https://images.unsplash.com/photo-1763568258239-d3b5c95019af?auto=format&fit=crop&w=800&q=80)

## Prerequisites

Custom Skills require code execution to be enabled. Go to Settings and turn it on. Skills work on Free, Pro, Max, Ultra, Team, and Enterprise plans. Recording a skill is limited to Pro, Max, Ultra, and Team plans in Cowork on Claude for Mac.

You need a clear, repeatable task. Good candidates include formatting reports, applying brand rules, summarizing data in a fixed structure, or following a checklist. Vague goals produce weak Skills.

## Record a skill on Mac

On Claude for Mac you can record a workflow instead of writing the file by hand. Open Cowork. Click the + button in the composer and choose Record a skill, or go to Customize > Skills, click Add, and select Record your screen.

Grant the Accessibility and Screen Recording permissions when macOS asks. Close sensitive windows first. Do not type passwords or show private data during the recording.

Start the recording and perform the task normally. Narrate your choices so Claude understands the reasons behind steps. A recording lasts up to about ten minutes. Click Done when finished. Claude reviews the capture and proposes a Skill. Expand the proposal to read it, then Save or Dismiss.

The video itself is not kept. Screenshots from the session remain in the Cowork task until you delete the task.

## Create the SKILL.md file

Create a folder named after your skill in lowercase letters, numbers, and hyphens. Inside it, create SKILL.md. The file must begin with YAML frontmatter.

Required fields are name and description. The name is human-friendly and up to 64 characters. The description (up to 200 characters in the Claude app docs) tells Claude when to invoke the Skill. Make it specific.

Example frontmatter:

```yaml
---
name: weekly-status
description: Compiles a weekly status report in the team format. Use when asked for a status update, weekly recap, or progress summary.
---
```

Below the frontmatter, write the instructions in Markdown. Use short imperative steps. Include examples of good output. Reference any supporting files you add later.

```markdown
# Weekly Status Report

1. List completed items from the past seven days.
2. Note blockers or items still in progress.
3. List the three highest-priority tasks for next week.
4. Use bold section titles and bullet points.
5. Keep the full report under 300 words.
```

Optional fields such as dependencies can list required packages if the Skill uses scripts. Keep the main file focused. Put large references in separate files inside the folder so they load only when needed.

## Package and upload the Skill

Ensure the folder name matches the name field. Zip the folder so the skill folder is the root of the ZIP (not nested inside another folder).

In Claude, go to Customize > Skills. Click the + button, then Create skill or Upload a skill. Select your ZIP. The Skill appears in your list and can be toggled on or off.

Custom Skills you upload are visible only to you until you share them. On Team and Enterprise plans you can share with specific people, groups, or the whole organization. Admins can see names and sharing status but not the file contents of private Skills.

After upload, test with ordinary language requests that match your description. If Claude does not trigger the Skill, edit the description to include the exact phrases you use. Adjust the instructions if the output format is wrong.

![Laptop on a desk showing programming code](https://images.unsplash.com/photo-1763568258187-a0d90864ed66?auto=format&fit=crop&w=800&q=80)

## Examples and best practices

A brand guidelines Skill can list official colors, fonts, and logo rules. Claude applies them every time you ask for a presentation or document. A data-extraction Skill can specify the exact CSV columns and validation rules for invoices.

Start simple. Use Anthropic’s pre-built Skills first to see the pattern. Write the description for Claude, not for humans. Include trigger phrases. Organize by purpose—one Skill per workflow.

Test with several prompts. Iterate on the description if activation is unreliable. Avoid putting secrets in the Skill. Review any scripts before uploading.

Skills work with connectors. For combining them with external tools, see our guide on [How to Use Claude Skills with MCP Servers](/blog/how-to-use-claude-skills-with-mcp-servers/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kS1MJFZWMq4"
    title="Creating custom Skills with Claude"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Custom Skills turn one-time instructions into reusable workflows. Create a folder, write a clear SKILL.md with a specific description, package it as a ZIP, and upload it. Or record the task on Mac and let Claude draft the Skill for you. Test thoroughly, then share with your team when ready.

Pick one repeated task this week. Build the Skill. The time you save compounds every time Claude follows your exact process.

## Sources

- Anthropic Help Center: How to create custom skills — https://support.claude.com/en/articles/12512198-how-to-create-custom-skills
- Anthropic Help Center: Use skills in Claude — https://support.claude.com/en/articles/12512180-use-skills-in-claude
- Anthropic YouTube: Creating custom Skills with Claude — https://www.youtube.com/watch?v=kS1MJFZWMq4
