# CareFlow
# Technical Specification

**Team Members:** Vaishnavi Koduri, Nurik Najmiddinov, Gunnar Heiert  
**Advisor:** Dr. Yu Zhao  
**Version:** 1.2  
**Date:** November 30, 2026  
**Requirements Baseline:** Requirements Document v1.1  

---

## 1. Document Control and Purpose

### 1.1 Version History

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | November 27, 2026 | CareFlow Team | Initial technical specification based on D0 and D1. |
| 0.2 | November 27, 2026 | CareFlow Team | Added D2 component responsibilities, role behavior, interfaces, upload rules, endpoints, and edge cases. |
| 1.0 | November 27, 2026 | CareFlow Team | Established the initial team-reviewed technical baseline. |
| 1.1 | November 29, 2026 | CareFlow Team | Added D2 figure references, technology-to-requirement mapping, the User entity, and Data Manager-only CSV upload permissions. |
| 1.2 | November 30, 2026 | CareFlow Team | Updated the requirements baseline to v1.1, aligned technical behavior with revised priorities, clarified measurable verification, and expanded traceability. |

### 1.2 Purpose

This document describes the technical architecture and implementation behavior of CareFlow. It defines the system components, their responsibilities, interfaces, data formats, API endpoints, error behavior, technology choices, constraints, and traceability to the requirements.

This specification is based on:

- Design D0 — High-Level System Architecture.
- Design D1 — Detailed Database, Forecasting, and Planning Design.
- Design D2 — Detailed Dashboard, Backend API, Authentication, Data Ingestion, and Edge-Case Design.
- Requirements Document v1.1.

Requirements Document v1.1 is the current requirements baseline. Changes to requirements must be reflected in the affected technical sections and traceability rows.

## 2. System Architecture

### 2.1 Architecture Overview

CareFlow uses a layered client-server architecture with a data-ingestion and forecasting pipeline. The initial implementation uses a modular monolithic backend rather than independently deployed microservices.

The browser dashboard communicates with the Backend API through HTTPS. The Backend API validates requests, checks authorization, and coordinates authentication, data ingestion, database operations, forecasting, and planning functions.

The Operations Database is the persistent source of truth for operational observations, user accounts, forecast runs, forecast values, planning settings, staffing estimates, and planning flags.

The architecture contains seven logical components:

| Component | Name | Responsibility | Design Source |
|---|---|---|---|
| C1 | Web Dashboard | Displays operational summaries, forecasts, staffing estimates, alerts, upload results, and accessible data tables. | D0, D2 |
| C2 | Backend API | Receives dashboard requests, validates them, checks authorization, and routes them to internal components. | D0, D2 |
| C3 | Authentication Module | Verifies credentials, validates JWTs, and evaluates role-based permissions. | D0, D2 |
| C4 | Data Ingestion | Receives CSV files, validates their contents, and imports valid records into the database. | D0, D2 |
| C5 | Operations Database | Stores operational observations, user accounts, forecast data, and planning information. | D0, D1 |
| C6 | Forecasting Service | Generates admissions and occupied-bed forecasts for up to seven days. | D0, D1 |
| C7 | Planning and Alerts | Evaluates forecast results and generates capacity flags and staffing estimates. | D0, D1 |

### 2.2 Architecture Diagram References

The following diagrams are part of the CareFlow design documentation and should be maintained with the project source files.

| Diagram | Repository File or Source | Purpose |
|---|---|---|
| D0 Block Diagram | `Design_Diagrams/D0_Block_Diagram.png` | Shows the seven system components and their interfaces. |
| D0 Data Flow | `Design_Diagrams/D0_Data_Flow.png` | Shows how information moves through the system. |
| D1 Entity Relationship Diagram | `Design_Diagrams/D1_ERD_1.png` | Shows the relational database entities and relationships. |
| D2 Figure 1 — Overall Architecture | `Design_Diagrams/Figure1_System_Architecture.png` | Shows the overall architecture and numbered interfaces. |
| D2 Figure 2 — Dashboard Mockup | `Design_Diagrams/Figure2_Dashboard_Mockup.png` | Shows the proposed dashboard layout. |
| D2 Figure 3 — Authentication Flow | `Design_Diagrams/Figure3_Authentication_RBAC_Flow.png` | Shows login, JWT verification, authorization, and role access. |
| D2 Figure 4 — CSV Upload Flow | `Design_Diagrams/Figure4_CSV_Ingestion_Error_Flow.png` | Shows CSV validation, transaction handling, and forecast triggering. |
| D2 Figure 5 — Forecast State Machine | `Design_Diagrams/Figure5_ForecastRun_State_Machine.png` | Shows QUEUED, RUNNING, SUCCESS, and FAILED states. |
| D2 Figure 6 — Component Interaction | `Design_Diagrams/Figure6_Component_Interaction_Data_Ownership.png` | Shows component interactions and data ownership. |

### 2.3 Deployment Model

The initial deployment consists of:

1. A browser-based React dashboard.
2. A Python/FastAPI backend application.
3. A PostgreSQL relational database.
4. Forecasting and planning modules running as part of the backend application.
5. Docker containers used to package the application services.
6. The selected Azure for Students environment for deployment.

