# I build infrastructure for coding agents.

I'm Tim. I build the tooling that lets multiple coding agents work in parallel, run the right tests, and catch unsafe changes before merge. Most of my work lives in private repos; I'm publishing the reusable pieces here.

<p>
  <img src="https://github.com/TimFux11/TimFux11/blob/main/harness.svg#gh-dark-mode-only" width="760" alt="Parallel coding agent harness flow: orchestrator slots, hooks and lint, diff-aware CI, and merge gates" />
  <img src="https://github.com/TimFux11/TimFux11/blob/main/harness.svg#gh-light-mode-only" width="760" alt="Parallel coding agent harness flow: orchestrator slots, hooks and lint, diff-aware CI, and merge gates" />
</p>

### What I'm open-sourcing

- **Agent & resource orchestration** *(Rust · upcoming)* — Coordinates parallel coding agents with host capacity monitoring, concurrency slots, task caching, and live run-state tracking so concurrent runs don't thrash the machine.
- **Agent hooks & static guardrails** *(upcoming)* — Enforces workspace boundaries, file-size limits, secret protection, and cross-repo TypeScript & Rust dependency rules before code lands.
- **Diff-aware testing & CI** *(upcoming)* — Maps changed files to ownership rules and runs only affected tests inside isolated environments with cached results.
- **Merge & security gates** *(upcoming)* — Blocks merges on leaked secrets, dependency and workflow regressions, and test-tampering patterns before review.

Also maintaining internal ops tooling for git-tracked server change logs, peer health watchers, and scheduled secret sweeps.

<p>
  <img src="https://github.com/TimFux11/github-stats/blob/generated/strip.svg#gh-dark-mode-only" width="760" alt="Recent 30-day GitHub activity and languages by active repo size" />
  <img src="https://github.com/TimFux11/github-stats/blob/generated/strip.svg#gh-light-mode-only" width="760" alt="Recent 30-day GitHub activity and languages by active repo size" />
</p>

<sub>Own repositories · <a href="https://github.com/TimFux11/github-stats/blob/generated/overview.svg">Detailed activity ↗</a> · <a href="https://github.com/TimFux11/github-stats/blob/generated/languages.svg">Languages ↗</a> · generated with <a href="https://github.com/jstrieb/github-stats">github-stats</a></sub>
