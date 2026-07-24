# ruiduobao Geo Skills for Claude Code

[![skills.sh](https://skills.sh/b/ruiduobao/ruiduobao)](https://skills.sh/ruiduobao/ruiduobao)

Claude Code plugin marketplace for geospatial skills by [ruiduobao](https://github.com/ruiduobao).

## Install

### Claude Code (recommended)

```bash
# Add this marketplace
/plugin marketplace add ruiduobao/claude-plugins

# Browse and install plugins
/plugin
```

Or install directly:

```bash
/plugin install china-admin-divisions@ruiduobao-geo-skills
```

### Cross-platform (skills.sh)

```bash
npx skills add ruiduobao/china-admin-divisions -g
npx skills add ruiduobao/era5-download -g
npx skills add ruiduobao/gpm-download -g
# ... etc
```

## Skills

| Skill | Description |
|-------|-------------|
| china-admin-divisions | Chinese administrative-division vector data |
| dem-terrain-analysis | DEM terrain analysis (slope, aspect, hillshade...) |
| download-dem-skill | DEM data download from Planetary Computer |
| era5-download | ERA5 reanalysis data download |
| geotiff-info | GeoTIFF metadata reader |
| gpm-download | GPM IMERG precipitation data |
| landcover-download | Global land cover data |
| landsat-download | Landsat 8/9 imagery download |
| modis-product-search | MODIS product query |
| rs-index-calc | Spectral indices calculation |
| rs-metadata-crawler | Satellite metadata crawler |
| satellite-search | Satellite parameter query |
| sentinel1-download | Sentinel-1 SAR download |
| stac-search | STAC universal search |
| vector-convert | Vector GIS format conversion |
| viirs-nightlights-download | VIIRS nighttime lights |
| world-boundry-download | Global administrative boundaries |

## License

Each skill has its own license. See individual repos for details.
