---
change: image-scan-fix
status: approved
author: ufawkes-bot@users.noreply.github.com
approved_by: philruff@macbookair.lan
approved_at: 2026-12-28
approved_sha: 6761f9e
---
# Clear the image scan findings of 2026-12-28: plan

1. Change the base digest and the snapshot date, and drop the two package names (R1, R2).
2. Add the `cross-spawn` override and update its lock file (R3).
3. Add the `cmake-js` override and update its lock file, with no other version moving (R4).
4. Push, then run the image build by hand on this branch. It scans with the gate on and publishes nothing (R5).

## Verification

- R1: the image build on this branch passes on both processors. The new base image was checked before: it holds the fixed `libc6` and `passwd` on both.
- R2: the same build finishes with the two names gone, and its scan reports neither package.
- R3: `npm ci` works in `opencode`, and `npm audit` finds nothing HIGH there.
- R4: `npm ci` works in `images/devsecops/node-ai`, and `npm audit` finds nothing there. `cmake-js` 9.0.0 with `tar` 8.1.12 downloads, checks and unpacks an archive, and the Gemini, Codex, qmd, Pyright, TypeScript and Bash server commands start.
- R5: the hand-started image build on this branch passes its scan, its tool checks and its rebuild comparison on amd64 and arm64, and `git diff origin/main -- images/devsecops/.trivyignore` is empty. The 2026-12-28 run already showed that the new snapshot clears `sudo`.

The `npm` checks, the base image check and the `cmake-js` check were run before this plan was written, on a copy outside the repo. The image build runs after the change is pushed.
