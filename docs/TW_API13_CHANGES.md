# EurekaTrackerAutoPopper Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/Infiziert90/EurekaTrackerAutoPopper>, remote `upstream`, branch `main`.
- Fork: <https://github.com/EnderWolf50/EurekaTrackerAutoPopper>, remote `origin`, maintained branch `api13`.
- Base: `ecd774f83429363c056e2b4f7bfb6f932cde1c3f`, 2025-11-23, "- Switch all timestamp generation to UtcNow". No tag.
- API boundary: the next upstream commit, `5d4531add41bf1a1b4a3ef6481e24b1079e0b05b` (2025-12-18, "- API 14"), has this base as its first parent. Its project diff moves `Dalamud.NET.Sdk/13.0.0` to `14.0.0`, `net9.0-windows` to `net10.0-windows`, and version `1.5.9.5` to `1.6.0.0`.
- Reference: <https://github.com/cycleapple/EurekaTrackerAutoPopper/tree/api13-tw>, remote `reference`. Its tip and merge base with `upstream/main` are both exactly the base above. `git log reference/api13-tw --not upstream/main` returns no commits; `git diff ecd774f8 reference/api13-tw` is empty.
- Reference changes by bucket: 0 interface translations, 0 version/repository/packaging changes, 0 required runtime fixes, 0 feature/behavior changes or backports. Reference project version: `1.5.9.5`.
- No step back was needed. No submodules, global SDK pin or GitHub build workflow is present at this base. The solution selects `EurekaTrackerAutoPopper/EurekaTrackerAutoPopper.csproj`.

## Changes

- The local NM pop echo and toast use the English abbreviation when Short Names is enabled. With Short Names off, the full name follows the UI language.

- `AGENTS.md`: points future work at this record and preserves the numeric-ID detection and Taiwan build invariants.
- `docs/TW_API13_CHANGES.md`: records upstream lineage, compatibility audit, package evidence and pending runtime checks.

- Taiwan Traditional Chinese interface: added `EurekaTrackerAutoPopper/Resources/Language.zh-TW.resx` (all 224 neutral keys), the catalog `EurekaTrackerAutoPopper/Localization/zh-TW.json` (embedded) with `EurekaTrackerAutoPopper/Loc.cs` for the literals outside the resx (About, Upload and Debug tabs, Occult Helper text, quest guide chapter headers and tips, chat echoes and the upload notice, unknown-value fallbacks), and the inventory `docs/zh-TW-inventory.tsv`. `Plugin.LanguageChanged` maps Dalamud's `tw` to `zh-TW`. Hardcoded: the seven `[HelpMessage]` command descriptions in `EurekaTrackerAutoPopper/Plugin.cs` and the manifest `Punchline` and `Description` in `EurekaTrackerAutoPopper/EurekaTrackerAutoPopper.json` are written in Chinese. Window titles, NM names and short names in `Library.cs`, the posted shout format (`PT`/`ET`) and the Forked Tower Discord server names stay English.

Before the localization, no production source, interface resources, packaging metadata or version changed from the upstream base.

Regional source audit:

- `Plugin.cs` identifies Eureka NMs through `FateId` and sends `TrackerId` to the external tracker. `Library.cs` contains English NM names and abbreviations used for output and selection, never matched against localized game names.
- `Plugin.cs` identifies fairies through `IBattleNpc.NameId` and `Library.Fairies`, bunny possession through status ID `1531`, and coffers/carrot objects through numeric object IDs. There is no incoming chat subscription or localized chat matcher at this revision. `ChatBox.cs` sends outgoing messages only.
- `Sheets.cs` loads current-client sheets without forcing English. `Fates.cs`, `QuestHelper.cs`, `EnumHelper.cs` and the Occult UI look up localized names by row ID. No `ClientLanguage` switch or English sheet request needs adaptation. `Plugin.LanguageChanged` retains upstream resource fallback through `CultureInfo`.
- The Taiwan client's game-text dump, held at `.local/tw_strings.tsv` in the parent plugin home repository, contains all 67 Eureka FATE rows from `Library.cs`, all 18 bunny/Occult FATE rows and all 16 DynamicEvent rows from `Fates.cs`, all four fairy BNpcName rows, and status row `1531`. Fairy names are `7184: 常風聖靈`, `7567: 恆冰聖靈`, `7764: 湧火聖靈`, `8131: 豐水聖靈`; status `1531` is `指引財寶`. These support the existing ID paths; no phrase was added.
- No plugin-defined `[FieldOffset]` structure, fixed native-memory offset or signature literal was found. Native members come from the target Dalamud's FFXIVClientStructs assembly. Compilation verifies member availability, not their runtime behavior. `Windows/LogWindow.cs` still assumes challenge-log tab index `13`; verify that in game.
- Traditional Chinese, gap round: the command help is English again in the `[HelpMessage]` attributes of `Plugin.cs` (the first pass had hard-coded the Chinese there, which also showed under English) and `Attributes/PluginCommandManager.cs` passes it through `Loc.T` when it registers the commands, so `/xlhelp` and the plugin installer follow Dalamud's language at load. The Quest Guide window title goes through `Loc.T` (「任務指南」, `Windows/QuestWindow.cs`); the other window titles stay English as feature names.
- Traditional Chinese, review fixes: the Quest Guide window (`Windows/QuestWindow.cs`) is constructed with upstream's `Quest Guide##EurekaLinker` and sets its title in `PreDraw` through `Loc.Label("Quest Guide") + "##EurekaLinker"`, so the English ID and saved position are upstream's, the `tw` ID does not depend on the translation, and the title follows a language switch.
- Traditional Chinese kept-English decisions (2026-12-01): localized the `Bunny` (`幸福兔`), `Log` (`記錄`) and `Occult Helper` (`新月島輔助`) window titles in `PreDraw` (`BunnyWindow.cs`, `LogWindow.cs`, `OccultWindow.cs`, keeping upstream `##EurekaLinker` IDs) and command help / button labels (`Plugin.cs`, `Language.zh-TW.resx`); added `EurekaFate.DisplayName` / `DisplayShortName` (`Library.cs`) and populated all 67 Eureka NM names from Taiwan `BNpcName` data in `EurekaTrackerAutoPopper/Localization/zh-TW.json` so tracker/echo/shout/UI draw sites (`Plugin.cs`, `MainWindow.Eureka.cs`, `ShoutWIndow.cs`) show Taiwan NM names under `tw` and English names/short names under English.

