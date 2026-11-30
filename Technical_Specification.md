# CareFlow Technical Specification

**Version:** 1.3  
**Date:** November 30, 2026  
**Team:** Vaishnavi Koduri, Nurik Najmiddinov, Gunnar Heiert  
**Advisor:** Dr. Yu Zhao  
**Requirements Baseline:** Requirements Document v1.2  
**Status:** Approved by the project team and advisor

## Document History

| Version | Date | Description |
|---|---|---|
| 0.1 | November 27, 2026 | Initial architecture and database design. |
| 0.2 | November 27, 2026 | Added component responsibilities, interfaces, authentication, ingestion, and error handling. |
| 1.0 | November 27, 2026 | Initial team approved technical specification. |
| 1.1 | November 29, 2026 | Added detailed role access, API behavior, and technology decisions. |
| 1.2 | November 30, 2026 | Revised design and traceability to address advisor feedback. |
| 1.3 | November 30, 2026 | Recorded final approval and aligned the specification with Requirements Document v1.2. |

## 1. Purpose and System Overview

This document describes the technical design of CareFlow. It defines the architecture, component boundaries, interfaces, data model, API behavior, technology stack, deployment approach, constraints, and requirements traceability.

CareFlow is a hospital operations and resource planning dashboard. It processes synthetic, aggregated daily operational data for Emergency, Medical-Surgical, and ICU departments. It displays current operational information, forecasts admissions and occupied beds for up to seven days, identifies potential capacity problems, and estimates staffing requirements.

The system supports human planning and decision-making. It does not process patient level clinical records or make autonomous clinical or staffing decisions.

## 2. System Architecture

### 2.1 Architecture Pattern

CareFlow uses a layered client-server architecture with a modular monolithic backend and a data processing pipeline.

The browser dashboard communicates with the Backend API over HTTPS. The backend authenticates users, enforces permissions, validates requests, and coordinates the internal components. PostgreSQL stores operational observations, user accounts, forecasts, planning settings, staffing estimates, and capacity flags.

The backend is logically divided into seven components. These components share one application deployment rather than running as independently deployed microservices.

A modular monolith was selected because the project has a three person team, a limited student cloud budget, and a relatively small expected workload. It also reduces deployment and operational complexity while preserving clear component responsibilities.

### 2.2 Components

| ID | Component | Responsibility | Owner |
|---|---|---|---|
| C1 | Web Dashboard | Displays operational summaries, forecasts, staffing estimates, flags, upload results, and accessible tables. | Vaishnavi Koduri |
| C2 | Backend API | Validates requests, checks permissions, coordinates components, and returns responses. | Vaishnavi Koduri |
| C3 | Authentication Module | Verifies credentials, issues and validates JWTs, and enforces role permissions. | Nurik Najmiddinov |
| C4 | Data Ingestion | Receives CSV files, validates rows, and imports valid records. | Nurik Najmiddinov |
| C5 | Operations Database | Stores users, observations, forecasts, planning settings, estimates, and flags. | Nurik Najmiddinov |
| C6 | Forecasting Service | Generates admissions and occupied bed forecasts. | Nurik Najmiddinov |
| C7 | Planning and Alerts | Evaluates capacity thresholds and calculates staffing estimates and gaps. | Vaishnavi Koduri |

### 2.3 Deployment Model

The planned deployment contains:

- React and TypeScript web dashboard.
- Python and FastAPI backend.
- PostgreSQL database.
- Forecasting and planning functionality within the backend application.
- Docker containers for repeatable deployment.
- Azure for Students as the planned cloud environment.
- GitHub Actions for automated build and deployment workflows where supported by the project budget.

The system can also run locally for development and testing. Cloud resources must remain within the project's $100 Azure for Students credit.

### 2.4 Data Flow

**Authentication and dashboard access**

1. A user opens the dashboard.
2. The dashboard displays the login page if the user has no valid session.
3. The user submits email and password through C2.
4. C3 retrieves the user record from C5 and verifies the password.
5. C3 issues a signed JWT when authentication succeeds.
6. The dashboard includes the token with protected API requests.
7. C2 asks C3 to validate the token and authorize the requested operation.
8. C2 retrieves the requested data from the appropriate component.
9. The dashboard displays the returned information.

**CSV ingestion and forecast generation**

