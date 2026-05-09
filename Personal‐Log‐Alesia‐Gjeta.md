# Personal Log — Alesia Gjeta

**Role:** Machine Learning — ARIMA demand forecasting models trained per product category, model persistence and loading · ETL Pipeline — data extraction, transformation, and loading from raw demand records into model-ready format · Anomaly Detection — hybrid rule-based and ML inference pipeline for identifying unusual orders

---

## Week 4 — 2025-04-28

This week I packaged the ML models for submission and verified that the full pipeline runs correctly on a clean environment without any cached model files. This was important because I wanted to confirm that `forecasting.py` correctly detects a missing model file and triggers training before attempting to load. I also finalised `inference.py` and confirmed that the hybrid anomaly detection approach works as intended: ANOM-prefixed orders are routed through the dedicated rule-based path and correctly flagged, while regular orders are evaluated against the statistical thresholds and only flagged if they fall outside the expected range. I wrote brief inline comments explaining the two paths in `inference.py` to make the logic clear for the grading review. During the presentation rehearsal I demonstrated the anomaly detection endpoint returning flagged orders with their scores and reasons.

**Tech explored:** ML model packaging, cold-start model training verification, Python inline documentation, anomaly detection pipeline validation

---

## Week 3 — 2025-04-21

This week I resolved a critical issue with the ARIMA forecasting system: it had been loading a single generic model regardless of which product category was requested, which meant all categories were getting the same predictions. I refactored `forecasting.py` so that each category has its own model file saved to disk (e.g. `models/arima_laptops.pkl`, `models/arima_monitors.pkl`), and the endpoint loads the correct one based on the category parameter. I also corrected the year labels in the forecast output — they were showing the wrong year range and now correctly reflect 2025/2026. Alongside this, I began working on `inference.py` for anomaly detection. I implemented the hybrid approach: a check for ANOM-prefixed order IDs routes those orders through the rule-based path, while all other orders are evaluated against z-score thresholds on quantity and revenue. I coordinated with Sabina Merkaj to confirm the exact ANOM order IDs in the seed data.

**Tech explored:** ARIMA per-category model architecture, Python pickle serialisation, z-score anomaly thresholds, hybrid rule-based ML pipelines

---

## Week 2 — 2025-04-14

This week I prototyped the ARIMA demand forecasting pipeline. I used the `statsmodels` library to fit an ARIMA(1,1,1) model to historical demand records grouped by product category. The training script reads `DemandRecord` rows from the database, groups them by category, fits a model on each group, and saves the trained model to disk using `pickle`. I tested this on sample data with three categories and confirmed that the per-category approach produces meaningfully different forecasts for each one, which validated the decision made in Week 1 not to use a single generic model. I also started sketching the ETL pipeline in `etl.py` — the logic for extracting raw demand data, normalising it into a consistent time-series format, and preparing it for the ARIMA training step. I raised a question in the team meeting about how the seed data's `DemandRecord` rows would be structured, which led to Sabina confirming the required fields.

**Tech explored:** statsmodels ARIMA, Python pickle for model persistence, time-series data grouping, ETL pipeline design

---

## Week 1 — 2025-04-07

This week we formed the team and I was assigned responsibility for the ML models and ETL pipeline. I spent the week researching ARIMA forecasting — specifically whether it was appropriate for the kind of demand data American Computers Albania would have (seasonal, category-specific electronics demand) and what order parameters (p, d, q) would be a reasonable starting point. I also looked into scikit-learn pipelines as a potential alternative but concluded that `statsmodels` ARIMA was a better fit for time-series demand forecasting specifically. I explored how anomaly detection could be implemented — reviewing both statistical approaches (z-scores, IQR) and model-based approaches — and proposed the hybrid rule-based design that the team later adopted. By the end of the week I had a clear technical plan for both the forecasting and anomaly detection components.

**Tech explored:** ARIMA forecasting theory, statsmodels vs scikit-learn for time-series, anomaly detection approaches, ML pipeline planning

---

## Research Log 4 — ARIMA Demand Forecasting and Hybrid Anomaly Detection

**Date:** 28.04.2025

**What I built:** A per-category ARIMA demand forecasting system that trains, saves, and loads individual models for each product category, and a hybrid anomaly detection pipeline in `inference.py` that combines ANOM-prefix identification with statistical z-score thresholds for regular orders.

**What worked:** Training separate ARIMA models per category and persisting them to disk worked well — the cold-start training runs once, and subsequent API calls load the cached model in milliseconds. The ANOM-prefix approach in the seed data made it easy to create reliable, repeatable anomaly test cases without depending on statistical randomness.

**What didn't:** The initial implementation used a single generic model, which produced identical forecasts for every category. This was a fundamental architectural mistake that required a full refactor of the training and loading logic in Week 3. Designing the per-category architecture from the start would have been more efficient.

**Key finding:** For ML systems that train on subsets of data (e.g. per category, per user, per region), the model persistence strategy needs to be designed upfront. A naming convention like `arima_{category}.pkl` is simple but must be consistent between the training step and the loading step — any mismatch causes a silent failure where the system trains a new model instead of loading the cached one.

**Code:** `feature/ml-pipeline` branch — `backend/` folder — `forecasting.py`, `inference.py`, `etl.py`
