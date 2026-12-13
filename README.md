# WEFAX Studio

A browser-based generator for monochrome weather charts inspired by traditional HF weather-fax transmissions.

## Run

Open `index.html` in a modern browser with an internet connection. No build step, package manager, or API key is required for ordinary non-commercial use.

1. Pan and zoom the Leaflet map to the region you want.
2. Select **Use map view**.
3. Choose a chart type and its options.
4. Select **Generate weather chart**.
5. Choose a forecast valid time where applicable, adjust layers, and download the chart as PNG.

## Chart types

- **Geopotential height map:** shaded grayscale geopotential-height field at 850, 700, 500, or 300 hPa. Optional height contours and wind barbs.
- **Upper-air wind analysis:** pressure-level wind barbs with optional geopotential-height shading and contours.
- **Surface pressure analysis:** mean sea-level pressure contours and 10 m wind barbs.
- **Terrain elevation map:** grayscale terrain elevation derived from the Copernicus GLO-90 digital elevation model, with optional elevation contours and coastlines.

Wind barbs use knots: pennant = 50 kt, full barb = 10 kt, and half barb = 5 kt.

## Data and rendering

- **Weather:** Open-Meteo Forecast API, including multi-coordinate requests in batches of up to 100 locations, pressure-level wind, geopotential height, and mean sea-level pressure.
- **Terrain:** Open-Meteo Elevation API, based on the Copernicus DEM GLO-90 90-metre digital elevation model. Terrain sampling uses a 33 × 33 grid, sent in batches of no more than 100 coordinates.
- **Map selection:** Leaflet with OpenStreetMap tiles.
- **Coastlines:** Natural Earth 1:110m coastline GeoJSON.
- **Chart rendering:** HTML Canvas. Scalar fields are interpolated from the sampled grid and rendered as monochrome grayscale rasters. Contours are interpolated locally using marching squares.
- **Export:** PNG at 1200×900, 1600×1200, or 2400×1800.

The weather charts use forecast point samples, not a numerical weather model's native grid. The resulting contours and shaded fields are interpolated visualizations, not official synoptic analyses. Fronts are not automatically identified.

## Data-use notes

The app runs in the browser and sends the selected coordinates and requested variables to Open-Meteo. Map tiles are loaded from OpenStreetMap and coastline data from the Natural Earth GitHub distribution. Review each provider's terms and attribution requirements before public or commercial deployment.

The generated charts are forecast visualizations, not official meteorological analyses, warnings, or navigation products.

## References

- [Open-Meteo Forecast API](https://open-meteo.com/en/docs)
- [Open-Meteo Elevation API](https://open-meteo.com/en/docs/elevation-api)
- [Copernicus DEM](https://spacedata.copernicus.eu/collections/copernicus-digital-elevation-model)
- [Leaflet](https://leafletjs.com/)
- [OpenStreetMap copyright and attribution](https://www.openstreetmap.org/copyright)
- [Natural Earth](https://www.naturalearthdata.com/)
