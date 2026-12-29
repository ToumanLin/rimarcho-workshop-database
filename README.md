# RimWorld Workshop database: additions

The packageIds of RimWorld Workshop items that [RimSort's Steam Workshop Database](https://github.com/RimSort/Steam-Workshop-Database) (steamDB) lacks or lists differently. [RimArcho](https://github.com/ToumanLin/RimArcho) uses it to find a missing Mod on the Workshop; any other tool may use it too.

It is an addition to steamDB, not a replacement. The missing packageIds are also offered to steamDB as a pull request, and an entry leaves this file once steamDB has it.

## Format

`additions.json` has steamDB's own shape, so a tool that reads steamDB can read it:

```json
{
  "version": 1798523391,
  "generated": "2026-12-29T05:49:51Z",
  "steamdb": 1790337009,
  "counts": { "missing": 4916, "filled": 684, "corrected": 12 },
  "database": {
    "<Workshop ID>": {
      "url": "https://steamcommunity.com/sharedfiles/filedetails/?id=<Workshop ID>",
      "packageId": "Author.Mod",
      "name": "...", "authors": "...", "steamName": "...", "gameVersions": ["1.6"]
    }
  }
}
```

- **`version`** is a Unix time: of two copies, the higher number is newer.
- **`steamdb`** is the `version` of the steamDB it was compared with.
- **`counts`**: `missing` items are not in steamDB; `filled` items are there without a packageId; `corrected` items have another packageId there.
- Only `url` and `packageId` are always present. Dependencies are not recorded.

## Using it with steamDB

Lay each entry over steamDB's entry with the same Workshop ID; the fields here win. Several items can share a packageId, because re-uploads and translations often keep the original's. When you look a packageId up, prefer the lowest Workshop ID, which is usually the original.

## Where the values come from

Each packageId is read from the item's own `About.xml`, downloaded anonymously with SteamCMD. When Steam was last asked, every item was public and not banned. Items on RimArcho's known-bad list are left out. The file is rebuilt every week.

## Corrections

Open an issue with the item's Workshop link.

## License

CC0 1.0, like steamDB.
