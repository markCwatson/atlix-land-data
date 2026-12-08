# atlix-land-data

Land boundary data packs for the Atlix Hunt app. The app downloads the pack
for the area in view and keeps it on the phone, so the land overlay works offline.

`us/` has one PMTiles file per state plus DC (`us-CO.pmtiles`, ...) and an
`index.json` with each file's size, sha256, bounds and zoom range. Each pack has
one layer, `public_land`, with the managing agency type, designation, unit name
and public access. Private, tribal and closed local land are left out.

The US data comes from the USGS Protected Areas Database of the United States
(PAD-US 4.1, Fee layer), which is public domain.

To rebuild, run `tools/build_land_tiles.py` in the Atlix repo and copy its output into `us/`.

The US data is released under CC0 (see LICENSE). Future folders such as `ca/`
may carry their own source licence, noted in that folder.

Credits: USGS Gap Analysis Project, PAD-US 4.1, https://doi.org/10.5066/P96WBCHS
