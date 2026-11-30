# CareFlow
## Technical Specification

**Version:** 1.2  
**Date:** November 30, 2026  
**Project Team:** Vaishnavi Koduri, Nurik Najmiddinov, Gunnar Heiert  
**Project Advisor:** Dr. Yu Zhao  
**Requirements Baseline:** Requirements Document v1.1  
**Status:** Approved by the project team

---

## Document History

| Version | Date | Author | Changes |
|---|---|---|---|
| 0.1 | November 27, 2026 | CareFlow Team | Initial technical design based on the project architecture and database design. |
| 0.2 | November 27, 2026 | CareFlow Team | Added detailed component responsibilities, interfaces, authentication, data ingestion, and API behavior. |
| 1.0 | November 27, 2026 | CareFlow Team | Initial team-approved technical specification. |
| 1.1 | November 29, 2026 | CareFlow Team | Added D2 diagram references, linked technology choices to requirements and constraints, added the User entity, and confirmed Data Manager-only CSV uploads. |
| 1.2 | November 30, 2026 | CareFlow Team | Updated the requirements baseline, incorporated advisor feedback, clarified forecast display behavior, expanded authorization testing, and updated traceability. |

## 1. Purpose

This document describes how CareFlow is structured and how its components work together.

It defines:

- The system architecture.
- The responsibilities of each component.
- Communication between components.
- Database entities and relationships.
- API endpoints and data formats.
- Authentication and authorization.
- CSV upload and validation behavior.
- Forecasting and planning behavior.
- Error handling.
- Technology choices.
- Project constraints.
- Requirements traceability and test cases.

This specification is based on the CareFlow architecture and design documents D0, D1, and D2. It uses Requirements Document v1.1 as its requirements baseline.

## 2. System Architecture

### 2.1 Architecture Overview

CareFlow uses a client-server architecture with a modular backend, a relational database, and a forecasting pipeline.

The user interacts with CareFlow through a web dashboard. The dashboard sends requests to the Backend API using HTTPS. The backend authenticates users, checks permissions, processes requests, and communicates with the internal system components.

The Operations Database stores operational data, user accounts, forecasts, planning settings, staffing estimates, and alerts.

The initial implementation uses a modular monolithic backend rather than independently deployed microservices. The components are separated logically so that each has a clear responsibility.

### 2.2 System Components

CareFlow contains seven main components.

| ID | Component | Responsibility |
|---|---|---|
| C1 | Web Dashboard | Displays operational information, forecasts, staffing estimates, alerts, upload results, and accessible data tables. |
| C2 | Backend API | Receives requests, validates them, checks permissions, and routes requests to the appropriate component. |
| C3 | Authentication Module | Verifies user credentials, validates JWTs, and checks role permissions. |
| C4 | Data Ingestion | Receives CSV files, validates their contents, and imports valid records into the database. |
| C5 | Operations Database | Stores operational observations, users, forecast data, and planning information. |
| C6 | Forecasting Service | Generates admissions and occupied-bed forecasts. |
| C7 | Planning and Alerts | Generates capacity warnings, staffing estimates, and staffing-gap information. |

### 2.3 Architecture Diagrams

The following diagrams describe the CareFlow design.

| Diagram | File | Description |
|---|---|---|
| D0 Block Diagram | `Design_Diagrams/D0_Block_Diagram.png` | Shows the seven components and their interfaces. |
| D0 Data Flow | `Design_Diagrams/D0_Data_Flow.png` | Shows how data moves through the system. |
| D1 Entity Relationship Diagram | `Design_Diagrams/D1_ERD_1.png` | Shows the database entities and relationships. |
| D2 Figure 1 — Overall Architecture | `Design_Diagrams/Figure1_System_Architecture.png` | Shows the overall system architecture and interfaces. |
| D2 Figure 2 — Dashboard Mockup | `Design_Diagrams/Figure2_Dashboard_Mockup.png` | Shows the proposed dashboard layout. |
| D2 Figure 3 — Authentication Flow | `Design_Diagrams/Figure3_Authentication_RBAC_Flow.png` | Shows authentication and role-based access. |
| D2 Figure 4 — CSV Upload Flow | `Design_Diagrams/Figure4_CSV_Ingestion_Error_Flow.png` | Shows CSV validation, database transactions, and forecast triggering. |
| D2 Figure 5 — Forecast State Machine | `Design_Diagrams/Figure5_ForecastRun_State_Machine.png` | Shows the forecast processing states. |
| D2 Figure 6 — Component Interaction | `Design_Diagrams/Figure6_Component_Interaction_Data_Ownership.png` | Shows component communication and data ownership. |

### 2.4 Deployment Model

The initial deployment consists of:

- A React and TypeScript web dashboard.
- A Python and FastAPI backend.
- A PostgreSQL database.
- A forecasting and planning pipeline.
- Docker containers for repeatable deployment.
- Azure for Students as the planned cloud environment.

Local development and testing can use the same application components without requiring a continuously running cloud deployment.

### 2.5 Main Data Flow

The normal CareFlow workflow is:

1. A user opens the CareFlow dashboard.
2. The system checks whether the user has a valid authenticated session.
3. If the user is not authenticated, the dashboard displays the login page.
4. The user submits their email and password.
5. The Backend API sends the credentials to the Authentication Module.
6. The Authentication Module retrieves the user account from the database and verifies the password.
7. If authentication succeeds, the system issues a signed JWT.
8. The dashboard uses the authenticated session to request operational information.
9. The Backend API verifies the token and checks the user's role.
10. The backend retrieves operational information and available forecasts.
11. The dashboard displays the results.
12. An authorized Data Manager can upload a CSV file.
13. The backend verifies that the user has the Data Manager role.
14. The Data Ingestion component validates the file and imports valid records.
15. After a successful import, the Forecasting Service is triggered.
16. The Forecasting Service generates admissions and occupied-bed forecasts.
17. The Planning and Alerts component evaluates the results and generates capacity flags and staffing estimates.
18. The dashboard retrieves and displays the updated information.

A successful data import is not undone if a forecast triggered afterward fails.

## 3. Component Design

### 3.1 C1 — Web Dashboard

**Purpose**

C1 provides the browser interface through which users interact with CareFlow.

**Responsibilities**

