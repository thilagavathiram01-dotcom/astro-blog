---
title: "How to Use SpannerCG to Cut AI Coding Agent Tokens"
description: "Set up Google’s open-source SpannerCG so AI coding agents query code graphs instead of scanning files, using up to 50% fewer tokens."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "developer", "tutorials", "how-to", "productivity"]
noindex: false
---

AI coding agents spend a large share of their token budgets just locating the right code. Google released SpannerCG on December 19, 2026, an open-source code-graph indexer and Model Context Protocol (MCP) tool that stores structural metadata in Cloud Spanner so agents can query precise slices, call paths, and impact analysis instead of reading full files. Internal benchmarks on multi-file repositories showed up to 50 percent fewer tokens and up to 65 percent fewer tool calls.

Source files stay in your environment. Only the graph metadata lives in a customer-managed Spanner instance. The tool connects natively to Claude Code, Google Antigravity, OpenAI Codex, and other MCP-compatible agents.

![Developers working on code](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Why agents waste tokens on code search

Most agents rely on grep, find, and full-file reads to explore a repository. Google noted that agents often devote 40 to 60 percent of conversation turns and token budgets to this search phase before they write or edit code. Repeated scans of the same large files inflate context length on later turns.

SpannerCG indexes syntax structures, symbol definitions, call paths, and cross-repository dependencies once. Agents then issue targeted graph queries. One call can return the relevant source, the call chain, and dependents instead of a chain of file reads.

## Prerequisites

You need a Google Cloud project with billing enabled if you use the shared Cloud Spanner backend. Alternatively, you can run a local Spanner Omni container for single-machine development. Node.js is required to install the CLI. An MCP-compatible coding agent such as Claude Code, Antigravity, or Codex is recommended.

Platform teams typically index repositories. Individual developers connect their agents to the shared graph.

## Install the CLI

Run the official package:

```bash
npm install -g @google-cloud/spannercg
```

Authenticate with Google Cloud if you plan to use a shared Spanner instance:

```bash
gcloud auth application-default login
```

## Set up the Spanner backend

For a shared team instance, run:

```bash
spannercg setup
```

The command provisions or verifies the Spanner instance and database. For local development without a Cloud project, use the Omni backend:

```bash
spannercg setup --backend omni
```

This starts a local container (default port 15000).

## Index a repository

Change into the repository directory. First run a census to scope the corpus:

```bash
cd /path/to/your-repo
spannercg census
```

Then index. Optionally supply a SCIP file for compiler-verified references:

```bash
spannercg index --scip path/to/index.scip
```

The tool writes a small `spannercg.json` with the repo ID and exclude patterns. Commit that file so other developers know the repository is onboarded. Source code itself is never uploaded.

To keep the graph current, add `spannercg sync` to your CI/CD pipeline after merges.

![Code on a computer screen](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Connect your coding agent

For individual developers, connect once:

```bash
spannercg connect
```

The CLI saves connection settings and can install the MCP server into detected agents (Claude Code, Cursor, Codex, Antigravity, Gemini CLI, and others). You can also run `spannercg install` separately.

For specific agents, plugins are available. Example for Claude Code:

```bash
claude plugin marketplace add cloudspannerecosystem/spannercg
claude plugin install spannercg@spannercg
```

Similar marketplace commands exist for Antigravity and Codex. After connection, open an onboarded repository in your agent and ask it to “Set up SpannerCG” or simply start querying.

## Use the graph in an agent

Agents receive the `spannercg_explore` tool. It accepts a natural-language question or symbol names and returns relevant source snippets, call paths, and dependents. Typical prompts include:

- “Show the callers of the authenticate function and any tests that cover it.”
- “What would break if I change the signature of processOrder?”
- “Find the implementation of the retry logic for BatchWrite.”

Because the graph is shared, every developer and agent sees the same consistent map without re-indexing locally. Cross-repository queries work without checking out every service.

## Tips for better results

Provide a SCIP artifact during indexing when your language has a reliable SCIP indexer. This improves reference accuracy. Exclude generated files, vendor directories, and large binary assets in `spannercg.json` to keep the graph focused. Run `spannercg sync` on every merge so agents see current code. Monitor token usage before and after on the same multi-file tasks; savings vary with codebase structure, language, and the agent’s reasoning effort.

If you already use Gemini models for coding, SpannerCG pairs well with efficient models such as Gemini Helium. See our [Gemini Helium guide](/blog/gemini-helium-guide/) for model selection and thinking-level tips that further reduce output tokens.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/tIYO0aTmv20"
    title="Spanner Graph: Graph databases reimagined"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

SpannerCG moves the expensive “find the code” step out of the agent’s token budget and into a deterministic graph query. Platform teams index once; every engineer’s agent then navigates large codebases with fewer file reads and lower cost. Start with the CLI, index one repository, connect your agent, and measure the difference on the next multi-file task.

## Sources

- Google Cloud Blog: Cut AI coding agent token costs with code graphs on Spanner (December 19, 2026)
- SpannerCG documentation and GitHub repository (cloudspannerecosystem/spannercg)
- Google Codelabs: Accelerate AI coding agents with Spanner Code Graphs
