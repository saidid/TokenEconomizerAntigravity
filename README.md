# TokenEconomizer for Antigravity

Experience-driven black-box cost control for coding agents, packaged as a standalone Antigravity plugin based on [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer).

TokenEconomizer learns from the sessions an agent runs in a repository and uses that experience to reduce wasted tokens in subsequent sessions without modifying the underlying agent.

## What It Does in Antigravity

1. **Micro-Skills (Repository Memory)**
   - Automatically learns repository facts from finished sessions using LLM-free environment-fact extraction (`envfacts`) and repository mapping (`repomap`), and injects verified facts at `SessionStart`.
   - Avoids repeatedly rediscovering build commands, test runner spellings (`python -m pytest`, `npx tsc`), required environment variables, or project layout quirks.
2. **Failure-Loop Intervention (Loop Guard)**
   - Learns how long normal turns take in a repository and watches for turns that get stuck repeating the same edits and failing checks.
   - Injects a rule-based redirect when a turn exceeds the repository backstop while churning on repeated failures, and surfaces an interrupt notice if the turn remains stuck.
3. **Session Cost & Savings Ledger**
   - Reads Antigravity session transcripts (`transcript_full.jsonl`) into a normalized ledger per repository so you can inspect token usage, folded sessions, and loop-guard activity.

## Slash Commands & Skills

Once installed and enabled, you can invoke these skills in chat or via slash commands:

- **`/te-status`** — Show learned facts, loop-guard state, folded sessions, and token accounting (`status`, `status --explain`).
- **`/te-microskills`** — Inspect injected and candidate repository facts, or forget/unforget specific facts by ID.
- **`/te-config`** — Show or change TokenEconomizer settings (`microskills`, `loopguard`, `repomap`, etc.) for the current repo or `--global`.
- **`/te-repos`** — List all tracked repositories, or migrate/merge repository state.
- **`/te-doctor`** — Check Python 3.10+ availability, state directory writability, `errors.log`, and Antigravity integration health.

## Antigravity Platform Notes

- **Requirements**: Python 3.10 or newer on `PATH` (or via `TE_PYTHON`). The bundled `tokeneconomizer` runtime uses the Python standard library only.
- **Lifecycle Hooks**: Runs `SessionStart`, `PreInvocation`, and `Stop` hooks from `hooks.json` with `--host antigravity`.
- **Platform Boundaries**:
  - **Tool Pruning**: Not supported on Antigravity (no per-tool deny-list setting is exposed by `agy`).
  - **LLM Side-Calls**: Disabled on Antigravity (`NO_SIDE_CALLS`), because `agy` does not provide a tool-free headless side-call mode. Micro-skills rely on LLM-free `envfacts` + `repomap`, and the loop guard relies on its learned repository envelope and rule-based backstop.

## Installation

Install from a local directory or a public GitHub repository:

```bash
agy plugin install https://github.com/saidid/TokenEconomizerAntigravity
```

Or validate locally before installing:

```bash
agy plugin validate --strict ./tokeneconomizer
agy plugin install ./tokeneconomizer
```

## License & Attribution

Licensed under the [MIT License](LICENSE). Built from [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) (Aaron J. Li, Weijia Xu, Chandan Singh, Zixiao Chen, Jeevana Priya Inala, Charlotte Siska, Acar Tamersoy, Bin Yu, Ion Stoica, Michel Galley, Jianfeng Gao).
