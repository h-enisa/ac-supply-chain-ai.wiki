# Personal Log — Natalia Muça

**Role:** Backend Development — FastAPI application entrypoint, route registration, API endpoint implementation · Authentication — JWT token generation, password hashing, login and register endpoints, auth middleware for protected routes

---

For the final Week 8 meeting, I attended the in-person session at the university library where we conducted a full live rehearsal of the project demo. I presented the authentication module during the run-through, demonstrating the JWT login flow, token refresh logic, and protected endpoint responses. I confirmed that all my code was finalized, tested, and merged into main with no outstanding issues. I also reviewed my personal wiki log one last time to ensure it accurately reflected my contributions across all phases of the project. Participating in this final meeting as a team reinforced how well our individual components came together into a cohesive and functional system.

---

In Week 7, I finalized the authentication module by addressing JWT token refresh edge cases that were identified during integration testing. I added handling for expired token scenarios and ensured that protected endpoints return clear error responses when authorization fails. I also wrote additional tests for the login, logout, and token refresh endpoints to improve coverage before the final submission. After completing the code, I pushed my changes to my feature branch and submitted my personal wiki log documenting the work done across all phases of the project, including the challenges faced with token validation and how they were resolved.

---
## Week 6 — 2026-05-18

This week I focused on keeping the authentication system stable as new features were added by the rest of the team. I tested the full auth flow end-to-end — registration, login, JWT token storage, token expiry handling, and the 401 redirect — confirming everything worked correctly with the new public routes Enisa added. I also verified that the role field (admin/viewer) was returned correctly in the login response and that the User Management section was showing only for admin accounts. I coordinated with Enisa on router.py to ensure the auth routes coexisted cleanly with the new public routes.

**Tech explored:** JWT token lifecycle, FastAPI dependency injection, role-based access in localStorage, SQLAlchemy session handling on schema changes
---
## Week 5 — 2025-05-05

This week's main focus was planning and beginning work on two new pages: the Orders page and the User Management page. After reviewing the professor's feedback, it was clear the system needed better visibility into order data — not just products and inventory — so I started designing the API endpoints that would feed the Orders table with live data including order reference, origin, branch, value, estimated delivery days, status, and delay risk.

For the Orders endpoint I had to think carefully about how to expose the ANOM-prefixed orders alongside regular orders, since the frontend needs to distinguish them visually (HIGH delay risk badge). I also started planning the User Management endpoint — this one needs to be admin-only, so I extended the existing role-checking middleware to support an `admin_required` dependency that any route can use. I drafted the route structure and schemas for both pages and shared them with Alesia Palloshi so she could start planning the frontend before the backend was fully built.

**Tech explored:** FastAPI admin-only route guards, order data endpoint design, cross-page API contract alignment with frontend

**Code:** `feature/orders-users` branch — `backend/main.py`, `backend/schemas.py`, `backend/auth.py`

---

## Research Log 5

### Orders API and User Management Endpoints

**Date:** 12.05.2025

**What I built:** Designed and began implementing `/orders/` endpoint returning all orders with status and delay risk. Designed `/users/` admin-only endpoint with deactivate action. Extended `auth.py` with `admin_required` dependency.

**What worked:** Sharing the API schema with Alesia Palloshi early meant she could start building the frontend table before the backend was complete. This parallel development saved a full day.

**What didn't:** The admin-only middleware needed more thought than expected — the existing JWT middleware only checked that a token was valid, not the role inside it. Extending it required careful handling to avoid breaking existing routes.

**Key finding:** Designing your API contract (schema + response format) before writing the implementation is worth the upfront time. It allows frontend and backend to develop in parallel without waiting on each other.

**Code:** `feature/orders-users` branch — `backend/main.py`, `backend/schemas.py`, `backend/auth.py`

## Week 4 — 2025-04-28

