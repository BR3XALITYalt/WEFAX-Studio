# WEFAX Studio

A browser-based generator for monochrome synoptic weather charts inspired by traditional HF weather-fax transmissions.

## Run

Open `index.html` in a modern browser with an internet connection. No build step, package manager, or API key is required for ordinary non-commercial use.

1. Pan and zoom the Leaflet map to the region you want.
2. Select **Use map view**.
3. Choose a chart type, pressure level, sample-grid density, and output size.
4. Select **Generate weather chart**.
5. Choose a forecast valid time, adjust layers, and download the chart as PNG.

## Chart types

- **Upper-air wind analysis:** pressure-level wind barbs and geopotential-height contours.
- **Geopotential height analysis:** pressure-level height contours, with optional wind barbs.
- **Surface pressure analysis:** mean sea-level pressure contours and 10 m wind barbs.

Supported pressure levels are 850, 700, 500, and 300 hPa. Wind barbs use knots, with 50 kt pennants, 10 kt full barbs, and 5 kt half barbs.

## Data and rendering

- **Weather:** Open-Meteo Forecast API, including multi-coordinate requests, pressure-level wind, geopotential height, and mean sea-level pressure.
- **Map selection:** Leaflet with OpenStreetMap tiles.
- **Coastlines:** Natural Earth 1:110m coastline GeoJSON.
- **Chart rendering:** HTML Canvas. Contour lines are interpolated locally from sampled grid values using marching squares.
- **Export:** PNG at 1200×900, 1600×1200, or 2400×1800.

The app samples a regular geographic grid from forecast point responses. It does not use the numerical weather model's native grid, so the contours are interpolated approximations rather than official synoptic analyses. It does not automatically identify warm fronts, cold fronts, or occlusions.

## Data-use notes

The app runs in the browser and sends the selected coordinates and requested variables to Open-Meteo. Map tiles are loaded from OpenStreetMap and coastline data from the Natural Earth GitHub distribution. Review each provider's terms and attribution requirements before public or commercial deployment.

The generated charts are forecast visualizations, not official meteorological analyses, warnings, or navigation products.

## References

- [Open-Meteo Forecast API](https://open-meteo.com/en/docs)
- [Leaflet](https://leafletjs.com/)
- [OpenStreetMap copyright and attribution](https://www.openstreetmap.org/copyright)
- [Natural Earth](https://www.naturalearthdata.com/)
