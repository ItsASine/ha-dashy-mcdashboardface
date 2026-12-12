## 0.1.2
- Removed: Lyra Floor Lamp and Ambiance Lamp cards from the Living Room on the Lights view, since both lamps are gone

## 0.1.1
- Feature: Tyco's feeder battery shows on the Cats view, like Iroh's and Zuko's
- Removed: Oven temperature card from the Kitchen section on Home

## 0.1.0
- Feature: Rebuilt as six sections views: Home, Lights, Air, Cats, Cameras and Health
- Feature: Home shows each room's temperature and a 24-hour temperature graph without drilling down (#1), with lights and Dysons in the same section
- Feature: Humidity and VOC badges on Home only appear when a reading is outside the green range, and full graphs are one tap away on the Air view (#2)
- Feature: Lights view lists every light by room, one tap from the top navigation (#3)
- Feature: Health view shows Pi-hole status, speed test, router status and devices connected to Wi-Fi (#4), plus fully offline devices, last backup and sensor batteries
- Feature: Cats view shows weight and visits for Tyco, Zuko and Iroh, feeder batteries, and both Litter-Robots' litter, waste drawer and filter dates
- Feature: Cameras view shows all six Ring cameras with their real names
- Enhancement: Every view uses Mushroom cards with borderless card-mod styling, and each room is one stack-in-card again
- Enhancement: Temperature, humidity and VOC icons are colour-coded by Airthings' thresholds again, on Home and the Air view
- Enhancement: Distinct room icons are back (bathtub and shower head for the bathrooms, laptop and desktop monitor for the offices, table for the dining room)
- Enhancement: Offline readings are hidden again on Home and Air, and offline devices are hidden on Home. The Lights and Health views still show them
- Change: auto-entities is no longer needed
- Fix: Resource paths in example-configuration.yml now use /local/community instead of /hacsfiles
- Removed: Per-room device subviews and the Living Room filter on a "living_room_lights" area that no longer exists

## 0.0.5
- Enhancement: Replaced mushroom-title-cards with template-cards to add enhanced styling, navigation actions, and icons
- Enhancement: Added sidebar configurations for all rooms with auto-entity cards to dynamically display device data based on areas
- Enhancement: Improved navigation and visual presentation of room-based cards
- Fix: Modified color thresholds configurations to align with updated value ranges
- Fix: Ensured consistency in gradient and color mapping logic throughout the dashboard

## 0.0.4
- Feature: Renamed dashboard from "Home" to "Home Dashboard"
- Feature: Added comprehensive room-based dashboard layout
- Feature: Added detailed sensor cards for temperature, humidity, and VOC
- Feature: Implemented custom styling and thresholds for sensor values
- Feature: Added mini-graph cards for historical sensor data visualization
- Enhancement: Improved overall dashboard organization and visual presentation
