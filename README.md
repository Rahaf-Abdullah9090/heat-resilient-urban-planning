# From Diagnosis to Prediction: Heat-Resilient Urban Planning in Riyadh & Jeddah

**Master's Final Project — Master of Smart and Sustainable Cities, KFUPM · August 2026**

An AI-based framework for heat-resilient planning of public open spaces, comparing two contrasting Saudi cities: Riyadh, an inland desert city, and Jeddah, a humid coastal city.

## Maps

![Land surface temperature classification, Riyadh](images/riyadh-lst-map.jpg)
*Land surface temperature classification — Riyadh (Landsat 9, Aug 2024)*

![Land surface temperature classification, Jeddah](images/jeddah-lst-map.jpg)
*Land surface temperature classification — Jeddah (Landsat 9, Jul 2024)*

## Approach
- Satellite-based Land Surface Temperature (LST), vegetation (NDVI), and built-up (NDBI) indices from Landsat 8/9 imagery
- Multi-temporal analysis in Google Earth Engine (2013–2024) to establish warming trends and model stability
- Random Forest machine-learning prediction of surface temperature
- Scenario-based simulation in a conceptual digital-twin environment

## Key findings
- Priority Greening Zones (>45°C) cover **84.9% of Jeddah** and **30.6% of Riyadh**
- Built-up density (NDBI) was the strongest predictor of surface temperature in both cities
- Random Forest performance: R² **0.80** (Jeddah), **0.51** (Riyadh)
- Significant summer warming 2013–2024: ~**2.04°C** in Riyadh and ~**1.68°C** in Jeddah
- Reflective high-albedo surfaces showed cooling potential of up to **4°C**

## Recommendation
A city-wide strategy for Jeddah and a targeted strategy for Riyadh — shifting urban heat planning from diagnosis to prediction, aligned with national sustainability and climate-resilience goals.

## Tools
Google Earth Engine · Landsat 8/9 · Random Forest · Remote Sensing · GIS · Digital Twin

---
By [Rahaf Bajabaa](https://github.com/Rahaf-Abdullah9090)
