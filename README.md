<img src="docs/banner.svg" alt="Aether Urban: AI geospatial agent for Colombo" width="100%">

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#reports">Reports</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-streaming-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Gemini_2.5_Flash-agent-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=flat-square" alt="MIT license"></a>
</p>

Planners in Colombo usually need a GIS analyst to answer simple questions: *how many buildings in Pettah are in poor condition, what can a resident reach on foot in ten minutes, does this design break the zoning rules?* Aether answers them in a chat. It chooses a spatial tool, runs the real analysis in Python, and draws the result on the map next to the conversation.

<p align="center">
  <img src="docs/screenshot.png" alt="Aether workspace: agent chat on the left, satellite map of Colombo on the right" width="100%">
</p>

## What it does

| Capability | Details |
|---|---|
| **Ask in plain English** | Questions about buildings, land use, zoning and roads in the Colombo study area. |
| **Walking access** | Network isochrones and shortest walking routes on the real street graph (OSMnx + NetworkX). |
| **Zoning checks** | Tests a proposed design against local zoning categories. |
| **Live map** | Answers stream in token by token while the result layers appear on a Leaflet map. |
| **Map tools** | Select an area, 3D buildings, route, isochrone, clear, and switch between satellite, street and dark base maps. |
| **Take it away** | Any result layer downloads as a shapefile for QGIS or ArcGIS. |
| **Choose the model** | Google Gemini, or a local model through Ollama for offline work. |

## How it works

```mermaid
flowchart LR
    U([Planner]) -->|question| UI[Chat + Leaflet map]
    UI -->|POST /api/chat · SSE stream| API[FastAPI]
    API --> LLM{{Gemini / Ollama}}
    LLM -->|tool call| T[spatial_tools.py]
    T --> G[(GeoPandas layers<br/>Colombo walk graph)]
    T -->|GeoJSON| UI
    UI -->|/api/download_shp| SHP[[Shapefile]]
```

The model's job is to choose **which** tool to call. The counts, areas and routes come from GeoPandas, Shapely and NetworkX running on the project data. The agent can call 12 tools:

<details>
<summary><b>Show the tool list</b></summary>

| Explore | Analyse | Move |
|---|---|---|
| `get_overview` | `filter_features` | `get_walking_route` |
| `get_layer_summary` | `calculate_area_by_category` | `get_network_isochrone` |
| `get_layer_columns` | `spatial_intersection` | `nearest_features` |
| `get_unique_values` | `zoning_compliance_check` | `proximity_analysis` |
</details>

## Built with

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,js,html,css,docker" alt="Python, FastAPI, JavaScript, HTML, CSS, Docker">
</p>

GeoPandas · Shapely · OSMnx · NetworkX · PyArrow · Pyogrio · scikit-learn · Leaflet · Google GenAI SDK

## Run it

<details>
<summary><b>With Python</b></summary>

```bash
git lfs pull                      # fetches the street graph and data layers
pip install -r requirements.txt
export GEMINI_API_KEY=your_key    # PowerShell: $env:GEMINI_API_KEY="your_key"
uvicorn app:app --port 7860
```

Open http://localhost:7860.
</details>

<details>
<summary><b>With Docker</b></summary>

```bash
docker build -t aether-urban .
docker run -p 7860:7860 -e GEMINI_API_KEY=your_key aether-urban
```
</details>

## Reports

The design and evaluation are written up in two reports:
[Final report (PDF)](Aether_Urban_Final_Report.pdf) · [Full report (PDF)](Aether_Urban_Full_Report.pdf)

---

<sub>Built by <a href="https://github.com/miralamendra">Miral Amendra</a>, Urban Informatics & Planning, University of Moratuwa · MIT licensed</sub>
