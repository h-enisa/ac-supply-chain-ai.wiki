# Personal Log — Enisa Halilaj

**Role:** Team Leader — project coordination, task delegation, milestone tracking, helping any team member when stuck · Repo Master — GitHub repository management, branch protection, code review, CI configuration · Documentation — README, diagrams, submission packaging

---

During Week 8, the final meeting, I led the team through the project submission checklist to ensure every deliverable was accounted for and correctly uploaded to the repository. I performed a final inspection of the main branch, confirmed all merges were clean, and submitted the GitHub repository link for grading. I also prepared and delivered the project overview and system architecture section of the live demo, walking the faculty through the overall structure, branch strategy, and documentation. Organizing this final in-person session at the university library allowed me to make sure every team member was aligned and confident before submission, and I am proud of the result we achieved as a team.

---

During Week 7, I focused on finalizing the repository for submission. I reviewed all open pull requests from each team member and performed the final merge of feature branches into main, resolving minor conflicts along the way. I updated the README with the complete project description, setup instructions, and a summary of all implemented features. I also completed the GitHub wiki, ensuring all pages were consistent and properly linked. Additionally, I coordinated with the rest of the team to confirm that all personal wiki logs were pushed before the deadline and that the repo was in a clean, submission-ready state.

---
## Week 6 — 2026-05-18
This week I handled repository coordination and took ownership of the public-facing API endpoints. I added two endpoints to `inventory.py`: `/public/products` which returns live product availability across all 6 branches without authentication, and `/public/log-search` which logs customer searches to the SearchLog table. I updated `router.py` to register the public_router alongside the protected routes. I also coordinated with Alesia Gjeta on the AI Agent design, reviewed the agent chat endpoint, and helped debug the branch detection ordering issue where queries like "stocks in Berat" were hitting the wrong intent handler.

**Tech explored:** FastAPI public routers without auth dependency, SQLAlchemy inventory joins, intent-based NLP routing ordering, GitHub conflict resolution
---

## Week 5 — 2025-05-05

This week started with reviewing the professor's feedback from the Week 4 submission. I went through all comments carefully and shared a summary with the team during our online meeting, making sure everyone understood which areas needed improvement and what new features we agreed to add. The two biggest additions are the Delay Prediction module and the Route Optimizer — both new AI features that Alesia Gjeta will build. My main job this week was to open GitHub issues for each new feature so that every task has a clear owner and description before anyone starts coding.

I updated the README to reflect the expanded scope of the project — adding sections for the two new AI modules, the ETL Pipeline page, the Orders page, and the User Management page. I also updated the navigation documentation so it matches the new sidebar structure that Alesia Palloshi will be implementing. On the repository side, I reviewed and merged two open PRs from last week that were still pending, and cleaned up stale branches that were no longer needed.

**Tech explored:** GitHub Issues workflow, README documentation for expanded system scope, branch cleanup, team coordination for parallel feature development

**Code:** `main` branch — `README.md`, `.github/`, `docs/`

---

## Research Log 5

### Repository Coordination and Feature Planning

**Date:** 09.05.2025

**What I built:** Updated README covering all new modules (Delay Prediction, Route Optimizer, ETL Pipeline, Orders, User Management). GitHub issues opened for each feature with clear descriptions and assignees.

**What worked:** Opening GitHub issues before development started meant everyone knew exactly what they were building before writing any code. This prevented the kind of integration mismatches we had in Week 3.

**What didn't:** The online meeting format made it slightly harder to do real-time code reviews compared to being in the same room. We compensated by being more detailed in PR descriptions.

**Key finding:** Good issue tracking at the start of a sprint saves more time than it costs. Writing a clear issue description forces you to think through the feature before building it.

**Code:** `main` branch — `README.md`, `docs/`, `.github/ISSUE_TEMPLATE`

## Week 4 — 2025-04-28

