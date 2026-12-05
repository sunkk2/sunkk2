# Hi, I'm sunkk2

Independent builder in Japan, working on **autonomous AI agent systems** — harnesses that let multiple coding/research agents run real work in parallel, with verification, budgets, and guardrails enforced in code rather than in prompts.

Most of my production code is currently in private repositories. This profile is a summary of what I'm building; I'm happy to walk through the systems in detail.

## What I'm building

### agentctl — a GitHub-native multi-agent harness
A unified dispatcher/controller for AI coding agents.

- **One task = one contract**: explicit scope, acceptance tests, and a defined done-condition for every unit of work
- **Parallel implementation lanes** with an **independent critic** reviewing every result — implementers never grade their own work
- **GitHub-native flow**: Issue → branch/PR → CI + automated review → **fail-closed merge gate** (nothing merges unless tests and review both pass)
- Budgets, agent identity, and verification rules enforced by the tool itself, not by asking models nicely
- Currently being run daily on real codebases, including head-to-head comparisons of harness designs and instruction sets (ablation evals scored by automated tests and blind review)

### Autonomous research loops for financial markets
A long-running research system in which agents propose, test, and discard trading hypotheses.

- Strict staging: backtest (with fees and slippage) → paper trading → only then is anything else even considered. **No real-money execution**
- A resident supervisor agent files work, inspects results, and keeps the queue moving; structural-defect decisions stay with a human
- Every result is recorded in a registry so failed hypotheses are not re-dug

### Smaller tools
- **mobile-notebook** — a mobile-optimized web app for NotebookLM-style deep research and audio overviews, built on the unofficial `notebooklm-py` library
- **antigravity-quota** — a stdlib-only dashboard for tracking subscription quota windows across multiple AI accounts
- **ai-skills** — a curated repository of reusable agent skills with sync tooling

## What I want to build with Grok

- **Grok Build as a lane in agentctl** — run the same contracts through Grok Build and my existing lanes, and compare them with the same scoring: automated acceptance tests, hidden probes, and blind review. I already have the eval harness; Grok would get real, reproducible numbers, not vibes
- **Grok Bot as a resident agent** — test it against the supervisor role I currently run with other harnesses: queue-driven work, inspections, and follow-up filing
- **Grok API in the research loop** — text/code/image/voice models as feature and analysis inputs, with the same backtest-and-guardrail discipline
- **Structured feedback** — eval results, failure cases, and harness-integration findings, shared directly with the team

## Interests

Multi-agent orchestration · agent evals and ablation studies · verification and guardrails in code · AI-assisted research systems · developer tooling

## Contact

- X: [@sylvester7114](https://x.com/sylvester7114)
