---
change: pipe-3-1-2
status: draft
author: ufawkes-bot@users.noreply.github.com
---
# Move to the released uFawkesPipe v3.1.2: spec

## Requirements

- R1. `.pre-commit-config.yaml` takes the shared hooks from `https://github.com/uFawkes/uFawkesPipe` at `v3.1.2`, and the note about the stopgap is gone.
- R2. Every uFawkesPipe workflow this repo calls is at `3b2e0daa`, the commit of v3.1.2.
- R3. `scripts/shift-left.sh` is the copy from v3.1.2, which accepts the uFawkes address as well as the old one.
- R4. The CI image pin does not change.

## Areas of concern

- **Order:** merge this after uFawkesAI 3.3.0 is released, so `main` stays green for the release.
- **The old `scripts/shift-left.sh` refuses the new address**, so R1 and R3 go in together.
- **Lint behaves a little differently in v3.1.2:** it skips TypeScript when there is no `package.json`, and it refuses an unknown language name.
