# ocean-data

Exploring ocean ecosystem data using AI-assisted analysis.

## Current Focus

Tide analysis for Half Moon Bay, CA — comparing the first week of March across 2024, 2025, and 2026.

**Data source:** [NOAA Tides & Currents API](https://tidesandcurrents.noaa.gov/) — Station 9414290 (Half Moon Bay)

## Notebooks

| Notebook | Description |
|---|---|
| `tide_analysis.ipynb` | Daily tide highs, lows, and fluctuations — year-over-year comparison |

## Setup

```bash
pip install -r requirements.txt
jupyter notebook
```

## Future Plans

- Expand to additional ocean data products (water temperature, wind, currents)
- Build a NOAA MCP server to manage multiple API endpoints
