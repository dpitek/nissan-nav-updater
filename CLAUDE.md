# CLAUDE.md

Project notes for Claude Code. Moved verbatim from ~/CLAUDE.md on 2026-11-28 so they load only in this repo.

## nissan-nav-updater — Nav SD Card Map Updater (`~/Developer/nissan-nav-updater`)
Modifies binary MAPAL/REFER/HOUSE/RDSTM nav SD card partitions. **Always back up the card before running.**

```bash
cd ~/Developer/nissan-nav-updater

# Backup card first (replace diskN):
sudo dd if=/dev/diskN of=~/nav-card-backup-$(date +%Y%m%d).img bs=1m

# Individual updaters:
python updaters/add_road.py --from-lat 34.400 --from-lon -77.578 --to-lat 34.405 --to-lon -77.579 --name "Road Name"
python updaters/add_road_interactive.py       # geocoded interactive version
python updaters/update_pois.py --fetch-only   # fetch OSM data without writing
python updaters/update_pois.py                # apply POIs to card
python updaters/update_roads.py --dry-run     # preview bulk road update
python updaters/update_roads.py               # bulk road update (slow, hours)

# Full pipeline:
python run_update.py --stages check,pois,eject
python run_update.py --stages check,pois,roads,eject

# Tests (run directly, not via pytest):
python3 tests/test_mapal.py
python3 tests/test_tiles.py
```

**Library modules:**

| Module | Purpose |
|---|---|
| `lib/tiles.py` | Tile naming, coordinate math |
| `lib/mapal.py` | MAPAL record read/decode/encode/append/scan |
| `lib/osm.py` | OpenStreetMap Overpass API fetcher |
| `lib/card.py` | macOS card detection, validation, ejection |
| `lib/refer.py` | POINT047 POI block reader/writer |

**What gets modified vs. not:**
- MAPAL001: map display layer — roads appear visually ✅
- REFER001/002: POI databases — Nearby Places results ✅
- RDSTM001: routing graph — NOT modified (no turn-by-turn to new roads)
- HOUSE001: address B-tree — NOT modified (no address search for new roads)
