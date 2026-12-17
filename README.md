# N499CP Flight Planner

**SIMULATOR USE ONLY. NOT FOR REAL WORLD NAVIGATION.**

Flight planning application for N499CP (2020 Cessna 172S NAV III), built for Civil Air Patrol San Diego Senior Squadron 57.

**Live:** [flightplanner.rpc-cyberflight.com](https://flightplanner.rpc-cyberflight.com)

## Architecture and scope

The browser presents the route and performance calculations; the service supplies access to supporting aviation data such as charts, terrain, and weather. This is the v2 implementation. See the separate [v3 source repository](https://github.com/rpcraighead/flight-planner-n499cp-v3); the public URL is not proof of which revision is deployed.

## Features

- **Route Planning** - Enter departure, destination, and waypoints. Calculates fuel burn, time enroute, headings, and wind corrections using real performance data from the C172S POH.
- **VFR/IFR Charts** - FAA sectional and IFR enroute charts via ArcGIS tile services with route overlay.
- **Vertical Terrain Profile** - Terrain elevation along the route using USGS Elevation API, with climb/descent gradients based on aircraft performance data.
- **Airport Data** - Airport info, runway diagrams (FAA d-TPP), current METAR, and runway lengths for all route airports.
- **Weather Briefing** - Live METAR, TAF, and winds aloft from aviationweather.gov.
- **Performance** - Takeoff and landing distance calculations adjusted for altitude, temperature, and wind.
- **Weight & Balance** - CG envelope verification with graphical output.
- **Reference** - V-speeds, limitations, and fuel data for the aircraft.

## Tech Stack

- **Backend:** Python / Flask
- **Frontend:** Vanilla JavaScript, Leaflet.js, HTML5 Canvas
- **Data:** SQLite (OurAirports data), FAA d-TPP diagrams, USGS elevation API, aviationweather.gov
- **Hosting:** Google Cloud Run

## Running Locally

```bash
pip install -r requirements.txt
python app.py
```

Open http://localhost:5000. Click "Update Database" on first run to download airport/navaid data.

## Deploying to Google Cloud Run

```bash
gcloud run deploy flight-planner \
  --source . \
  --region us-west1 \
  --allow-unauthenticated \
  --port 8080 \
  --memory 512Mi \
  --timeout 120 \
  --project cyberflight-web
```

## Review before using results

For simulator exercises, cross-check sample route, fuel, and performance results against independent references. Check source timestamps and behavior when charts, weather, or terrain data cannot be loaded. Do not rely on this tool for real-world navigation or dispatch.
