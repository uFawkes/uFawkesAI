---
change: org-move-ci
status: approved
author: ufawkes-bot@users.noreply.github.com
approved_by: philruff@macbookair.lan
approved_at: 2026-12-27
approved_sha: 38265e7
---
# Point CI and the board mirror at the uFawkes organization: plan

1. Change the owner in the path pattern of `scripts/test-main-ci-guard.sh`; confirm it fails against the old workflow (R2).
2. Change the owner in the three `uses:` lines (R1); confirm the test passes.
3. Add checks for the default and overridden project and owner to `scripts/test-board-mirror.sh`; confirm the default check fails, then change the defaults in `scripts/board-mirror.sh` (R3).
4. Update the link in `scripts/setup.sh` and the comments in `board-mirror.yml` (R4).
5. Pin the uFawkesPipe hooks to `4c1b521d` with the follow-up comment (R5).
6. Replace the four `| grep -q` conditions (R6).
7. Run the pre-commit hooks on all files, then open the pull request and check that both workflows start (R1).

## Verification

- R1: actionlint and schema hooks pass; CI Quality Gate and Main CI Guard run on the pull request.
- R2: the test fails before step 2 and passes after it.
- R3: `bash scripts/test-board-mirror.sh` passes.
- R4: the diff holds only the owner, project number and comments.
- R5: the parity hook passes with the new pin.
- R6: actionlint passes; the conditions behave as before.
