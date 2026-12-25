<div align="center">

<img src="frontend/logo.png" alt="MARIS" width="100" />

# MARIS
**Marine Intelligence & Surveillance System**

*Detect. Trace. Protect.*

![SIH 2026](https://img.shields.io/badge/SIH-2026-orange) ![Python](https://img.shields.io/badge/Python-3.11+-blue) ![Flask](https://img.shields.io/badge/Flask-API-lightgrey) ![PyTorch](https://img.shields.io/badge/PyTorch-AI-red) ![Leaflet](https://img.shields.io/badge/Leaflet-Map-green)

[Live Demo](https://YOUR-VERCEL-URL.vercel.app) · [API](https://maris-m4g7.onrender.com) · **Team Latte Logic**

</div>

---

## What is MARIS?

Spotting an oil spill from space is only half the problem. **Who caused it?**

MARIS takes a Sentinel-1 SAR image and goes from **detection to attribution**: it finds the spill, traces it back to a probable source, and ranks the vessels that were nearby.



https://github.com/user-attachments/assets/a8c2209f-94bd-47a8-944a-c2441fbb6588



![Dashboard](docs/images/map.png)

## Pipeline

```
SAR image → AI detection → Wind & currents → Drift + backward trace → AIS vessel ranking → Map dashboard
```

| Step | What it does |
|---|---|
| **Detect** | MobileNetV2 classifier + Grad-CAM on SAR chips |
| **Environment** | Wind (ERA5) and ocean current (CMEMS) at the spill |
| **Trace** | Physics-based drift model projects forward and traces back to an origin zone |
| **Attribute** | AIS tracks scored on distance, timing, trajectory and continuity |
| **Visualize** | Interactive Leaflet map with spill, source, drift path and vessel tracks |

## Quick Start

```bash
git clone https://github.com/Nezza983/maris.git
cd maris/backend
pip install -r requirements.txt
python app.py                      # API on :5000
```

```bash
cd ../frontend
python -m http.server 8000         # open http://localhost:8000
```

> Use an **offshore** coordinate (default: `15.35, 73.55`, off Goa).

## API

```bash
curl -X POST https://maris-m4g7.onrender.com/api/analyze \
  -F "image=@test_oil.png" -F "latitude=15.35" \
  -F "longitude=73.55" -F "timestamp=2026-08-27T06:00:00"
```

Returns detection, drift trajectory, probable source, risk level and ranked vessels as JSON.

## What's real vs. interim

| Module | Status |
|---|---|
| AI detection | Real |
| Environment | Real (auto mock-fallback without API keys) |
| Drift and tracing | Interim physics-based model |
| AIS attribution | Real scoring logic on **synthetic** AIS data |
| Satellite acquisition (GEE) | Built, not live-wired (GEE exports are async) |

Vessel scores are **correlation scores for triage, not proof of responsibility.**

## Stack

`Python` · `Flask` · `PyTorch` · `OpenCV` · `Pandas` · `Leaflet.js` · `Google Earth Engine` · `Render` · `Vercel`

## Team Latte Logic

**Munazza** ([@Nezza983](https://github.com/Nezza983)) · **Arzish** ([@Arzish29](https://github.com/Arzish29)) · **Uswa** ([@Uswafatima111](https://github.com/Uswafatima111)) · *add the rest*

Built for **Smart India Hackathon 2026**.
