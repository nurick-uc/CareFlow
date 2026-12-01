

# CareFlow — Technical Specification Document

**Team members:** Vaishnavi Koduri, Nurik Najmiddinov, Gunnar Heiert\
**Advisor:** Dr. Yu Zhao  
**Version:** 1.3 — Test-case traceability update\
**Date:** December 1, 2026\
**Requirements baseline:** `Requirements_Document.md`, version 1.1\
**Status:** Advisor-reviewed design baseline; implementation and verification remain in progress.

## 1. Version and Change Log

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | Nov. 27, 2026 | Initial specification from D0, D1, and Week 8 implementation planning. | CareFlow team |
| 1.0 | Nov. 27, 2026 | Added component responsibilities, interfaces, API contracts, stack, and traceability. | CareFlow team |
| 1.1 | Nov. 30, 2026 | Aligned traceability with revised requirements; clarified role permissions, performance status, and D1 User-entity gap. | Vaishnavi Koduri; Nurik Najmiddinov |
| 1.2 | Nov. 30, 2026 | Condensed the specification to the assignment page limit; aligned document control and advisor review with the revised requirements baseline. | Vaishnavi Koduri; Nurik Najmiddinov |
| 1.3 | Dec. 1, 2026 | Expanded TC-01 through TC-17 to executable case IDs and linked the test plan. Retained TC-18 through TC-23, added accuracy cross-reference, and corrected the requirements version and team roster. | Gunnar Heiert |

## 2. Architecture Summary

CareFlow uses a layered, browser-based client-server architecture with a data-ingestion and forecasting pipeline. The initial deployment is a **modular monolith**, not a microservices system. D0 defines seven logical components:

| Component | Responsibility |
|---|---|
| **C1 — Web Dashboard** | Displays operational summaries, forecasts, capacity flags, staffing estimates, upload results, and accessible data-table alternatives. |
| **C2 — Backend API** | Validates requests, enforces authorization, coordinates services, and returns API responses. |
| **C3 — Auth Module** | Validates email/password credentials, issues signed JWTs, and verifies identity and role. |
| **C4 — Data Ingestion** | Parses and validates operational CSV files and submits valid observations for storage. |
| **C5 — Operations Database** | Stores departments, daily observations, forecast runs/values, planning settings, staffing estimates, flags, and user accounts. |
| **C6 — Forecasting Service** | Retrieves historical observations and generates admissions and occupied-bed forecasts. |
| **C7 — Planning & Alerts** | Evaluates forecasts against capacity and staffing settings and stores flags and staffing estimates. |

**Data flow:** Users interact with C1 over HTTPS. C1 calls C2 through I2; C2 uses C3 for authentication and coordinates C4–C7 through D0 interfaces. For uploads, C4 validates the CSV and commits valid rows to C5 through I6 in a transaction. After commit, C4 sends a one-way trigger to C6 through I10. C6 reads history through I8, records a ForecastRun, and stores successful forecast values. C7 evaluates successful results through I12 and reads/writes planning data through I9. C2 retrieves stored information through I7 and forecast status/results through I11, then returns JSON to C1. A forecast failure does not undo a successful import or replace the latest successful forecast.

**Deployment:** Docker packages the application and supporting services for a small Azure for Students deployment. PostgreSQL is the relational store. Model training is local/CPU-based. The initial design does not require GPU hosting, a separate message broker, microservices, or dedicated hardware.