This week I focused on final coordination and making sure the project was submission-ready. I led the final meeting where each team member presented their contribution, and I handled the last round of PR reviews and merges into main. I also stepped in to support Alesia Palloshi with some final adjustments to the sign-in and registration frontend forms — specifically making sure the form validation messages were displaying correctly and that the auth token was being stored and read consistently across pages. On the backend side, I helped Natali verify that the register and login endpoints were returning the correct response structure so the frontend forms could consume them without issues. I assembled the full submission package: README, diagrams folder, and meeting reports. I also confirmed the grading scope for each team member to make sure no one had over-included files outside their responsibility.

**Tech explored:** Frontend form validation, JWT token flow end-to-end, GitHub repository cleanup, technical documentation, project packaging for academic submission

---

## Week 3 — 2025-04-21

This week I was involved in both coordination and direct technical support across the team. On the backend side, I worked alongside Natalia Muça on the sign-in and registration endpoints — specifically helping debug an issue where the register endpoint was not returning a 409 conflict response correctly when a duplicate username was submitted. We traced it to a missing exception handler and fixed it together. On the frontend side, Alesia Palloshi had an issue with the registration form not correctly displaying server-side validation errors returned by the API — the error response JSON was being ignored silently. I helped her update the fetch call in `api.js` to check the response status before parsing the body, and then display the error message to the user. Alongside this, I continued code review of open PRs and updated the README and UML diagrams to reflect the system as built.

**Tech explored:** FastAPI exception handlers, HTTP 409 Conflict responses, JavaScript fetch error handling, UML diagramming

---

## Week 2 — 2025-04-14

This week I set up the GitHub repository structure properly and got the team into a working collaborative flow. I created branch protection rules, set up the folder structure, and wrote the initial README skeleton. I also started supporting Natalia Muça early with the authentication module — we discussed together how the register and login flow should work, what fields the request body should include, and what the JWT response should look like so the frontend forms could use it. I also had a first conversation with Alesia Palloshi about the sign-in and registration pages: what fields she needed on the forms, what the success and error states should look like visually, and how the token would be stored after a successful login. Getting both sides aligned early avoided mismatches between the API response and the form logic later.

**Tech explored:** GitHub branch protection, repository structure, JWT auth flow design, frontend-backend contract alignment

---

## Week 1 — 2025-04-07

This week we formed the team and I took on the role of team leader and repo master. We defined the full scope of the project — demand forecasting, anomaly detection, inventory management, and supplier tracking for American Computers Albania — and I assigned responsibilities based on each person's strengths. I created the GitHub repository, set up the initial commit, and shared access with all team members. I also made sure everyone had a clear understanding of the branching strategy before any code was written: all work goes through feature branches, no direct pushes to main, and PRs need at least one review before merging. As team leader I made it clear from day one that my role includes jumping in to help wherever the team gets stuck — whether that is backend, frontend, or anything in between.

**Tech explored:** GitHub repository setup, `.gitignore` configuration, team coordination, project planning

---

## Research Log 4 — Team Leadership, Auth Support and Cross-Team Coordination

**Date:** 28.04.2025

**What I built:** A clean, submission-ready GitHub repository with full documentation. Directly contributed to the backend register and login endpoints alongside Natalia Muça, and helped Alesia Palloshi get the sign-in and registration frontend forms working correctly end-to-end with proper error handling and token storage.

**What worked:** Staying involved across both the backend and frontend sides of the authentication flow meant that when issues came up — like the frontend silently ignoring API error responses — I already understood both sides well enough to help fix them quickly. Early alignment between Natalia's API response structure and Alesia's form expectations prevented bigger integration problems later.

**What didn't:** The gap between what the register endpoint returned and what the frontend form expected was not caught until Week 3, because the two sides were developed independently without testing against each other early enough. Earlier integration testing of the auth flow specifically would have caught this sooner.

**Key finding:** As team leader, the most valuable thing is staying close enough to each person's work to spot blockers before they become delays — not just tracking progress in meetings, but understanding the actual code well enough to jump in and help when needed.

**Code:** `main` branch — `README.md`, `.gitignore`, `requirements.txt`, `docs/diagrams/` · Contributed to `backend/auth.py` (register/login) alongside Natalia Muça · Contributed to `frontend/js/api.js` and `frontend/login.html` alongside Alesia Palloshi
