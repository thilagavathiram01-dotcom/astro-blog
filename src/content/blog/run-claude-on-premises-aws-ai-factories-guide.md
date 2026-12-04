---
title: "How to Run Claude On-Premises with AWS AI Factories"
description: "Step-by-step guide to deploy Claude models on-premises via AWS AI Factories for data sovereignty, with Bedrock APIs and security details."
pubDate: 2026-12-04T10:30:00
heroImage: "https://images.unsplash.com/photo-1564457461758-8ff96e439e83?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "security", "ai"]
noindex: false
---

Organizations that must keep sensitive data inside their own facilities can now run Anthropic’s Claude models on premises. On December 2, 2026, AWS and Anthropic announced that Claude is available through AWS AI Factories, with inference staying inside the customer’s data center.

This is the first time Claude has been offered in this on-premises form. Banks, government agencies, and other regulated teams that previously could not send prompts to the public cloud now have a managed path that still uses familiar Amazon Bedrock APIs.

![Rows of server cabinets in a modern data center](https://images.unsplash.com/photo-1564457461758-8ff96e439e83?auto=format&fit=crop&w=800&q=80)

## What AWS AI Factories provides

An AWS AI Factory is dedicated infrastructure that AWS installs and operates inside a facility the customer owns or leases. The customer supplies the physical space, power, and cooling. AWS deploys the accelerators (Trainium or NVIDIA GPUs), networking, storage, and services, and holds the deployment to the same security and operational standards as an AWS Region, backed by service-level agreements.

Claude is served through Amazon Bedrock inside that factory. Prompts and outputs stay on premises by default. AWS states that the Nitro System provides zero operator access on the GPUs, so neither AWS operators nor the model provider can access customer data. Model providers also do not train on that data.

Available models include Claude Opus, Sonnet, and Haiku. Access to Claude Fable varies by geography. New models become available in an AI Factory when they launch in AWS Regions, using the same Bedrock capabilities and APIs. Tools such as Claude Code can be pointed at the on-premises endpoint.

Early organizations exploring the option include Turkish bank Akbank, Brazilian legal-tech company Forlex, and Brazilian energy company Petrobras.

## How the deployment works

You do not download weights or stand up the hardware yourself. AWS builds and operates the stack. Once live, the AI Factory connects to the AWS services, tools, and data pipelines you already use. A private connection to the customer’s local network is available. The factory is accessed through the standard management console and API endpoints of its parent AWS Region.

Anthropic’s Enterprise Frontier Safeguards (in public beta) will also be available in these environments. The offering is available in approved geographies and is obtained through your Anthropic or AWS account team. Pricing has not been published publicly; deployments are sized for larger environments that start at thousands of chips.

![Close-up of network cables connected to server equipment](https://images.unsplash.com/photo-1682559736721-c2e77ff4c650?auto=format&fit=crop&w=800&q=80)

## Step-by-step: Getting Claude on premises

1. **Assess requirements.** Confirm you have suitable data-center space, power, and cooling capacity. Review local data-sovereignty rules and identify the workloads that must stay on premises. Decide which Claude model family (Opus, Sonnet, Haiku) best matches the latency and capability needs.

2. **Contact your account teams.** Reach out to your Anthropic account team and your AWS account team. Request information on AWS AI Factories for Claude. They will discuss geography availability, operator nationality and security-clearance agreements, capacity planning, and the evaluation process. Setup typically takes months.

3. **Agree on the deployment.** Jointly define the physical site, power draw, accelerator mix (Trainium, NVIDIA, or both), and the parent AWS Region. Sign the agreements that cover operation, SLAs, and data handling.

4. **AWS installs and validates.** AWS deploys the hardware and software. After acceptance testing, the Bedrock endpoint becomes available. Point existing applications, Claude Code, or custom agents at the new endpoint using the same API calls you already use in the cloud.

5. **Integrate and test.** Run a controlled pilot with non-sensitive then sensitive data. Verify that prompts and outputs remain inside your facility. Enable logging, IAM controls, and any required safeguards. Monitor latency and throughput. Scale capacity as needed under the joint plan.

6. **Operate under shared responsibility.** You continue to manage your applications, user permissions, and internal policies. AWS operates the infrastructure. Review CloudTrail (or equivalent) logs and conduct periodic access reviews.

## Claude Managed Agents on Bedrock

In the same announcement, Claude Managed Agents for Amazon Bedrock entered preview. This is a separate offering in which AWS operates Anthropic’s agent harness. Long-running agents can plan, call tools, and work for hours; the tools and code stay in the customer’s AWS account. The managed-agents service can also run inside an AI Factory. For teams already building agents on Bedrock, this reduces operational overhead while keeping data inside AWS boundaries.

If you are evaluating open-weights options on the same platform, see our guide to [using Amazon Ergo on Bedrock](/blog/amazon-ergo-open-weights-bedrock-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PK5g1x5cKOQ"
    title="Anthropic Expands AWS Partnership With New AI Tools"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Security and sovereignty considerations

The primary value is data residency: inference occurs on hardware inside your building. Zero-operator-access claims and the Nitro System are designed to prevent AWS staff and the model provider from reading prompts or outputs. You and AWS jointly agree on the nationality and clearance level of the operators who can enter the facility.

An AI Factory still connects to a parent AWS Region over the AWS global network for management. Plan for that connectivity and for any residual dependencies. There is no publicly described fully disconnected mode. For the highest-sensitivity workloads, conduct your own risk assessment and keep a fallback path (cloud Bedrock or another approved model) until acceptance testing is complete.

## Tips for successful adoption

- Start the conversation early; capacity and site preparation take time.
- Map which data truly must stay on premises versus what can remain in the public cloud to control cost.
- Re-use existing Bedrock code and IAM patterns so the application layer changes little.
- Test Claude Code and any agent harnesses against the on-premises endpoint before production cut-over.
- Document the shared-responsibility model clearly for auditors and compliance teams.
- Monitor Anthropic and AWS updates for new model availability and safeguard features.

## Conclusion

AWS AI Factories give regulated organizations a practical way to run frontier Claude models while keeping inference inside their own facilities. The combination of AWS-operated infrastructure, Bedrock APIs, and zero-operator-access hardware addresses long-standing data-sovereignty barriers. Contact your account teams to evaluate fit, then follow the joint deployment process to bring the endpoint online and integrate it with your existing tools and agents.

## Sources

- AWS, AWS AI Factories now bring Anthropic and OpenAI models to customers’ own data centers, December 2, 2026: https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/
- Anthropic, Run Claude on premises via AWS AI Factories, December 2, 2026: https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories
- Amazon, AWS and Anthropic bring Claude on-premises via AI Factories, December 2, 2026: https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents
- Bloomberg Tech, Anthropic Expands AWS Partnership With New AI Tools: https://www.youtube.com/watch?v=PK5g1x5cKOQ
