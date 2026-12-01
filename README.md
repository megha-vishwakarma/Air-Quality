# 🌿 AirWatch — Urban Air Quality Platform

AirWatch is a single-file web app (`index.html`, no build step) for monitoring urban air quality. It shows live AQI for a city, draws the **real city boundary** on an interactive map, and adds personal tools that turn raw AQI numbers into decisions.

> AQI uses the **India CPCB National AQI** scale (Good → Hazardous), the same bands used by [aqi.in](https://www.aqi.in/).

---

## ✨ Features

### Monitoring & map
- **Live AQI** for 13 preset cities (Mumbai, Delhi, Bengaluru, Chennai, Kolkata, Pune, Hyderabad, Ahmedabad, Jaipur, Lucknow, Nagpur, London, New York) plus **search for any city**
- **Real city outline** from OpenStreetMap, with the area outside the city dimmed
- **Zone markers** (model grid cells inside the city) coloured by AQI, with heat halos
- **Time-travel slider**: scrub 6 days back to 2 days ahead, or press play
- **AQI analysis panel**: city average, worst/cleanest zone, spread, main pollutant, 24 h change, cleanest/dirtiest hour ahead
- "My location" button (position never leaves your device)
- Dashboard with forecast chart, pollutants vs WHO 2021 guidelines, cigarette-equivalent, light/dark theme

### Smart Tools
| Tool | What it does |
|------|--------------|
| ⏰ Best-Time Planner | Finds the cleanest window in the next 24 h for walking, running, cycling, commuting, kids' play or ventilating your home, weighted by breathing rate |
| 🩺 Personal Risk Profile | Health profile (asthma, child, 65+, pregnancy, heart, outdoor work, mask) sets your own AQI limit and personalises advice |
| 📓 Exposure Diary | Log time outdoors; computes an activity- and mask-adjusted cigarette-equivalent dose from real hourly PM2.5 |
| 🔎 Source Fingerprint | Heuristic estimate of likely sources (traffic, dust, burning, industry, ozone chemistry) |
| 🧮 What-If Simulator | Projects AQI if the city cut each pollution source |

### Community & analytics
- **Report pollution** (industrial smoke, vehicles, dust, garbage burning), optionally pinned on a map; "I see this too" support votes
- **Smart alerts**: threshold alert and 12 h forecast-spike warning, optional browser notifications
- **Analytics**: live city ranking, zone bars, 7-day trend, typical-day-by-hour, complaints vs AQI per zone
- **Export** to CSV or print
- **Admin tab**: PIN-protected complaint management and city-wide advisory banner
- Accessible: keyboard-navigable tabs, ARIA labels, reduced-motion support, table alternative for the chart

---

## 🚀 Getting started

No install or build needed.

```bash
git clone https://github.com/<your-username>/airwatch.git
cd airwatch

# Option 1: open directly
open index.html

# Option 2 (recommended): serve over localhost
python3 -m http.server 8000
# then visit http://localhost:8000
```

**Serve it over HTTPS or localhost.** The admin lock uses the Web Crypto API (secure contexts only), and OpenStreetMap's geocoder may reject requests from a plain `file://` page.

An internet connection is needed for live data and map tiles. Offline, AirWatch falls back to a clearly labelled **simulated** demo and a plain SVG outline.

---

## 📡 Data sources

| Purpose | Source |
|---------|--------|
| Hourly pollutant concentrations (PM2.5, PM10, NO₂, O₃, SO₂, CO) | [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) (CAMS atmospheric model), no API key |
| City boundaries & search | [OpenStreetMap Nominatim](https://nominatim.org/) |
| Map tiles | [OpenStreetMap](https://www.openstreetmap.org/copyright) via [Leaflet](https://leafletjs.com/) 1.9.4 |

**Accuracy note:** values are model estimates on roughly 11 km grid cells, not street-level sensor readings. AQI is computed instantaneously from the CPCB sub-index breakpoints rather than 24 h-averaged, so it can differ from official station values. Use AirWatch for trends and comparisons, not regulatory decisions.

---

## 🔒 Security

- Content Security Policy restricting scripts (hash-pinned) and network calls to the required hosts
- Subresource Integrity on the Leaflet script/CSS
- All user text sanitised and rendered via `textContent` (no `innerHTML` with user data)
- Validated `localStorage` reads, complaint rate-limiting, honeypot field, duplicate detection
- CSV formula-injection protection
- Admin PIN stored as a salted PBKDF2-SHA-256 hash; lockout after repeated failures; 10-minute idle auto-lock

> ⚠️ **This is a front-end-only project.** The admin lock deters casual changes but is *not* real access control, and complaints are stored in each visitor's browser (`localStorage`). A production deployment needs a backend with server-side authentication and a database.

### Updating the CSP hash
The inline script is pinned in the CSP `script-src` by SHA-256. **If you edit the inline `<script>`, regenerate the hash**, otherwise the browser will block the script:

```bash
python3 - <<'EOF'
import re, hashlib, base64
s = open('index.html').read()
body = re.search(r'<script>(.*?)</script>', s, re.S).group(1)
print("sha256-" + base64.b64encode(hashlib.sha256(body.encode()).digest()).decode())
EOF
```
Replace the existing `'sha256-…'` value in the `<meta http-equiv="Content-Security-Policy">` tag.

---

## 🗂️ Project structure

```
airwatch/
├── index.html   # HTML + CSS + JS, entire app
└── README.md
```

Inside `index.html` the script is organised into: constants (AQI levels, CPCB breakpoints, cities) → pure helpers (AQI, geometry, analysis) → storage → data layer (`Geo`, `Air`) → views (Dashboard, Map, Tools, Complaints, Analytics, Admin). Pure functions are exposed as `window.AirWatchCore` for testing.

---
<!--
## 🛠️ Customising

- **Add a city:** append an entry to the `CITIES` array (`id`, `name`, `q` search query, `lat`, `lon`, `sim` fallback PM2.5).
- **Change AQI scale:** edit `LEVELS` and `BP` (breakpoints) near the top of the script.
- **Refresh interval:** `REFRESH_MS` (default 15 min).

---

## 🗺️ Roadmap ideas
- Backend (auth + database) for shared complaints and real admin roles
- Ground-sensor data (e.g. OpenAQ, CPCB) alongside model data
- Clean-route suggestions using exposure-weighted routing
- Hindi / regional language support
- PWA / offline caching and push alerts

---

## 📄 License

MIT — add a `LICENSE` file before publishing.

## 🙏 Acknowledgements
[Open-Meteo](https://open-meteo.com/) · [OpenStreetMap](https://www.openstreetmap.org/) contributors · [Leaflet](https://leafletjs.com/) · [aqi.in](https://www.aqi.in/) for the AQI scale reference

*Air quality information is for awareness only and is not medical advice.*  -->