- Display current operational information.
- Display seven-day admissions forecasts.
- Display seven-day occupied-bed forecasts.
- Allow hospital-wide and department-level views.
- Display staffing estimates and possible shortages.
- Allow Data Managers to upload CSV files.
- Display CSV validation results.
- Display forecast status and system errors.
- Provide accessible alternatives to charts and other visual information.

**Communication**

C1 communicates with C2 through I2. It does not communicate directly with the database.

**Main frontend data objects**

| Object | Attributes | Purpose |
|---|---|---|
| UserSession | access_token, user_role, expires_at | Stores the current authenticated session. |
| DashboardFilter | scope, from_date, to_date | Stores selected dashboard filters. |
| ForecastView | run_id, forecast_dates, forecast_values, generated_at | Holds forecast information for display. |
| OperationsView | department, admissions, discharges, occupied_beds, bed_capacity | Holds operational summary information. |
| UploadView | filename, upload_status, rows_accepted, rows_rejected | Holds CSV upload results. |
| ErrorView | error_code, message, request_id | Holds user-visible error information. |
| UIState | selected_page, loading, selected_department | Controls the current interface state. |

These objects represent temporary frontend data. They are not additional database entities.

**Behavior**

1. C1 opens in the user's browser.
2. C1 checks for a valid authentication session.
3. If the user is not authenticated, C1 displays the login page.
4. After successful login, C1 loads the dashboard.
5. C1 requests operational information through C2.
6. C1 displays current operational summaries.
7. The user selects a department or hospital-wide view.
8. C1 sends the selected filters to C2.
9. C2 returns operational information and available forecast results.
10. C1 displays the results using cards, charts, and data tables.
11. A Data Manager can select a CSV file for upload.
12. C1 checks the file type and size before submission.
13. C1 sends the file to C2.
14. C1 displays the validation report returned by the backend.
15. If an error occurs, C1 displays an accessible error message.

**Error handling**

- Invalid inputs are displayed near the relevant field.
- Expired sessions require the user to log in again.
- Temporary network failures display an error and retry option.
- Previously retrieved information may remain visible during a temporary failure, with an indication that it may be outdated.
- Error messages must be accessible to users relying on assistive technology.

### 3.2 C2 — Backend API

**Purpose**

C2 is the main communication layer between the dashboard and the internal CareFlow components.

**Technology**

Python and FastAPI.

**Responsibilities**

- Receive HTTPS requests from C1.
- Validate request parameters and data formats.
- Verify authentication and authorization through C3.
- Route requests to C4, C5, C6, and C7.
- Return standardized JSON responses.
- Generate or propagate request identifiers.
- Log application errors without exposing sensitive information.
- Enforce role restrictions on the backend.

**Main request and response objects**

| Object | Attributes | Purpose |
|---|---|---|
| APIRequest | request_id, endpoint, method, user_id | Represents an incoming API request. |
| APIResponse | request_id, status_code, response_body | Represents an API response. |
| APIError | error_code, message, details, request_id | Represents an application error. |
| ForecastRequest | scope, horizon_days | Contains forecast request parameters. |
| PlanningRequest | scope, from_date, to_date | Contains planning-information filters. |
| UploadRequest | filename, file_content, uploader_id | Contains upload information. |

These are temporary request and response structures.

**Request behavior**

1. C2 receives an HTTPS request from C1.
2. C2 identifies the endpoint and HTTP method.
3. C2 validates the request parameters.
4. C2 extracts the authorization token when required.
5. C2 sends the token to C3 for verification.
6. If authentication fails, C2 returns HTTP 401.
7. If authorization fails, C2 returns HTTP 403.
8. If the request is valid, C2 routes it to the appropriate component.
9. C4 handles CSV upload requests.
10. C5 handles database operations.
11. C6 handles forecast requests.
12. C7 provides staffing estimates and capacity flags.
13. C2 receives the result and formats it as JSON.
14. C2 returns the response to C1.

**Error handling**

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

If a required dependency becomes unavailable, C2 returns an appropriate error instead of returning incomplete or misleading information.

Unexpected errors are logged with a request identifier. Passwords and access tokens must not be written to logs.

### 3.3 C3 — Authentication Module

**Purpose**

C3 verifies the identity and permissions of CareFlow users.

**Supported roles**

- Administrator
- Bed Manager
- Charge Nurse
- Data Manager

**Authentication method**

CareFlow uses signed JSON Web Tokens (JWTs) with a maximum lifetime of 60 minutes.

**Main data objects**

| Object | Attributes | Persistence |
|---|---|---|
| User | user_id, email, password_hash, role, active | Stored in C5. |
| AuthenticationToken | token_id, user_id, issued_at, expires_at | Logical token representation; a separate persistent session table is not required by D2. |
| AuthorizationResult | user_id, role, authorized, reason | Temporary authorization result. |

**Login process**

1. C3 receives login credentials from C2.
2. C3 checks that the email and password fields are present.
3. C3 retrieves the corresponding user account from C5.
4. C3 checks whether the account exists and is active.
5. C3 verifies the submitted password against the stored password hash.
6. If the credentials are invalid, C3 returns a generic authentication error.
7. If the credentials are valid, C3 generates a signed JWT.
8. The token includes the user ID, assigned role, and expiration information.
9. C3 returns the token and user information to C2.

**Protected-request process**

1. C2 receives a protected request.
2. C2 sends the token to C3.
3. C3 verifies the token signature and expiration.
4. C3 checks the user's role against the requested operation.
5. C3 returns the authorization result to C2.
6. C2 either allows the operation or returns HTTP 401 or 403.

**Role-permission matrix**

| Function | Administrator | Bed Manager | Charge Nurse | Data Manager |
|---|---|---|---|---|
| View hospital-wide dashboard | Yes | Yes | No | No |
| View department dashboard | Yes | Yes | Yes | No |
| View forecasts | Yes | Yes | Yes | No |
| Request new forecast | Yes | No | No | No |
| View staffing estimates | Yes | Yes | Yes | No |
| Upload CSV data | No | No | No | Yes |
| Modify planning settings | Yes | No | No | No |

This is the team-approved working role-permission matrix from D2.

**Backend authorization is required.** Hiding an action in the dashboard does not prevent a user from sending a direct API request. The backend must check the user's role for every protected operation.

**CSV upload permissions**

- Data Manager: may submit a CSV upload if authenticated.
- Administrator: must receive HTTP 403.
- Bed Manager: must receive HTTP 403.
- Charge Nurse: must receive HTTP 403.

