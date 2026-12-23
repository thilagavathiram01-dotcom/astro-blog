---
title: "Anthropic OSS Scanner: 21,337 Fixes in Two Months"
description: "Anthropic's free OSS Scanner sent 85,077 reports and drove 21,337 patches. Step-by-step enrollment and results from the Dec 2026 update."
pubDate: 2026-12-23T14:00:00
heroImage: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "security", "developer", "ai-tools"]
noindex: false
---

Open-source maintainers received 85,077 vulnerability reports from Anthropic's free OSS Scanner in roughly two months. They patched 21,337 of them. High- and critical-severity findings saw a 36% fix rate.

The December 22, 2026 update from Anthropic's Frontier Red Team details these early results. The tool uses Claude models to scan enrolled projects at no cost to maintainers. Reports arrive with reproducers and candidate patches, generated without prior human review.

This guide covers what the numbers mean, how the scanner works, and the exact steps to enroll an eligible project.

## What the numbers show

As of December 15, 2026, 594 projects had enrolled. The scanner sent 85,077 reports. Maintainers patched 25% overall and 36% of the 12,253 high- or critical-severity reports (4,378 fixes).

Median time to fix stood at 6.6 days overall and 4.7 days for high/critical findings. Within two weeks of the first reports on October 15, maintainers had fixed as many high- and critical-severity issues as the previous six months of Anthropic's manual coordinated vulnerability disclosure (CVD) program.

External reviewers confirmed accuracy. In early December they judged 99 of 100 high- and critical-severity findings met Anthropic's CVD bar. Medium-severity reports hit 94% and low-severity 76%. Severity ratings matched external reviewers on 78% of 186 confirmed findings.

![Server racks in a data center](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## How OSS Scanner operates

Core maintainers enroll by opening a pull request on the anthropics/oss-scanner GitHub repository. They add a `projects/<name>/project.yaml` config plus a Dockerfile that builds the project.

Anthropic builds the project in an isolated VM with network access, then scans it with no internet. Agents double-check findings, perform root-cause analysis, and propose patches. A second agent vets the patches before they go out.

84% of reports arrived with at least one Claude-vetted patch. Issues with a patch were about 40% more likely to be fixed within two weeks. Of merged patches, maintainers used 17% unchanged, made slight edits to 49%, and rewrote or replaced 34%.

Claude-written patches that were merged unchanged were reverted only 0.2% of the time within 14 days, versus 2.3% for maintainer-written patches. 85% of Claude patches fully addressed the issue without introducing a new one, compared with 62% of maintainer-written ones (with the caveat that maintainers often handle more complex cases).

Scans have grown more thorough. On the same test codebases the October version found 369 issues, November found 584, and December found 734.

## Step-by-step enrollment

1. Confirm your project meets the eligibility criteria. Anthropic prioritizes projects with critical impact on infrastructure and user security, similar to Google's OSS-Fuzz guidelines. Decisions are case-by-case.

2. Fork or clone the anthropics/oss-scanner repository.

3. Create the directory `projects/<your-project-name>/`.

4. Add `project.yaml` with required fields: repo URL, primary_contact email, and path to your Dockerfile. Optional fields include threat_model, report_guidelines, and severity cutoffs.

5. Supply a Dockerfile that builds a runnable version of the project (network allowed during build).

6. Open a pull request. Anthropic reviews and merges eligible enrollments.

7. After merge the scanner imports the project, builds it, and begins periodic scans. Reports arrive by email (or via GitHub Security Advisories if configured).

New features in the December update include private GitHub Security Advisories, dependency risk alerts, custom report and patch guidelines, and severity filters.

![Code on a computer screen](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=800&q=80)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/sDpkV_iEnck"
    title="Find and fix security vulnerabilities with Claude"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Costs and practical tips

Anthropic covered an estimated $8.7 million in API costs for the two months, or roughly $79 per report ($550 if counting only high/critical). Maintainers pay nothing.

Tips for maintainers:

- Provide a clear threat model in your config so severity ratings better match your priorities.
- Start with higher severity cutoffs if volume is high; you can lower them later.
- Review patches carefully. Even high-quality ones benefit from your domain knowledge.
- Use the GitHub Security Advisories option for private tracking.
- Combine with existing tools. The scanner complements rather than replaces fuzzing or manual review. See also our guide to [Android 17 advanced protection features](/blog/android-17-advanced-protection-six-features/).

Reports can still contain ordinary bugs or hardening suggestions at lower severities. High- and critical-severity findings have shown strong validity in external checks.

## Conclusion

OSS Scanner has shifted the bottleneck from discovery to triage for the 594 enrolled projects. The combination of high-signal high-severity findings, ready patches, and zero cost has produced 21,337 fixes in two months. Eligible maintainers can enroll today via a single pull request.

**Sources**

- Anthropic: OSS Scanner: Early results and updates (December 22, 2026)
- Anthropic: Launching an opt-in vulnerability-finding service for open-source software (October 8, 2026)
- GitHub: anthropics/oss-scanner repository