The backend is logically separated into components but is deployed as a modular application. This approach reduces hosting complexity and cost while preserving clear responsibilities between components.

### 2.4 Main Data Flow

1. A user opens the CareFlow dashboard.
2. C1 displays the login page if the user is not authenticated.
3. C1 sends login information to C2.
4. C2 requests authentication from C3.
5. C3 retrieves account information from C5 and verifies the password.
6. C3 issues a signed JWT after successful authentication.
7. C1 uses the authenticated session to request operational information.
8. C2 verifies the token and checks the user's permissions through C3.
9. C2 retrieves information from C5 or routes the request to the appropriate component.
10. C1 displays operational summaries, forecasts, staffing estimates, and planning flags.
11. An authorized Data Manager submits a CSV file through C1 and C2.
12. C4 validates the file and commits valid observations to C5.
13. After a successful import commit, C4 triggers C6.
14. C6 creates a ForecastRun and generates forecast values.
15. C7 evaluates successful forecast results and produces capacity flags and staffing estimates.
16. C1 retrieves and displays the results through C2.

A successful data import is not undone if a subsequent forecast fails.

## 3. Component Specifications

### 3.1 C1 — Web Dashboard

**Purpose:** Provides the browser interface through which users interact with CareFlow.

**Responsibilities:**

- Display current operational information.
- Display admissions and bed-occupancy forecasts for up to seven days.
- Allow hospital-wide or department-specific selection.
- Display staffing estimates and possible shortages.
- Allow authorized Data Managers to upload CSV files.
- Display upload-validation results.
- Display forecast status and system errors.
- Provide accessible equivalents for charts and visual information.

**Communication:** C1 communicates with C2 through I2. It does not communicate directly with the database.

**Main frontend data objects:**

| Object | Attributes | Purpose |
|---|---|---|
| UserSession | access_token, user_role, expires_at | Represents the current authenticated session. |
| DashboardFilter | scope, from_date, to_date | Stores selected dashboard filters. |
| ForecastView | run_id, forecast_dates, forecast_values, generated_at | Holds forecast information for display. |
| OperationsView | department, admissions, discharges, occupied_beds, bed_capacity | Holds operational summary information. |
| UploadView | filename, upload_status, rows_accepted, rows_rejected | Holds CSV upload results. |
| ErrorView | error_code, message, request_id | Holds user-visible error information. |

These objects represent temporary frontend state and do not create additional persistent database entities.

**Behavior:**

1. C1 checks whether a valid authentication session is available.
2. If the user is not authenticated, C1 displays the login page.
3. After successful authentication, C1 loads the dashboard.
4. C1 requests operational information through C2.
5. The user selects a department or hospital-wide scope.
6. C1 submits the selected filters to C2.
7. C1 displays results using KPI cards, charts, and equivalent data tables.
8. If the user uploads a CSV, C1 checks the file type and size before submission.
9. C1 submits the file through C2 and displays the returned validation report.
10. If an error occurs, C1 displays an accessible message and an appropriate retry or correction option.

**Error handling:**

- Invalid inputs are displayed next to the relevant field.
- Expired sessions return the user to the login page.
- Temporary network failures display a retry option.
- Previously retrieved information may remain visible during a temporary failure, with an indication that it may be outdated.
- Errors must be accessible to users relying on assistive technology.

### 3.2 C2 — Backend API

**Purpose:** Acts as the central communication layer between C1 and the internal CareFlow components.

**Responsibilities:**

- Receive HTTPS requests from C1.
- Validate request parameters and data formats.
- Verify authentication and authorization through C3.
- Route requests to C4, C5, C6, or C7.
- Format results into standardized JSON responses.
- Assign or propagate request identifiers.
- Log unexpected errors without exposing sensitive information.

**Technology:** Python and FastAPI.

**Request behavior:**

1. C2 receives an HTTPS request from C1.
2. C2 identifies the endpoint and HTTP method.
3. C2 validates request parameters and data formats.
4. C2 extracts the authorization token when required.
5. C2 sends the token to C3 for authentication and authorization verification.
6. If authentication fails, C2 returns HTTP 401.
7. If authorization fails, C2 returns HTTP 403.
8. If the request is valid, C2 routes it to the appropriate internal component.
9. C2 receives the result and formats it into a standardized JSON response.
10. C2 returns the response to C1.

**Error behavior:**

| Condition | HTTP Status | Behavior |
|---|---:|---|
| Invalid request parameters | 400 | Return a validation error. |
| Missing or invalid authentication | 401 | Reject the request. |
| Insufficient permissions | 403 | Reject the request. |
| Requested resource not found | 404 | Return a not-found error. |
| Uploaded file exceeds maximum size | 413 | Reject the upload. |
| Invalid or insufficient operational data | 422 | Return a data-validation error. |
| Rate limit exceeded, if enabled | 429 | Reject or defer the request. |
| Unexpected internal error | 500 | Return a standardized server error. |
| Required service or database unavailable | 503 | Return a service-unavailable error. |

If C5 or another required dependency becomes unavailable, C2 returns HTTP 503 rather than returning incomplete or misleading information.

Unexpected exceptions are logged with a request identifier. Passwords and access tokens must not be written to logs.

