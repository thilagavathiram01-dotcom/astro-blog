---
title: "How to Use Amazon Ergo on Bedrock: Open-Weights Guide"
description: "Step-by-step guide to access Amazon Ergo 1.1T open-weights model on Bedrock for coding agents, with pricing, speed, and Hugging Face options."
pubDate: 2026-12-02T12:00:00
heroImage: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai"]
noindex: false
---

Amazon released Ergo on December 1, 2026, its first open-weights frontier model. Built for software engineering and agentic workflows, the 1.1 trillion parameter mixture-of-experts model runs on Amazon Bedrock at competitive pricing and high speed. This guide shows how to access it, call it for coding tasks, and understand the open-weights option.

Ergo uses 55 billion active parameters per token and supports a 1 million token context window. Amazon positions it as a strong U.S. open-weights alternative for long-running agent work. Teams already on AWS can add it without switching platforms.

![Rows of server racks in a data center](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

## What Amazon Ergo offers

Ergo ranks first among U.S. open-weights models on the seven coding benchmarks Amazon reported. It places first or second among broader open-weights comparisons on several public tests. On Amazon’s internal AI SWE benchmark it scored 65.4. Amazon states it finishes AI SWE tasks in 14.3 minutes at $1.41 per task on average.

Pricing on Bedrock is $1 per million input tokens, $0.03 per million cached input tokens, and $3 per million output tokens. The model generates more than 400 output tokens per second. A limited-preview Turbo mode on Trainium3SR reaches 2,200 tokens per second. Prompts and outputs are not used for training, and Bedrock provides zero data retention options along with IP indemnity for outputs.

## Step 1: Enable Ergo in Amazon Bedrock

Sign in to the AWS Management Console and open Amazon Bedrock. Navigate to the Model access page or the model catalog. Search for Amazon Ergo. Select the model and request access if it is not already enabled for your account. Access is available through US and Global cross-Region inference profiles.

Confirm that your IAM user or role has permissions for bedrock:InvokeModel and related actions. Enable the Bedrock service in the Regions you plan to use. Once enabled, the model appears under foundation models for inference.

## Step 2: Call Ergo from the console or SDK

In the Bedrock console, open the playground for Ergo. Paste a coding or agent prompt and generate a response. For production use, call the InvokeModel or Converse API with the model ID for Amazon Ergo. Use the AWS SDK for your language or the Bedrock Agent SDK if you are building multi-step agents.

A simple Python example with boto3 looks like this: create a Bedrock Runtime client, pass the model ID, and send a messages payload. Set temperature and max tokens according to your task. Monitor token usage and latency in CloudWatch.

![Colorful code displayed on a computer monitor](https://images.unsplash.com/photo-1487058792275-0ad4aaf24ca7?auto=format&fit=crop&w=800&q=80)

## Step 3: Use Ergo with coding agents and tools

Amazon states Ergo works with existing coding tools including Claude Code, Codex, OpenCode, and Kiro. Configure the tool’s model endpoint or provider settings to point at the Bedrock Ergo model ID. For agentic loops, pair the model with Bedrock Agents or your own orchestration that calls tools and verifies results.

Because the context window is 1 million tokens, you can pass large codebases or long design documents in a single request. Amazon reports strong results on DeepSWE (74.2 percent) and other agentic coding benchmarks. Test with a small feature request first, then scale to multi-file changes.

## Step 4: Download open weights from Hugging Face

The weights are available on Hugging Face under the Amazon-FMR organization as Ergo. The license is the Amazon Ergo Open-Weights License. It permits commercial use, fine-tuning, and redistribution subject to the acceptable use policy. Downloads are large: the MXFP4 version is approximately 626 GB.

Self-hosting requires multi-GPU hardware. You can run the model with SGLang or vLLM. For fine-tuning, use Amazon SageMaker AI with ready-made recipes or your own. Most teams start on Bedrock and move to self-hosting only when they need full control or custom data.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/6-LdlFZfW9c"
    title="Introducing Amazon Ergo: A Frontier Open Weight Model"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for production use

Start with cross-Region inference profiles to balance cost and latency. Enable prompt caching for repeated prefixes to reduce input costs. Compare Ergo against other models you already use on the same tasks; Amazon’s internal results show it ahead of prior-generation closed models on some held-out work. Review the Frontier Model Safety Report when Amazon publishes it.

If you are already building agents on Google Cloud, see our guide to [accessing OpenAI models in Model Garden](/blog/access-openai-models-google-cloud-model-garden/). The choice between platforms often comes down to existing commitments and data residency needs.

## Conclusion

Amazon Ergo gives teams a high-capability open-weights model that is immediately usable on Bedrock. Enable the model, test it in the playground or via the API, and integrate it with your preferred coding agent. The combination of speed, cost, and open weights makes it a practical option for software engineering workflows that previously required closed models.

## Sources

- Amazon, Introducing Amazon Ergo, December 1, 2026: https://www.aboutamazon.com/amazon-ergo
- AWS, Amazon Ergo open weight foundation model is now available on Amazon Bedrock, December 1, 2026: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/
- AWS product page: https://aws.amazon.com/products/ergo/
- AWS Developers YouTube, Introducing Amazon Ergo: https://www.youtube.com/watch?v=6-LdlFZfW9c
