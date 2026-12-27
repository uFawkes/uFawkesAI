---
change: org-move-ci
status: accepted         # draft → accepted (Product Owner) | rejected
author: ufawkes-bot@users.noreply.github.com
origin: incident         # idea | ticket | incident | review
ticket:                  # PROJ-123 if the project uses Jira
created: 2026-12-27
approved_by: philruff@macbookair.lan
approved_at: 2026-12-27
approved_sha: eb379eb
---
# Intent: Point CI and the board mirror at the uFawkes organization

## Problem

The suite's repositories moved from `paruff` to the `uFawkes` organization around 2026-12-22. GitHub redirects links and clones, but not reusable workflows. `ci-quality.yml` and `main-ci-guard.yml` still call `paruff/uFawkesPipe/...`, so every pull request since the move fails both with "workflow was not found", and the scheduled image lock bump cannot dispatch CI. The board moved too: Project #7 is now organization Project #1, so `scripts/board-mirror.sh` targets a project that no longer exists.

## Proposed outcome

CI Quality Gate and Main CI Guard start again on pull requests, and the board mirror writes to the organization's project.

## Affected users and systems

Every pull request in this repo; the image lock bump; `.github/workflows/{ci-quality,main-ci-guard,board-mirror,secret-scan}.yml`; `.pre-commit-config.yaml`; `scripts/{board-mirror,setup,test-board-mirror,test-main-ci-guard}.sh`.

## Constraints

Keep the reusable workflows at the pinned uFawkesPipe commit (v3.1.1): only the owner in the path changes. The parity hook at v3.1.1 recognises only the old owner, so the hook pin moves with it. Image paths stay at `ghcr.io/paruff`, where the images still are and where the reusable preflight requires them.

## How we know it worked

The next pull request runs CI Quality Gate and Main CI Guard instead of failing at workflow parsing.

## Out of scope

The Secret Scan failure (gitleaks-action needs a licence for organizations); moving the container images; the uFawkesPipe URL in `.pre-commit-config.yaml` and `scripts/shift-left.sh`, which redirects and can move with v3.1.2; links in docs (separate pull request).

## Open questions

- Does `BOARD_TOKEN` have access to the organization's project?
