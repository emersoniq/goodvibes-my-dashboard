PROJECT: My Dashboard
=====================
Single-page HTML dashboard. No build step. Open index.html in browser.

FILES
-----
index.html   — entire app (HTML + CSS + JS, self-contained)
readme.txt   — this file

LAYOUT
------
2-column grid: RSS feed (left, wide) | Clock / Weather / Webcam / Quote stacked (right)
Responsive: single-column stack on mobile (<760px)

FEATURES
--------
- Live clock: current time + date, 12h format, ticks every second, auto-detects local timezone
- Motivational quote: fetched from dummyjson.com/quotes/random; falls back to 10 hardcoded quotes
- RSS newsfeed: add/remove any RSS or Atom feed URL; feeds persisted in localStorage
  Default feeds: Hacker News, BBC News
  CORS proxy: api.allorigins.win (no API key)
- Webcam module: supports HLS (.m3u8 via hls.js CDN), MJPEG streams (img tag), generic video URLs,
  web player embeds (iframe), device camera (getUserMedia); URL persisted in localStorage
- Weather module: Open-Meteo API (no key); auto-detects location via browser geolocation;
  falls back to city name search (Open-Meteo geocoding); °F/°C toggle; coords cached in localStorage
  Reverse geocoding: Nominatim (OpenStreetMap)
- Color theme slider: hue slider (0-360) updates all accent colors via CSS custom property; saved in localStorage

USAGE
-----
  http://localhost:8080              # local
  http://192.168.1.189:8080         # any device on network

  open index.html          # file:// fallback (no server needed)

SERVER (macOS launchd)
----------------------
  Plist: ~/Library/LaunchAgents/com.goodvibes.dashboard.plist
  Logs:  /tmp/dashboard-access.log  /tmp/dashboard-error.log

  launchctl load   ~/Library/LaunchAgents/com.goodvibes.dashboard.plist   # start
  launchctl unload ~/Library/LaunchAgents/com.goodvibes.dashboard.plist   # stop
  launchctl list | grep goodvibes                                          # status

  Starts automatically on login (KeepAlive = true, auto-restarts on crash)

ADDING RSS FEEDS
----------------
Paste feed URL into the "News Feed" input, optionally name it, press Add or Enter.
Remove feeds by clicking ✕ on the chip. All feeds refresh in parallel.

WEBCAM SOURCES
--------------
- HLS stream:   paste .m3u8 URL → click Load
- MJPEG stream: paste .mjpg/.mjpeg/.cgi URL → click Load
- IP camera:    paste stream URL → click Load (falls back to HTML5 video)
- Device cam:   click 📷 button → browser requests camera permission

DEPENDENCIES (CDN)
------------------
- hls.js@1: https://cdn.jsdelivr.net/npm/hls.js@1 (webcam HLS only)

API (all free, no key required)
--------------------------------
Quotes:          https://dummyjson.com/quotes/random
RSS proxy:       https://api.allorigins.win/get?url=
Weather:         https://api.open-meteo.com/v1/forecast
Geocoding:       https://geocoding-api.open-meteo.com/v1/search
Reverse geocode: https://nominatim.openstreetmap.org/reverse

CHANGELOG
---------
2026-05-20  Initial build — clock, quote widget, refresh button, dark CSS theme
2026-05-20  Fix quote source — api.quotable.io defunct; switched to dummyjson.com with hardcoded fallback
2026-05-20  Add RSS newsfeed module (allorigins proxy, localStorage, add/remove feeds, Atom+RSS2 support)
2026-05-20  Add webcam module (HLS via hls.js, MJPEG, generic video, device camera via getUserMedia)
2026-05-20  Webcam: add iframe fallback for web player pages (ipcamlive and similar embeds)
2026-05-20  Redesign layout — 2-column grid dashboard replacing single-column stack
2026-05-20  Add weather module — Open-Meteo API, geolocation + city search fallback, °F/°C toggle
2026-05-20  Add color theme slider — hue wheel updates all accent colors, persisted in localStorage
2026-05-20  Add persistent web server — Python http.server on port 8080 via macOS launchd
