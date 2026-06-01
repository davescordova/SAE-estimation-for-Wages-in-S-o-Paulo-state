# Small Area Estimation (SAE) of Formal Sector Wages in São Paulo State (2023)

This repository contains a streamlined, end-to-end Python pipeline designed for Jupyter Notebooks running in a Linux/WSL environment. The project implements a Frequentist Small Area Estimation (SAE) framework using the classical Fay-Herriot area-level model to smooth volatile direct wage estimates across all 645 municipalities in the State of São Paulo, Brazil.

## Project Overview

Direct statistical estimators often fail or introduce extreme design variance when sample sizes are small within specific geographic domains (e.g., small municipalities with limited formal job registries). This pipeline addresses that limitation by:
1. Fetching microdata directly from the **Base dos Dados** BigQuery public data lakes (RAIS 2023, IBGE PIB 2023, and Geobr boundaries).
2. Approximating analytical design variances across municipalities based on active formal job counts (`quantidade_vinculos_ativos`).
3. Deploying a Fay-Herriot model to "borrow strength" from an auxiliary economic predictor (**GDP per capita**) to compute **Empirical Best Linear Unbiased Predictors (EBLUPs)**.
4. Generating a high-resolution publication-quality cartographic visualization.

## Features

- **Automated Data Pipeline:** Programmatic execution of BigQuery SQL queries with active credential token mapping.
- **Cross-Language Integration:** Uses `rpy2` within a context manager to seamlessly pass native Pandas dataframes to R, execute the robust `sae` library (`mseFH`), and return results without disk-write overhead.
- **Advanced Metric Mapping:** Projects spatial geometries dynamically to **SIRGAS 2000 / UTM Zone 23S (EPSG:31983)** to compute mathematically rigorous graphic scales (100 km metric bar) and spatial centroids.
- **Custom Production Cartography:** Features a custom-rendered 16-point geometric compass rose, an isolated extreme values scoreboard highlighting the maximum and minimum wage boundaries (Gavião Peixoto and Três Fronteiras), and automated labeling of key population centers (São Paulo, Campinas, Guarulhos, etc.) using smart offsets to eliminate overlapping text.

## Directory Structure

```text
├── SAE_Iracemapolis.ipynb          # Main linear Jupyter Notebook
├── README.md                       # Project documentation
├── sae_sp_frequentist.xlsx         # Modeled dataset including EBLUPs and CVs
└── sae_sp_mapa_eblup_final.png     # Exported publication-ready map (300 DPI)