---
change: pipe-3-1-2
status: approved
author: ufawkes-bot@users.noreply.github.com
approved_by: philruff@macbookair.lan
approved_at: 2026-12-30
approved_sha: 5f4e8a0
---
# Move to the released uFawkesPipe v3.1.2 and the uFawkes images: spec

## Requirements

- R1. `.pre-commit-config.yaml` takes the shared hooks from `https://github.com/uFawkes/uFawkesPipe` at `v3.1.2`, and the note about the stopgap is gone.
- R2. Every uFawkesPipe workflow this repo calls is at `3b2e0daa`, the commit of v3.1.2.
- R3. `scripts/shift-left.sh` is the copy from v3.1.2, which accepts the uFawkes address as well as the old one.
- R4. `ci-quality.yml` pins `ghcr.io/ufawkes/ufawkes-ci` by the digest that uFawkesPipe's `main` published on `fawkes-core` 3.3.0 (uFawkesPipe#383).
- R5. `.devcontainer/devcontainer.json` and `live-acceptance.yml` pin `ghcr.io/ufawkes/fawkes-space:3.3.0` by the digest named in the v3.3.0 release.
- R6. The README, `SECURITY.md` and the pages under `docs/` give the uFawkes address for images from 3.3.0 on, and say that releases up to 3.2.0 stay at the old one. `AGENTS.md` is left to the owner.

## Areas of concern

- **R4 waits for uFawkesPipe#383.** Pre-flight compares the CI image with the devcontainer and fails when they come from different releases, so R4 and R5 go in together.
- **Order:** merge this after uFawkesAI 3.3.0 is released, so `main` stays green for the release.
- **The old `scripts/shift-left.sh` refuses the new address**, so R1 and R3 go in together.
- **Lint behaves a little differently in v3.1.2:** it skips TypeScript when there is no `package.json`, and it refuses an unknown language name.
