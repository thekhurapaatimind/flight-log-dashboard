# Flight Log Dashboard

An interactive, static dashboard visualizing a personal flight log (48 segments, May 2023 – Dec 2026) across Indian airports.

**Live demo:** enable GitHub Pages for this repo (Settings → Pages → Deploy from branch `main` / root) and it will be served at `https://<your-username>.github.io/<repo-name>/`.

## What it shows

- KPI summary: total flights, airports visited, estimated distance flown, date range, busiest route
- A route map of India (scaled to the airports actually flown, with a bubble-size legend) with airports sized by traffic and routes drawn as weighted arcs
- A cumulative "flights over time" chart
- Airline and aircraft-type share donuts
- A year × month calendar heatmap of flight activity
- Flights-per-year and departure-time-of-day bar charts
- A table of top routes with airlines flown

## Stack

Plain HTML/CSS/JS with [D3.js](https://d3js.org/) (loaded from CDN) reading `flights.csv`. No build step — just open `index.html` or serve the folder statically.

## Data notes

- Airport coordinates are approximate city-centre positions, used only to place markers, draw connecting lines, and estimate straight-line (haversine) distance — not real flight paths or great-circle routing.
- The background India outline is a simplified illustrative shape, not a precise coastline, and the map projection is fit to the airports actually flown so the route network stays legible.
- `TVR` is read as Thiruvananthapuram.

To update the data, edit `flights.csv` (columns: `seq, date, year, month, hour, origin, origin_city, origin_lat, origin_lon, dest, dest_city, dest_lat, dest_lon, aircraft, airline`) and reload the page — everything else recomputes automatically.
