# Ride planner

A one-page road-bike loop planner. Enter a start, an optional via point, a date and start time and a distance;
it plans loops that favour bike lanes and avoid gravel, puts the far end near halfway, and shows the map,
% of each road type, riding times at 25 / 28 / 30 km/h, the weather and wind at the start, halfway and finish, and any
ferry crossings. Reverse the loop if you like (it is routed again, for one-way paths), then download the GPX for Garmin, Strava or Komoot.

Everything runs in the browser and uses free services:

- Routing: [BRouter](https://brouter.de) (trekking profile, OpenStreetMap data)
- Place search: [Nominatim](https://nominatim.openstreetmap.org)
- Weather: [Open-Meteo](https://open-meteo.com)
- Map: [Leaflet](https://leafletjs.com) with © OpenStreetMap contributors tiles

`index.html` is self-contained (Leaflet 1.9.4 is inlined).