These restrictions must be tested through direct backend API requests using tokens for all four roles.

**Security behavior**

- Passwords must never be stored in plaintext.
- Only secure password hashes are stored in C5.
- Expired, invalid, or incorrectly signed tokens are rejected.
- Invalid credentials produce the same general login error to avoid disclosing whether an account exists.
- Authentication fails safely if C5 is unavailable.
- Authentication tokens are never written to application logs.

### 3.4 C4 — Data Ingestion

**Purpose**

C4 receives operational CSV files, validates their contents, and transfers valid records to C5.

**Supported CSV fields**

- `date`
- `department`
- `admissions`
- `discharges`
- `occupied_beds`
- `bed_capacity`
- `staff_on_shift`

**Main data objects**

| Object | Attributes | Persistence |
|---|---|---|
| ImportBatch | import_batch_id, uploader_id, filename, status, created_at | Persistent only if supported by the C5 schema or another approved mechanism. |
| ValidatedRecord | observation_date, department, admissions, discharges, occupied_beds, bed_capacity, staff_on_shift | Temporary before insertion into C5. |
| ValidationError | row_number, field_name, reason | Temporary validation object. |
| ValidationReport | import_batch_id, rows_accepted, rows_rejected, errors | Returned to C2/C1; persistent storage only if specified in the implemented design. |

C4 must not introduce a second operational database or duplicate the persistent data model owned by C5.

**CSV validation rules**

| Field | Validation Rule |
|---|---|
| date | Must be a valid date in YYYY-MM-DD format. |
| department | Must match an existing department. |
| admissions | Must be a nonnegative integer. |
| discharges | Must be a nonnegative integer. |
| occupied_beds | Must be a nonnegative integer. |
| bed_capacity | Must be a positive integer. |
| staff_on_shift | Must be a nonnegative integer. |
| Occupied beds and capacity | Occupied beds cannot exceed bed capacity. |
| CSV structure | All required column headers must be present. |
| File size | Must not exceed 10 MB. |
| Encoding | Must use UTF-8 encoding. |

**Duplicate-record handling**

- Duplicate department/date observations within the same file must not be silently combined or double-counted.
- Conflicting rows are rejected and identified in the validation report.
- If an uploaded observation conflicts with an existing department/date record, the existing observation is preserved and the uploaded row is rejected.
- The validation report identifies the affected row and explains the conflict.

**Upload process**

1. C4 receives a CSV file from C2.
2. C4 checks the file format and size.
3. C4 checks that all required column headers are present.
4. C4 parses the file into individual records.
5. Each row is checked for valid dates and departments.
6. Numerical values are checked for valid formats and ranges.
7. Occupied beds are checked against bed capacity.
8. Valid and invalid rows are separated.
9. If required headers are missing, the entire file is rejected.
10. If individual rows contain invalid values, those rows are rejected and listed in the validation report.
11. C4 submits valid records to C5 through I6 using a database transaction.
12. If a database constraint or connection failure occurs, C5 rolls back the transaction.
13. C4 marks the import as failed.
14. If the transaction succeeds, C5 commits the valid records.
15. C4 creates a validation report containing accepted-row count, rejected-row count, and row-level errors.
16. After a successful import, C4 sends a one-way forecast trigger to C6 through I10.
17. C4 returns the import result and validation report to C2.

A forecast failure does not undo a successful database import.

### 3.5 C5 — Operations Database

**Purpose**

C5 stores the persistent operational and planning data used by CareFlow.

**Technology**

PostgreSQL, with SQLAlchemy for database access and Alembic for schema migrations.

**Database entities**

| Entity | Main Attributes | Purpose |
|---|---|---|
| Department | department_id, name, capacity-related information | Represents a supported hospital department. |
| DailyObservation | observation_id, department_id, observation_date, admissions, discharges, occupied_beds, bed_capacity, staff_on_shift | Stores aggregated daily operational data. |
| User | user_id, email, password_hash, role, active | Stores application accounts and roles. |
| ForecastRun | run_id, scope, horizon_days, status, generated_at, model_name | Tracks each forecasting execution. |
| ForecastValue | forecast_value_id, run_id, target_date, predicted_admissions, predicted_occupied_beds | Stores forecast values for each date. |
| PlanningSetting | setting_id, department_id, capacity_threshold, patients_per_staff | Stores department-level planning assumptions. |
| StaffingEstimate | staffing_estimate_id, department_id, target_date, estimated_required_staff, available_staff, staffing_gap, status | Stores staffing estimates and their availability. |
| PlanningFlag | flag_id, department_id, target_date, flag_type, severity, description | Stores capacity and planning warnings. |

**Data integrity rules**

- Primary keys uniquely identify records.
- Foreign keys preserve relationships between departments, observations, forecasts, and planning records.
- A department/date observation must not be duplicated.
- Invalid department references must be rejected.
- Occupied beds must not exceed bed capacity.
- Database transactions must prevent partially committed imports.
- Passwords must be stored as secure hashes.
- Patient-identifiable information must not be included in the initial schema.

**Error handling**

- Constraint violations reject invalid writes.
- Failed import transactions are rolled back.
- Database connection failures are returned to dependent components as service-unavailable errors.
- Failed forecast writes result in a failed ForecastRun and must not replace the previous successful forecast.

### 3.6 C6 — Forecasting Service

**Purpose**

C6 generates admissions and occupied-bed forecasts from historical daily observations.

**Inputs**

- Historical DailyObservation records from C5.
- Requested department or hospital-wide scope.
- Forecast horizon.
- Forecasting model and model parameters.

**Outputs**

- ForecastRun identifier.
- ForecastRun status.
- Predicted admissions for each forecast date.
- Predicted occupied beds for each forecast date.
- Model name and generation timestamp.
- Data or execution errors when applicable.

**Responsibilities**

- Retrieve historical observations.
- Check that at least 60 valid historical days exist for the requested scope.
- Generate forecasts for the requested horizon.
- Create and update ForecastRun records.
- Store forecast values in C5.
- Make successful forecasts available to the dashboard.
- Preserve the previous successful forecast if a new run fails.

**Forecast states**

A forecast follows one of these paths:

`QUEUED → RUNNING → SUCCESS`

or

`QUEUED → RUNNING → FAILED`

**Forecast rules**

