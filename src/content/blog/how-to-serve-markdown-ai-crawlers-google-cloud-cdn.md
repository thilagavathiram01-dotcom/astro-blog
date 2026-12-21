---
title: "How to Serve Markdown to AI Crawlers with Google Cloud CDN"
description: "Step-by-step guide to serving lightweight Markdown to AI crawlers via Google Cloud CDN and the AICO Terraform module."
pubDate: 2026-12-21T14:00:00
heroImage: "https://images.unsplash.com/photo-1752742111841-f490c48aa668?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "google", "how-to"]
noindex: false
---

AI crawlers increasingly pull page content directly instead of following links. A Google Cloud blog post published mid-December 2026 outlined a practical way to serve them clean Markdown while keeping normal HTML for people and Googlebot. The post was later removed, but the open-source AI Content Optimizer (AICO) Terraform module it pointed to remains available.

This guide shows how to generate Markdown ahead of time, detect AI crawlers at the edge, and deliver the files from Cloud CDN. Google Search does not use Markdown or llms.txt files, so the setup targets other AI systems.

## Why Markdown Helps AI Crawlers

Many AI crawlers skip JavaScript. Single-page apps can return an empty shell. Generic parsers also struggle with tables, prices, and product specs buried in heavy HTML.

A pre-rendered Markdown file solves both problems. In the Google Cloud example, a template-heavy product page dropped from about 150 KB of HTML to roughly 2 KB of Markdown before compression. Smaller responses cut egress costs and keep bot traffic off your origin servers.

Markdown also gives you control over the exact text an AI system sees. Headings, lists, and tables stay intact without menus, scripts, or styling.

![Laptop screen showing lines of code in a dark editor](https://images.unsplash.com/photo-1763568258239-d3b5c95019af?auto=format&fit=crop&w=800&q=80)

## How the Edge Pattern Works

The recommended flow has three stages:

1. **Generate** Markdown offline from your sitemap or build process. Store the files in Cloud Storage.
2. **Identify** AI crawlers at the load balancer using Service Extensions. Check User-Agent, known IP ranges, or the Accept: text/markdown header.
3. **Deliver** the Markdown from Cloud CDN’s global cache. Humans and traditional search crawlers such as Googlebot continue to receive the normal HTML.

The design adds routing beside your existing load balancer. You do not move IP addresses, SSL certificates, or backends. Removing the rules restores the original setup.

Because generation happens on a schedule, production servers stay out of the request path. AICO refreshes content from the sitemap every six hours and falls back to the live page if a Markdown version is missing.

## Deploy with the AICO Terraform Module

AICO is an open-source Terraform module published by Mike Hansen, one of the Google Cloud post’s authors. It runs entirely inside your own Google Cloud project on top of an existing global external Application Load Balancer.

### Prerequisites

- Google Cloud project with billing enabled
- Existing global external Application Load Balancer with Service Extensions enabled
- gcloud CLI authenticated with Application Default Credentials
- Terraform 1.9 or later

### Steps

1. Clone the repository: `git clone https://github.com/mikehansen20/cloudcdn-ai-content-optimizer`
2. Review the README and set required variables (project ID, load balancer details, sitemap URL).
3. Run `terraform init` then `terraform plan` to inspect changes.
4. Apply with `terraform apply`. The module creates Cloud Storage buckets, a scheduled Cloud Run or similar pipeline, Service Extensions rules, and CDN configuration.

Extraction uses a hybrid approach. JSON-LD structured data is pulled deterministically when present. Complex pages escalate to Gemini 3.5 Flash via Vertex AI only when needed. No model call happens on the live request path.

The module also generates llms.txt and optionally llms-full.txt indexes.

![Computer screen displaying HTML and web development code](https://images.unsplash.com/photo-1607706189992-eae578626c86?auto=format&fit=crop&w=800&q=80)

## llms.txt Example

An llms.txt file is a plain Markdown index of key pages. AICO can produce one automatically. A minimal version looks like this:

```
# Your Site Name

> One-sentence description of the site.

## Key Pages

- [Home](https://example.com/): Overview of the product.
- [Pricing](https://example.com/pricing): Current plans and costs.
- [Docs](https://example.com/docs): Technical guides.
```

Google Search documentation states that Search does not use llms.txt or Markdown files for ranking or AI features such as AI Overviews. Keeping the file for other systems is fine and does not affect Google visibility.

## Comparison with Cloudflare Markdown for Agents

Cloudflare offers a similar feature that converts HTML to Markdown on the fly when a client sends Accept: text/markdown. AICO generates files ahead of time and serves them from cache. The Google Cloud approach keeps everything inside your project with no third-party vendor in the request path.

Both methods reduce payload size. Pre-generation gives more predictable performance and lets you review the Markdown before it is served.

## Tips and Caveats

- Keep the Markdown equivalent to the content human visitors see. The authors of the original post noted this distinction avoids cloaking concerns.
- Monitor Cloud CDN cache hit rates and egress costs after deployment.
- The original Google Cloud blog post was removed a few days after publication. Rely on the public AICO repository and Google Cloud documentation for Cloud CDN, Load Balancing, and Service Extensions.
- Test with a known AI crawler User-Agent before full rollout.
- For related Google Cloud AI access patterns, see our guide on [accessing OpenAI models in Google Cloud Model Garden](/blog/access-openai-models-google-cloud-model-garden/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ftocllBHpe0"
    title="Getting started with Cloud CDN"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Serving pre-rendered Markdown from Cloud CDN lets AI crawlers read clean content while protecting your origin servers and reducing transfer costs. The AICO Terraform module provides a ready starting point that stays inside your Google Cloud project.

Google Search continues to use normal HTML and does not rely on these files. For other AI systems that struggle with JavaScript-heavy or template-heavy pages, the edge Markdown pattern is a practical, controllable option.

## Sources

- Google Cloud Blog (archived references to the December 2026 post by Vinod Muralidhar and Mike Hansen)
- AI Content Optimizer (AICO) open-source Terraform module: github.com/mikehansen20/cloudcdn-ai-content-optimizer
- Google Search Central guidance on generative AI features (Search does not use llms.txt or Markdown)
- Official Cloud CDN and Load Balancing documentation
- YouTube: Getting started with Cloud CDN (Google Cloud Tech)
