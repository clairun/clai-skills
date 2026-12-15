# CLAI Skills

Choose the work each agent does. These read-only guides help agents exercise judgment within your instructions and permissions.

| Core skill | Use it to | Manager | Principal | Developer | Reviewer |
|---|---|:---:|:---:|:---:|:---:|
| [Engineering principles](engineering-principles/SKILL.md) | Challenge assumptions and check your own work | ✓ | ✓ | ✓ | ✓ |
| [Delegate](delegate/SKILL.md) | Assign work, accept results and run independent reviews | ✓ | ✓ | | |
| [Plan](plan/SKILL.md) | Order deliverables and track decisions across runs | ✓ | ✓ | | |
| [Implement](implement/SKILL.md) | Change code and exercise the real feature | | ✓ | ✓ | |
| [Review](review/SKILL.md) | Assess a change or audit a codebase | ✓ | ✓ | | ✓ |
| [Investigate](investigate/SKILL.md) | Explain failures or compare technical options | ✓ | ✓ | ✓ | ✓ |

These are starting selections. Add Delegate to any agent that coordinates reviews or ships code in any form.
This includes pushing, opening or merging PRs, deploying, releasing, delivering a final patch directly or declaring work shipped.
Add specialists to any role as needed.

- [Databases](databases/SKILL.md) covers migrations, locks and recovery.
- [Distributed systems](distributed-systems/SKILL.md) covers service contracts, failure and rollout.
- [Performance](performance/SKILL.md) covers profiling and fair comparisons.

After refreshing from the previous catalog, reselect skills for each agent because all folder IDs changed.

Ideas for the debugging, measurement, verification, and review guidance were adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) (MIT License, copyright 2026 Lauren Tan).