- The primary forecast horizon is seven days.
- Supported request values range from one through seven days.
- At least 60 valid historical days are required for the requested scope.
- Fewer than 60 valid days means no forecast is generated for that scope.
- Matching requests for the same department scope and horizon must reuse an existing run ID if a matching run is already QUEUED or RUNNING.
- A later request or successful import may initiate a new run with a unique run ID.
- A failed run must not be published as a successful forecast.
- A failed run must not overwrite the previous successful forecast.

Forecast accuracy must be evaluated using MAE and compared with a baseline forecast.

### 3.7 C7 — Planning and Alerts

**Purpose**

C7 evaluates forecast results and generates capacity flags and staffing estimates.

**Inputs**

- Forecast values from C6.
- Department capacity settings.
- Department patients-per-staff settings.
- Available staff counts.
- Department information.

**Responsibilities**

- Compare predicted occupancy against the configured capacity threshold.
- Generate capacity flags.
- Calculate required staff using the configured department staffing assumption.
- Compare required staff with available staff.
- Calculate staffing gaps.
- Store PlanningFlag and StaffingEstimate records in C5.
- Make planning results available to C2.

**Configuration rules**

- The default capacity threshold is 90% when a valid stored threshold is unavailable.
- Department-specific staffing ratios are configuration values.
- The system must not invent a staffing ratio when the required configuration is missing.
- If required staffing configuration is missing, C7 marks the staffing estimate as unavailable.
- The dashboard displays a configuration warning for the affected department.

**Notifications**

Notifications are displayed inside the CareFlow dashboard. They are generated from PlanningFlag records stored in C5.

Each notification identifies:

- Affected department.
- Date.
- Flag type.
- Severity.
- Relevant planning information.

Notifications are informational. They do not automatically modify staffing assignments or bed allocations.

## 4. Supporting Functionality

### 4.1 Authentication and Authorization

C3 performs authentication, and C2 enforces authorization. All protected operations require a valid authenticated identity and an appropriate role.

The role-permission matrix in Section 3.3 is the authorization baseline.

The backend must check permissions for every protected request. The dashboard may hide unavailable actions, but that does not replace server-side authorization.

### 4.2 Notifications

Notifications are derived from PlanningFlag records generated by C7 and stored in C5.

If planning information cannot be retrieved, C1 displays an error and retains previously retrieved information when possible. The dashboard must indicate when displayed information may be outdated.

### 4.3 Configuration Management

Planning thresholds are stored in the PlanningSetting entity in C5. Application and deployment settings are maintained through environment configuration.

| Setting | Value or Rule |
|---|---|
| Forecast horizon | Seven days by default; supported values from one through seven days. |
| Minimum historical data | 60 valid days. |
| Maximum CSV size | 10 MB. |
| JWT expiration | 60 minutes. |
| Default capacity threshold | 90%. |
| Staffing ratios | Department-specific configuration; no invented default. |

Invalid configuration values are rejected. The last valid value may be retained only when safe and consistent with the affected operation.

### 4.4 Logging and Monitoring

The initial implementation uses application-level structured logging. A separate logging database or independently deployed logging service is not required.

**Log objects**

| Object | Attributes |
|---|---|
| LogEvent | timestamp, severity, component, event_type, request_id, message |
| ErrorEvent | timestamp, component, error_code, request_id, recoverable |
| AuditEvent | timestamp, user_id, action, resource_id, outcome |

Important operations and failures are logged, including:

- Authentication outcomes.
- CSV import results.
- Validation failures.
- Forecast requests.
- Database failures.
- Authorization denials.
- API errors.

Passwords, plaintext credentials, authentication tokens, and patient-identifiable information must be excluded from logs.

## 5. Interface Specifications

The numbered interfaces I1–I13 are established in D0 and detailed in D1 and D2. Interface identifiers must remain consistent across the project design documents.

| Interface | Connection | Input | Output | Format / Protocol | Error Behavior |
|---|---|---|---|---|---|
| I1 | User ↔ C1 | Login information, department selection, date filters, file selection | Dashboard pages, charts, tables, warnings, validation results | Browser interface over HTTPS | C1 displays accessible input and API errors. |
| I2 | C1 ↔ C2 | API requests, authorization token, filters, upload requests | JSON responses, forecasts, operational summaries, error messages | REST over HTTPS | 400 for invalid parameters, 401 for authentication failure, 403 for authorization failure, 500/503 for server or dependency failure. |
| I3 | C2 ↔ C3 | Email/password for login; JWT for protected requests | Access token, user ID, role, authorization result | In-process Python objects/dictionary | Invalid credentials or tokens result in authentication errors; C2 returns 401 or 403. |
| I4 | External file source E1 → C1 | User-selected operational CSV | File-selection result | Browser file interface; UTF-8 CSV | C1 rejects unsupported file types and oversized files. |
| I5 | C2 ↔ C4 | File bytes and uploader ID | Accepted/rejected row counts, validation errors, import batch ID | In-process Python objects/dictionary | Missing required columns reject the whole file; invalid rows are identified and rejected while valid rows may continue. |
| I6 | C4 → C5 | Validated operational records and import metadata | Database insert result and transaction outcome | SQL rows over PostgreSQL protocol/TCP | Constraint or connection failure rolls back the transaction and marks the batch failed. |
| I7 | C2 ↔ C5 | Read queries with scope/date range; planning-setting updates | Occupancy, forecasts, staffing estimates, flags, settings | SQL rows over database connection | Query over two seconds or connection error returns 503 to C1. |
| I8 | C6 ↔ C5 | Historical rows for the last 365 days | Forecast rows containing run ID, scope, target date, predicted admissions, predicted occupied beds, generated time, and model name | SQL rows over database connection | Fewer than 60 valid days means no forecast for that scope. A write failure marks the run failed and preserves the previous successful forecast. |
| I9 | C7 ↔ C5 | Forecast rows, department capacity threshold, patients-per-staff settings, and staff-on-shift information | Capacity/staffing flags and staffing-estimate rows | SQL rows over database connection | Missing settings use the 90% capacity default where applicable; a missing staffing ratio must not be invented. Write failures are logged and retried according to the planning policy. |
| I10 | C4 → C6 | Import batch ID and affected department identifiers | One-way trigger; no direct response | In-process Python object/dictionary | Forecast failure does not undo the import. C6 manages the ForecastRun record and status. |
| I11 | C2 ↔ C6 | Scope and horizon_days | Run ID, status, and data errors | In-process Python object/dictionary | Missing or invalid data produces no forecast and a data-validation error. |
| I12 | C6 → C7 | Forecast run ID | Number of flags created | In-process Python object/dictionary | C7 failure does not invalidate forecast results; the error is logged and flags may be reevaluated later. |
| I13 | C3 ↔ C5 | User email lookup | User ID, password hash, and role | SQL query/row | Unknown email returns the same generic login error as an incorrect password. |