This week I completed the remaining API endpoints and did a full deployment verification pass. I finished the supplier CRUD routes and the anomaly list endpoint, making sure all responses matched the Pydantic schemas correctly. I also spent time ensuring the JWT middleware was applied consistently across all protected routes — there had been one route in the products module that was missing the dependency injection, which I caught during the final integration test. I participated in the presentation rehearsal and walked the team through the authentication flow: how the login endpoint generates a token, how the middleware validates it on each request, and how the role field on the User model can be used to gate admin-only operations. I also confirmed that all endpoints returned the correct HTTP status codes for both success and error cases, which was something Alesia Palloshi had flagged during her QA pass in Week 3.

**Tech explored:** FastAPI dependency injection, JWT middleware, HTTP status code conventions, API integration testing

---

## Week 3 — 2025-04-21

This week I completed the core authentication system and made it fully functional end-to-end. The login endpoint now issues a signed JWT token, and the middleware correctly rejects requests with missing or expired tokens. I also fixed the ProductOut schema issue that had been blocking Sabina's work — the `supplier_id` field needed to be marked as `Optional` because not every product query returns a joined supplier record. Once that was resolved, the products endpoint worked cleanly. I also added the demand history endpoint so the frontend could query aggregated data by category, and I implemented basic input validation on the register endpoint to reject duplicate usernames and invalid email formats. By the end of the week I had a working Postman collection covering all auth and product routes, which I shared with Alesia Palloshi for her testing work.

**Tech explored:** JWT token generation and validation, Pydantic Optional fields, FastAPI middleware, input validation, Postman collections

---

## Week 2 — 2025-04-14

This week I set up the FastAPI project scaffold and implemented the initial structure for the backend. I created `main.py` as the application entrypoint, registered the router prefixes for each module, and set up CORS middleware so the HTML/JS frontend could communicate with the API during development. I also drafted `schemas.py` with the initial Pydantic models for request and response validation, and began work on `auth.py` — specifically the password hashing function using bcrypt and the JWT token creation logic. During the Week 2 meeting, I raised the ProductOut schema issue and we agreed that `supplier_id` should be optional. I also contributed to the discussion about seed data design, particularly how ANOM-prefixed order IDs would allow the anomaly detection pipeline to identify test anomalies reliably.

**Tech explored:** FastAPI project structure, CORS configuration, Pydantic schemas, bcrypt password hashing, JWT with python-jose

---

## Week 1 — 2025-04-07

This week we formed the team and I was assigned responsibility for the backend and authentication layer. I spent the week researching FastAPI's approach to authentication — specifically how JWT tokens are issued and validated — and reviewing how other FastAPI projects structure their routers and schemas. I set up my local development environment with Python 3.11, a virtual environment, and the initial set of dependencies including `fastapi`, `uvicorn`, `sqlalchemy`, `psycopg2`, and `python-jose`. I also read through the project brief carefully to understand what API endpoints would be needed and began sketching out the route structure. By the end of the week I had a clear picture of how the backend would be organised and was ready to start scaffolding in Week 2.

**Tech explored:** FastAPI documentation, JWT authentication concepts, Python virtual environments, dependency planning

---

## Research Log 4 — JWT Authentication and API Endpoint Design

**Date:** 28.04.2025

**What I built:** A complete JWT-based authentication system with login and register endpoints, bcrypt password hashing, token validation middleware, and a full set of protected API routes covering products, orders, suppliers, anomalies, and demand history.

**What worked:** FastAPI's dependency injection system made it straightforward to apply the auth middleware consistently — defining it once as a dependency and injecting it into any route that needed protection. Pydantic schemas caught validation errors automatically and returned clean error messages to the client.

**What didn't:** The ProductOut schema issue with `supplier_id` caused some confusion early on — marking a field as required when the underlying query does not always join that table leads to validation errors that are difficult to debug without understanding the schema deeply. Making it `Optional` from the start would have saved time.

**Key finding:** Designing schemas carefully before writing endpoints saves significant refactoring time. When the response schema does not match what the ORM query actually returns, debugging the mismatch is harder than getting the schema right upfront.

**Code:** `feature/auth-backend` branch — `backend/` folder — `main.py`, `auth.py`, `schemas.py`
