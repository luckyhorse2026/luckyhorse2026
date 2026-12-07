### Hi there

I build and evaluate miners for [Bittensor](https://bittensor.com) subnets. Right now that means LLM routing:
picking the model, provider and reasoning effort for each request, so that accuracy per dollar comes out highest.

**Public projects**

| Repo | What it is |
|---|---|
| [sn34-dashboard](https://github.com/luckyhorse2026/sn34-dashboard) | Static dashboard for the SN34 (Yugos) LLM-router competition: runs, champions, datasets and economics, built from the public API and chain |
| [yugos-miner-tools](https://github.com/luckyhorse2026/yugos-miner-tools) | Pre-submission checks for router bundles against the live model card, plus a watcher for new benchmark packs |
| [llm-budget-proxy](https://github.com/luckyhorse2026/llm-budget-proxy) | OpenAI-style chat endpoint that sends `claude-*` to Anthropic and the rest to OpenRouter, with a hard spending cap per provider |
| [paired-speedup](https://github.com/luckyhorse2026/paired-speedup) | Compares two builds or agents over paired benchmark runs: geometric-mean speed-up and a one-sided Wilcoxon signed-rank p-value, with failed runs counted as timeouts |

**Topics I work on:** cost-aware model routing, evaluating agents inside real coding harnesses (Claude Code, Codex
CLI, OpenCode), and benchmark measurement that matches hosted time and call limits.
