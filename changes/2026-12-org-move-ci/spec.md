---
change: org-move-ci
status: approved
author: ufawkes-bot@users.noreply.github.com
approved_by: philruff@macbookair.lan
approved_at: 2026-12-27
approved_sha: 06eefe6
---
# Point CI and the board mirror at the uFawkes organization: spec

## Requirements

- R1. `ci-quality.yml` and `main-ci-guard.yml` call `uFawkes/uFawkesPipe` reusable workflows at the commit already pinned (`a16b0d5d`, v3.1.1).
- R2. `scripts/test-main-ci-guard.sh` requires the `uFawkes/uFawkesPipe` path and still requires a 40-hex pin.
- R3. `scripts/board-mirror.sh` defaults to project 1, owner `uFawkes`; the `PROJECT` and `OWNER` overrides still work. `scripts/test-board-mirror.sh` checks both.
- R4. The docs link printed by `scripts/setup.sh` and the comments in `board-mirror.yml` name the organization.
- R5. The uFawkesPipe hooks in `.pre-commit-config.yaml` are pinned to `4c1b521d` (uFawkes/uFawkesPipe#368), where the parity check accepts the new owner. A comment says to move to v3.1.2 when it is tagged. `uFawkes.dev`, `uFawkesDojo` and `uFawkesDevX` do the same.
- R6. The four `| grep -q` conditions in `ci-quality.yml` and `secret-scan.yml` that shellcheck reports as SC2337 no longer use a pipe and decide the same way. They block committing these files.

## Design

Text substitutions, one hook pin, and four equivalent shell conditions. No permission or input changes. The organization project has the same Status and Gate options the script looks up by name.

## Verification

- R1: the pinned commit resolves in `uFawkes/uFawkesPipe`; actionlint and the workflow schema check pass; the pull request's own CI starts.
- R2: `bash scripts/test-main-ci-guard.sh`.
- R3: `bash scripts/test-board-mirror.sh`.
- R4: `git diff`.
- R5: `pre-commit run shift-left-parity --all-files` fails with the old pin and passes with the new one.
- R6: `pre-commit run actionlint --all-files` passes; each condition gives the same result before and after on matching and non-matching input.

## Areas of concern

- The hook pin is an unreleased commit until v3.1.2 is tagged.
- Only a real pull request proves R1 fully: GitHub resolves reusable workflows on its side.
- If `BOARD_TOKEN` cannot write the organization's project, the board mirror fails at run time; the token must be replaced.
- Already present, not changed here: `board-mirror.sh` reads at most 300 items (the project has 596) and matches on issue number without the repository, so it can miss an issue or pick another repo's.
