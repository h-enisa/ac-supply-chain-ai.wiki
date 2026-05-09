# Personal Log — Alesia Palloshi

**Role:** Frontend Development — HTML/JS pages for all system views, Chart.js data visualisations, API integration with the backend · Tester — manual QA across all user flows, bug reporting and verification

---

## Week 4 — 2025-04-28

This week I completed the final frontend QA pass and fixed the last remaining bug — the Chart.js tooltip misalignment on the demand forecast page, which was caused by mismatched x-axis labels between the forecast data array and the label array I was generating. Once that was resolved, all five pages loaded and functioned correctly end to end. I also added basic error handling to the shared `api.js` helper so that if a request fails (e.g. due to an expired JWT token), the user sees a readable message rather than a blank page. During the presentation rehearsal I demonstrated the full frontend flow: logging in, viewing the dashboard KPIs, navigating to the inventory table, checking the demand forecast chart, and reviewing the anomalies page. I also verified that the supplier management page correctly reflected changes made through the API.

**Tech explored:** Chart.js label alignment, JavaScript error handling, JWT token expiry handling in the frontend, end-to-end manual testing

---

## Week 3 — 2025-04-21

This week I focused on integrating the frontend pages with the real backend API. Previously the pages had been using hardcoded placeholder data; this week I replaced all of that with live `fetch()` calls to the FastAPI endpoints using the JWT token stored in `localStorage`. The inventory table now loads real product data and displays the correct stock status badges (green for In Stock, amber for Low Stock, red for Out of Stock). The demand forecast page renders a Chart.js line chart using data returned from the `/forecast/{category}` endpoint, with 2025/2026 year labels on the x-axis. I executed 12 manual test cases across all pages and found three bugs: the chart tooltip misalignment (pending), an inventory filter that was not resetting correctly (fixed), and a missing auth header on one API call that was returning 401 errors (fixed).

**Tech explored:** Fetch API with auth headers, Chart.js line chart configuration, DOM manipulation for dynamic tables, manual test case design

---

## Week 2 — 2025-04-14

This week I built the HTML structure and CSS styling for all five main pages: Dashboard, Inventory, Demand Forecast, Anomaly Detection, and Suppliers. Each page shares a common navbar and a consistent visual style. The dashboard page includes placeholder KPI cards (total products, low stock count, pending orders, active suppliers) and a Chart.js canvas element ready for the forecast data. The inventory table is built with JavaScript-generated rows so it can be populated dynamically from the API. I also set up `api.js` as a shared helper module with a base URL constant and a wrapper function for authenticated fetch calls, so each page does not need to repeat the token handling logic. At the end of the week I shared the wireframes and the initial HTML pages with the team for feedback.

**Tech explored:** HTML5 semantic structure, CSS layout and responsive design, Chart.js initialisation, JavaScript module patterns

---

## Week 1 — 2025-04-07

This week we formed the team and I was assigned responsibility for the frontend and testing. My first task was to understand what pages the system would need and what data each one would display. Based on the system requirements we discussed as a team, I identified five key views: a dashboard for overview KPIs and charts, an inventory management page, a demand forecast visualisation page, an anomaly detection results page, and a supplier management page. I started sketching wireframes for each and researching how Chart.js handles time-series data, since the demand forecast would need a line chart with date-based x-axis labels. I also read through the FastAPI documentation to understand what format the API responses would come back in, so I could plan how to map them to the UI components.

**Tech explored:** Chart.js documentation, wireframing, API response structures, frontend planning

---

## Research Log 4 — Frontend Integration and Manual QA

**Date:** 28.04.2025

**What I built:** Five fully integrated HTML/JS frontend pages connected to the FastAPI backend via authenticated fetch calls, a shared `api.js` helper module, Chart.js visualisations for demand forecasting, and a suite of 12 manual test cases covering all major user flows.

**What worked:** Using a shared `api.js` module for all authenticated fetch calls meant that when the token handling logic needed to change, I only had to update it in one place. Chart.js was straightforward to configure once the data format from the backend was clear.

**What didn't:** The Chart.js tooltip misalignment was tricky to debug because the visual symptom (tooltip showing on the wrong data point) did not immediately suggest a label array length mismatch as the root cause. It required inspecting the exact arrays being passed to the chart constructor.

**Key finding:** Integrating the frontend with a real API reveals issues that placeholder data completely hides — especially around data formats, array lengths, and auth token lifecycle. Manual testing after integration is essential even if the individual components worked in isolation.

**Code:** `feature/frontend` branch — `frontend/` folder — `index.html`, `inventory.html`, `forecast.html`, `anomalies.html`, `suppliers.html`, `js/api.js`