**Design references:** [CareFlow repository](https://github.com/nurick-uc/CareFlow) · [D0/D1/D2 design diagram directory](https://github.com/nurick-uc/CareFlow/tree/main/Design_Diagrams). D0 is the high-level component/data-flow source; D1 defines detailed data, forecasting, and planning design; D2 defines detailed dashboard, API, authentication, ingestion, role, and edge-case behavior. Diagrams are referenced, not duplicated.

## 3. Interfaces and Data Formats

### 3.1 Interface Conventions

- Browser/API communication: HTTPS; REST-style HTTP methods; API prefix `/api/v1`.
- JSON: UTF-8; dates `YYYY-MM-DD`; timestamps UTC ISO 8601.
- Protected endpoints: `Authorization: Bearer <JWT>`; signed tokens expire within 60 minutes.
- File upload: `multipart/form-data`; UTF-8 CSV with header row; maximum 10 MB.
- Internal calls: in-process Python objects, except database operations, which use PostgreSQL over TCP.
- Standard errors: HTTP status, stable `error_code`, message, and relevant field/row details.
- C2/C3 enforce authorization on the server. Hiding a frontend control is not authorization.

### 3.2 Component Boundary Interfaces

| Interface | Boundary and inputs | Outputs / format | Protocol | Error behavior |
|---|---|---|---|---|
| **I1** | User ↔ C1; login form, scope, date range, file selection, navigation. | Accessible pages, charts/tables, KPIs, flags, upload results. | Browser UI over HTTPS; HTML/CSS/JavaScript. | Labeled, announced errors and retry options; invalid file type/size rejected before upload. |
| **I2** | C1 ↔ C2; JWT, scope, horizon (1–7), date filters, upload, planning requests. | UTF-8 JSON summaries, forecasts, staffing, flags, reports, errors. | REST over HTTPS. | 400 invalid input; 401 missing/invalid/expired token; 403 role denied; 404 missing resource; 422 invalid/insufficient data; 503 service/database unavailable. |
| **I3** | C2 ↔ C3; credentials or JWT. | Token, user ID, role, authentication/authorization result. | In-process Python call. | Generic invalid-credential error; invalid token 401; authenticated wrong role 403. |
| **I4** | External file → C1; selected CSV. | File selection; no response payload. | Browser file selection; UTF-8 CSV, maximum 10 MB. | Unsupported format/oversized file rejected with explanation. |
| **I5** | C2 ↔ C4; file bytes, uploader ID, metadata. | Import batch ID and validation report with accepted/rejected counts and `{row, field, reason}` errors. | In-process Python call. | Missing headers reject whole file; invalid rows reported/excluded; file-level format/size failures rejected. |
| **I6** | C4 → C5; validated date, department, admissions, discharges, occupied beds, capacity, staff count, batch ID. | SQL rows and transaction result. | PostgreSQL over TCP; one transaction per import batch. | Constraint/connection failure rolls back the batch; it is not reported committed. |
| **I7** | C2 ↔ C5; authorized reads by scope/date and planning-setting updates. | Observation, forecast, staffing, flag, and setting rows. | PostgreSQL over TCP. | Query/database failure returns 503; previously displayed data is marked potentially outdated. |
| **I8** | C6 ↔ C5; historical observations for requested departments. | ForecastRun and ForecastValue records, including run ID, scope, dates, predictions, generation time, and model version. | PostgreSQL over TCP. | Fewer than 60 valid days prevents forecasting for that scope; failed writes mark run FAILED and preserve the previous successful forecast. |
| **I9** | C7 ↔ C5; forecast rows, thresholds, patients-per-staff ratio, and available staff. | PlanningFlag and StaffingEstimate rows. | PostgreSQL over TCP. | Missing capacity threshold may use labeled 90% default; missing/invalid staffing ratio makes estimate unavailable. Persistence failures are logged. |
| **I10** | C4 → C6; committed import batch ID and affected departments. | One-way forecast trigger; C6 creates/manages run status. | In-process Python call. | Forecast failure does not undo import; C6 records FAILED and retains previous successful forecast. |
| **I11** | C2 ↔ C6; scope (`ALL` or department) and horizon (1–7). | Run ID, status, errors, forecast results/status. | In-process Python call. | Invalid/insufficient input returns an error; C2 returns 422 for invalid/insufficient forecast input. |
| **I12** | C6 → C7; successful forecast run ID. | Planning evaluation result and number of flags created. | In-process Python call. | Planning failure is logged; forecast remains available and evaluation can be retried. |
| **I13** | C3 ↔ C5; email or user ID lookup. | User ID, password hash, role, active status. | PostgreSQL over TCP. | Unknown user/wrong password return same generic login error; database failure fails authentication closed. |

### 3.3 Data Model and CSV Contract

D1 defines these operational entities:

| Entity | Key fields and purpose |
|---|---|
| Department | `department_id` PK, `department_code`, `name`; parent for department records. |
| DailyObservation | `observation_id` PK, department FK, date, admissions, discharges, occupied beds, bed capacity, staff on shift; unique `(department_id, observation_date)`. |
| ForecastRun | `run_id` UUID PK, scope, horizon, status, generated time, model version, data-through date, error summary. |
| ForecastValue | ID PK, run and department FKs, target date, predicted admissions/occupied beds, occupancy percentage; unique `(run_id, department_id, target_date)`. |
| PlanningSetting | ID PK, department FK, capacity threshold, patients-per-staff, updated time; unique department. |
| StaffingEstimate | ID PK, run/department FKs, target date, required staff, available staff, gap. |
| PlanningFlag | ID PK, run/department FKs, target date, flag type, severity, threshold used, message. |

**D1 alignment item:** D0/D2 require C3/I13 account lookup, but the current D1 ERD still needs an explicit `User` entity: `user_id` PK, unique `email`, `password_hash`, `role`, and `active`. This is **In Progress**, not represented as already completed. No patient-level entity is included.

**Required CSV header:**

```csv
date,department,admissions,discharges,occupied_beds,bed_capacity,staff_on_shift
```

**Validation:** `date` must be valid `YYYY-MM-DD`; department must exist; admissions, discharges, occupied beds, and staff on shift must be nonnegative integers; bed capacity must be a positive integer; occupied beds cannot exceed capacity. Missing headers reject the entire file. Invalid rows are identified and excluded while valid rows may proceed. Duplicate department/date rows are rejected; existing observations are preserved if an incoming row conflicts. Valid rows are committed in one transaction; a failed transaction rolls back the batch.

### 3.4 API Endpoint Table

All endpoints except login require a valid Bearer JWT. JSON uses UTF-8.

| Method and endpoint | Inputs / purpose | Success response | Main errors / access |
|---|---|---|---|
| `POST /api/v1/auth/login` | `{email, password}` | 200: access token, token type, expiry, user ID, role. | 401 generic invalid credentials; 503 auth database unavailable. Only unauthenticated endpoint. |
| `GET /api/v1/forecasts?scope=ALL&horizon_days=7` | Retrieve latest successful forecast for `ALL` or department; horizon 1–7. | 200: run, scope, horizon, generated time, model version, forecast, flags, staffing. | 400 invalid parameters; 401; 403; 404 unknown department; 503 no successful result/database unavailable. |
| `POST /api/v1/forecasts` | Administrator request: `{scope, horizon_days}`. | 202: run ID, `QUEUED` status, submission time. | 400 invalid input; 401; 403 non-admin; 422 insufficient history; 503 unavailable. |
| `GET /api/v1/forecasts/{run_id}` | Retrieve run by UUID. | 200: run metadata, status, error summary, forecast, flags, staffing. QUEUED/RUNNING have no result arrays; FAILED includes error summary. | 400 malformed UUID; 401; 403; 404 unknown run; 503 database unavailable. |
| `GET /api/v1/planning?scope=ALL&from_date=YYYY-MM-DD&to_date=YYYY-MM-DD` | Retrieve settings, staffing estimates, and flags; inclusive date range, maximum 90 days. | 200: scope, generation time, settings, staffing, flags. | 400 invalid scope/date/range; 401; 403; 503 planning data unavailable. |
| `PUT /api/v1/planning/settings` | Administrator updates department capacity threshold and/or patients-per-staff setting. | 200: saved department settings and update time. | 400 invalid values; 401; 403 non-admin; 404 unknown department; 503 database unavailable. |
| `POST /api/v1/uploads` | Data Manager-only multipart CSV upload. | Import batch ID, status, accepted/rejected counts, row errors. | 400 unsupported format/missing headers; 401; 403 wrong role; 413 over 10 MB; 422 invalid upload/no valid rows; 503 ingestion/database failure. |
| `GET /api/v1/uploads/{batch_id}` | Retrieve upload batch status/report. | 200: batch ID, status, counts, validation errors. | 400 invalid ID; 401; 403; 404 unknown batch; 503 report unavailable. |

**API alignment item:** D2 requires batch-ID status retrieval. The team must finalize batch metadata persistence consistently with D1; C4 must not create an undocumented second operational database. The upload success status code must also be made consistent in the implementation contract.

### 3.5 Forecasting and Planning Rules

- **Forecasting (C6):** Require at least 60 valid historical days for every department in scope. Create a run and transition `QUEUED → RUNNING → SUCCESS` or `QUEUED → RUNNING → FAILED`. Generate one to seven future days. A failed/incomplete run is never returned as successful; prior successful results remain retrievable.
- **Capacity (C7):** Occupancy percentage = `(predicted occupied beds / bed capacity) × 100`. Generate a warning at or above the configured threshold and a critical flag at or above 100%. Use and label 90% only when the capacity threshold is unavailable.
- **Staffing (C7):** Required staff = `ceiling(predicted occupied beds / patients_per_staff)`. Gap = `max(0, required_staff − available_staff)`. If the ratio is missing, zero, or negative, mark the estimate unavailable; do not invent a ratio. All outputs require human review.

## 4. Technology Stack

| Layer | Choice | Justification tied to requirements/constraints |
|---|---|---|
| Frontend | React, TypeScript | Interactive dashboards, filters, labeled controls, charts and table alternatives (REQ-06, REQ-08, NFR-05); open source (CON-01). |
| Backend/API | Python, FastAPI | REST/JSON, typed request validation, and shared language for ingestion/forecasting (REQ-01–REQ-07, NFR-01–NFR-04); open source (CON-01). |
| Database | PostgreSQL | Relational keys, uniqueness, indexes, and transactional imports (NFR-07, CON-03); open source and low-cost (CON-01). |
| Data processing | pandas, NumPy | CSV parsing, preparation, and numerical operations (REQ-02, REQ-03, NFR-03). |
| Forecast/evaluation | XGBoost, scikit-learn | Proposed structured-data model and MAE/baseline evaluation (CON-06); CPU/local training controls cost (CON-01). |
| DB access/migrations | SQLAlchemy, Alembic | Structured database access and controlled schema migrations (NFR-07). |
| API validation | Pydantic | Typed validation and response serialization (REQ-01–REQ-07). |
| Packaging | Docker | Consistent local/deployment environment (NFR-09). |
| Hosting | Azure for Students | Small service tiers within available credit (CON-01, NFR-09). |
| Source/secrets | GitHub, GitHub Actions secrets | Version control and credentials outside source code (CON-05). |

A separate message broker, microservices deployment, GPU service, dedicated hardware, and premium always-on infrastructure are excluded from the initial design because their cost/complexity is not justified by the planned workload.

## 5. Known Constraints

| ID | Inherited constraint | Technical consequence: what it forces or rules out |
|---|---|---|
| CON-01 | $100 Azure for Students credit per student for 12 months; free/open-source tools required. | Use small Azure tiers, Docker, open-source libraries, local CPU training, and shut down resources between demos. Rules out paid GPU training and premium always-on services. |
| CON-02 | Restricted real hospital data requires training, institutional approval, and a data-use agreement. | Use synthetic data initially; no restricted data without required approvals. |
| CON-03 | Synthetic aggregated department-level data only; no patient identifiers. | CSV and database remain department/day level. Rules out patient-level tables, names, dates of birth, and medical record numbers. |
| CON-04 | HTTPS and authenticated RBAC for protected functions. | C2/C3 enforce permissions server-side; frontend visibility is supplemental, not authorization. |
| CON-05 | Credentials in GitHub Actions secrets; database firewall restricted to backend address. | No secrets in source, README, logs, or committed environment files; restrict database ingress. Private networking/key vault are not assumed within budget. |
| CON-06 | Forecast error compared with a baseline; staffing alerts require human review. | Display measured MAE beside baseline and label estimates. Rules out autonomous clinical decisions, automatic bed assignments, and staffing changes. |

## 6. Traceability Matrix

The matrix covers every REQ, NFR, and CON in `Requirements_Document.md` v1.1. Status values are limited to **Designed**, **In Progress**, and **Planned**. “Designed” means a design element is specified; it does not mean testing has passed. TC identifiers reference [Test_Plan.md](Test_Plan.md). All cases are planned for CS 5002 execution.

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ-01 | Email/password authentication and server-enforced role permissions. | D0 C2/C3, I2/I3/I13; D1 C5 account storage; D2 C2/C3 role authorization. | In Progress | TC-01A, TC-01B, TC-01C |
| REQ-02 | UTF-8 CSV upload with required fields and 10 MB maximum. | D0 C1/C2/C4, I2/I4/I5; D2 C4 upload validation. | Designed | TC-02A, TC-02B, TC-02C |
| REQ-03 | Accepted/rejected counts, row-level errors, and whole-file missing-header rejection. | D0 C4/I5; D2 C4 validation report and EC-12–EC-20. | Designed | TC-03A, TC-03B, TC-03C |
| REQ-04 | One-to-seven-day forecast for ALL or department scope with at least 60 valid days. | D0 C6/I8/I10/I11; D1 ForecastRun/ForecastValue and algorithm; D2 C6 lifecycle/API. | Designed | TC-04A, TC-04B, TC-04C, TC-04D |
| REQ-05 | Reject insufficient-history forecast and identify affected scope. | D0 C6/I8/I11; D1 minimum-history rule; D2 C6 validation/errors. | Designed | TC-05A, TC-05B, TC-05C |
| REQ-06 | Occupancy display and threshold capacity flags; labeled 90% default. | D0 C1/C7, I9/I12; D1 PlanningSetting/ForecastValue/PlanningFlag; D2 C7. | Designed | TC-06A, TC-06B, TC-06C |
| REQ-07 | Required/available staff and gap; no invented ratio if missing. | D0 C7/I9/I12; D1 StaffingEstimate/PlanningSetting; D2 C7/EC-27. | Designed | TC-07A, TC-07B, TC-07C |
| REQ-08 | Equivalent chart tables, labeled controls, accessible errors, no color-only meaning. | D0 C1/I1; D2 C1 dashboard/accessibility behavior. | Designed | TC-08A, TC-08B, TC-08C |
| NFR-01 | Stored-data/forecast retrieval within 3 seconds under defined workload. | D0 C2/C5, I2/I7; D1 C5 indexes; D2 C2/I7 query behavior. | Planned | TC-09A, TC-09B, TC-09C |
| NFR-02 | Seven-day forecast within 120 seconds under defined workload. | D0 C6/I8/I10/I11; D1 C6 algorithm; D2 C6 run lifecycle. | Planned | TC-10A, TC-10B, TC-10C |
| NFR-03 | CSV validation report within 30 seconds for defined sample. | D0 C4/I5/I6; D2 C4 validation pipeline. | Planned | TC-11A, TC-11B, TC-11C |
| NFR-04 | HTTPS, signed JWT within 60 minutes, server-side authorization. | D0 C2/C3, I2/I3/I13; D2 C2/C3 authentication and authorization. | Designed | TC-12A, TC-12B, TC-12C |
| NFR-05 | Keyboard-only operation of all primary dashboard tasks. | D0 C1/I1 accessibility intent; D2 C1 dashboard interaction design. | In Progress | TC-13A, TC-13B, TC-13C |
| NFR-06 | Preserve previous successful forecast; never publish failed/incomplete run as successful. | D0 C6/I8/I10/I11; D1 ForecastRun; D2 C6 state machine/failure flow. | Designed | TC-14A, TC-14B, TC-14C |
| NFR-07 | Relational keys, uniqueness, and atomic transactional imports. | D0 C4/C5, I6/I7; D1 ERD/constraints/transactions; D2 C4/C5/EC-16–EC-20. | Designed | TC-15A, TC-15B, TC-15C |
| NFR-08 | No patient-identifiable data in initial implementation. | D0 C4/C5; D1 department-level schema; D2 C4/C5 data model/logging exclusions. | Designed | TC-16A, TC-16B, TC-16C |
| NFR-09 | Containerized deployment to Azure for Students. | D0 deployment boundary; D1 stack; D2 deployment/configuration assumptions. | Planned | TC-17A, TC-17B, TC-17C |
| CON-01 | Limited budget; open-source stack and Azure for Students credit. | D0 architecture rationale; D1 stack/deployment; D2 deployment configuration. | Designed | TC-18 |
| CON-02 | Restricted real data requires approval/training/agreement. | D0 data-flow boundary; D1 synthetic dataset; D2 ingestion/data model. | Designed | TC-19 |
| CON-03 | Synthetic aggregated data only; no patient identifiers. | D0 C4/C5; D1 relational schema; D2 C4/C5 data contract. | Designed | TC-20 |
| CON-04 | HTTPS and authenticated RBAC for protected functionality. | D0 C1/C2/C3, I1/I2/I3; D2 C2/C3 authorization. | Designed | TC-12A, TC-12B, TC-12C, TC-21 |
| CON-05 | Credentials in GitHub Actions secrets; database firewall restricted to backend address. | D0 deployment/security boundary; D1 Azure/deployment stack; D2 environment configuration. | In Progress | TC-22 |
| CON-06 | Forecast error compared with baseline; staffing alerts require human review. | D0 C6/C7; D1 model evaluation/planning; D2 C7 informational alerts. | In Progress | TC-04D, TC-23 |

**Traceability completeness:** All 23 requirement/constraint IDs have a named D0/D1/D2 design reference; no row is left blank or marked ORPHANED.

**Open alignment and verification work:**
1. Add the `User` entity to the D1 ERD to align with C3/I13.
2. Verify keyboard-only completion and screen-reader behavior for primary tasks.
3. Measure the 3-second, 120-second, and 30-second performance targets.
4. Demonstrate GitHub Actions secret use and database firewall restriction.
5. Measure MAE against a baseline and verify human-review labels.
6. Finalize upload-batch status persistence and the upload success status code consistently across D1/D2 and the API.

## 7. Advisor Review Record

**Review date:** November 30, 2026  
**Reviewer:** Dr. Yu Zhao  
**Review format:** Written feedback on requirements and technical-design documents  
**Outcome:** Revised baseline approved by advisor.

**Topics and feedback:** The advisor found the documents generally clear, specific, and testable. The advisor considered nine Must Have requirements reasonable and achievable, but noted the original set contained three functional and six non-functional requirements. The advisor recommended revisiting functional priorities from the user-story perspective.

**Changes made:** The Must set was retained and rebalanced to five functional Must requirements (REQ-01, REQ-02, REQ-03, REQ-04, REQ-06) and four non-functional Must requirements (NFR-04, NFR-06, NFR-07, NFR-08). The technical specification was aligned to that baseline, with explicit interface contracts, role enforcement, traceability, and measurable verification targets.

**Approval:** Dr. Yu Zhao approved the revised baseline.
