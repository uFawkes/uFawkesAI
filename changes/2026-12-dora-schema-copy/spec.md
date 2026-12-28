---
change: dora-schema-copy
status: approved
author: ufawkes-bot@users.noreply.github.com
approved_by: philruff@macbookair.lan
approved_at: 2026-12-28
approved_sha: 251939c
---
# Bring the deployment event schema copy up to uFawkesObs 1.1.0: spec

## Requirements

- R1. The copy is byte-identical to `dora/events/deployment-event.schema.json` at uFawkesObs `v1.1.0`.
- R2. `ufawkesobs-deployment-event.schema.release` names `v1.1.0`.
- R3. Events the emitter sends today are still valid.

## Verification

- R1: `scripts/checks/ac-suite-04.sh` in uFawkes.dev.
- R2 and R3: `bash scripts/test-emit-dora-event.sh`.
