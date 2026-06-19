# What Is My IP?

A modern, no-compile single-page app that detects your public IP address and shows your geolocation on a full-screen satellite hybrid map.

🌐 **[Live Demo → sounny.github.io/whatismyip](https://sounny.github.io/whatismyip)**

## Features

- 🗺️ **Full-screen satellite/hybrid map** powered by Leaflet.js + Esri World Imagery (no API key required)
- 📍 **Live pin** dropped at your IP's geolocation
- 🌙 **Light & dark mode** with a one-click toggle (respects your OS preference)
- 🪟 **Glassmorphism UI card** showing:
  - Public IP address
  - City, region, country & flag
  - ISP / Organization
  - ASN
  - Timezone & postal code
  - Coordinates
- 📱 **Fully responsive** — card docks to the left on desktop, bottom-sheet on mobile
- ⚡ **Zero build step** — plain HTML + CSS + vanilla JS, works on GitHub Pages out of the box

## How it works

IP geolocation data is fetched from [ipapi.co](https://ipapi.co) (free tier, no account or API key needed). The map is rendered with [Leaflet 1.9](https://leafletjs.com/) using free Esri satellite imagery tiles.

## Deployment (GitHub Pages)

1. Go to **Settings → Pages** in this repository.
2. Set source to **Deploy from a branch → `main` → `/ (root)`**.
3. Visit `https://<your-username>.github.io/whatismyip`.
