---
change: image-scan-fix
status: draft
author: ufawkes-bot@users.noreply.github.com
---
# Clear the image scan findings of 2026-12-28: plan

1. Change the base digest and the snapshot date, and drop the two package names (R1, R2).
2. Add the `cross-spawn` override and update its lock file (R3).
3. Add the `cmake-js` override and update its lock file, with no other version moving (R4).
4. Push, then run the image build by hand on this branch. It scans with the gate on and publishes nothing (R5).

## Verification Strategy

Done before this plan was written, on a copy outside the repo:

- `npm ci` works with both lock files. `npm audit` finds nothing HIGH in `opencode` and nothing at all in `node-ai`.
- `cmake-js` 9.0.0 with `tar` 8.1.12 downloads, checks and unpacks an archive. The Gemini, Codex, qmd, Pyright, TypeScript and Bash server commands start.
- The new base image holds the fixed `libc6` and `passwd` on both processors.
- The pre-commit hooks pass on the changed files.

After the change is pushed:

- R1 to R5: the hand-started build passes its scan, its tool checks and its rebuild comparison on both processors.
- `sudo`: the 2026-12-28 run already showed that the new snapshot clears it.
