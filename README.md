# Weather-app

## Jobsite Weather Planner

Fieldcast is a responsive construction weather-planning dashboard. Choose a jobsite on the map or enter coordinates, review the seven-day forecast, and compare the selected work hours with general crane, roofing, and concrete planning thresholds.

## Features

- Current conditions, seven-day forecast, and today's hourly outlook from Open-Meteo.
- Leaflet map, draggable marker, device location, and manual coordinate entry.
- Custom work hours with matching hourly ratings for crane, roofing, and concrete work.
- Best available consecutive three-day concrete window.
- Seven-day project weather exposure score.

## Run locally

The app is a static site. From this folder, run:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000`. The map and forecast require an internet connection. Device location generally requires localhost or HTTPS.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select branch `main` and folder `/(root)`, then save. The site entry point is `index.html`.

## Important

Ratings and scores are general educational planning guidance, not engineering or safety determinations. Follow official alerts, site safety plans, equipment instructions, and project specifications.

See [spec.md](spec.md) for calculation assumptions, staged build plan, and forecast validation. See [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md) for the submission checklist and troubleshooting.
