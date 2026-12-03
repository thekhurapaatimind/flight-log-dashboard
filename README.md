# Flight Log Dashboard

An interactive, static dashboard visualizing a personal flight log (48 segments, May 2023 – Dec 2026) across Indian airports.

**Live demo:** enable GitHub Pages for this repo (Settings → Pages → Deploy from branch `main` / root) and it will be served at `https://<your-username>.github.io/<repo-name>/`.

## What it shows

- KPI summary: total flights, airports visited, date range, busiest route
- A route map of India with airports sized by traffic and routes drawn as weighted arcs
- Airline and aircraft-type share donuts
- Flights-per-year and departure-time-of-day bar charts
- A sortable table of top routes with airlines flown

## Stack

Plain HTML/CSS/JS with [D3.js](https://d3js.org/) (loaded from CDN) reading `flights.csv`. No build step — just open `index.html` or serve the folder statically.

## Data notes

- Airport coordinates are approximate city-centre positions, used only to place markers and draw connecting lines (not real flight paths).
- The background India outline is a simplified illustrative shape, not a precise coastline.
- `TVR` is read as Thiruvananthapuram.

To update the data, edit `flights.csv` (columns: `seq, date, year, month, hour, origin, origin_city, origin_lat, origin_lon, dest, dest_city, dest_lat, dest_lon, aircraft, airline`) and reload the page — everything else recomputes automatically.
