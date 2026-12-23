# atlix-land-data

Land boundary data packs for the Atlix Hunt app. The app downloads the pack
for the area in view and keeps it on the phone, so the land overlay works offline.

`us/` has one PMTiles file per state plus DC (`us-CO.pmtiles`, ...) and an
`index.json` with each file's size, sha256, bounds and zoom range. Each pack has
one layer, `public_land`, with the managing agency type, designation, unit name
and public access. Private, tribal and closed local land are left out.

The US data comes from the USGS Protected Areas Database of the United States
(PAD-US 4.1, Fee layer), which is public domain.

`ca/` has one file per province or territory (`ca-NS.pmtiles`, ...), except
British Columbia, Ontario and Quebec, which are split west to east into three files each
so no single download is too big. Every province has the protected areas from
CPCAD. Nova Scotia, New Brunswick, Ontario and BC also have provincial Crown land,
Saskatchewan has its Wildlife Habitat Protection Act lands, Manitoba has provincial
forests and Crown wildlife areas (partial coverage), and Quebec has public land use
plan zones (planning zones, not ownership).

`index.json` at the top lists every pack in both folders.

To rebuild, run `tools/build_land_tiles.py` in the Atlix repo (`--country ca` for
Canada, then `--merge-root` for the top index) and copy its output in.

The US data is released under CC0 (see LICENSE). The Canadian data stays under
the open government licences it came with; `ca/NOTICE` lists each source and the
credit it needs.

Credits: USGS Gap Analysis Project, PAD-US 4.1, https://doi.org/10.5066/P96WBCHS
