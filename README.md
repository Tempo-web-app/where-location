# WHERE — Location Intelligence

A responsive, single-page location dashboard. No build tools or framework required.

## Features
- Browser geolocation, requested only after the user clicks **Find my location**
- Latitude, longitude and reported accuracy
- Reverse place lookup with OpenStreetMap Nominatim
- Approximate elevation from Open-Meteo
- Browser-detected timezone and live local clock
- Straight-line distances to Tokyo, London, New York, Singapore and Sydney
- Embedded OpenStreetMap view
- Responsive layout and reduced-motion support

## Run locally
Because browser geolocation requires a secure context, use HTTPS or localhost. For example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy with GitHub Pages
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the default branch and **/(root)**, then save.
4. Wait for GitHub Pages to publish the site.

## Privacy and external services
The page does not store location history. When the user requests their location, coordinates are used in the browser and sent to:
- OpenStreetMap Nominatim for reverse geocoding
- Open-Meteo for elevation data
- OpenStreetMap for map tiles / map display

Those services receive the coordinates needed to provide their features. Location access is optional. Review each provider's usage policies before operating this as a high-traffic public service.

## Files
- `index.html` — complete website; plain HTML, CSS and JavaScript
