# Personal Log — Alesia Palloshi

**Role:** Frontend Development — HTML/JS pages for all system views, Chart.js data visualisations, API integration with the backend · Tester — manual QA across all user flows, bug reporting and verification

---

The Week 8 meeting was held in person at the university library and served as our final preparation before submission. I led the full UI walkthrough during the demo rehearsal, presenting all 12 pages of the system starting from the login screen through the customer portal, dashboard, inventory views, and AI agent interface. I had completed all QA sign-offs in the previous week, so this session was focused entirely on delivery and presentation flow. I made sure every page loaded correctly in the demo environment and that all Chart.js visualizations rendered as expected. Presenting the frontend in person to the full team and seeing everything work together was a great way to close out the project.

---

For Week 7, I completed the final round of QA testing across the full frontend, testing all pages in both Chrome and Firefox to catch any remaining layout or functionality issues. I fixed a responsiveness bug on the customer portal (customer.html) and resolved a Chart.js rendering issue on the dashboard that appeared on smaller screen sizes. I also polished the floating chat widget styling to ensure consistent alignment across viewports. Once all fixes were applied and verified, I marked both index.html and customer.html as feature-complete. I then prepared a demo walkthrough script covering all 12 UI pages for the final project presentation and submitted my personal wiki log documenting all frontend contributions.

---

## Week 6 — 2026-05-18


This week I built the AI Agent section in `index.html` and the public customer portal in `customer.html`. The Agent section includes a thinking animation on load, recommendation cards with priority score bars and color coding, reasoning toggles, supplier comparison tables, agent memory (localStorage), and Purchase Order PDF generation on reorder approval. I also built the floating chat widget — AC logo button at bottom right with no background circle, proactive alert badge, voice input via Web Speech API, and inline action buttons that navigate to relevant dashboard sections. For `customer.html` I built the complete public page with a navy hero, search bar, category filters, product cards with per-branch stock, and silent search logging to the backend.

**Tech explored:** CSS custom properties, Web Speech API, localStorage persistence, dynamic HTML with template literals, CSS transitions, window.open for PDF preview
---
## Week 5 — 2025-05-05

This week I worked on two new frontend pages: the ETL Pipeline page and the Orders page. I also continued improving the overall UI consistency across all existing pages based on the professor's feedback.

For the ETL Pipeline page I designed a two-column layout — pipeline stages on the left with numbered icons and DONE badges, and run statistics plus a console output panel on the right. The console output is styled to look like a real terminal: dark background, green `[OK]` lines, lighter `[IN]` lines. For the Orders page I built a sortable table matching the existing Inventory page style, with coloured status badges (DELIVERED in green, PROCESSING in amber, IN_TRANSIT in blue, DELAYED in red) and delay risk badges (LOW/MEDIUM/HIGH). I also added a status filter dropdown at the top right.

One thing I worked hard on this week was UI consistency — making sure the topbar, sidebar active state, badge colours, and font sizes are the same across all pages. Previously each page was slightly different because they were built at different times. I went through all six existing pages and standardised them.

**Tech explored:** Frontend terminal-style console UI, badge colour system standardisation, dropdown filter component, multi-page UI consistency review

**Code:** `feature/frontend-new-pages` branch — `frontend/etl.html`, `frontend/orders.html`, `frontend/js/api.js`

---

## Research Log 5

### ETL Pipeline UI and Orders Table

**Date:** 12.05.2025

**What I built:** ETL Pipeline page with stage list, run statistics (records, null rate, duration), and terminal-style console output. Orders page with full table, status/risk badges, and status filter dropdown. UI consistency pass across all 6 existing pages.

**What worked:** The terminal-style console on the ETL page was a good design choice — it makes the page feel technical and accurate, which matches what the ETL pipeline actually does. Using a dark background with monospace font immediately communicates "system output" to the viewer.

**What didn't:** Standardising the UI across all pages took longer than expected because some pages had inline styles instead of using the shared CSS. Going forward all styles should go in a shared stylesheet.

**Key finding:** UI consistency matters more than any individual page's design. When all pages look like they belong to the same system, the whole product feels more polished and professional.

**Code:** `feature/frontend-new-pages` branch — `frontend/etl.html`, `frontend/orders.html`, `frontend/js/api.js`, `frontend/style.css`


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
