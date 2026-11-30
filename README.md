# Vayu Gati 3D slab data

Data files read by the 3D slab view and the map of Vayu Gati. All are made from public data.

| Files | What they are | Source and licence |
|---|---|---|
| `terrain.*`, `districts/`, `tiles30/` | Ground heights | FABDEM V1-2, University of Bristol, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (non-commercial use, with credit, shared under the same licence). Resampled and cut into pieces. |
| `terrain/` | Elevation tiles for the flat map (Web Mercator, zoom 5 to 12, Terrarium encoding in lossless WebP, half-metre steps) | FABDEM V1-2, University of Bristol, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Hawker et al., 2022), resampled; shared under the same licence. Parts of tiles outside 21-26° N, 83-88° E are from [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) (SRTM and other open data). |
| `sentinel2/` | Ground pictures | Contains modified Copernicus Sentinel data (2024-25). |
