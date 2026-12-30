---
change: pipe-3-1-2
status: approved
author: ufawkes-bot@users.noreply.github.com
approved_by: philruff@macbookair.lan
approved_at: 2026-12-30
approved_sha: 29a0c07
---
# Move to the released uFawkesPipe v3.1.2 and the uFawkes images: plan

1. Point the shared hooks at the uFawkes address and `v3.1.2`, and drop the stopgap note (R1).
2. Move the calls in `ci-quality.yml` and `main-ci-guard.yml` to `3b2e0daa` (R2).
3. Replace `scripts/shift-left.sh` with the copy from v3.1.2 (R3).
4. Once uFawkesPipe#383 has published, pin the new `ufawkes-ci` digest in `ci-quality.yml` (R4), and `fawkes-space:3.3.0` in the devcontainer and `live-acceptance.yml` (R5).
5. Update the image addresses in the README, `SECURITY.md`, `docs/DEVCONTAINER.md` and `docs/RUNBOOKS.md` (R6).

## Verification

- R1: `pre-commit run` passes on the changed files, and `grep 4c1b521d .pre-commit-config.yaml` finds nothing.
- R2: `bash scripts/test-main-ci-guard.sh` passes, and a search of `.github/workflows` finds uFawkesPipe only at `3b2e0daa`.
- R3: `bash scripts/shift-left.sh check-shift-left-parity` runs the tool from the new address and passes.
- R4: Pre-flight passes on the pull request, with its release match on, and `cosign verify` accepts the pinned `ufawkes-ci` digest.
- R5: the live acceptance workflow, started on the branch, passes on the new image: the template, all four harnesses, the unit tests and the hooks.
- R6: a search for `ghcr.io/paruff` finds only `AGENTS.md`, history, test data and the lines about releases up to 3.2.0.

## Added after the approval

The owner approved the steps above in uFawkes/uFawkesAI#454, before the code was written. Building them needed one step more:

6. Give `grep` its input directly on eight lines in five scripts (`check-agents.sh`, `check-review-md.sh`, `check-secret-detection.sh`, `test-check-secret-detection.sh`, `test-opencode-live.sh`). ShellCheck 0.12 in the new image reports SC2337 there, so Pre-flight can't pass (R4) without it: under `pipefail`, `cmd | grep -q` can fail although it matched. What each script accepts and refuses doesn't change.

`.agents/README.md` and `.devcontainer/Dockerfile` also get the new address, because the search in R6 covers them.
