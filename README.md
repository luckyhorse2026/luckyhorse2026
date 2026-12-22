<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="luckyhorse2026: LLM agents, model routing, evaluation" width="100%">
</picture>

I build LLM agents and the tools to measure them: routers that pick a model for each request, test setups with real time and cost limits, and dashboards for the open AI competitions on [Bittensor](https://bittensor.com).

### Projects

| Project | What it does | Built with |
|---|---|---|
| [**paired‑speedup**](https://github.com/luckyhorse2026/paired-speedup) | Tells you whether build B is really faster than build A, or just lucky: geometric-mean speed-up and a signed-rank test over paired runs | Python, standard library only |
| [**llm‑budget‑proxy**](https://github.com/luckyhorse2026/llm-budget-proxy) | One OpenAI-style endpoint for Anthropic and OpenRouter models, with a spending cap per provider | Node.js |
| [**sn34‑dashboard**](https://github.com/luckyhorse2026/sn34-dashboard) | Runs, champions, datasets and economics of an LLM-routing competition (Bittensor SN34), from public data | React, Vite, Python |
| [**yugos‑miner‑tools**](https://github.com/luckyhorse2026/yugos-miner-tools) | Checks a router bundle against the live model card before you pay for a hosted run | Python, Shell |

### How I work

- **Compare in pairs.** Two versions run on the same tasks, and a difference counts only when it is larger than the noise.
- **Count failures.** A failed run is charged as a timeout, never dropped.
- **Cap the spend in code.** A runaway test should stop itself, not be noticed the next morning.

### Tools I use

Python, PyTorch, JavaScript, Node.js, React, Docker, Linux

### Contact

Questions and bug reports are welcome: please open an issue in the project it is about.
