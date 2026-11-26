See AGENTS.md

## Active device failure handoff (2026-11-10)
Read `docs/diagnostics/2026-11-10-mond-posterboard-backup-failure.md` before touching Apply, PosterBoard, templates, protective backup or Windows packaging. It includes user-reported logs, reproduced late failure, uploaded screenshots, attempted commits, CI result and device verification gaps. Avoid making the user repeat a 3-hour backup until preflight is reliable. Source tests passing is not device success.

## Mandatory cross-project file picker standard

**RELEASE-BLOCKING:** Follow [MANDATORY_FILE_PICKER.md](https://github.com/soum91/tweaks/blob/main/MANDATORY_FILE_PICKER.md) and this repository's AGENTS.md for every existing and future importer, exporter, signer, browser and file picker. A picker that merely opens but ignores a file tap is broken. Require end-to-end real-device selection/import verification before claiming a fix; preserve security scope and asynchronous staged files; report actionable failures. Propagate this requirement to every new app. Do not weaken existing policies.
