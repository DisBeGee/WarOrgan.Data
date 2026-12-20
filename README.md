# WarOrgan.Data Fork

An unofficial Warhammer 40,000 11th Edition dataset for WarOrgan, for personal and community use. It is a fork of [WarOrgan.Data](https://github.com/zenchovey/WarOrgan.Data); the shared WarOrgan model is unchanged, so the dataset works in the standard app. The fork adds stricter validation to the builder, plus two tools for producing and checking the data.

## Installing the dataset

Paste this URL into WarOrgan's dataset importer:

`https://github.com/DominicWatts/WarOrgan.Data/releases/latest/download/DominicWatts-WH40K11e.zip`

It always points at the latest release. Import the ZIP directly; do not extract it. The dataset ID, `DominicWatts-WH40K11e`, never changes, so saved army lists keep working across updates. To install an older version, use the ZIP attached to that release on [GitHub Releases](https://github.com/DominicWatts/WarOrgan.Data/releases).

To try unreleased changes, import the development build instead: `https://github.com/DominicWatts/WarOrgan.Data/releases/download/develop-build/DominicWatts-WH40K11e.zip`. It replaces the released dataset in the app, so re-import the release URL afterwards to go back.

## What it covers

All 34 armies, with each Space Marine chapter as its own faction, plus the 11th Edition core stratagems.

The dataset's [README](WarOrgan.Data.BuildDataset/Assets/WH40K11e/README.md) lists coverage, sources and known limitations in detail. [FACTIONS.md](FACTIONS.md) shows live issue counts for each faction.

## Progress

The [project board](https://github.com/users/DominicWatts/projects/1) tracks every issue live. To see where things stand:

- [Open work](https://github.com/users/DominicWatts/projects/1/views/4): everything not yet done, newest first.
- [Status board](https://github.com/users/DominicWatts/projects/1/views/2): issues in columns by status (Todo, In progress, Needs testing, Blocked, Done).
- [By faction](https://github.com/users/DominicWatts/projects/1/views/3): issues grouped by faction.
- [Issues](https://github.com/users/DominicWatts/projects/1/views/1): every issue, newest first.

## How the data is made

Each faction is built up from four sources, in this order:

1. **BSData** (the November 2026 dump) provides the base data. `WarOrgan.Data.BsdataImport` converts it into a draft roster.
2. **ListForge**'s BSData export, a newer copy of the same catalogues, replaces the base where they differ.
3. **GW**'s official Warhammer 40,000 app data overrides both where it covers the same records.
4. **GW's 11th Edition faction packs** apply the latest corrections.

Existing fixes and records with no replacement are carried forward. Codexes are not used as a source.

Faction work happens on four group branches, `faction/imperium`, `faction/space-marines`, `faction/chaos` and `faction/xenos`; [HANDOVER.md](HANDOVER.md#faction-groups) lists which factions each covers. Work is merged into `dataset/develop` for testing, and releases are merged into `dataset/wh40k11e` and tagged.

- Release history: [CHANGELOG.md](CHANGELOG.md).
- Outstanding work: [GitHub issues](https://github.com/DominicWatts/WarOrgan.Data/issues).
- Contributing, including how to keep JSON files formatted: [CONTRIBUTING.md](CONTRIBUTING.md).

## What's included

- **WarOrgan.Data.Model** — the data model shared with the WarOrgan app.
- **WarOrgan.Data.BuildDataset** — loads, validates and packages the dataset.
- **WarOrgan.Data.BsdataImport** — drafts a faction roster from a BSData dump. See its [README](WarOrgan.Data.BsdataImport/README.md).
- **WarOrgan.Data.WahapediaCheck** — compares rosters with Wahapedia and reports every difference. See its [README](WarOrgan.Data.WahapediaCheck/README.md).

## Licence

The model, build tools and project documentation are available under the [MIT License](LICENSE). They are provided as is, without warranty, with the liability disclaimer set out in the licence.
