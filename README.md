# DroneTogs ZIP + Airport Lookup v2.4

Changes in this build:
- ZIP search still works as before.
- 4-character airport identifier search still works as before.
- Decode functions and decode output are unchanged.
- Airport city/state appears beside airport identifiers in METAR and TAF result cards.
- Server enriches METAR/TAF results from the NOAA/AWC station cache.
- High-volume improvements: bounded response cache increased, enriched station/weather cache added, duplicate same-location nearby requests are coalesced, stale-if-error NOAA cache behavior retained, and Render-safe cache headers are preserved.

Deploy on Render with:
- Environment: Node
- Build Command: npm install
- Start Command: npm start

Test after deploy:
- /health
- /api/test-weather
- /api/airport?icao=KJFK
- /api/nearby?lat=40.6413&lon=-73.7781&prefer=KJFK