### 3.3 C3 — Authentication Module

**Purpose:** Verifies the identity and access permissions of CareFlow users.

**Supported roles:**

1. Administrator
2. Bed Manager
3. Charge Nurse
4. Data Manager

**Technology:** Signed JSON Web Tokens (JWTs), with an expiration of no more than 60 minutes.

**Login behavior:**

1. C3 receives login credentials from C2.
2. C3 checks that the email and password fields are present.
3. C3 retrieves the corresponding user account from C5.
4. C3 checks whether the account exists and is active.
5. C3 verifies the submitted password against the stored password hash.
6. If credentials are invalid, C3 returns a generic authentication error.
7. If credentials are valid, C3 generates a signed JWT.
8. The token includes the user ID, assigned role, and expiration information.
9. C3 returns the token and associated user information to C2.

**Protected-request behavior:**

1. C2 receives a protected request.
2. C2 sends the token to C3.
3. C3 verifies the token signature and expiration.
4. C3 checks the user's role against the requested operation.
5. C3 returns an authentication and authorization result to C2.
6. C2 allows the operation or returns HTTP 401/403.

**Role-access matrix:**

| Function | Administrator | Bed Manager | Charge Nurse | Data Manager |
|---|---|---|---|---|
| View hospital-wide dashboard | Yes | Yes | No | No |
| View department dashboard | Yes | Yes | Yes | No |
| View forecasts | Yes | Yes | Yes | No |
| Request new forecast | Yes | No | No | No |
| View staffing estimates | Yes | Yes | Yes | No |
| Upload CSV data | No | No | No | Yes |
| Modify planning settings | Yes | No | No | No |

These permissions must be enforced by the backend. Hiding a dashboard option does not replace server-side authorization.

**Error behavior:**

- Missing credentials: HTTP 400.
- Invalid credentials: HTTP 401.
- Missing or invalid JWT: HTTP 401.
- Expired JWT: HTTP 401.
- Insufficient role permissions: HTTP 403.
- User database unavailable: HTTP 503.

Passwords are stored as secure password hashes, never as plaintext.

### 3.4 C4 — Data Ingestion

**Purpose:** Receives, validates, and imports operational CSV files.

**Technology:** Python, pandas, and Pydantic validation.

**Accepted file format:**

- UTF-8 CSV.
- Maximum file size: 10 MB.
- Required fields:

| Field | Expected Type | Validation |
|---|---|---|
| date | Date | Valid date in the supported format. |
| department | String | Must match a configured department. |
| admissions | Integer | Must be zero or greater. |
| discharges | Integer | Must be zero or greater. |
| occupied_beds | Integer | Must be zero or greater and not exceed bed capacity. |
| bed_capacity | Integer | Must be greater than zero. |
| staff_on_shift | Integer | Must be zero or greater. |

**Validation behavior:**

1. Confirm that the uploader is authenticated and has the Data Manager role.
2. Check file type and maximum size.
3. Read the CSV using UTF-8 encoding.
4. Confirm that all required headers are present.
5. Validate individual row values and data types.
6. Reject rows containing invalid values.
7. Detect duplicate department/date observations.
8. Produce a validation report containing accepted rows, rejected rows, and row-level errors.
9. Insert valid rows using database transaction handling.
10. Trigger forecasting after a successful import commit when appropriate.

A file missing required headers is rejected in its entirety. Invalid individual rows are reported and excluded from insertion. A database transaction failure causes rollback rather than a partial commit.

**Output:** A structured upload result containing a batch identifier, upload status, accepted-row count, rejected-row count, and validation errors.

**Error behavior:**

- Unsupported file type: HTTP 400.
- File larger than 10 MB: HTTP 413.
- Missing required headers: HTTP 422.
- Invalid row values: included in the validation report.
- Database insertion failure: transaction rollback and failed import status.
- Forecast failure after successful import: import remains committed; forecast status is recorded separately.

### 3.5 C5 — Operations Database

**Purpose:** Stores persistent operational and application data.

**Technology:** PostgreSQL with SQLAlchemy and Alembic.

**Main entities:**

| Entity | Main Attributes | Purpose |
|---|---|---|
| Department | department_id, name, bed_capacity | Stores supported hospital departments. |
| DailyObservation | observation_id, department_id, date, admissions, discharges, occupied_beds, bed_capacity, staff_on_shift | Stores aggregated daily operational information. |
| User | user_id, email, password_hash, role, active | Stores user accounts and access roles. |
| ForecastRun | run_id, scope, status, started_at, completed_at, error_message | Tracks each forecast execution. |
| ForecastValue | forecast_id, run_id, department_id, forecast_date, predicted_admissions, predicted_occupancy | Stores forecast results. |
| PlanningSetting | setting_id, department_id, capacity_threshold, patients_per_staff | Stores department-level planning assumptions. |
| StaffingEstimate | estimate_id, department_id, forecast_date, required_staff, available_staff, staffing_gap | Stores staffing calculations. |
| PlanningFlag | flag_id, department_id, forecast_date, flag_type, severity, message | Stores capacity and staffing warnings. |

**Database rules:**

