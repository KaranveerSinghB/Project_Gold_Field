# Automated Satellite Fire Detection & Dispatch System (Punjab)

**Live Dashboard:** (https://punjab-gold-field.streamlit.app)

## Overview
An automated, near real-time Spatial Decision Support System (SDSS) designed to monitor agricultural fires across Punjab, India. Using NASA FIRMS VIIRS thermal telemetry, the system filters out low-confidence noise, classifies fire severity by Fire Radiative Power (FRP), and automatically routes district-specific emergency alerts via Telegram.

The architecture addresses two distinct seasonal challenges:
* **Wheat Harvest (April–May):** Rapid emergency dispatch for accidental standing-crop fires.
* **Rice Harvest (October–November):** Spatial monitoring and data-driven policy analysis for crop residue (stubble) burning.

## System Architecture & Methodology
* **Telemetry Ingestion:** Queries the NASA FIRMS `VIIRS_SNPP_NRT` API (375m spatial resolution) over a rolling 24-hour window with hourly auto-refreshes and caching.
* **Geofencing & Spatial Routing:** Applies coordinate exclusion zones and maps thermal anomalies to Punjab's 23 districts. Includes **Border-Fire Logic** that detects overlapping jurisdictional proximity and routes alerts to multiple district Nodal Officers simultaneously.
* **Severity Classification:** Ranks anomalies into three tiers (`CRITICAL`, `HIGH`, `MONITOR`) using dynamic FRP thresholds and NASA confidence levels.
* **False-Positive Verification:** Integrates a toggleable Google Satellite basemap via Folium so dispatchers can visually cross-reference alerts against reflective surfaces (e.g., metal roofs, water bodies) to rule out solar glint.
* **Automated Dispatch:** Connects to the Telegram Bot API with session-level deduplication to prevent repeat notifications.

## Repository Structure
```text
├── .streamlit/          # Streamlit viewer configuration
├── docs/                # Technical architecture brief & research paper
├── fire_tracker.py      # Main Streamlit application, GIS mapping, and dispatch engine
└── requirements.txt     # Python dependencies
