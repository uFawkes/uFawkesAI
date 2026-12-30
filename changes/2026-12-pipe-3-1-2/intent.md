---
change: pipe-3-1-2
status: accepted         # draft → accepted (Product Owner) | rejected
author: ufawkes-bot@users.noreply.github.com
origin: ticket           # idea | ticket | incident | review
ticket:                  # PROJ-123 if the project uses Jira
created: 2026-12-28
approved_by: philruff@macbookair.lan
approved_at: 2026-12-30
approved_sha: 5451e04
---
# Intent: Move to the released uFawkesPipe v3.1.2 and the uFawkes images

## Problem

This repo takes its shared hooks from uFawkesPipe commit `4c1b521d`, which was never released, and calls three of Pipe's workflows at v3.1.1. The pin was a stopgap until v3.1.2 was tagged, which happened on 2026-12-28 (uFawkesPipe#378).

Its CI image and devcontainer still come from `ghcr.io/paruff`, at the 2.2.0 release. Since 3.3.0 the images are published at `ghcr.io/ufawkes`, and they have been public since 2026-12-30.

## Proposed outcome

Every hook and workflow from uFawkesPipe comes from v3.1.2, under the uFawkes address. The CI image and the devcontainer come from `ghcr.io/ufawkes`, both on uFawkesAI 3.3.0.

## Affected users and systems

People and agents who commit to this repo: their next commit installs the hooks once more, because the address changed. Projects started from this template before the change keep what they have. Anyone who opens the devcontainer downloads the new image once.

## Out of scope

Deleting the images at the old address. Older releases stay there.