- Primary keys identify each record.
- Foreign keys maintain valid relationships between entities.
- A unique constraint prevents duplicate department/date observations.
- Database transactions protect imports from partial commits.
- Occupied beds cannot exceed bed capacity.
- Patient-identifiable fields are excluded from the initial schema.
- Passwords are stored only as secure hashes.

**Error behavior:**

- Constraint violations reject the affected operation.
- Transaction failures trigger rollback.
- Database unavailability is reported through the backend as a service-unavailable error.
- Failed forecast writes must not replace the most recent successful forecast.

### 3.6 C6 — Forecasting Service

**Purpose:** Generates admissions and occupied-bed forecasts from historical operational observations.

**Technology:** Python, pandas, NumPy, scikit-learn, and XGBoost.

**Input:**

- Historical DailyObservation records.
- Requested forecast scope.
- Requested forecast horizon, from one through seven days.
- Department and planning information required by the model.

**Processing behavior:**

1. Receive a forecast request from C2 or the data-ingestion workflow.
2. Create a ForecastRun with status QUEUED.
3. Change the status to RUNNING when processing begins.
4. Retrieve valid historical observations from C5.
5. Confirm that at least 60 days of valid historical data are available for the requested scope.
6. Prepare the historical features.
7. Generate admissions and occupied-bed predictions.
8. Store forecast values in C5.
9. Mark the ForecastRun as SUCCESS when all required results are stored.
10. If processing fails, mark the run as FAILED and record the error.

**Forecast state machine:**

`QUEUED → RUNNING → SUCCESS`

`QUEUED → RUNNING → FAILED`

A failed forecast must not replace the most recent successful forecast.

Forecast outputs are estimates. Their accuracy must be evaluated using MAE and compared with a baseline forecast.

### 3.7 C7 — Planning and Alerts

**Purpose:** Converts operational and forecast information into capacity flags and staffing estimates.

**Responsibilities:**

- Evaluate predicted occupancy against configured capacity thresholds.
- Generate capacity warnings.
- Calculate required staffing using the configured patients-per-staff assumption.
- Compare estimated staffing requirements with staff on shift.
- Identify possible staffing gaps.
- Store planning flags and staffing estimates.

**Capacity behavior:**

- The default capacity threshold is 90%.
- Department-specific thresholds may be configured.
- A capacity flag is generated when predicted occupancy reaches or exceeds the configured threshold.
- Predicted occupancy at or above 100% is treated as a critical capacity condition.

**Staffing behavior:**

1. Retrieve the department staffing configuration.
2. Retrieve the relevant forecast and available staffing count.
3. Calculate estimated required staff using the configured patients-per-staff assumption.
4. Compare required staff with available staff.
5. Store the staffing estimate and resulting gap.
6. Display a warning when a possible shortage is identified.

If the required staffing configuration is missing, C7 marks the estimate unavailable and displays a configuration warning. It must not invent a staffing ratio.

Capacity flags and staffing alerts are estimates and require human review. They do not automatically change bed assignments or staff schedules.

## 4. Interfaces and Data Formats

### 4.1 Interface Summary

The system uses the thirteen logical interfaces defined in D0.

| Interface | Connection | Input | Output | Format / Protocol | Error Behavior |
|---|---|---|---|---|---|
| I1 | C1 internal dashboard interface | User selections and dashboard actions | Updated dashboard views | Browser UI | Display accessible validation or system error. |
| I2 | C1 ↔ C2 | Authentication and operational requests | API responses | HTTPS, JSON | HTTP 400, 401, 403, 404, 500, or 503 as appropriate. |
| I3 | C2 ↔ C3 | Credentials, JWT, requested action | Authentication and authorization result | Internal function call, JSON objects | Reject invalid token or unauthorized action. |
| I4 | C1 → C2/C4 | CSV file and upload request | Upload response | HTTPS multipart/form-data | Reject unsupported or oversized file. |
| I5 | C2 → C4 | Validated upload request | Validation result | Internal function call | Return file or row validation errors. |
| I6 | C4 ↔ C5 | Valid operational rows | Insert result and batch information | SQL transaction | Roll back failed transaction. |
| I7 | C2 ↔ C5 | Operational and planning queries | Stored operational information | SQLAlchemy/PostgreSQL | Return service-unavailable error if database is unavailable. |
| I8 | C2 → C6 | Forecast request and scope | Forecast run information | Internal function call | Return insufficient-data or forecast error. |
| I9 | C2 ↔ C7 | Planning request and forecast context | Capacity flags and staffing estimates | Internal function call | Return configuration or processing error. |
| I10 | C4 → C6 | Successful import notification | Forecast run initiation | Internal function call | Import remains committed if forecasting fails. |
| I11 | C6 ↔ C5 | Historical observations and forecast values | Stored forecast results | SQLAlchemy/PostgreSQL | Mark run FAILED if required writes fail. |
| I12 | C6 → C7 | Successful forecast results | Planning evaluation request | Internal function call | Planning failure is recorded without corrupting forecast results. |
| I13 | C3 ↔ C5 | User account lookup | User record and password hash | SQLAlchemy/PostgreSQL | Authentication fails safely if account lookup fails. |

### 4.2 Data Exchange Standards

