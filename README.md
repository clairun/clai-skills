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

Add specialists to any role as needed.

- [Databases](database-migrations/SKILL.md) covers migrations, locks and recovery.
- [Distributed systems](distributed-systems-architect/SKILL.md) covers service contracts, failure and rollout.
- [Performance](performance-measurement/SKILL.md) covers profiling and fair comparisons.

## Upgrade saved selections

CLAI discovers each folder's `SKILL.md`. Its frontmatter gives the display name and description.
Saved selections use folder IDs. Missing IDs can be skipped silently. There is no automatic migration.

**Before refreshing**, check each agent. For every retired ID selected, add and save its replacement from the old catalog first.
Keep the retired selection until the upgrade so you retain its guidance on the old version.
If the replacement is already selected, keep it. After refreshing, verify the new names and remove stale selections.
If you already refreshed, select the missing replacements now.

| Retired ID | Keep or add this ID | New name |
|---|---|---|
| `iterative-review` | `delegation` | Delegate |
| `work-ledger` | `project-planning` | Plan |
| `project-verification` | `development-discipline` | Implement |
| `codebase-quality-audit` | `code-review-checklist` | Review |

Other IDs stay selected. `self-reflection` becomes Engineering principles and `root-cause-debugging` becomes Investigate.
`database-migrations`, `distributed-systems-architect` and `performance-measurement` become Databases, Distributed systems and Performance respectively.

Ideas for the debugging, measurement, verification, and review guidance were adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) (MIT License, copyright 2026 Lauren Tan).
