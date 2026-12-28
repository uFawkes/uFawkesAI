---
change: dora-schema-copy
status: approved
author: ufawkes-bot@users.noreply.github.com
approved_by: philruff@macbookair.lan
approved_at: 2026-12-28
approved_sha: 57c6232
---
# Bring the deployment event schema copy up to uFawkesObs 1.1.0: plan

1. Replace the copy with the file from the uFawkesObs `v1.1.0` tag (R1).
2. Change the release file to `v1.1.0` (R2).
3. Note the new release in `docs/ai-sdlc/dora-events/plan.md`.

## Verification

- R1: the uFawkes.dev check no longer names this repo.
- R2 and R3: `bash scripts/test-emit-dora-event.sh` passes.
