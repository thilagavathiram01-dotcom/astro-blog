---
title: "How to Create a Chat Agent in Gemini Enterprise"
description: "Step-by-step guide to building a chat agent in Gemini Enterprise using natural language prompts or the flow builder for business automation."
pubDate: 2026-12-03T14:00:00
heroImage: "https://images.unsplash.com/photo-1775994121020-86426451f8bf?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Business teams need agents that answer questions, pull from company data, and complete routine tasks without writing code. Gemini Enterprise provides a chat agent builder that supports both quick prompt-based creation and a visual flow builder for more control.

This guide shows how to create one. You will start with a simple prompt, then move to the designer for multi-step workflows. The process takes minutes once your Google Cloud project is set up.

## What a Gemini Enterprise Chat Agent Does

A chat agent in Gemini Enterprise responds to user messages, uses connected data sources, and can call tools or subagents. It runs on Gemini models and inherits your organization's security and governance settings.

Unlike general chatbots, these agents stay inside your enterprise boundary. They can reference internal documents, knowledge bases, and approved tools while logging actions for review. The same agent can later connect to larger Agent Platform runtimes if you need code-level customization.

For developers who already use coding agents, see our related guide on [getting started with Google Cloud Gemini agent](/blog/get-started-google-cloud-gemini-agent/).

![Person working at a computer with code on screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Prerequisites

You need a Google Cloud project with Gemini Enterprise enabled. Access the Gemini Enterprise web app in your browser. Your account must have permission to create agents.

Optional but recommended: connect data sources such as Google Drive, BigQuery, or approved third-party tools before you start. This lets the agent ground answers in real information from the first test.

## Create a Chat Agent with a Prompt

The fastest path uses natural language.

1. Open the Gemini Enterprise web app.
2. In the navigation menu, select **+ New agent** then **Chat agent**.
3. The canvas opens in chat mode. Type a clear description of the agent's purpose. Example: "Help employees find answers in the HR knowledge base and summarize policy documents. Keep responses under 150 words and cite the source document."
4. Optional: Click **Manage your data** and enable the sources the agent should use.
5. Test the agent in the preview pane by asking sample questions. Adjust the prompt if answers miss key details.
6. Save the agent and share it with the appropriate group.

This method suits single-purpose agents that mainly answer questions. The system generates the underlying instructions and model configuration for you.

## Switch to the Flow Builder for More Control

When you need multi-step logic or subagents, use the designer.

1. From the same chat agent canvas, click **Proceed to builder**.
2. A default node named **My Agent** appears. Click it and set the name, description, and detailed instructions.
3. Choose the Gemini model. Use a Flash model for quick lookups. Reserve higher-capability models for complex reasoning.
4. Add data sources and tools under the relevant section. Upload extra reference files if needed.
5. Add starter prompts so users know what to ask.
6. To add subagents, hover over the main node and select **Add subagent**. Connect them in the flow for tasks such as research then summary then action.
7. Test the full flow with realistic inputs. Review the conversation path and tool calls.
8. Deploy or publish when the behavior matches your requirements.

The flow builder keeps the same chat interface for end users while giving you visibility into each step.

![AI interface on a laptop screen](https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=800&q=80)

## Tips for Better Agents

Write instructions that specify format, tone, and boundaries. Include what the agent should do when it lacks information instead of guessing.

Start with one clear job. Add capabilities only after the basic version works reliably in tests.

Review logs after the first day of use. Common fixes include tightening data source permissions or adding more starter prompts.

If you later need custom code, export or recreate the agent with the Agent Development Kit. The console version remains useful for non-developer owners.

## Conclusion

Gemini Enterprise lets you create a chat agent in minutes with a prompt or refine it in the visual builder. Connect your data sources, write clear instructions, and test with real questions before sharing. The result is an agent that answers from your own knowledge and follows your rules.

Official documentation covers the latest UI details and limits. Check the Gemini Enterprise section of Google Cloud docs for updates on models and data connectors.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/eIBrvOUbufY"
    title="Build agents with Agent Platform"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

**Sources**

- [Create a chat agent](https://docs.cloud.google.com/gemini/enterprise/docs/workflow-builder/create-chat-agent) — Google Cloud Documentation
- [Build with Gemini Enterprise Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build) — Google Cloud Documentation
- [Agent Platform overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/overview) — Google Cloud Documentation
