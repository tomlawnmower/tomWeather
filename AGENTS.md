# AGENTS.md — Repository Context & Architecture Guide

## Overview

**TomWeather** is a zero-dependency, single-page hourly weather web application built using vanilla HTML5, CSS3, and modern JavaScript. It is designed to be lightweight, performant, mobile-friendly, and capable of running directly in any modern browser without a build step or external libraries.

---

## File Structure

```
TomWeather/
├── index.html    # The entire application: markup, styling, and JavaScript logic
├── README.md     # High-level user-facing documentation and features
└── AGENTS.md     # Engineering & architectural context for AI agents and developers
```

---

## Architecture & Data Flow

### 1. Data Sources & External APIs
- **US ZIP Code Lookup**: `https://api.zippopotam.us/us/{zip}`
  - Used when the search query is exactly 5 digits (`/^\d{5}$/`).
  - Resolves city name, state abbreviation, and latitude/longitude.
- **Global City Geocoding**: `https://geocoding-api.open-meteo.com/v1/search?count=10&language=en&name={query}`
  - Matches city names worldwide.
  - Supports comma-separated US state queries (e.g., `Denver, CO`) matching against a built-in US state abbreviation dictionary (`ABBR`).
- **Weather Forecasts**: `https://api.open-meteo.com/v1/forecast`
  - Fetches hourly data: `temperature_2m`, `precipitation_probability`, `snowfall`.
  - Fetches daily data: `weather_code`, `temperature_2m_max`, `temperature_2m_min`, `precipitation_sum`, `sunrise`, `sunset`.
  - Units requested: `temperature_unit=fahrenheit&precipitation_unit=inch&timezone=auto`.
  - Range requested: `forecast_days=7` or `16`.

### 2. State & Storage
State is tracked in memory and persisted to browser `localStorage`:
- **Application State (`hourlywx.v1`)**:
  - `recents`: Array of up to 8 recent locations (`{ label, lat, lon }`).
  - `cur`: The currently selected location object.
  - `unit`: Selected temperature unit (`'F'`, `'C'`, or `'both'`).
  - `days`: Selected forecast horizon (`7` or `16`).
- **Forecast Cache (`hourlywx.cache.v1`)**:
  - Keyed by `"{lat.toFixed(2)},{lon.toFixed(2)},{days}"`.
  - 30-minute Time-To-Live (TTL = `30 * 60000` ms).
  - Keeps up to 12 recent cache entries less than 24 hours old.
  - Serves as an offline fallback if network requests fail.

### 3. Rendering Pipeline
When `render(l, d)` is invoked:
1. **Dimensions**:
   - `DAYW = 136px` per day column.
   - `W = days * DAYW` total width of the scrollable canvas.
   - `TH = 200px` height for the temperature chart; `PH = 170px` height for the precipitation chart.
2. **Units & Conversions**:
   - `isBoth = state.unit === 'both' || state.unit === 'FC'`
   - `C = state.unit === 'C'`
   - `toC = v => (v - 32) * 5 / 9`
   - `cv = v => C ? toC(v) : v`
   - `U = isBoth ? '°F / °C' : (C ? '°C' : '°F')`
3. **Daily Summary Header (`.days`)**:
   - Displays day/date label, high/low temperatures, WMO weather emoji & description, and daily precipitation sum.
   - If `isBoth` is active, displays both °F and °C stacked (`High | Low` in °F, followed by `High | Low` in °C), and precipitation in both `in` and `mm`.
4. **SVG Visualizations**:
   - **Night bands**: Semi-transparent background rectangles (`fill="var(--night)"`) calculated between solar sunset and sunrise times.
   - **Temperature Curve**: Inline SVG `<path>` plotted using `niceRange(min, max)` and mapped to Y coordinates (`yT`).
   - **Precipitation & Snowfall**: Area fills and lines for precipitation probability (0–100%) and estimated snowfall.
   - **Current Time Marker (`#now`)**: Vertical line marking real-time position within the forecast range based on `utc_offset_seconds`.
5. **Interactive Crosshair & Scrubber Tooltips**:
   - Mouse/touch scrubber calculates hover position `i` along the timeline.
   - Updates `#hl` (vertical cursor line), `#tip-time` (hourly timestamp), `#tip-temp` (temperature badge), and `#tip-precip` (precipitation % badge).
   - Tooltip positions dynamically flip left (`badgeX = px - 6; transform = 'translate(-100%, -50%)'`) when nearing the right boundary (`px + threshold > W`) to prevent horizontal clipping.
6. **Drag-to-Scroll**:
   - Pointer events allow horizontal dragging on desktop mice as well as native touch scrolling.

---

## Styling & Design Conventions

- **CSS Variables**: Theme colors are defined on `:root` and automatically adapt to dark mode via `@media (prefers-color-scheme: dark)` and `:root[data-theme="dark"]`:
  - `--bg`, `--card`, `--text`, `--muted`, `--line`, `--night`
  - `--temp`, `--rain`, `--fill`, `--hi`, `--lo`, `--chip`, `--snow`, `--snowfill`
- **Minimalist & Native**: System UI typography (`system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`), rounded segmented buttons (`.seg`), and pill chips (`.chip`) for recents.
- **Safe Area Insets**: Incorporates `env(safe-area-inset-top)` and `env(safe-area-inset-bottom)` for mobile viewports (notches/home bars).

---

## Development & Maintenance Guidelines

1. **No External Build Steps**: Keep the application zero-dependency. Do not introduce npm packages, bundlers, or transpilers unless requested by the user.
2. **Single-File Integrity**: All CSS, HTML, and JS live directly within `index.html`. Any modifications should maintain clean separation across the `<style>`, `<body>`, and `<script>` sections.
3. **Data Caching & API Etiquette**: Keep Open-Meteo API calls optimized and respect the caching mechanism (`hourlywx.cache.v1`). Avoid unnecessary network polling.
4. **Local Testing**:
   - Start a local server: `python -m http.server` or `npx serve .`.
   - Validate JS syntax changes with Node.js: `node -e "const fs = require('fs'); new (require('vm')).Script(fs.readFileSync('index.html', 'utf8').match(/<script>([\s\S]*?)<\/script>/)[1]);"`.