1. An authorized Data Manager selects a CSV file.
2. C1 sends the file to C2 using multipart form data.
3. C2 verifies the user's identity and Data Manager permission.
4. C4 validates the file type, size, headers, and individual rows.
5. C4 returns a validation report identifying accepted and rejected rows.
6. Valid rows are written to C5 using a database transaction.
7. After a successful import, C6 is triggered through I10.
8. C6 checks historical data availability and generates forecasts.
9. C6 stores forecast results and updates the forecast run status.
10. C7 evaluates capacity thresholds and staffing settings.
11. C2 makes the results available to C1 for display.

A successful import remains committed if the subsequent forecast fails. A failed forecast does not replace the most recent successful forecast.

## 3. Component Specifications

### 3.1 C1: Web Dashboard

**Inputs:** User credentials, selected department, date range, forecast horizon, and CSV file.

**Outputs:** Operational summaries, forecast charts and tables, capacity flags, staffing estimates, upload validation reports, and error messages.

**Communication:** HTTPS requests to C2 using JSON. CSV files use multipart form data.

**Behavior:** The dashboard provides hospital wide and department views. It displays stored forecast results, loading states, validation results, and errors. Every chart has an equivalent data table. Primary tasks support keyboard navigation.

**Errors:** Expired sessions require login again. Network and server errors are presented through accessible messages. The dashboard must not display incomplete results as successful.

### 3.2 C2: Backend API

**Inputs:** HTTPS requests, JWT access tokens, JSON request bodies, query parameters, and CSV uploads.

**Outputs:** JSON responses containing requested information, processing status, or standardized errors.

**Responsibilities:** Validate inputs, verify tokens through C3, enforce backend role permissions, coordinate C4 through C7, and return consistent responses.

**Errors:** Invalid input returns 400, missing or invalid authentication returns 401, insufficient permissions return 403, missing resources return 404, oversized uploads return 413, invalid operational data return 422, and unavailable services return 503. Unexpected errors return 500 with a request identifier.

### 3.3 C3: Authentication Module

**Inputs:** Email, password, JWT, and requested operation.

**Outputs:** Authentication result, signed JWT, user identity, role, and authorization result.

**Behavior:** C3 verifies credentials against the stored password hash. It issues signed access tokens that expire within 60 minutes. It checks permissions on the backend for protected operations.

**Errors:** Invalid credentials return a generic login error. Missing, invalid, or expired tokens are rejected. Unauthorized roles cannot access protected operations.

### 3.4 C4: Data Ingestion

**Inputs:** UTF-8 CSV file with the required headers and a maximum size of 10 MB.

**Required fields:** `date`, `department`, `admissions`, `discharges`, `occupied_beds`, `bed_capacity`, and `staff_on_shift`.

**Outputs:** Import batch identifier, accepted row count, rejected row count, and errors containing row number, field, and reason.

**Behavior:** C4 checks the file format and headers, validates individual rows, and passes valid observations to C5. Missing required headers reject the file. Invalid rows are reported and excluded from the import. Duplicate department and date records must not be silently combined.

**Errors:** Invalid files and rows produce validation errors. Database failures roll back the affected transaction. A forecast failure after a successful import does not undo the import.

### 3.5 C5: Operations Database

**Inputs:** User records, operational observations, forecast results, planning settings, staffing estimates, and capacity flags.

**Outputs:** Stored records and query results requested by other components.

**Database:** PostgreSQL with SQLAlchemy and Alembic for database access and schema migrations.

**Integrity:** Primary keys, foreign keys, unique constraints, and transactions protect data consistency. Department and date observations must not be duplicated.

### 3.6 C6: Forecasting Service

**Inputs:** Historical operational observations, department scope, and forecast horizon.

**Outputs:** Forecast run identifier, processing status, predicted admissions, predicted occupied beds, generation time, and model information.

**Behavior:** C6 requires at least 60 valid historical days for the requested scope. It generates predictions for up to seven future days. Forecast runs follow QUEUED, RUNNING, and either SUCCESS or FAILED. The service stores successful results and preserves the previous successful forecast if a new run fails.

**Evaluation:** Forecast performance is compared with a baseline using Mean Absolute Error (MAE). Forecasts are presented as estimates rather than guaranteed outcomes.

### 3.7 C7: Planning and Alerts

**Inputs:** Forecast run results, department capacity, planning settings, and available staff counts.

**Outputs:** Capacity flags, staffing estimates, staffing gaps, and configuration warnings.