### 5.1 Interface Details

**I5 — Upload Processing**

The validation report contains the import batch identifier, accepted-row count, rejected-row count, and row-level errors.

**I6 — Database Import**

Validated operational records are submitted through a database transaction. If insertion fails, the transaction is rolled back.

**I7 — Operations and Planning Queries**

A database query exceeding two seconds or a database connection error returns HTTP 503 to C1 through C2.

**I8 — Forecast Data**

C6 retrieves historical records from C5 and stores forecast results. A successful run publishes forecast values. A failed run does not replace the previous successful forecast.

**I9 — Planning Data**

The 90% default applies only to the capacity threshold. It must not be used as a default staffing ratio.

**I10 — Import-Triggered Forecasting**

I10 is a one-way trigger. C4 sends the import batch identifier and affected department identifiers to C6 after a successful import commit. C6 creates and manages the ForecastRun record. C2 retrieves forecast status separately through the forecast-status endpoint.

**I11 — Forecast Requests**

C2 sends the requested scope and forecast horizon to C6. The response includes the run identifier, status, and any data errors.

## 6. REST API Specification

The CareFlow API uses the `/api/v1/` base path.

### 6.1 Endpoint Summary

| Method | Endpoint | Purpose | Input | Successful Result |
|---|---|---|---|---|
| POST | `/api/v1/auth/login` | Authenticate a user. | Email and password JSON. | Access token, user ID, and role. |
| POST | `/api/v1/auth/logout` | End the current client session. | Current authenticated token. | Logout/session confirmation. |
| GET | `/api/v1/operations` | Retrieve current operational information. | Scope and date-range query parameters. | Operational summaries and records. |
| POST | `/api/v1/uploads` | Submit a CSV file for validation and import. | Multipart CSV file. | Import result and validation report. |
| GET | `/api/v1/uploads/{batch_id}` | Retrieve upload status and validation results. | Import batch UUID. | Upload status and validation report. |
| POST | `/api/v1/forecasts` | Request a new forecast. | Scope and horizon_days JSON. | HTTP 202, run ID, QUEUED status, and submitted timestamp. |
| GET | `/api/v1/forecasts/{run_id}` | Retrieve forecast status and results. | Forecast run UUID. | Run status and available forecast results. |
| GET | `/api/v1/planning` | Retrieve staffing estimates and planning flags. | Scope and date-range filters. | Staffing estimates and planning flags. |

### 6.2 Login Endpoint

**POST `/api/v1/auth/login`**

The endpoint receives email and password credentials. C3 retrieves the user account from C5 and verifies the submitted password against the stored password hash.

Successful authentication returns a signed JWT with a maximum lifetime of 60 minutes, the user ID, and the user's assigned role.

Invalid credentials return a generic authentication error.

### 6.3 CSV Upload Endpoint

**POST `/api/v1/uploads`**

The endpoint accepts a CSV file submitted by an authorized Data Manager.

The file must:

- Use UTF-8 encoding.
- Contain all required column headers.
- Be no larger than 10 MB.
- Contain valid department/date observations.
- Follow the numerical validation rules in Section 3.4.

The backend must verify that the authenticated user has the Data Manager role before processing the file.

**Expected authorization results**

| User Role | Expected Result |
|---|---|
| Administrator | HTTP 403 Forbidden |
| Bed Manager | HTTP 403 Forbidden |
| Charge Nurse | HTTP 403 Forbidden |
| Data Manager | May proceed to file validation if authentication and other checks pass. |

These results must be tested by calling the backend endpoint directly with tokens for each role. Testing only whether the dashboard hides the upload button is not sufficient.

The endpoint returns an import batch identifier and validation results.

**GET `/api/v1/uploads/{batch_id}`**

This endpoint retrieves the status and validation results associated with an upload batch.

The implementation must retain or otherwise retrieve the corresponding batch status and report. The persistence mechanism must remain consistent with the C5 database design.

### 6.4 Forecast Endpoint

**POST `/api/v1/forecasts`**

Example request:

```json
{
  "scope": "ICU",
  "horizon_days": 7
}
```

Example successful response:

```json
{
  "run_id": "example-run-id",
  "status": "QUEUED",
  "submitted_at": "2026-11-20T18:15:00Z"
}
```

The endpoint returns HTTP 202 Accepted when a valid forecast request is queued.

Forecast processing is asynchronous. The client retrieves status and available results through:

`GET /api/v1/forecasts/{run_id}`

The valid run states are:

- QUEUED
- RUNNING
- SUCCESS
- FAILED

If a matching forecast request for the same scope and horizon is already QUEUED or RUNNING, the system reuses the existing run ID rather than creating a duplicate active run.

When a run succeeds, its result includes predicted admissions and occupied-bed values for each requested forecast date. The dashboard must display both forecast measures for all seven dates in the primary workflow.

### 6.5 Standard API Error Response

Example:

```json
{
  "error_code": "INVALID_SCOPE",
  "message": "The requested department does not exist.",
  "request_id": "example-request-id"
}
```

The example values are illustrative and do not represent an actual system record.

### 6.6 HTTP Error Statuses

| Status | Meaning |
|---|---|
| 400 | Invalid request parameters. |
| 401 | Missing or invalid authentication. |
| 403 | User does not have permission. |
| 404 | Requested resource not found. |
| 413 | Uploaded file exceeds the maximum size. |
| 422 | Invalid or insufficient operational data. |
| 429 | Request rate limit exceeded, if rate limiting is enabled. |
| 500 | Unexpected internal server error. |
| 503 | Required service or database unavailable. |

### 6.7 Authorization Requirements

Protected endpoints require a valid authentication token and an authorized role.

C2 performs server-side authorization checks before forwarding requests to internal components.

The dashboard may hide unavailable actions, but interface visibility does not replace backend authorization.

The endpoint-to-role mapping follows the team-approved role-access matrix in Section 3.3. Only the Data Manager role may upload CSV files. Unauthorized upload attempts must be rejected by the backend with HTTP 403.

