---
change: image-scan-fix
status: approved
author: ufawkes-bot@users.noreply.github.com
approved_by: philruff@macbookair.lan
approved_at: 2026-12-28
approved_sha: 5773148
---
# Clear the image scan findings of 2026-12-28: spec

## Requirements

- R1. The base image is `debian:trixie-slim` at digest `faa19aad…8979` (built 2026-12-18), and `APT_SNAPSHOT` is `20261228T000000Z`.
- R2. `zlib1g` and `libzstd1` are no longer named in the core install. The new base has both fixed versions, which is when their comment says to drop them.
- R3. `opencode/package.json` overrides `cross-spawn` to 7.1.2.
- R4. `images/devsecops/node-ai/package.json` overrides `cmake-js` to 9.0.0, which brings `tar` 8.1.12.
- R5. The scan gate passes on amd64 and arm64, and `.trivyignore` stays empty.

## Areas of concern

- **Not just `tar`:** forcing `tar` 8 under `cmake-js` 8 breaks its download step (`dest.on is not a function`). `cmake-js` 9 was written for `tar` 8.
- **A major version under qmd:** `node-llama-cpp` asks for `cmake-js` 8 and only runs it to compile from source. The image ships the compiled version. Compiling from source with `cmake-js` 9 was not tested.
- **Release age:** the repo waits seven days before it takes a new release. All of these are older than that. `tar` 8.2.3 came out today, so it is not used.
- **The newer snapshot** also brings every Debian update since 2026-12-20.
