# CLAI Skills

Choose the work each agent does. These read-only guides help agents exercise judgment within your instructions and permissions.

| Core skill | Use it to | Manager | Principal | Developer | Reviewer |
|---|---|:---:|:---:|:---:|:---:|
| [Engineering principles](self-reflection/SKILL.md) | Challenge assumptions and check your own work | ✓ | ✓ | ✓ | ✓ |
| [Delegate](delegation/SKILL.md) | Assign work, accept results and run independent reviews | ✓ | ✓ | | |
| [Plan](project-planning/SKILL.md) | Order deliverables and track decisions across runs | ✓ | ✓ | | |
| [Implement](development-discipline/SKILL.md) | Change code and exercise the real feature | | ✓ | ✓ | |
| [Review](code-review-checklist/SKILL.md) | Assess a change or audit a codebase | ✓ | ✓ | | ✓ |
| [Investigate](root-cause-debugging/SKILL.md) | Explain failures or compare technical options | ✓ | ✓ | ✓ | ✓ |

These are starting selections. Add Delegate to any agent that pushes, opens PRs, deploys, releases or coordinates reviews. Add specialists to any role as needed.

- [Databases](database-migrations/SKILL.md) covers migrations, locks and recovery.
- [Distributed systems](distributed-systems-architect/SKILL.md) covers service contracts, failure and rollout.
- [Performance](performance-measurement/SKILL.md) covers profiling and fair comparisons.

## Saved selections

CLAI skips retired skills after a refresh. If an agent used one, select its replacement unless already selected.
The nine remaining folder IDs are unchanged.

| Retired ID | Keep or add this ID | New name |
|---|---|---|
| `iterative-review` | `delegation` | Delegate |
| `work-ledger` | `project-planning` | Plan |
| `project-verification` | `development-discipline` | Implement |
| `codebase-quality-audit` | `code-review-checklist` | Review |

Ideas for the debugging, measurement, verification, and review guidance were adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) (MIT License, copyright 2026 Lauren Tan).