## 7. Technology Stack

The following technologies form the planned CareFlow stack. Exact package versions must be taken from the project's dependency files rather than assumed.

| Layer | Technology | Reason for Selection |
|---|---|---|
| Frontend | React and TypeScript | Supports the dashboard, user interaction, department filters, charts, and accessible data presentation. |
| Backend API | Python and FastAPI | Provides REST endpoints, request validation, authentication integration, and component coordination. |
| Database | PostgreSQL | Provides relational storage, keys, constraints, and transactions for operational and planning data. |
| ORM and migrations | SQLAlchemy and Alembic | Support database access and controlled schema changes. |
| Data processing | pandas and NumPy | Support CSV processing, data validation, and numerical operations. |
| Machine learning | scikit-learn and XGBoost | Provide forecasting-model options that can be evaluated against a baseline. |
| Backend validation | Pydantic | Supports structured request and data validation. |
| Visualization | Plotly.js | Supports dashboard charts and interactive operational displays. |
| Containerization | Docker | Provides a repeatable deployment environment. |
| Cloud environment | Azure for Students | Provides the planned student cloud environment within the available credit. |
| Source control and automation | GitHub and GitHub Actions | Support source control, collaboration, and deployment workflows. |

### 7.1 Technology Constraints

- Use free or open-source tools where possible.
- Keep Azure usage within the available student credit.
- Avoid paid GPU training and premium always-on cloud services.
- Use local development and model training when practical.
- Record exact dependency versions from the actual project configuration.
- Do not commit database credentials or other secrets to the repository.

## 8. Project Constraints

The following constraints are part of the CareFlow project and must be followed during implementation.

| ID | Constraint | Technical Consequence |
|---|---|---|
| CON-01 | The project has no funding beyond team resources and the Azure for Students allowance of $100 in credit for 12 months. The project must use free/open-source tools and the student Azure environment. | Use small Azure deployment tiers and free/open-source software. Avoid paid GPU training and premium always-on services. |
| CON-02 | Access to restricted real hospital data requires appropriate training, institutional approval, and a data-use agreement. | Use synthetic data for the initial implementation. Do not use restricted hospital records without required approval. |
| CON-03 | The initial system uses synthetic, aggregated department-level operational data. Patient names, dates of birth, medical record numbers, and other patient identifiers are excluded. | Keep the CSV format and database schema at department/day level. Do not introduce patient-level entities or identifiers. |
| CON-04 | Browser/API communication must use HTTPS, and protected application functionality must require authentication and role-based access. | Enforce authentication and authorization on the backend. Frontend visibility alone is not an access-control mechanism. |
| CON-05 | Database credentials must be stored in GitHub Actions secrets rather than committed to the repository. Database firewall rules must restrict access to the backend address. | Keep credentials outside source control and restrict database access to the backend. |
| CON-06 | Forecasts must be presented as estimates with measured error compared with a baseline. Staffing alerts are estimates that require human review. | Clearly label forecasts and alerts as decision-support information. Do not implement autonomous clinical decisions, automatic bed assignments, or automatic staffing changes. |

### 8.1 Constraint Implementation

**CON-01 — Budget**

Monitor cloud-resource usage and avoid services that could exceed the available student credit. Use local development and model training where practical.

**CON-02 — Restricted Data**

Use synthetic data for the initial implementation. Do not introduce real hospital data without the required institutional approval, training, and data-use agreement.

**CON-03 — Privacy**

Keep the CSV format and database entities at the aggregated department/date level. Do not collect or store patient names, dates of birth, medical record numbers, or other patient identifiers.

**CON-04 — Secure Communication and Access**

Use HTTPS for browser/API communication. Protected endpoints must require authentication, and the backend must enforce role authorization.

**CON-05 — Secrets and Database Access**

Store database credentials in GitHub Actions secrets rather than source code. Restrict database firewall access to the backend address. Do not include credentials in logs or committed configuration files.

**CON-06 — Human Review and Forecast Evaluation**

Evaluate forecasts using MAE and compare their performance with a baseline. Clearly label forecasts and staffing alerts as estimates. Users remain responsible for reviewing the information. The application must not automatically assign beds or change staff schedules.

## 9. Error and Edge-Case Handling

The following behavior defines how CareFlow handles invalid input, failed operations, and unavailable services.

| ID | Component | Condition | Required Behavior |
|---|---|---|---|
| EC-01 | C1 | User is not authenticated. | Display the login page. |
| EC-02 | C1/C2 | Authentication token expires. | Reject the protected request and require the user to authenticate again. |
| EC-03 | C2/C3 | User attempts an operation outside their role permissions. | Return HTTP 403 and do not execute the operation. |
| EC-04 | C4 | File is larger than 10 MB. | Reject the file and return a file-size error. |
| EC-05 | C4 | File has an unsupported format or encoding. | Reject the file and identify the supported CSV format. |
| EC-06 | C4 | CSV contains invalid individual rows. | Reject invalid rows and identify their row numbers and reasons in the validation report. |
| EC-07 | C4 | Required CSV headers are missing. | Reject the entire file. |
| EC-08 | C4/C5 | Database fails during import. | Roll back the transaction and mark the import as failed. |
| EC-09 | C5 | Occupied beds exceed bed capacity. | Reject the invalid observation. |
| EC-10 | C5 | Duplicate department/date observation is submitted. | Prevent duplicate records and report the conflict. |
| EC-11 | C5 | Observation references a nonexistent department. | Reject the record through database referential-integrity enforcement. |
| EC-12 | C5 | Database connection is unavailable. | Return an appropriate service-unavailable response. |
| EC-13 | C6 | Fewer than 60 valid historical days are available. | Do not generate a forecast for the affected scope; return a data error. |
| EC-14 | C6 | Multiple forecast runs overlap. | Track runs by unique IDs and apply the duplicate-active-run policy. |
| EC-15 | C6 | Required historical features are missing. | Stop forecast generation and record the missing fields. |
| EC-16 | C6 | Forecast model or execution environment fails. | Set the run status to FAILED and preserve the previous successful forecast. |
| EC-17 | C7 | Predicted occupancy reaches or exceeds 100%. | Generate a critical capacity flag. |
| EC-18 | C7 | Repeated forecast runs generate duplicate flags. | Apply deduplication using department, date, and flag type. |
| EC-19 | C7 | Required staffing settings are missing. | Do not invent a staffing ratio. Mark the estimate unavailable and display a configuration warning. |
| EC-20 | C7 | Database write for planning flags fails. | Log the failure and retry evaluation during the next processing cycle. |
| EC-21 | Supporting function | Configuration contains an invalid threshold. | Reject the configuration and retain the last valid value where safe. |
| EC-22 | Supporting function | Multiple components write logs simultaneously. | Use a thread-safe or process-safe logging mechanism. |
| EC-23 | Supporting function | A malformed logging event is generated. | Reject the malformed event without interrupting normal application processing. |
| EC-24 | Supporting function | Logging destination becomes unavailable. | Use an available local fallback and surface critical monitoring failures. |