**Behavior:** C7 compares predicted occupied beds with the configured capacity threshold. The default threshold is 90%. It calculates staffing estimates using configured patients per staff assumptions.

**Errors:** If a required staffing setting is missing, the estimate is marked unavailable and a configuration warning is displayed. C7 failure does not invalidate a successful forecast. Planning results can be reevaluated during a later run.

## 4. Data Design

### 4.1 Database Entities

| Entity | Purpose | Important Data |
|---|---|---|
| Department | Represents a supported hospital department. | Department identifier, name, capacity information. |
| DailyObservation | Stores aggregated daily operational data. | Date, department, admissions, discharges, occupied beds, bed capacity, staff on shift. |
| ForecastRun | Tracks one forecast execution. | Run ID, scope, status, generated time, model name. |
| ForecastValue | Stores individual forecast values. | Run ID, target date, predicted admissions, predicted occupied beds. |
| PlanningSetting | Stores department planning assumptions. | Capacity threshold, patients per staff ratio. |
| StaffingEstimate | Stores calculated staffing information. | Department, target date, estimated staff, available staff, staffing gap. |
| PlanningFlag | Stores capacity warnings and planning flags. | Department, target date, flag type, threshold information. |
| User | Stores application account information. | User ID, email, password hash, role. |

The database stores aggregated operational information only. Patient names, dates of birth, medical record numbers, and other patient identifiers are excluded.

### 4.2 Relationships and Integrity

A Department can have multiple DailyObservation records, ForecastValue records, PlanningSetting records, StaffingEstimate records, and PlanningFlag records. A ForecastRun can have multiple ForecastValue records. Each ForecastValue belongs to one ForecastRun. User records identify the account and role used for authorization.

Database constraints prevent duplicate department and date observations. Foreign keys preserve relationships between records. Transactions prevent partial commits when an import or database operation fails.

### 4.3 Forecast Run Lifecycle

| State | Meaning |
|---|---|
| QUEUED | Forecast request has been accepted and is waiting to run. |
| RUNNING | Forecast generation is in progress. |
| SUCCESS | Forecast values were generated and stored successfully. |
| FAILED | Forecast generation or storage failed. |

A failed run must not be displayed as a successful forecast. The most recent successful forecast remains available when a later run fails.

## 5. Interface Specifications

The interface identifiers below follow the D0 architecture.

| Interface | Source and Destination | Input | Output and Format | Protocol and Error Behavior |
|---|---|---|---|---|
| I1 | User to C1 | User actions and selections | Dashboard content | Browser interaction. |
| I2 | C1 to C2 | Credentials, filters, requests, CSV file | JSON response or upload result | REST over HTTPS; JSON UTF-8 and multipart form data. Uses 400, 401, 403, 413, 422, 500, and 503 as applicable. |
| I3 | C2 to C3 | Credentials, JWT, requested operation | Authentication and authorization result | Internal function call; invalid credentials or tokens are rejected. |
| I4 | External data source to C1 | CSV file | UTF-8 CSV with required headers | File transfer; maximum 10 MB. |
| I5 | C2 to C4 | Validated upload request and file content | Import result and validation report | Internal function call; malformed data returns validation errors. |
| I6 | C4 to C5 | Validated operational records | Transaction result | PostgreSQL SQL transaction; database failure rolls back the affected transaction. |
| I7 | C2 to C5 | Read query, scope, and date range | Operational records and stored results | SQL query; unavailable database returns a service error. |
| I8 | C6 to C5 | Historical data query and forecast values | Forecast records and run status | SQL read and write; failed writes mark the run FAILED and preserve the previous successful forecast. |
| I9 | C7 to C5 | Forecast results and planning settings | Capacity flags and staffing estimates | SQL read and write; missing settings use the defined default threshold where applicable and generate configuration warnings for missing staffing ratios. |
| I10 | C4 to C6 | Successful import batch and affected departments | Forecast initiation | Internal function call after successful data commit. |
| I11 | C2 to C6 | Scope and forecast horizon | Run ID, status, generation time, and data errors | Internal function call; insufficient history returns a data error. |
| I12 | C6 to C7 | Successful forecast run identifier and results | Planning flags and staffing estimates | Internal function call; planning failure does not invalidate forecast results. |
| I13 | C3 to C5 | User email and account lookup | User ID, password hash, and role | SQL query; unknown user and incorrect password produce the same login error. |

