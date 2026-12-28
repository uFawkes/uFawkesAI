---
change: image-scan-fix
status: draft            # draft → accepted (Product Owner) | rejected
author: ufawkes-bot@users.noreply.github.com
origin: incident         # idea | ticket | incident | review
ticket:                  # PROJ-123 if the project uses Jira
created: 2026-12-28
approved_by:             # who accepted the intent (filled in by the PO or recorded on acceptance)
---
# Intent: Clear the image scan findings of 2026-12-28

## Problem

The scheduled image build failed on 2026-12-28 (run 52240729968). Its scan found 30 CRITICAL or HIGH findings that have a fix, in what this repo controls. The same scan runs on release tags, so it would stop the 3.3.0 image too. They come from three places:

| Where | Findings | Why it stays |
| ----- | -------- | ------------ |
| Debian: `libc6`, `libc-bin`, `passwd`, `login.defs`, `sudo` | 5 | All but `sudo` come with the pinned base image, and a newer apt snapshot does not upgrade those |
| `cross-spawn` 7.0.6 in the OpenCode config | 3, one CRITICAL | `@opencode-ai/sdk` pins that exact version, its latest release too |
| `tar` 7.5.23 under `cmake-js`, under qmd | 22 | `cmake-js` 8 accepts only `tar` 7, and the fixes are in `tar` 8 |

## Proposed outcome

The scan passes on both processors, with no finding added to `.trivyignore`.

## Affected users and systems

Anyone who uses the uFawkes CDE Space image, and the 3.3.0 release. No other suite repo changes until it moves to a new image.

## Out of scope

The weekly tool bump (#443), and the findings in prebuilt binaries, which the scan only reports.
