# Personal Log — Natalia Muça

**Role:** Backend Development — FastAPI application entrypoint, route registration, API endpoint implementation · Authentication — JWT token generation, password hashing, login and register endpoints, auth middleware for protected routes

---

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