### 9.1 Import and Forecast Failure Handling

CSV import and forecasting are separate operations.

- A missing required CSV header rejects the entire file.
- Invalid individual rows are reported and excluded from insertion.
- Valid rows are committed using a database transaction.
- A transaction failure causes rollback and prevents a partial import.
- After a successful commit, C4 triggers C6 through I10.
- A subsequent forecast failure does not undo the committed import.
- A failed forecast does not replace the previous successful forecast.

## 10. Requirements Traceability

This section maps every requirement and project constraint in Requirements Document v1.1 to the relevant design components and test cases.

### 10.1 Status Definitions

- **Designed:** The corresponding behavior is documented in the architecture or design. This does not mean implementation or testing is complete.
- **In Progress:** Implementation or verification has started but is not complete.
- **Planned:** The work remains to be completed.
- **ORPHANED:** No supporting design element has been identified. The missing design decision must be documented and assigned for resolution.

The test cases below define the planned verification approach. They do not indicate that testing has already passed.

### 10.2 Traceability Matrix

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ-01 | Authenticate users and enforce role-based access. | D0 I3/I13; D2 C2/C3, login flow, role-access matrix. | Designed | TC-01 |
| REQ-02 | Accept required UTF-8 CSV fields and enforce the 10 MB maximum size. | D0 I4/I5; D2 C1/C2/C4, CSV validation rules. | Designed | TC-02 |
| REQ-03 | Return accepted/rejected counts and row-level validation errors. | D0 I5/I6; D2 C4 ValidationReport and upload workflow. | Designed | TC-03 |
| REQ-04 | Generate and display seven-day hospital-wide or department-level admissions and occupancy forecasts. | D0 I1/I2/I8/I10/I11; D1 C5/C6; D2 C1/C2/C6 and dashboard mockup. | Designed | TC-04 |
| REQ-05 | Reject forecasts when fewer than 60 valid historical days are available. | D0 I8/I11; D1 C6; D2 C6 and insufficient-data behavior. | Designed | TC-05 |
| REQ-06 | Display current and predicted occupancy and capacity flags using the 90% default threshold. | D0 I1/I7/I9; D1 C5/C7; D2 C1/C7 and configuration rules. | Designed | TC-06 |
| REQ-07 | Calculate staffing estimates and staffing gaps using department configuration. | D0 I1/I9/I12; D1 StaffingEstimate; D2 C1/C7 and missing-configuration behavior. | Designed | TC-07 |
| REQ-08 | Provide accessible chart alternatives, labeled controls, and accessible errors. | D0 I1; D2 C1 dashboard and accessibility behavior. | Designed | TC-08 |
| NFR-01 | Return stored operational information within 3 seconds under the defined workload. | D0 I2/I7; D1 C5; D2 C2 and I7 error behavior. | Designed | TC-09 |
| NFR-02 | Complete a seven-day forecast within 120 seconds under the defined workload. | D0 I8/I10/I11; D1 C6; D2 C6 forecast lifecycle. | Designed | TC-10 |
| NFR-03 | Return a CSV validation report within 30 seconds for the defined sample workload. | D0 I5/I6; D2 C4 validation process. | Designed | TC-11 |
| NFR-04 | Enforce HTTPS, signed JWT expiration, and server-side role authorization. | D0 I2/I3/I13; D2 C2/C3 and authentication flow. | Designed | TC-12 |
| NFR-05 | Provide table equivalents for all charts and keyboard access to primary tasks. | D0 I1; D2 C1 dashboard and accessibility behavior. | Designed | TC-13 |
| NFR-06 | Preserve the previous successful forecast when a new forecast fails. | D0 I8/I10/I12; D1 ForecastRun; D2 C6 and forecast failure behavior. | Designed | TC-14 |
| NFR-07 | Use relational constraints and transaction handling to preserve data integrity. | D1 C5 ERD; D2 C4/C5, I6, and import edge cases. | Designed | TC-15 |
| NFR-08 | Exclude patient-identifiable information from the initial implementation. | D0 data-flow constraints; D1 C5; D2 C4/C5. | Designed | TC-16 |
| NFR-09 | Support containerized deployment in the selected Azure environment. | D0 architecture rationale; project deployment plan; technology stack. | Planned | TC-17 |
| CON-01 | Limited project budget and free/open-source technology requirement. | D0 architecture rationale; project deployment plan. | Designed | TC-18 |
| CON-02 | Restricted real data requires approval and a data-use agreement. | Week 3 Constraints Essay; D0 data-source boundary; D2 scope. | Designed | TC-19 |
| CON-03 | Synthetic aggregated data only; no patient identifiers. | D0 data flow; D1 C5; D2 C4/C5. | Designed | TC-20 |
| CON-04 | HTTPS and backend authentication/role authorization. | D0 I2/I3/I13; D2 C2/C3. | Designed | TC-12 |
| CON-05 | Secrets outside source control and database access restricted to the backend. | Week 3 Constraints Essay; D0 deployment boundary; project deployment plan. | Planned | TC-21 |
| CON-06 | Forecasts and staffing alerts are estimates requiring human review. | D1 C6/C7; D2 C1/C7 and project scope. | Designed | TC-22 |

### 10.3 Relationship to Earlier D2 Requirement IDs

D2 uses FR-01 through FR-05 for its original functional requirements. The current Requirements Document uses REQ-01 through REQ-08 to provide more detailed and independently testable requirements.

The original D2 functional requirements map as follows:

