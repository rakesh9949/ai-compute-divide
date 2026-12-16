# The AI Compute Divide: GPU Access and Research Inequality

Interactive D3.js dashboard built for CSCE 5320 Scientific Data Visualization at the University of North Texas (Group 4, Fall 2026).

It looks at how cloud GPU prices and the 2023-24 GPU shortage (2020-2026) relate to who publishes compute-heavy AI research: industry versus universities, and which countries.

**Live dashboard:** https://rakesh9949.github.io/ai-compute-divide/ (or download `index.html` and open it in a browser; data and the world map are embedded, and D3 v7 and TopoJSON load from cdnjs/jsdelivr).

## Research questions

1. How did cloud GPU prices and frontier training costs change from 2020 to 2026, and how did compute-intensive paper output move relative to them?
2. How did the share of industry, academic and joint work change?
3. Which countries lead or lag in compute-intensive AI output?
4. Which organisations are outliers (high output with limited resources)?

## Dashboard views

Four linked views with shared filters (subfield, GPU price series, sector, year range):

- **Price and publications over time**: compute-intensive papers per quarter against GPU price, with an indexed toggle and event markers (export controls Oct 2022, H100 on AWS Jul 2023, controls tightened Oct 2023, AWS price cuts Jun 2025)
- **Who builds notable models**: 100% stacked area of industry, academic and joint share
- **Where they are built**: world choropleth, count versus share of models at or above 10^23 FLOP
- **Organisations**: log-log scatter of largest training run against number of models, with a brush that highlights countries on the map

## Data (all public)

| Source | Use |
|---|---|
| arXiv metadata (CC0) via [ArxivDB](https://github.com/guanqun-yang/ArxivDB) | 384,571 papers, 2020-2026, primary category cs.CL, cs.CV, cs.LG, cs.AI (cs.LO as a low-compute reference) |
| [gpu-price-history](https://github.com/rahilmittal1/gpu-price-history) | Cloud GPU rental prices, $/GPU-hour (AWS list prices and 13 providers from 2023) |
| Epoch AI notable models and ML hardware | 615 models (2020-2026), training compute, organisation, country; FP16 FLOP/s per GPU |

## Method

- A paper is tagged compute-intensive by a keyword rule on title and abstract (LLM, pre-training, foundation model, GPU counts, GPU-hours, billions of parameters or tokens, scaling laws, diffusion models, and similar), applied only to the four AI categories.
- Cost per unit of compute = $/GPU-hour / (peak FP16 FLOP/s x 3600), reported as US$ per 10^18 FLOP.
- All sources are joined by quarter in DuckDB. 2026 Q4 is incomplete and excluded.
- Results are associations only, not causal claims.

## Selected findings

- AWS list prices stayed flat (A100 $4.10, H100 $12.29 per GPU-hour) until a cut of about one third in June 2025; the shortage shows in market prices (H100 neocloud median $2.59 in 2023 Q4, $3.95 in 2024 Q1).
- Compute-intensive papers grew from 343 (2020 Q1) to 13,190 (2026 Q3); their share rose from 8% (2020) to 49% (2025). The H100 price and that share show no clear short-run link (Spearman -0.27, p = 0.39).
- Industry's share of notable models rose from 52% (2020) to 92% (2025). Of 150 models at or above 10^23 FLOP, 135 came from industry and 2 from academia alone.
- The US (381 models) and China (147) account for 86% of notable models.

## Team

- Rakesh Vilasagaram: data engineering, D3.js dashboard
- Naga Tejaswi Guduru: GPU price data, Tableau
- Abhilash Reddy Venereddy: analysis, final report
