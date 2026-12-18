---
title: "How to Scan and Patch Code Vulnerabilities with CodeMender CLI"
description: "Step-by-step guide to install CodeMender CLI, scan for vulnerabilities with cm find, verify exploits in a sandbox, and apply patches using public Gemini models."
pubDate: 2026-12-18T18:30:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "developer", "security", "google", "gemini"]
noindex: false
---

Security reviews catch many issues, but deep logic flaws and exploitable paths still slip through. CodeMender is Google’s autonomous code security agent that runs on Gemini models. The local CLI (`cm`) lets you scan, verify, and patch vulnerabilities on your machine while the heavy reasoning stays in Google Cloud.

This guide covers setup, a sample scan, verification, and fixing—using the default public Gemini 3.8 Flash model. No special Fairwind access required.

![Developer working on secure code analysis](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Prerequisites

You need:

- A Google Cloud project with the Agent Platform API (`aiplatform.googleapis.com`), Cloud Resource Manager API, Service Usage API, and Agent Registry API enabled.
- IAM roles: Agent Platform User (`roles/aiplatform.user`) and Service Usage Consumer (`roles/serviceusage.serviceUsageConsumer`).
- Google Cloud CLI (`gcloud`) installed and authenticated.
- Git for version control tracking.
- A project root with source code. Python, Go, Java, and similar languages work well.

Enable the APIs in the Cloud Console or with `gcloud services enable`.

## Install the CodeMender CLI

Binaries live in Artifact Registry. For Linux x86_64:

```bash
gcloud artifacts generic download \
  --project=cmoc-prod \
  --location=us \
  --repository=codemender-cli-production \
  --package=cm \
  --version=stable \
  --name=cm-linux-amd64.zip \
  --destination=./
```

Unzip, make executable, and move to your PATH:

```bash
unzip cm-linux-amd64.zip
chmod +x cm
sudo mv cm /usr/local/bin/cm
cm --version
```

macOS (Apple Silicon), Windows, and other architectures follow the same pattern with the matching zip name from the [official docs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/codemender/set-up-environment).

Authenticate and set your project:

```bash
gcloud auth application-default login
export GOOGLE_CLOUD_PROJECT="your-project-id"
```

## Initialize the Workspace

From your project root:

```bash
cm init
```

This creates `~/.codemender/` with `config.yaml`. Add `--verify` to test connectivity:

```bash
cm init --verify
```

Or run `cm health` anytime to check credentials, config, reachability, and IAM without starting a scan.

Edit `~/.codemender/config.yaml` (or use `cm init --project` for a repo-scoped file) to set:

```yaml
vcs:
  type: "git"
build:
  command: "python3 -m compileall -q ."  # or your real build/test command
```

The sandbox is on by default and limits the agent to the scan target directory.

![Code editor displaying vulnerability findings](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Scan for Vulnerabilities

CodeMender offers three find modes:

- Deep scan (default): comprehensive analysis.
- Quick scan: faster triage with `--quick`.
- Diff scan: only changed files with `--diff` (ideal for pre-commit or PRs).

For a local directory:

```bash
cm find ./src --model gemini-3.8-flash
```

Output lists findings with 8-character IDs, severity, CWE type, file, and confidence. Example from the official codelab on a deliberately vulnerable Python Flask app:

```
ID        SEVERITY    TYPE    FILE                        TITLE
49fe487d  CRITICAL    CWE-89  sample_app/data_service.py  SQL Injection in get_user endpoint
```

You can import existing SAST results with `cm report import --file findings.json` (Simple JSON or SARIF).

View results anytime:

```bash
cm report
cm report --format html --open
cm report --format json
```

## Verify a Finding

`cm verify` runs a proof-of-concept exploit in the local sandbox to confirm the issue is real and reduce false positives.

```bash
cm verify 49fe487d --model gemini-3.8-flash
```

The agent starts services if needed, crafts the exploit, and marks the finding VERIFIED or DISMISSED. Artifacts land in `.exploit/`. Use this for complex cases; obvious issues can go straight to fix.

## Generate and Apply a Patch

`cm fix` creates a candidate patch, applies it in the sandbox, runs your `build.command`, re-tests the exploit, then writes the change if everything passes.

```bash
cm fix 49fe487d -c "Use parameterized queries only" --model gemini-3.8-flash
```

Flags:

- `-c` / `--context`: coding guidelines or constraints.
- `-y` / `--yes`: auto-approve writes.

Review the diff with `cm vcs diff`, stage with `cm vcs stage`, then commit normally. The finding status updates to FIXED in `cm report`.

For CI pipelines, see the related guide on running CodeMender in GitHub pull requests: [/blog/how-to-run-codemender-in-github-pull-requests/](/blog/how-to-run-codemender-in-github-pull-requests/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aAdMt9ZeY0s"
    title="How to scan, verify, and fix code vulnerabilities with CodeMender"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Results

- Prefer `--model gemini-3.8-flash` (default) or higher public models like `gemini-4-argon` when available. Cyber-specialized models need Fairwind access.
- Keep the sandbox enabled. Only use `--sandbox=false` or `--unrestricted` for debugging.
- Provide a solid `build.command` so fixes are validated.
- Start with `--quick` on large repos, then deep-scan critical modules.
- Use `cm update` periodically; the CLI auto-checks but you can force it.
- Findings are non-deterministic—treat CodeMender as a strong supplement to traditional SAST, not a replacement.

## Conclusion

CodeMender CLI turns vulnerability discovery into a closed loop: find, verify with a real exploit, and patch with automated regression checks—all driven by Gemini and executed locally. Set up once, run `cm find` on your next change, and let the agent handle the heavy lifting while you stay in control of the final commit.

Official sources: [CodeMender setup docs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/codemender/set-up-environment), [fix and patch guide](https://docs.cloud.google.com/gemini-enterprise-agent-platform/codemender/fix-and-patch), and the [CLI Basics codelab](https://codelabs.developers.google.com/codelabs/cloud-run/code-mender-cli).

## Understanding the Local-First Model

CodeMender keeps source code local. The CLI sends only targeted snippets and tool results to the cloud reasoning engine via the Interactions API. Builds, tests, and exploit PoCs run in your sandbox. This design supports air-gapped or sensitive environments better than fully cloud-based scanners.

You can tune concurrency, timeout, and other behaviors in config.yaml. The `cm health --json` output is useful for CI preflight checks.

## Integrating with Existing Workflows

For teams already using Bandit, Semgrep, or commercial SAST, export SARIF and import it. CodeMender then verifies and patches those findings without a fresh discovery pass. Diff mode (`cm find . --diff=origin/main`) fits pull-request gates: it examines only modified files plus their callers and callees, finishing in minutes instead of hours.

On Windows or in Cloud Shell the same commands apply; just adjust the binary path. After a successful fix, run your full test suite once more before merging—the built-in build.command is a safety net, not a complete replacement for your CI.

These steps turn CodeMender from a research demo into a practical daily tool for developers who want higher-confidence security fixes without leaving the terminal.
