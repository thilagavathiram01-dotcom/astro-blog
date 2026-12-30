---
title: "Audit Android Apps with Play Policy Insights Skill"
description: "Install the Play Policy Insights skill via Android CLI and run pre-submission checks for data safety, permissions, and account deletion."
pubDate: 2026-12-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to"]
noindex: false
---

Google Play rejections slow down launches. The Play Policy Insights skill lets AI agents review your Android app against key policies before you submit. It checks data safety, restricted permissions, and account deletion requirements using official guidance.

This skill lives in the android/skills repository. It works with any agent that can read SKILL.md files, including Claude Code, Gemini, Antigravity, and Codex. Pair it with Android CLI for easy install and updates.

## What the skill checks

The skill focuses on three policy domains that often cause issues:

- Data safety declarations and actual data collection in code
- Restricted permissions and high-risk APIs
- Account deletion flows and demo login credentials for published apps

It cross-references your manifest, source, and (when available) existing Play Console Data safety form. The output is a compliance report with findings and suggested next steps. It is guidance, not a guarantee of approval.

![Android phone showing code next to a laptop](https://images.unsplash.com/photo-1607252650355-f7fd0460ccdb?auto=format&fit=crop&w=800&q=80)

## Install Android CLI and the skill

First install or update Android CLI. Download the installer from the official page and run it. Then confirm the version:

```bash
android --version
```

Initialize the base skill so your agent knows the CLI commands:

```bash
android init
```

Add the policy skill to your project root:

```bash
android skills add play-policy-insights --project=.
```

List installed skills to verify:

```bash
android skills list
```

Update later with `android skills update play-policy-insights` or `android skills update --all`.

For full CLI setup details, see our guide on [setting up Android skills with the CLI for any agent](/blog/setup-android-skills-with-cli-for-ai-agents/).

## Run the audit with your agent

Open your preferred coding agent in the project directory. Prompt it clearly:

"Audit this Android app for potential Google Play policy issues using the play-policy-insights skill. Focus on data safety, restricted permissions, and account deletion."

The agent loads the SKILL.md instructions. It runs a two-phase process:

1. Fact gathering and triage with a Python orchestrator script that maps the codebase.
2. Detailed analysis of activated goals (permissions, data safety parts, etc.), followed by aggregation and a critic review.

The skill creates a temporary scratch directory (`.scratch/play_policy_insights_<uuid>`) and writes intermediate JSON files there. At the end it generates `compliance_report.md`.

Agents that support sub-agents can run analysis in parallel (up to three at a time). Others execute the steps sequentially. The final report lists findings with severity and recommended fixes.

![Developer workspace with smartphone and laptop displaying code](https://images.unsplash.com/photo-1517430816045-df4b7de11d1d?auto=format&fit=crop&w=800&q=80)

## Interpret the report and fix issues

Open the generated compliance_report.md. Typical findings include:

- Undeclared data collection that appears in code but is missing from the Data safety form
- Sensitive permissions without prominent disclosure or user consent flows
- Missing or incomplete account deletion functionality
- Demo credentials that do not match published requirements

Fix the code or manifest, then re-run the skill. Update your Play Console Data safety form to match the code. Repeat until the high-priority items are resolved.

The skill also works alongside the official Play Policy Insights lint checks available in Android Studio (Code > Inspect for Play Policy Insights). Use both for broader coverage.

## Tips for better results

- Run the skill on a clean build after syncing Gradle.
- Include the full project root so the orchestrator can map modules and dependencies.
- Cross-check the report against the current Google Play Policy Center pages.
- Combine with other skills such as android-permissions-security for deeper permission audits.
- Keep skills updated so the policy text stays current.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/bpzna5zZW7c"
    title="Review potential policy risks early using the Android CLI and Google Play Policy Insights skill"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Play Policy Insights skill turns policy review into a repeatable agent task. Install it once with Android CLI, prompt your agent, and review the generated report before every major submission. This catches common rejection causes early and reduces back-and-forth with the Play review team.

Start with one project, verify the report against known issues, then add the skill to your standard pre-release checklist.

## Sources

- Android Developers Blog: Compose Previews, Crashlytics signals, profiling, and 40+ skills (15 December 2026)
- android/skills repository: play/play-policy-insights/SKILL.md
- Android CLI skills documentation: developer.android.com/tools/agents/android-cli
- YouTube: Android Developers, Review potential policy risks early using the Android CLI and Google Play Policy Insights skill
- Play Policy Insights in Android Studio: developer.android.com/studio/publish/insights