### 5.1 Data and Timing Expectations

- CSV files use UTF-8 encoding and include a header row.
- The maximum upload size is 10 MB.
- Forecast requests support a horizon of up to seven days.
- Forecast generation requires at least 60 valid historical days.
- The default capacity threshold is 90%.
- The D0 timing targets are validation within 30 seconds, updated forecasts and flags within two minutes after upload, stored results displayed within three seconds, and a new forecast completed within two minutes.

## 6. REST API Specification

The API uses versioned REST endpoints under `/api/v1`. Browser communication uses HTTPS. JSON is the standard request and response format except for file uploads.

| Method and Endpoint | Purpose | Access |
|---|---|---|
| POST `/api/v1/auth/login` | Authenticate user and issue JWT. | Public login |
| POST `/api/v1/auth/logout` | End the current application session. | Authenticated |
| GET `/api/v1/users/me` | Retrieve current user identity and role. | Authenticated |
| GET `/api/v1/dashboard` | Retrieve dashboard summary information. | Authenticated roles |
| GET `/api/v1/operations` | Retrieve operational information by scope and date range. | Authenticated roles |
| POST `/api/v1/uploads` | Upload and validate a CSV file. | Data Manager |
| GET `/api/v1/uploads/{batch_id}` | Retrieve upload batch status and validation results. | Authorized roles |
| POST `/api/v1/forecasts` | Start a forecast for a scope and horizon. | Authorized roles |
| GET `/api/v1/forecasts/{run_id}` | Retrieve forecast run status and results. | Authenticated roles |
| GET `/api/v1/planning` | Retrieve capacity flags and staffing estimates. | Authenticated roles |
| GET `/api/v1/settings` | Retrieve planning settings. | Authorized roles |
| PUT `/api/v1/settings` | Update permitted planning settings. | Administrator |

The exact role permissions for each protected endpoint follow the approved D2 role access matrix. The Data Manager role is required for CSV uploads. Permissions are enforced by C2 and C3 on the backend, even when the frontend hides an unavailable action.

### 6.1 Standard Error Response

API errors use a consistent JSON structure containing an error code, human readable message, optional field or row details, and request identifier. Error responses must not expose passwords, tokens, database credentials, or internal stack traces.

## 7. Authentication and Authorization

CareFlow uses email and password authentication. Passwords are stored as secure hashes and never as plaintext. Successful login produces a signed JWT with an expiration no later than 60 minutes after issue.

Every protected API request must include a valid token. C2 verifies the token through C3 and checks the user's role before executing the operation. Backend authorization is mandatory. Frontend restrictions are only a user interface convenience and do not replace backend checks.

The application roles are:

- **Administrator:** Reviews hospital wide operational information and manages permitted planning settings.
- **Bed Manager:** Reviews department occupancy, forecasts, and capacity information.
- **Charge Nurse:** Reviews department staffing estimates and possible staffing gaps.
- **Data Manager:** Uploads and validates operational CSV files.

Unauthorized operations return HTTP 403. Missing, invalid, or expired authentication returns HTTP 401.

## 8. Technology Stack

| Technology | Purpose | Design Reason |
|---|---|---|
| React | Web interface | Component based dashboard development. |
| TypeScript | Frontend language | Type checking for dashboard data and interactions. |
| Python | Backend and data processing | Supports API development and data analysis. |
| FastAPI | Backend API framework | Provides structured REST endpoints and request validation. |
| PostgreSQL | Relational database | Supports structured operational records and relational integrity. |
| SQLAlchemy | Database access | Provides Python database models and queries. |
| Alembic | Schema migrations | Tracks database schema changes. |
| pandas | Data processing | Supports CSV processing and tabular operations. |
| NumPy | Numerical processing | Supports forecasting calculations. |
| scikit-learn and XGBoost | Forecasting experiments | Provide model training and evaluation options. |
| Pydantic | Data validation | Validates API and application data structures. |
| Plotly.js | Data visualization | Displays operational trends and forecasts. |
| Docker | Application packaging | Supports repeatable development and deployment. |
| Azure for Students | Planned cloud hosting | Fits the student project deployment environment. |
| GitHub Actions | Build and deployment automation | Supports repository based automation. |

Technology choices support the project requirements while respecting CON-01. The design does not require paid GPU training or premium always on infrastructure.

