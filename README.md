# WEFAX Studio

A browser-based generator for monochrome synoptic weather charts inspired by traditional HF radiofacsimile transmissions.

## Run

Open `index.html` in a modern browser with an internet connection. No build step or API key is required for ordinary non-commercial use.

1. Pan and zoom the Leaflet map to the region you want.
2. Select **Use map view**.
3. Choose a pressure level, sample-grid density, and output size.
4. Select **Generate weather chart**.
5. Choose a forecast valid time, then download the chart as PNG.

## Products

- **Upper-air height and wind:** geopotential-height contours at 850, 700, 500, or 300 hPa, with optional wind barbs.
- **Surface pressure and wind:** mean sea-level pressure contours at 4 hPa intervals with wind barbs.

The 500 hPa chart uses 60 m geopotential-height contour intervals and emphasizes the 5640 m contour. Upper-air wind barbs are shown at 30 knots and above. Barb conventions are 50 kt pennants, 10 kt full barbs, and 5 kt half barbs.

This is a contour chart, not a shaded terrain/elevation image. The contour lines represent the altitude of a constant-pressure surface in the atmosphere.

## Data and rendering

- **Weather model:** NCEP GFS 0.25° selected explicitly through the Open-Meteo Forecast API.
- **Grid-cell selection:** nearest model grid cell, with statistical elevation downscaling disabled by passing one `nan` elevation value for every requested coordinate.
- **Sampling:** configurable 25 × 25, 41 × 41, or 61 × 61 geographic sample grid, requested in batches of at most 100 coordinates.
- **Map selection:** Leaflet with OpenStreetMap tiles.
- **Coastlines:** Natural Earth 1:110m coastline GeoJSON.
- **Projection:** Mercator.
- **Contours:** HTML Canvas marching-squares segments at 60 m geopotential-height intervals or 4 hPa pressure intervals.
- **Export:** PNG at 1200×900, 1600×1200, or 2400×1800.

The selected locations are sampled from one fixed model instead of allowing an automatic best-match model to vary between locations. The API returns nearest grid-cell values, but this browser implementation still samples the regional field at a configurable set of points and interpolates contour segments between them. It does not render the raw native GRIB grid. Fronts and short-wave trough axes are not automatically analyzed.

## Data-use notes

The app sends the selected coordinates and requested variables to Open-Meteo. Map tiles are loaded from OpenStreetMap and coastline data from Natural Earth. Review each provider's terms and attribution requirements before public or commercial deployment.

The output is a model-derived forecast visualization, not an official NOAA analysis, warning, or navigation product.

## References

- [Open-Meteo Forecast API](https://open-meteo.com/en/docs)
- [Open-Meteo GFS and RRFS API](https://open-meteo.com/en/docs/gfs-api)
- [OPC Radiofacsimile Charts User's Guide](https://ocean.weather.gov/UsersGuide/UGprint.php)
- [Leaflet](https://leafletjs.com/)
- [OpenStreetMap copyright and attribution](https://www.openstreetmap.org/copyright)
- [Natural Earth](https://www.naturalearthdata.com/)
