# HarnMaster Comprehensive Pricelist (`HarnMaster-CPL`)

Converts [toastygm/hm3-cpl](https://github.com/toastygm/hm3-cpl) (Foundry VTT HârnMaster 3 Comprehensive Price Lists) into the **HarnMaster Comprehensive Pricelist** Fantasy Grounds Unity (`.mod`) module for the **HarnMaster3.5E** ruleset.

## Features

- Converts all **40 vendor/craft compendium packs** (**869 items**: 717 general gear items, 131 armor pieces, 21 containers) into a single FGU module (`HarnMaster3.5E_CPL.mod`).
- Preserves vendor/guild groupings as FGU `<category>` groups (`Apothecary`, `Armorer`, `Clothier`, etc.).
- Maps `armorgear` records to `HarnMaster3.5E` fields:
  - Material → `<subtype>` (`Cloth`, `Kurbul`, `Leather`, `Mail`, `Plate`, `Quilt`, `Ring`, `Scale`)
  - Protection → `<armor_blunt>`, `<armor_edge>`, `<armor_point>`, `<armor_fire>`
  - Hit locations → `<armor_coverage>` (`Sk`, `Fa`, `Nk`, `Sh`, `Ua`, `El`, `Fo`, `Ha`, `Tx`, `Ab`, `Hp`, `Gr`, `Th`, `Kn`, `Ca`, `Ft`)
- Formats prices in pence (`<cost>570d</cost>`) and numeric weights (`<weight>`).

## Prerequisites

- Python 3.9+ (standard library only, no third-party packages required)
- `db.xml` is the converted Fantasy Grounds Unity authoring campaign database. Upstream files from `toastygm/hm3-cpl` are **not** vendored or downloaded locally once converted.

## Checking Upstream Changes (`toastygm/hm3-cpl`)

The last-reviewed upstream commit is recorded in `upstream-tracking.json`. To inspect what has changed upstream without downloading any upstream files:

```bash
# Check for new upstream commits and changed files
python scripts/sync_upstream.py

# Include unified patches (optionally filter by path prefix)
python scripts/sync_upstream.py --diff
python scripts/sync_upstream.py --diff --path packs/

# After reviewing/reflecting relevant changes into db.xml, advance the tracking baseline
python scripts/sync_upstream.py --mark-synced
```

## Attribution & License

- **Upstream Foundry Module**: [toastygm/hm3-cpl](https://github.com/toastygm/hm3-cpl) by Toasty
- **Comprehensive Price Lists**: Scythen ([Lythia.com](https://www.lythia.com/game_aides/comprehensive-pricelist/))
- **License**: [Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported (CC BY-NC-SA 3.0)](LICENSE)