## 9. Constraints and Design Decisions

| Constraint | Technical Response | Consequence |
|---|---|---|
| CON-01: $100 Azure credit for 12 months | Use small Azure resources, free tools, and local training. | Deployment and workload must remain within the student budget. |
| CON-02: Approval required for restricted hospital data | Use synthetic data for the initial system. | Real hospital data cannot be introduced without required approvals. |
| CON-03: Aggregated data only | Store department and date level observations. | No patient level records or identifiers. |
| CON-04: HTTPS and role based access | Secure API communication and enforce authorization in C2 and C3. | Frontend only access restrictions are insufficient. |
| CON-05: Secure credentials and database access | Store credentials in GitHub Actions secrets and restrict database firewall access to the backend. | Secrets must not be committed to the repository. |
| CON-06: Human review and forecast evaluation | Compare forecasts with a baseline and label planning outputs as estimates. | The system does not make autonomous staffing or clinical decisions. |

The selected modular monolith avoids the deployment overhead of microservices. Forecast results are stored and served to the dashboard rather than recalculated for every page view. Rule based capacity flags are used because they are explainable and suitable for the project's scope. A relational database was selected to preserve consistency between observations, forecasts, settings, and user records.

## 10. Error and Failure Handling

| Failure | Expected Behavior |
|---|---|
| Invalid CSV header | Reject the file and identify missing required fields. |
| Invalid CSV row | Reject the row and report its row number, field, and reason. |
| File exceeds 10 MB | Reject the upload. |
| Duplicate department and date | Prevent duplicate storage through validation and database constraints. |
| Database transaction failure | Roll back the affected transaction. |
| Insufficient forecast history | Do not publish a new successful forecast and return an insufficient data error. |
| Forecast processing failure | Mark the run FAILED and preserve the previous successful forecast. |
| Forecast database write failure | Mark the run FAILED and preserve the previous successful forecast. |
| Planning calculation failure | Keep valid forecast results available and reevaluate planning information later. |
| Missing staffing setting | Mark the staffing estimate unavailable and show a configuration warning. |
| Expired or invalid JWT | Return HTTP 401. |
| Insufficient role permission | Return HTTP 403. |
| Database or required service unavailable | Return HTTP 503 without presenting incomplete data as successful. |

Logs may contain request identifiers and technical error information. Passwords, access tokens, database credentials, and patient identifiable information must not be logged.

## 11. Requirements Traceability

The following matrix connects every requirement and constraint to the design elements that implement or address it. Status describes design coverage, not proof that implementation or testing is complete.

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ-01 | Authentication and role based access | D0 C2, C3; D1 User; D2 RBAC | Designed | TC-01 |
| REQ-02 | CSV format and size validation | D0 C1, C2, C4; D2 upload flow | Designed | TC-02 |
| REQ-03 | Upload validation report | D0 I5; D1 DailyObservation; D2 ingestion flow | Designed | TC-03 |
| REQ-04 | Seven day admissions and occupancy forecasts | D0 C6; D1 ForecastRun, ForecastValue; D2 forecast flow | Designed | TC-04 |
| REQ-05 | Insufficient history rejection | D0 I11; D1 ForecastRun; D2 forecast behavior | Designed | TC-05 |
| REQ-06 | Occupancy display and capacity flags | D0 C1, C7; D1 PlanningFlag; D2 dashboard | Designed | TC-06 |
| REQ-07 | Staffing estimates and gaps | D0 C7; D1 PlanningSetting, StaffingEstimate; D2 planning flow | Designed | TC-07 |
| REQ-08 | Accessible dashboard alternatives | D0 C1; D2 dashboard | Designed | TC-08 |
| NFR-01 | Stored result response time | D0 C1, C2, C5; D2 API design | Designed | TC-09 |
| NFR-02 | Forecast completion time | D0 C6; D1 ForecastRun; D2 forecast flow | Designed | TC-10 |
| NFR-03 | CSV validation completion time | D0 C4; D2 ingestion flow | Designed | TC-11 |
| NFR-04 | HTTPS, JWT, password security, backend authorization | D0 C2, C3; D1 User; D2 RBAC | Designed | TC-12 |
| NFR-05 | Keyboard accessibility and chart alternatives | D0 C1; D2 dashboard | Designed | TC-13 |
| NFR-06 | Preserve previous successful forecast | D0 C6; D1 ForecastRun, ForecastValue; D2 failure handling | Designed | TC-14 |
| NFR-07 | Database integrity and transactions | D0 C5; D1 relational schema; D2 ingestion flow | Designed | TC-15 |
| NFR-08 | Exclude patient identifiers | D0 C4, C5; D1 data model; D2 CSV contract | Designed | TC-16 |
| NFR-09 | Containerized deployment and health checks | D0 deployment model; D2 deployment design | Designed | TC-17 |
| CON-01 | Limited student cloud budget | D0 architecture decision; D2 technology choices | Designed | TC-18 |
| CON-02 | Approval required for restricted hospital data | D0 external data assumptions; D2 data scope | Designed | TC-19 |
| CON-03 | Synthetic aggregated data only | D0 C4, C5; D1 DailyObservation | Designed | TC-20 |
| CON-04 | HTTPS and role based access | D0 C2, C3; D2 security design | Designed | TC-21 |
| CON-05 | Secure credentials and restricted database access | D0 deployment model; D2 security design | Designed | TC-22 |
| CON-06 | Human review and forecast evaluation | D0 C6, C7; D1 forecast and planning entities; D2 dashboard | Designed | TC-23 |

