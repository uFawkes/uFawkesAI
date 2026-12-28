---
change: pipe-3-1-2
status: draft
author: ufawkes-bot@users.noreply.github.com
---
# Move to the released uFawkesPipe v3.1.2: plan

1. Point the shared hooks at the uFawkes address and `v3.1.2`, and drop the stopgap note (R1).
2. Move the calls in `ci-quality.yml` and `main-ci-guard.yml` to `3b2e0daa` (R2).
3. Replace `scripts/shift-left.sh` with the copy from v3.1.2 (R3).

## Verification

- R1: `pre-commit run` passes on the changed files, and `grep 4c1b521d .pre-commit-config.yaml` finds nothing.
- R2: `bash scripts/test-main-ci-guard.sh` passes, and a search of `.github/workflows` finds uFawkesPipe only at `3b2e0daa`.
- R3: `bash scripts/shift-left.sh check-shift-left-parity` runs the tool from the new address and passes.
- R4: `git diff origin/main` shows no change to a `ufawkes-ci` line, and the pull request's own checks pass.
