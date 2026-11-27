# EurekaTrackerAutoPopper Taiwan API 13 branch

`api13` keeps Infiziert90/EurekaTrackerAutoPopper at its last Dalamud API 13 revision for the Taiwan client (game 7.3), plus the maintenance documentation in `docs/TW_API13_CHANGES.md`. Read that record before changing this branch.

## Invariants

- Preserve upstream behavior and interface text. FATEs, fairies, bunny status and coffers are recognized by numeric IDs; English NM labels are output labels, not game-text matchers.
- Build against the Taiwan Dalamud by passing the existing `DALAMUD_HOME` value as `DalamudLibPath`; verify API 13 in the packaged manifest.
