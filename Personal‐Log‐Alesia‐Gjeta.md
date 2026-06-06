# Personal Log — Alesia Gjeta

**Role:** Machine Learning — ARIMA demand forecasting models trained per product category, model persistence and loading · ETL Pipeline — data extraction, transformation, and loading from raw demand records into model-ready format · Anomaly Detection — hybrid rule-based and ML inference pipeline for identifying unusual orders

---

In Week 8, I attended the final in-person meeting at the university library where we rehearsed the full project demo. I presented the machine learning layer, covering the ARIMA demand forecasting models, the anomaly detection pipeline, and the AI Agent endpoints including priority scoring, supplier comparison, and proactive alert generation. I demonstrated live predictions using the seeded data and explained the hybrid rule-based approach used for anomaly classification. All ML code was finalized and confirmed working in the merged main branch before the session. Wrapping up the project with a live demo rehearsal gave the team a clear picture of how the ML components tie into the rest of the system, and I am satisfied with the accuracy and reliability of the final models.

---

During Week 7, I retrained the ARIMA forecasting models using the updated seed data provided by Sabina, which improved per-category demand prediction accuracy. I ran a full evaluation of the models and documented the performance metrics in the wiki. I also reviewed the anomaly detection logic in inference.py to confirm that the hybrid rule-based approach was functioning correctly with the latest data, and made a minor threshold adjustment for the electronics category based on the new records. All AI Agent endpoints in ml.py were tested end-to-end — including priority scoring, supplier comparison, and proactive alerts — and confirmed working before the final merge. I pushed my branch and completed my personal wiki log for the full project.

---

## Week 6 — 2026-05-18

This week I implemented the entire AI Agent backend in `ml.py`. The core was `/agent/recommendations` — it scans inventory, reads customer search logs, and compares prices against competitors to generate reorder, reprice, and promote recommendations. Each recommendation carries a 0-100 priority score computed from four signals: stock ratio vs reorder point (40pts), days until stockout (15pts), customer search demand (25pts), and competitor price gap (20pts). Every recommendation also includes a step-by-step reasoning chain. I also built `/agent/supplier-compare` ranking all suppliers by a combined performance score, `/agent/proactive-alerts` for the floating chat badge, `/agent/demand-gaps`, `/agent/price-intelligence`, `/agent/chat` with full intent routing across 10+ query types, and `/reorder-alerts` with per-branch scanning. Enisa caught a branch detection bug during testing — "stocks in Berat" was hitting the generic stock handler — and I fixed it by moving branch detection to the top of the intent chain.

**Tech explored:** Priority scoring algorithms, intent-based NLP routing, SQLAlchemy aggregation queries, chain-of-thought reasoning generation
---

## Week 5 — 2025-05-05

This week I took on the two new AI modules that the team decided to add after reviewing the professor's feedback: Delay Prediction and Route Optimizer. Both are significant additions to the ML layer.

For Delay Prediction I implemented a Random Forest Classifier that takes shipment inputs — route, distance, weather score, customs risk, supplier rating, and lead time — and predicts whether a shipment is at LOW, MEDIUM, or HIGH risk of delay. The model outputs a risk probability, a text explanation listing the top contributing features, and a confidence score. I also added feature importance output so the frontend can display a horizontal bar chart showing which factors matter most. The model is trained on the order data with delay labels derived from the `status` and `estimated_days` fields.

For the Route Optimizer I implemented a greedy heuristic that takes a set of Albanian branch delivery locations and finds a cost-efficient routing plan. The algorithm minimises total cost by selecting routes greedily based on distance and cost per km. The output is a list of optimized routes with distance, cost, estimated time, and percentage saving compared to the unoptimised baseline.

I also updated `etl.py` to expose a `/etl/run` endpoint that the ETL Pipeline frontend page can call to trigger and monitor the pipeline stages.

**Tech explored:** scikit-learn Random Forest Classifier, feature importance extraction, greedy routing heuristic, ETL trigger endpoint

**Code:** `feature/ml-new-modules` branch — `backend/delay_prediction.py`, `backend/route_optimizer.py`, `backend/etl.py`

---

## Research Log 5

### Delay Prediction and Route Optimizer

**Date:** 12.05.2025

**What I built:** Random Forest Classifier for delay prediction with feature importance output (accuracy 88.9%, precision 93.3%, recall 88.7%). Greedy route optimizer for Albanian branch delivery network with cost savings calculation. ETL trigger endpoint.

**What worked:** The Random Forest Classifier performed well straight away because the feature set (customs risk, distance, weather, supplier rating, lead time) maps directly to real-world delay causes. Feature importance output was easy to add since scikit-learn exposes it directly from the trained model.

**What didn't:** The initial greedy heuristic produced routes that were locally optimal but globally suboptimal — it was picking the cheapest next step without looking ahead. Adding a small lookahead window improved the total savings significantly.

**Key finding:** For route optimisation, greedy algorithms are fast and easy to explain, but they need at least a small lookahead to avoid obviously bad choices. A one-step lookahead is often enough to fix the worst cases without the complexity of a full dynamic programming solution.

**Code:** `feature/ml-new-modules` branch — `backend/delay_prediction.py`, `backend/route_optimizer.py`, `backend/etl.py`, `backend/inference.py`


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
