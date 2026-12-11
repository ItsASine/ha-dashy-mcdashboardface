# ha-dashy-mcdashboardface

*A Home Assistant dashboard made of YAML, vibes, and a sadness for Dwain's being no longer maintained.*

This is our personal dashboard, built for a tablet-friendly, clean interface. It's designed for our household, but you're welcome to fork it or take ideas from it.

**Views:**
- **Home:** people, weather and Pi-hole badges, then one section per room with its temperature, a 24-hour temperature graph, lights and Dysons. Humidity and VOC only show when they're outside the green range
- **Lights:** every light by room, including ones with no room set
- **Air:** 24-hour temperature, humidity and VOC graphs per room, coloured by Airthings' suggested thresholds
- **Cats:** weight and litter box visits per cat, feeder batteries, and Litter-Robot litter, waste drawer and filter dates
- **Cameras:** every Ring camera, labeled by room
- **Health:** devices that are fully offline, last backup, speed test, Pi-hole, router status, devices connected to Wi-Fi and sensor batteries

## Prerequisites

Home Assistant 2025.1 or later, plus one HACS frontend card:
- mini-graph-card (for the colour-threshold air graphs)

Everything else uses built-in cards (sections views, heading, tile, picture-entity, markdown and button).

**Thresholds** (Airthings' suggested ranges):
- Temperature: blue under 66°F, green 66–74°F, yellow 74–80°F, red above 80°F
- Humidity: red under 25%, yellow 25–30%, green 30–60%, yellow 60–70%, red above 70%
- VOC: green under 250 ppb, yellow 250–2,000 ppb, red above 2,000 ppb

Entity IDs are specific to our home. If you fork this, swap them for yours.

## Installation

### 1. Install as HACS Repository
1. Go to HACS > ⋮ > Custom repositories
2. Add this repository URL with category "Dashboard"
3. Click Install

### 2. Configure Dashboard
Copy the contents of [example-configuration.yml](example-configuration.yml) into your `configuration.yaml`. This will set up the dashboard with the required resources and configuration.

### 3. Restart & Reload
1. Restart Home Assistant
2. Go to Configuration > Dashboards
3. The dashboard should appear in your sidebar as "Dashy McDashboardface"

## Troubleshooting

If a card shows "Entity not available":
1. The entity ID may differ in your home. Check it in Settings > Devices & services > Entities
2. If the device is offline, the Health view lists it

If the dashboard doesn't update after a HACS update:
1. Go to Settings > Dashboards > Dashy McDashboardface
2. Click ⋮ > Refresh
3. Refresh your browser

---

### License
MIT. Use freely, no warranty, blame your cat if it breaks.
