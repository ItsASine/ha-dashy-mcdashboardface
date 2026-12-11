## 0.1.0
- Feature: Rebuilt as four sections views: Home, Cats, Cameras and Health
- Feature: Home shows each room's lights, Dysons and air readings in one section, with people, weather and Pi-hole as badges
- Feature: Cats view shows weight and visits for Tyco, Zuko and Iroh, feeder batteries, and both Litter-Robots' litter, waste drawer and filter dates
- Feature: Cameras view shows all six Ring cameras with their real names
- Feature: Health view lists fully offline devices, last backup, speed test, Pi-hole and sensor batteries
- Enhancement: Uses built-in cards only, so the dashboard no longer depends on HACS frontend cards (down from 1,751 lines to about 450)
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