| Original D2 Requirement | Current Requirement |
|---|---|
| FR-01 — Seven-day admissions and bed-occupancy forecasts | REQ-04 |
| FR-02 — Monitor current and predicted bed occupancy by department | REQ-06 |
| FR-03 — Estimate staffing requirements and identify possible shortages | REQ-07 |
| FR-04 — Upload and validate operational CSV files | REQ-02 and REQ-03 |
| FR-05 — Accessible operational reports and forecast information | REQ-08 |

The NFR identifiers in Requirements Document v1.1 are the current requirements baseline. Their descriptions should be taken from that document rather than assumed to match earlier D2 descriptions.

### 10.4 Design Gaps

No requirement is intentionally marked ORPHANED in this version. D0, D1, and D2 provide design elements for each requirement.

Two areas require particular attention during implementation:

**Forecast display**

REQ-04 requires the dashboard to display both predicted admissions and predicted occupied beds for all seven future dates. The dashboard, forecast service, and forecast interfaces provide the design basis. TC-04 must verify the complete display behavior.

**Backend upload authorization**

Only the Data Manager may upload CSV files. The C3 role matrix and C2 authorization behavior define this restriction. TC-01, TC-02, and TC-12 must verify it through direct backend API requests.

If a future review identifies a requirement without supporting design:

1. Mark its Design Component cell as ORPHANED.
2. Explain the missing design decision in this section.
3. Assign an owner and target date.
4. Identify the design document that must be updated.
5. Do not mark the requirement as fully designed until the gap is addressed.

## 11. Verification and Test Plan

The following test cases define how CareFlow requirements will be verified.

| Test ID | Test Description |
|---|---|
| TC-01 | Test valid and invalid login, JWT verification, token expiration, and role access. Attempt protected operations directly through the API. Verify that Administrator, Bed Manager, and Charge Nurse receive HTTP 403 when uploading a CSV and that Data Manager can proceed to validation. |
| TC-02 | Test required CSV headers, UTF-8 format, a file at the 10 MB limit, an oversized file, and upload authorization using all four roles. Verify backend rejection of unauthorized roles. |
| TC-03 | Test missing headers, invalid dates, negative values, occupied beds exceeding capacity, duplicate department/date records, and validation-report contents. Verify accepted and rejected row counts and row-level errors. |
| TC-04 | Generate seven-day admissions and occupancy forecasts for hospital-wide and department-level scopes. Verify that the dashboard displays both predicted admissions and predicted occupied beds for all seven future dates. |
| TC-05 | Submit a forecast request with fewer than 60 valid historical days. Verify that no new successful forecast is published. |
| TC-06 | Test predicted occupancy below, equal to, and above the 90% capacity threshold. Verify the correct department and date capacity flags. |
| TC-07 | Calculate staffing estimates using configured patients-per-staff values and known available-staff counts. Test missing staffing configuration and verify that the estimate is marked unavailable. |
| TC-08 | Verify chart data-table alternatives, labeled controls, accessible errors, and keyboard navigation. |
| TC-09 | Measure operational query response times under the three-department, one-year workload. |
| TC-10 | Measure forecast execution time under the three-department, one-year workload. |
| TC-11 | Measure validation time for the planned 90-day, three-department CSV sample. |
| TC-12 | Test HTTPS, missing/invalid/expired JWTs, 60-minute expiration, and server-side role authorization. Include direct API authorization checks. |
| TC-13 | Perform keyboard-only walkthroughs and inspect every chart for an equivalent data table. |
| TC-14 | Simulate forecast-processing and forecast-write failures. Verify FAILED status and continued availability of the previous successful forecast. |
| TC-15 | Test primary keys, foreign keys, unique constraints, invalid observations, and transaction rollback. |
| TC-16 | Inspect CSV files, database schema, and test data for patient-identifiable information. |
| TC-17 | Deploy the application using Docker in the selected Azure for Students environment and record resource consumption. |
| TC-18 | Review selected technologies and hosting resources against the project budget and free/open-source constraint. |
| TC-19 | Verify that no restricted real hospital dataset is used without required approval and a data-use agreement. |
| TC-20 | Inspect the CSV format, database schema, and generated test data for patient names, dates of birth, medical record numbers, and other patient identifiers. |
| TC-21 | Inspect repository contents and history for committed credentials. Verify that deployment secrets are configured outside source control and database access is restricted to the backend address. |
| TC-22 | Inspect dashboard wording and system behavior to verify that forecasts and alerts are presented as estimates requiring human review. |

Test results must be recorded separately from the test plan. A test case should only be marked passed after the test has actually been performed and its result documented.

## 12. Review and Approval

### 12.1 Project Team Approval

The revised Technical Specification version 1.2 was reviewed and approved by all three CareFlow team members on November 30, 2026.

| Team Member | Approval | Date |
|---|---|---|
| Vaishnavi Koduri | Approved | November 30, 2026 |
| Nurik Najmiddinov | Approved | November 30, 2026 |
| Gunnar Heiert | Approved | November 30, 2026 |

### 12.2 Advisor Feedback

Dr. Yu Zhao reviewed the earlier project documents and provided written feedback on November 30, 2026.

He stated that the requirements were generally clear, specific, and testable. He considered nine Must Have requirements reasonable, but recommended that essential functionality for each user story be included in the initial implementation. He also confirmed that limiting CSV uploads to the Data Manager role was reasonable, provided the restriction is enforced and tested by the backend.

The team incorporated this feedback by:

- Updating the requirements baseline to Requirements Document v1.1.
- Clarifying that the dashboard must display predicted admissions and occupied-bed values for all seven forecast dates.
- Expanding TC-04 to verify forecast display, not only forecast generation.
- Expanding TC-01, TC-02, and TC-12 to verify backend authorization.
- Explicitly documenting the expected HTTP 403 response for unauthorized CSV upload attempts.
- Retaining the team-approved role-access matrix with CSV upload restricted to Data Manager.

This section records the feedback received and the resulting changes. It does not represent the revised document as separately approved by the advisor.

## 13. Document Maintenance

This document is the current technical reference for CareFlow.

Changes to architecture, components, interfaces, API behavior, database entities, technology choices, or error handling must be reflected in this specification.

Changes that affect system requirements must also be reflected in Requirements Document v1.1 or a later approved version.

The D0, D1, and D2 diagrams must remain consistent with this document. If an architectural or interface change is made, the affected diagrams and traceability entries must be updated.

Design status, implementation status, and test status must be tracked separately. A documented design does not automatically mean that a feature has been implemented or verified.
