# OpenGTAMap database

The map data of [OpenGTAMap](https://opengtamap.org), the free, editable map of Leonida (GTA VI),
exported every night. Served at https://opengtamap.org/db/ and mirrored to https://github.com/mKenfenheuer/opengtamap-db
in the same layout.

## Licence

Open Database License 1.0 (ODbL), as OpenStreetMap's data. Credit
"© OpenGTAMap contributors" and share databases built on it under the same
licence. Background sources and their credits: https://opengtamap.org/copyright

## Layout

| Path | What |
|---|---|
| `index.json` | every file below with size and SHA-256, the latest changeset |
| `latest/leonida.osm.gz` | the whole map, OpenStreetMap XML (osmium, JOSM, tilemaker, planetiler) |
| `latest/leonida.geojson.gz` | every tagged feature as GeoJSON, multipolygons assembled |
| `latest/state.txt` | `sequenceNumber`: the last changeset the dump contains |
| `changesets/index.json` | all changesets: id, user, comment, time, number of changes, file |
| `changesets/state.txt` | the last changeset written |
| `changesets/AAA/BBB/CCC.osc.gz` | changeset AAABBBCCC as osmChange, as OSM's replication diffs |
| `changesets/AAA/BBB/CCC.json` | its metadata |

Coordinates are in degrees, as in the editor (the game's metres divided by
111,320). Elements the OpenGTAMap models drew that no mapper has checked
yet carry `ogm:review=model`.

## Staying in sync

Start from `latest/leonida.osm.gz`, then apply every changeset after the
`sequenceNumber` in `latest/state.txt` up to the one in
`changesets/state.txt`, in order, for example with
`osmium apply-changes leonida.osm.gz 040.osc.gz 041.osc.gz -o new.osm.gz`.
`index.json` lists each file's SHA-256 to check a download.

From GitHub, the repository holds the current state only (one commit, renewed
every night; the history is in `changesets/`):

```sh
git clone --depth 1 https://github.com/mKenfenheuer/opengtamap-db.git
git -C opengtamap-db fetch --depth 1 && git -C opengtamap-db reset --hard origin/main
```
