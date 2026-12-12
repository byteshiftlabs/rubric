# Rubric

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![CI](https://github.com/byteshiftlabs/rubric/actions/workflows/validate-metadata.yml/badge.svg)

A set of reusable prompt guides for AI-assisted software work.

## Quick start

Load only the guides a task needs:

1. [core/shared-contract.md](core/shared-contract.md), the rules for every task. Add [core/memory-contract.md](core/memory-contract.md) if the host has memory.
2. One task guide, such as [debugging](development/debugging.md), [code review](development/code-review.md), [test generation](development/test-generation.md), [git workflow](development/git-workflow.md) or [release check](development/repo-integrity-audit.md). The rest are in [development](development) and [setup](setup).
3. Optionally, [development/model-adapters.md](development/model-adapters.md) to adjust prompt structure for a model family (Claude, GPT, Gemini, Llama, Mistral, Grok, or reasoning models). Make per-model changes there, not in the task guides.

If you are packaging this repo for a tool, search index or MCP server, see [meta/CONSUMING.md](meta/CONSUMING.md).

## What this does and doesn't guarantee

- **This standardizes inputs, not outputs.** Loading the same guides for the same task does not make two runs produce the same result — the model's generation is still stochastic. What this repo controls is what rules, scope, and checklist the model sees before it starts, not what it does with them.
- **There is no measured evidence this improves outcomes.** No controlled before/after evaluation of this repo exists. Its rationale is established prompt-engineering and process-engineering practice (scoped context, explicit non-negotiable rules, checklists with mandatory per-section status) applied consistently, not a benchmarked result specific to this repo.

## Running this repo as an MCP server

`rubric_mcp.py` runs this repo as an MCP server, so a host can call it directly instead of you finding and pasting files by hand. It has four tools:

- `get_index` — the full guide list as JSON
- `select_guides` — the smallest set of guides for a task you describe
- `get_guide` — the raw content of one guide file
- `get_shared_contract` — the content of `core/shared-contract.md` directly

To run it:

```bash
pip install .
python3 rubric_mcp.py
```

An example MCP client config is in [.vscode/mcp.json](.vscode/mcp.json).

## Repository layout

- [core](core) — rules that stay the same across tasks and models
- [development](development) — one guide per kind of task: coding, review, tests, debugging, git, and audits
- [setup](setup) — project setup, architecture, documentation, prose style, and reproducibility guidance
- [meta](meta) — machine-readable index of every guide, for tools that package or search this repo
- `rubric_mcp.py`, `pyproject.toml` — the MCP server that exposes this repo as callable tools

## Disclaimer

This repository is provided for reference. Its authors are not responsible for any actions, decisions, or consequences that result from using it, including anything done by an AI agent following this guidance. Use is at your own risk.

See [LICENSE](LICENSE) for the separate software warranty disclaimer.

## License

MIT — see [LICENSE](LICENSE).