- Browser-to-backend communication uses HTTPS.
- API request and response bodies use JSON unless a file upload requires multipart/form-data.
- CSV files use UTF-8 encoding.
- Database communication uses SQLAlchemy with PostgreSQL.
- Dates use a consistent ISO-style date representation.
- API errors include an error code, readable message, and request identifier where available.
- Sensitive information such as passwords and JWTs must not be included in application logs.

## 5. API Endpoint Specification

The following endpoints define the primary browser-to-backend operations.

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/api/v1/auth/login` | Authenticate a user and return a signed JWT. | Public login endpoint |
| POST | `/api/v1/auth/logout` | End the current client session and perform any supported token invalidation. | Authenticated |
| GET | `/api/v1/operations` | Retrieve current operational summaries for the requested scope. | Administrator, Bed Manager, Charge Nurse |
| POST | `/api/v1/uploads` | Upload and validate a CSV file. | Data Manager |
| GET | `/api/v1/uploads/{batch_id}` | Retrieve upload status and validation results. | Data Manager |
| POST | `/api/v1/forecasts` | Request a new forecast. | Administrator |
| GET | `/api/v1/forecasts/{run_id}` | Retrieve forecast results and run status. | Administrator, Bed Manager, Charge Nurse |
| GET | `/api/v1/planning` | Retrieve capacity flags and staffing estimates. | Administrator, Bed Manager, Charge Nurse |

### 5.1 API Request and Response Behavior

**Login request**

Input: email and password.

Successful output: signed access token, user identifier, role, and expiration information.

Invalid credentials return HTTP 401. Missing required fields return HTTP 400.

**Operational information request**

Input: department or hospital-wide scope and optional date filters.

Output: operational summaries containing admissions, discharges, occupied beds, bed capacity, and available staffing information.

Invalid filters return HTTP 400. Unauthorized roles receive HTTP 403.

**CSV upload request**

Input: multipart/form-data containing one CSV file.

Output: upload batch identifier, status, accepted-row count, rejected-row count, and row-level validation errors.

Files larger than 10 MB return HTTP 413. Missing headers or invalid file structure return HTTP 422.

**Forecast request**

Input: requested scope and forecast horizon from one through seven days.

Output: forecast run identifier and initial status.

Insufficient historical data returns an appropriate validation error. Processing failures are recorded using the FAILED forecast state.

**Forecast result request**

Input: forecast run identifier.

Output: run status, forecast dates, predicted admissions, and predicted occupied beds when available.

An unknown run identifier returns HTTP 404. A still-running forecast returns its current status rather than incomplete results presented as successful.

**Planning request**

Input: department or hospital-wide scope and optional date filters.

Output: capacity flags, staffing estimates, and staffing-gap information where configuration is available.

Missing staffing configuration is represented as unavailable rather than replaced with an assumed value.

## 6. Technology Stack

The following technologies are selected to support the requirements while staying within the project's budget and deployment constraints.

| Layer | Technology | Reason for Selection | Related Requirements / Constraints |
|---|---|---|---|
| Frontend | React and TypeScript | Supports a modular dashboard, reusable components, typed data, and accessible interfaces. | REQ-04, REQ-06, REQ-07, REQ-08, NFR-05 |
| Backend API | Python and FastAPI | Provides structured REST endpoints, request validation, and integration with Python data-processing tools. | REQ-01, REQ-02, REQ-03, NFR-04 |
| Database | PostgreSQL | Provides relational storage, primary and foreign keys, unique constraints, and transactions. | NFR-07, CON-03 |
| ORM and migrations | SQLAlchemy and Alembic | Supports database access and controlled schema changes. | NFR-07 |
| Data processing | pandas and NumPy | Supports CSV processing, validation, data preparation, and numerical calculations. | REQ-02, REQ-03, REQ-04 |
| Forecasting | scikit-learn and XGBoost | Supports forecasting models and evaluation against a baseline. | REQ-04, CON-06 |
| Validation | Pydantic | Provides structured validation of API requests and application data. | REQ-01, REQ-02, REQ-03 |
| Visualization | Plotly.js | Supports interactive operational charts and forecast visualizations. | REQ-04, REQ-06, REQ-07, REQ-08 |
| Containerization | Docker | Provides a consistent application environment for local development and deployment. | NFR-09, CON-01 |
| Cloud deployment | Azure for Students | Provides the selected student cloud environment within the available credit. | NFR-09, CON-01 |
| Source control and CI | GitHub and GitHub Actions | Supports collaboration, version control, and secure deployment configuration. | CON-01, CON-05 |

Specific package versions will be recorded in the project's dependency and configuration files. No unverified version numbers are assumed in this specification.

## 7. Constraints and Design Consequences

| ID | Constraint | Technical Consequence |
|---|---|---|
| CON-01 | The project has $100 in Azure for Students credit for 12 months and must use free/open-source tools and the student Azure environment. | Use small deployment tiers and free/open-source libraries. Avoid paid GPU training and premium always-on services. |
| CON-02 | Restricted real hospital data requires appropriate training, institutional approval, and a data-use agreement. | Use synthetic data for the initial implementation. No restricted hospital data is used without the required approvals. |
| CON-03 | The initial system uses synthetic aggregated department-level data and excludes patient identifiers. | The database and CSV schema operate at department/day level. No patient-level records are created. |
| CON-04 | Browser/API communication must use HTTPS and protected functionality must require authentication and role-based access. | Configure HTTPS and enforce JWT authentication and backend authorization. |
| CON-05 | Database credentials must be stored in GitHub Actions secrets rather than committed to the repository. Database firewall rules must restrict access to the backend address. | Keep credentials outside source control, configure deployment secrets, and restrict database ingress. |
| CON-06 | Forecasts must be presented as estimates with measured error compared with a baseline. Staffing alerts require human review. | Evaluate forecasts using MAE and a baseline. Clearly label predictions and alerts as decision-support information. |

### 7.1 Security and Privacy

- Passwords are stored as secure hashes.
- JWTs are signed and expire within 60 minutes.
- Protected endpoints require authentication.
- Backend role checks are required for every protected operation.
- Data Manager-only upload permissions are enforced by the backend.
- Credentials and tokens are not written to logs.
- Patient-identifiable information is excluded from the initial CSV contract and database schema.
- Database credentials are stored outside the source repository.
- Database ingress is restricted to the backend address.

### 7.2 Forecast and Planning Safety

- Forecast values are estimates, not guarantees.
- Forecast quality is evaluated using MAE and compared with a baseline forecast.
- Capacity flags and staffing estimates support human review.
- The system does not automatically assign beds or change staff schedules.
- Missing staffing configuration produces an unavailable estimate rather than an invented value.

## 8. Error Handling and Edge Cases

The system must handle the following conditions consistently.

| ID | Component | Condition | Expected Behavior |
|---|---|---|---|
| EC-01 | C1/C2 | User submits an empty login form. | Display required-field errors. |
| EC-02 | C3 | User submits invalid credentials. | Return HTTP 401 without revealing whether the email exists. |
| EC-03 | C3 | JWT is expired or invalid. | Reject the request and require authentication again. |
| EC-04 | C3 | User attempts an action outside their role. | Return HTTP 403. |
| EC-05 | C4 | Unsupported file type is uploaded. | Reject the file. |
| EC-06 | C4 | File exceeds 10 MB. | Reject the file with HTTP 413. |
| EC-07 | C4 | Required CSV headers are missing. | Reject the entire file. |
| EC-08 | C4 | CSV contains invalid dates or negative values. | Reject affected rows and identify errors in the report. |
| EC-09 | C4 | Occupied beds exceed bed capacity. | Reject the affected row. |
| EC-10 | C4 | Duplicate department/date observations are uploaded. | Prevent duplicate records and report the affected rows. |
| EC-11 | C4/C5 | Database fails during insertion. | Roll back the transaction and mark the import as failed. |
| EC-12 | C4/C6 | Forecast fails after successful import. | Keep the successful import committed and record the forecast failure separately. |
| EC-13 | C5 | Database connection is unavailable. | Return an appropriate service-unavailable response. |
| EC-14 | C4 | Two files are uploaded simultaneously. | Assign unique batch identifiers and isolate each upload transaction. |
| EC-15 | C5 | Observation references a nonexistent department. | Reject the record through the foreign-key constraint. |
| EC-16 | C6 | Fewer than 60 valid historical days are available. | Stop forecast generation for the requested scope and return an insufficient-data error. |
| EC-17 | C6 | Required historical features are missing. | Stop forecast generation and record the missing information. |
| EC-18 | C6 | Multiple forecast runs overlap. | Track each run using a unique identifier and follow the documented execution policy. |
| EC-19 | C6 | Forecast model or execution environment fails. | Mark the run FAILED and preserve the previous successful forecast. |
| EC-20 | C7 | Predicted occupancy reaches or exceeds the configured threshold. | Generate the appropriate capacity flag. |
| EC-21 | C7 | Predicted occupancy reaches or exceeds 100%. | Generate a critical capacity flag. |
| EC-22 | C7 | Required staffing settings are missing. | Mark the estimate unavailable and display a configuration warning. |
| EC-23 | C7 | Repeated forecast runs generate duplicate flags. | Deduplicate using department, date, and flag type. |
| EC-24 | C1 | Temporary network failure occurs. | Display an accessible error and provide an appropriate retry option. |
| EC-25 | C2/C5 | Database write for planning information fails. | Record the failure without corrupting existing forecast data. |
| EC-26 | Supporting function | Configuration contains an invalid threshold. | Reject the invalid configuration and retain the last valid value where safe. |
| EC-27 | Supporting function | Logging destination becomes unavailable. | Avoid interrupting normal application processing and surface critical monitoring failures. |

### 8.1 Import and Forecast Failure Separation

CSV import and forecasting are separate operations.

- A missing required CSV header rejects the entire file.
- Invalid individual rows are reported and excluded from insertion.
- Valid rows are committed using database transaction handling.
- A transaction failure causes rollback and prevents a partial import.
- After a successful commit, C4 triggers C6.
- A subsequent forecast failure does not undo the committed import.
- A failed forecast does not replace the previous successful forecast.

## 9. Requirements Traceability Matrix

The following matrix maps every requirement and constraint in Requirements Document v1.1 to its supporting design elements and planned test case.

**Status definitions:**

- **Designed:** The corresponding behavior or design element is documented. This does not mean it has been implemented or tested.
- **In Progress:** Implementation or verification has begun but is not complete.
- **Planned:** The design or implementation work remains to be completed.
- **ORPHANED:** No supporting design element has been identified. An explanation and corrective action must be added.

The test case identifiers are proposed identifiers for the implementation test plan. They do not indicate completed testing.

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ-01 | Authenticate users and enforce role-based access. | D0 I3/I13; D2 C2/C3, login flow, role-access matrix. | Designed | TC-01 |
| REQ-02 | Accept required UTF-8 CSV fields and enforce 10 MB maximum size. | D0 I4/I5; D2 C1/C2/C4, CSV validation rules. | Designed | TC-02 |
| REQ-03 | Return accepted/rejected counts and row-level validation errors for uploads. | D0 I5/I6; D2 C4 ValidationReport and upload workflow. | Designed | TC-03 |
| REQ-04 | Generate and display seven-day hospital-wide or department-level admissions and occupancy forecasts. | D0 I8/I10/I11; D1 C5/C6; D2 C2/C6. | Designed | TC-04 |
| REQ-05 | Reject forecasts when fewer than 60 valid historical days are available. | D0 I8/I11; D1 C6; D2 C6 and edge-case behavior. | Designed | TC-05 |
| REQ-06 | Display occupancy and capacity flags using the 90% default threshold. | D0 I7/I9; D1 C5/C7; D2 C1/C7 and configuration rules. | Designed | TC-06 |
| REQ-07 | Calculate staffing estimates and staffing gaps using department configuration. | D0 I9/I12; D1 StaffingEstimate; D2 C7. | Designed | TC-07 |
| REQ-08 | Provide accessible chart alternatives, labeled controls, and accessible errors. | D0 I1; D2 C1 dashboard and accessibility behavior. | Designed | TC-08 |
| NFR-01 | Return stored operational information within 3 seconds for at least 95% of requests under the defined workload. | D0 I2/I7; D1 C5; D2 C2. | Designed | TC-09 |
| NFR-02 | Complete a seven-day forecast within 120 seconds for at least 95% of runs under the defined workload. | D0 I8/I10/I11; D1 C6; D2 C6 forecast lifecycle. | Designed | TC-10 |
| NFR-03 | Return CSV validation reports within 30 seconds for at least 95% of defined sample uploads. | D0 I5/I6; D2 C4 validation pipeline. | Designed | TC-11 |
| NFR-04 | Enforce HTTPS, signed JWT expiry, password protection, and server-side role authorization. | D0 I2/I3/I13; D2 C2/C3 and authentication flow. | Designed | TC-12 |
| NFR-05 | Provide table equivalents for all charts and keyboard access to primary tasks. | D0 I1; D2 C1 dashboard and accessibility behavior. | Designed | TC-13 |
| NFR-06 | Preserve the previous successful forecast in all tested forecast failure scenarios. | D0 I8/I10/I12; D1 ForecastRun; D2 C6. | Designed | TC-14 |
| NFR-07 | Use relational constraints and transaction handling to preserve data integrity. | D1 C5 ERD; D2 C4/C5, I6, database error behavior. | Designed | TC-15 |
| NFR-08 | Exclude patient-identifiable information from the initial implementation. | D0 data-flow constraints; D1 C5; D2 C4/C5. | Designed | TC-16 |
| NFR-09 | Run required application services using the documented container configuration and pass deployment health checks. | D0 architecture; Docker configuration; deployment plan. | Planned | TC-17 |
| CON-01 | Limited student budget and free/open-source technology requirement. | D0 architecture rationale; technology stack; deployment plan. | Designed | TC-18 |
| CON-02 | Restricted real data requires approval and a data-use agreement. | Week 3 constraints; D0 data-source boundary; D2 scope. | Designed | TC-19 |
| CON-03 | Synthetic aggregated data only; no patient identifiers. | D0 data flow; D1 C5; D2 C4/C5. | Designed | TC-20 |
| CON-04 | HTTPS and backend authentication/role authorization. | D0 I2/I3/I13; D2 C2/C3. | Designed | TC-12 |
| CON-05 | Secrets outside source control and database ingress restricted to backend. | Week 3 constraints; deployment boundary; GitHub Actions configuration. | Planned | TC-21 |
| CON-06 | Forecasts and staffing alerts are estimates requiring human review. | D1 C6/C7; D2 C1/C7 and scope boundaries. | Designed | TC-22 |

### 9.1 Relationship to D2 Requirement Identifiers

D2 uses FR-01 through FR-05 for its five original functional requirements and NFR-01 through NFR-09 for its non-functional requirements.

The current requirements baseline uses REQ-01 through REQ-08 for the expanded functional requirements and NFR-01 through NFR-09 for the non-functional requirements. The expanded requirements preserve the original D2 user goals while separating detailed behaviors into independently verifiable requirements.

| Original D2 Requirement | Current Requirement |
|---|---|
| FR-01 — Seven-day admissions and bed-occupancy forecasts | REQ-04 |
| FR-02 — Monitor current and predicted bed occupancy by department | REQ-06 |
| FR-03 — Estimate staffing requirements and identify possible shortages | REQ-07 |
| FR-04 — Upload and validate operational CSV files | REQ-02, REQ-03 |
| FR-05 — Accessible operational reports and forecast information | REQ-08 |

The NFR identifiers in the current requirements baseline are independently defined. Their descriptions in Requirements Document v1.1 are authoritative.

### 9.2 Orphaned Requirements Review

No requirement is currently marked ORPHANED because D0, D1, and D2 provide corresponding design elements for each listed requirement.

If implementation or team review identifies a requirement without an adequate design element:

1. Mark its Design Component cell as ORPHANED.
2. Explain the missing design decision in this section.
3. Assign an owner and target date.
4. Identify the design document that must be updated.
5. Do not claim the requirement is fully designed until the missing element is addressed.

### 9.3 Proposed Test Case Descriptions

| Test ID | Test Description |
|---|---|
| TC-01 | Test valid and invalid login, JWT verification, token expiration, and allowed/denied role access. |
| TC-02 | Test required CSV headers, UTF-8 format, a file at the 10 MB limit, and a file exceeding the limit. |
| TC-03 | Test missing headers, invalid dates, negative values, occupied beds exceeding capacity, duplicate department/date records, and validation-report contents. |
| TC-04 | Generate seven-day admissions and occupancy forecasts for hospital-wide and individual-department scopes and verify that results are displayed. |
| TC-05 | Submit a forecast request with fewer than 60 valid historical days and verify that no new successful forecast is published. |
| TC-06 | Test predicted occupancy below, equal to, and above the 90% capacity threshold. |
| TC-07 | Calculate staffing estimates using configured patients-per-staff values and known available-staff counts. Also test missing staffing configuration. |
| TC-08 | Verify chart data-table alternatives, labeled controls, accessible errors, and keyboard navigation. |
| TC-09 | Time operational queries under the three-department, one-year workload and verify the 95% response-time target. |
| TC-10 | Time forecast execution under the three-department, one-year workload and verify the 95% completion-time target. |
| TC-11 | Time validation of the planned 90-day, three-department CSV sample and verify the 95% completion-time target. |
| TC-12 | Test HTTPS, missing/invalid/expired JWTs, 60-minute expiration, password storage, and server-side role authorization. |
| TC-13 | Perform keyboard-only walkthroughs and inspect every chart for an equivalent data table. |
| TC-14 | Simulate forecast-processing and forecast-write failures. Verify FAILED state and continued availability of the previous successful forecast. |
| TC-15 | Test primary keys, foreign keys, unique constraints, invalid observations, and transaction rollback. |
| TC-16 | Inspect CSV files, database schema, logs, and test data for patient-identifiable information. |
| TC-17 | Deploy the application using Docker in the selected Azure for Students environment and verify service health checks. |
| TC-18 | Review selected technologies and hosting resources against the student budget and free/open-source constraint. |
| TC-19 | Verify that no restricted real hospital dataset is used without required approval and a data-use agreement. |
| TC-20 | Inspect the CSV contract, database schema, and generated test data for patient names, dates of birth, medical record numbers, and other patient identifiers. |
| TC-21 | Inspect repository contents and history for committed credentials. Verify that deployment secrets are configured outside source control and database ingress is restricted to the backend address. |
| TC-22 | Inspect dashboard wording and system behavior to verify that forecasts and alerts are presented as estimates requiring human review. |

## 10. Review Record

### 10.1 Team Review

All three listed CareFlow team members confirmed that they were comfortable with the revised technical architecture, interfaces, role-access matrix, API behavior, and implementation decisions.

| Reviewer | Review Result | Date |
|---|---|---|
| Vaishnavi Koduri | Approved | November 30, 2026 |
| Nurik Najmiddinov | Approved | November 30, 2026 |
| Gunnar Heiert | Approved | November 30, 2026 |

### 10.2 Advisor Feedback and Changes

Dr. Yu Zhao reviewed the earlier requirements and technical documents. He found the requirements generally clear, specific, and testable. He considered nine Must Have requirements reasonable but recommended reviewing the distribution because only three of the original Must Have requirements were functional.

He recommended prioritizing essential functionality from the perspective of the user stories and ensuring that each user can complete the main tasks the system is intended to support. He also emphasized that role permissions, particularly Data Manager-only CSV uploads, must be enforced and tested on the backend.

The revised technical specification reflects this feedback by:

- Using Requirements Document v1.1 as its baseline.
- Aligning the component responsibilities with the revised Must Have functionality.
- Making the Data Manager-only upload restriction explicit in the role matrix and API access table.
- Keeping backend authorization and its testing explicit.
- Updating traceability descriptions to match the revised requirement statements.
- Connecting each technology choice to the requirements or constraints it supports.

## 11. Conclusion

The Technical Specification defines the architecture and technical behavior of CareFlow across its seven system components, numbered interfaces, relational database, CSV ingestion process, authentication and authorization, forecasting, planning, and error handling.

Together with D0, D1, D2, and Requirements Document v1.1, this specification provides the technical baseline for implementation and verification.

The documented design describes the intended system behavior. Implementation, performance testing, accessibility verification, deployment validation, and other test results must be recorded separately as they are completed.
