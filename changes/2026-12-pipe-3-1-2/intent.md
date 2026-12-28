---
change: pipe-3-1-2
status: draft            # draft → accepted (Product Owner) | rejected
author: ufawkes-bot@users.noreply.github.com
origin: ticket           # idea | ticket | incident | review
ticket:                  # PROJ-123 if the project uses Jira
created: 2026-12-28
---
# Intent: Move to the released uFawkesPipe v3.1.2

## Problem

This repo takes its shared hooks from uFawkesPipe commit `4c1b521d`, which was never released, and calls three of Pipe's workflows at v3.1.1. The pin was a stopgap until v3.1.2 was tagged, which happened on 2026-12-28 (uFawkesPipe#378).

## Proposed outcome

Every hook and workflow from uFawkesPipe comes from v3.1.2, under the uFawkes address.

## Affected users and systems

People and agents who commit to this repo: their next commit installs the hooks once more, because the address changed. Projects started from this template before the change keep what they have.

## Out of scope

The `ufawkes-ci` image pin. The image at the new address is still private, and it is rebuilt after uFawkesAI 3.3.0.