## Build and package

The existing machine-local `DALAMUD_HOME` value selects the Taiwan Dalamud. From this repository root, in PowerShell:

```powershell
dotnet restore EurekaTrackerAutoPopper/EurekaTrackerAutoPopper.csproj --locked-mode "-p:DalamudLibPath=$env:DALAMUD_HOME/" --nologo
dotnet build EurekaTrackerAutoPopper/EurekaTrackerAutoPopper.csproj -c Release --no-restore "-p:DalamudLibPath=$env:DALAMUD_HOME/" --nologo
```

Last verified build: 2026-11-27, commit `ecd774f83429363c056e2b4f7bfb6f932cde1c3f`. Only documentation sits above it; production source is identical to that commit.

- Evaluated target: `net9.0-windows`; lockfile restore enabled; `DalamudLibPath` resolved to the supplied Taiwan injector directory.
- Release build: succeeded, 29 upstream warnings (obsolete members and nullable initialization), 0 errors.
- Packaged manifest: `EurekaTrackerAutoPopper.json` inside the ZIP; `InternalName` `EurekaTrackerAutoPopper`, `DalamudApiLevel` `13`, `AssemblyVersion` `1.5.9.5`.
- Package: `EurekaTrackerAutoPopper/bin/Release/EurekaTrackerAutoPopper/latest.zip`.
- SHA-256: `62a0bd4627a3b90dadbd0dd12c082ae03a5a09eedb2e226585ecf3c9d73d88c7`.
- Reference tip project version: `1.5.9.5`; the version is unchanged here.
- No build-property override beyond `DalamudLibPath`; no deployment or release was performed.

## Runtime verification

- Pending in-game check: Under `tw`, trigger a local NM pop echo and toast with Short Names on and off. Check for the English abbreviation and the full Taiwan name, respectively. Under English, check for the English abbreviation and full name.

Confirmed in game: none.

Mechanical checks on 2026-11-27: the parent repository's `scripts/sigscan.py` scanned this checkout against the configured Taiwan game executable: 0 patterns, 0 distinct, 0 missing. There are no missing patterns to classify as mandatory or optional. This does not scan signatures embedded in the supplied Dalamud assemblies. The source and Taiwan row audit above is static verification, not a live test suite.

Pending in-game checks:

- Command help and Quest Guide title: with Dalamud's language set to `tw` at plugin load, the `/el` command help in `/xlhelp` and the plugin installer and the Quest Guide window title show Traditional Chinese; with English at load they show English.
- Load/reload and open existing settings, overlays and quest guide with the Taiwan UI language.
- Detect Eureka NM spawns, issue tracker pops, copy/post the existing shout format, and exercise sound/pull timers.
- Detect fairies and bunny status, record coffer statistics, and display proximity indicators and map/minimap/flag markers.
- Read challenge-log progress on tab `13` and elemental level through native structures.
- Exercise Occult FATE/critical-event state, Forked Tower counters and player levels, pot timers, treasure visibility, carrot detection and marker switching through the target FFXIVClientStructs members.
- Check external tracker creation/pop calls and existing permission-gated Occult uploads with Taiwan worlds/datacenters. No external request was made during this audit.
- With Dalamud's language set to `tw`, verify the configuration tabs, quest guide, bunny, log, Occult Helper and fast-switch windows, chat echoes (NM pop, fairy, treasure, carrot) and the upload notice are Traditional Chinese, and the posted shout keeps the English NM names. Switch Dalamud to English and verify the interface returns to English without reloading.
- Quest Guide after the review fixes: `/elquest` in English keeps its saved position and reads `Quest Guide`; switching Dalamud to `tw` while it is open changes the title to 「任務指南」 without moving or resizing it.
- Kept-English decisions: with Dalamud's language set to `tw`, check that `/elbunny`, `/ellog`, `/eloccult` window titles and `/xlhelp` descriptions show `幸福兔`, `記錄`, `新月島輔助`, and that Eureka NM selectors, echo/toast notifications, shout window and copied shout messages show Taiwan `BNpcName` NM names; switch to English and verify all revert to English names and short names.

No user decision is required for this branch. Publishing/installing and live acceptance remain separate work.

## Rebase policy

Keep `api13` based on the upstream commit above. The next upstream commit is the API 14 boundary, so no later first-parent upstream revision remains on API 13. Review later fixes individually and take only changes required to preserve existing Taiwan behavior, after checking the target assemblies, executable and real game data. Treat the cycleapple branch as evidence, never as the base. Preserve upstream interface resources and version unless a separately authorized publication changes the version.
