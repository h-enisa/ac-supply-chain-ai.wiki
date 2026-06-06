# Project Overview

## About the Project

AC Supply Chain AI is an intelligent supply chain management system developed for American Computers Albania, a real electronics retailer operating multiple branches across Albania. The system addresses core operational challenges in inventory management, demand forecasting, and supply chain anomaly detection by integrating a modern web backend with machine learning capabilities.

The project was developed as part of a graded software engineering course at the Faculty of Information Technology, with the goal of producing a functional, production-ready prototype that demonstrates applied AI in a real business context.

---

## Problem Statement

American Computers Albania manages stock across several physical branches in Tirana and other cities. Without an automated system, tracking inventory levels, anticipating demand spikes, and catching irregularities in supply orders requires significant manual effort and is prone to error. This system automates those processes and exposes them through a web interface accessible to staff.

---

## Objectives

- Provide a centralized inventory dashboard that reflects real-time stock levels across branches
- Forecast future product demand using historical sales data and time-series modeling
- Detect anomalies in supply chain data such as unusual order quantities or price deviations
- Secure all endpoints with role-based authentication using JWT tokens
- Deliver a clean, accessible frontend that non-technical staff can use without training

---

## System Architecture

The application follows a three-tier architecture:

**Frontend** — A plain HTML and JavaScript interface styled with CSS and powered by Chart.js for data visualization. It communicates with the backend exclusively through REST API calls.

**Backend** — Built with FastAPI (Python), the backend handles routing, business logic, authentication, and communication with both the database and the ML module. It runs on port 8000.

**Database** — PostgreSQL is used for persistent storage, with SQLAlchemy as the ORM layer. The schema covers users, products, inventory records, orders, and demand records.

**ML Module** — A Python module integrating scikit-learn and statsmodels. It provides ARIMA-based demand forecasting and a hybrid rule-based and statistical anomaly detection pipeline, exposed via internal API routes.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Backend Framework | FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| ML / Forecasting | statsmodels (ARIMA), scikit-learn |
| Frontend | HTML, CSS, JavaScript |
| Data Visualization | Chart.js |
| Authentication | JWT (JSON Web Tokens) |
| Version Control | GitHub |

---

## Team Members

| Name | Role |
|---|---|
| Enisa Halilaj | Team Leader, Repository Management, Documentation |
| Natali Muca | Backend Development, JWT Authentication |
| Sabina Merkaj | Database Design, SQLAlchemy Models, Seed Data |
| Alesia Palloshi | Frontend Development, QA Testing |
| Alesia Gjeta | ML Models, ARIMA Forecasting, Anomaly Detection, ETL Pipeline |

---

## Repository Structure

The main repository is hosted at `h-enisa/ac-supply-chain-ai`. The wiki you are currently reading is maintained as a submodule of the main repository to ensure contribution history is visible and traceable per team member.

Key source files and their owners:

| File | Owner |
|---|---|
| `auth.py` | Natali Muca |
| `models.py` | Sabina Merkaj |
| `ml.py` | Alesia Gjeta |
| `inventory.py` | Enisa Halilaj |
| `index.html`, `customer.html` | Alesia Palloshi |

---

## Running the Project

**Requirements:** Python 3.10, PostgreSQL running locally, dependencies installed via `pip install -r requirements.txt`

**Terminal 1 — Start the backend:**
```
cd american_computers_backend
uvicorn main:app --reload
```

**Terminal 2 — Serve the frontend:**
```
cd american_computers_backend
py -3.10 -m http.server 3000
```

The API will be available at `http://localhost:8000` and the frontend at `http://localhost:3000`.

---

## Core Features

**Inventory Management**
Staff can view current stock levels per product and per branch. The dashboard updates dynamically and displays low-stock warnings when quantities fall below a defined threshold.

**Demand Forecasting**
The system uses an ARIMA model trained on historical sales records to predict demand for the upcoming period. Forecasts are displayed as line charts on the frontend and help procurement staff plan orders in advance.

**Anomaly Detection**
A hybrid detection pipeline flags unusual patterns in supply chain data, such as order quantities that deviate significantly from historical norms or price anomalies. Flagged records are assigned an anomaly reference code in the format `AC-2025-ANOM-001` and surfaced to the user through the dashboard.

**Authentication**
All routes are protected using JWT-based authentication. Users log in with their credentials and receive a token that must be included in subsequent requests. Role-based access control restricts certain operations to authorized staff only.

---

## Project Status

The system has been fully implemented and demonstrated. All five major modules (authentication, inventory, database, frontend, and ML) are integrated and functional. The project has been presented as a live demo covering the full user flow from login through forecasting and anomaly detection.