### 11.1 Verification Test Cases

| Test Case | Verification |
|---|---|
| TC-01 | Test login success and failure. Verify each role can access only permitted backend operations. |
| TC-02 | Upload valid, oversized, malformed, and missing header CSV files. |
| TC-03 | Upload valid and invalid rows. Verify accepted and rejected counts and row level error details. |
| TC-04 | Generate hospital wide and department forecasts for up to seven days using at least 60 valid historical days. |
| TC-05 | Request a forecast with fewer than 60 valid days and verify that no new successful forecast is published. |
| TC-06 | Test occupancy below, at, and above 90% and verify capacity flags. |
| TC-07 | Compare staffing estimates with independently calculated values and test missing settings. |
| TC-08 | Inspect every chart alternative and complete primary tasks using keyboard navigation and assistive technology. |
| TC-09 | Measure dashboard and stored result response times under the defined workload. |
| TC-10 | Measure forecast execution time under the defined workload. |
| TC-11 | Measure CSV validation time using the defined 90 day sample file. |
| TC-12 | Test HTTPS, token expiration, invalid tokens, password storage, and backend authorization. |
| TC-13 | Verify keyboard access and equivalent tables for all charts. |
| TC-14 | Simulate forecast processing and database write failures and verify preservation of the previous successful forecast. |
| TC-15 | Test duplicate observations, foreign key restrictions, and transaction rollback. |
| TC-16 | Inspect the CSV contract, schema, test data, and logs for patient identifiers. |
| TC-17 | Deploy using the documented container configuration and verify application health checks. |
| TC-18 | Review selected cloud resources and estimated usage against the available student credit. |
| TC-19 | Verify that the initial data source is synthetic and that restricted real data is not used without approval. |
| TC-20 | Inspect the data model and sample dataset to verify department and date level aggregation. |
| TC-21 | Test protected endpoints using missing tokens, invalid tokens, and unauthorized roles. |
| TC-22 | Inspect repository secrets configuration and database firewall restrictions. |
| TC-23 | Verify forecast error evaluation and confirm that planning outputs require human review. |

## 12. Review and Approval

The project team and advisor approved the technical direction and revised project baseline.

The advisor's feedback emphasized that essential functionality should be prioritized from the perspective of complete user stories, rather than treating individual requirements as isolated tasks. The revised design supports the essential user goals through authentication, CSV upload and validation, forecasting, occupancy monitoring, staffing estimates, and accessible dashboard information.

The approved authorization design restricts CSV uploads to the Data Manager role. This permission is enforced and tested by the backend rather than relying only on frontend visibility.

| Reviewer | Review Result | Date |
|---|---|---|
| Vaishnavi Koduri | Approved | November 30, 2026 |
| Nurik Najmiddinov | Approved | November 30, 2026 |
| Gunnar Heiert | Approved | November 30, 2026 |
| Dr. Yu Zhao | Approved | November 30, 2026 |

## 13. Design Maintenance

Changes to component responsibilities, interfaces, data structures, API behavior, technology choices, or requirements must be reflected in the relevant design documents. Changes that affect approved scope or priorities must be reviewed by the project team and advisor. The traceability matrix must be updated whenever a requirement or its design implementation changes.
