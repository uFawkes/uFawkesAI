---
change: dora-schema-copy
status: accepted         # draft → accepted (Product Owner) | rejected
author: ufawkes-bot@users.noreply.github.com
origin: ticket           # idea | ticket | incident | review
ticket: uFawkes/uFawkes.dev#232
created: 2026-12-27
approved_by: philruff@macbookair.lan
approved_at: 2026-12-28
approved_sha: 1dd1f6e
---
# Intent: Bring the deployment event schema copy up to uFawkesObs 1.1.0

## Problem

`scripts/testdata/ufawkesobs-deployment-event.schema.json` is a copy of uFawkesObs's schema. uFawkesObs 1.1.0 added the optional `deployment_intent` field, and the copy lacks it, so AC-SUITE-04 is not met.

## Proposed outcome

The copy is the 1.1.0 file, unchanged.

## Affected users and systems

Only `scripts/test-emit-dora-event.sh`, which reads the copy. No emitted event changes.

## How we know it worked

uFawkes.dev's `scripts/checks/ac-suite-04.sh` no longer names uFawkesAI.

## Out of scope

Sending `deployment_intent` in events.
