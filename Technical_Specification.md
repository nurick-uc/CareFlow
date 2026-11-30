
# CareFlow — Technical Specification Document

**Team Members:** Vaishnavi Koduri; Nurik Najmiddinov  
**Advisor:** Dr. Yu Zhao  
**Version:** 1.2 — Revised technical specification  
**Date:** November 30, 2026  
**Requirements Baseline:** `Requirements_Document.md`, Version 1.1, November 30, 2026  
**Status:** Revised design specification; implementation and performance verification remain in progress.

---

# 1. Version and Change Log

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | Nov. 27, 2026 | Initial technical specification consolidated from D0, D1, and the Week 8 implementation plan. | CareFlow Team |
| 1.0 | Nov. 27, 2026 | Team-reviewed technical baseline with component descriptions, interfaces, API contracts, technology stack, and traceability. | CareFlow Team |
| 1.1 | Nov. 30, 2026 | Re-aligned traceability to Requirements Document v1.1; clarified role permissions, performance targets, and the outstanding D1 User-entity update. | Vaishnavi Koduri; Nurik Najmiddinov |
| 1.2 | Nov. 30, 2026 | Expanded authentication and authorization design; specified performance test workloads; detailed keyboard and screen-reader accessibility behavior; expanded relational schema, keys, relationships, constraints, and transaction behavior; revised traceability descriptions and test cases. | Vaishnavi Koduri; Nurik Najmiddinov |

## 1.1 Purpose and Design References

This document describes the technical architecture and intended implementation behavior of CareFlow. It defines component responsibilities, interfaces, data formats, API endpoints, error handling, database structure, technology choices, inherited constraints, and traceability between requirements and design elements.

This specification is based on:

- **Design D0:** High-Level System Architecture.
- **Design D1:** Detailed Database, Forecasting, Planning, and API Design.
- **Design D2:** Detailed Dashboard, Backend API, Authentication, Data Ingestion, and Edge-Case Design.
- **Requirements Document:** Version 1.1, November 30, 2026.

The technical design uses the requirement IDs established in Requirements Document v1.1. Those identifiers remain stable across the design and subsequent testing documents.

The status values in the traceability matrix describe the state of design documentation and alignment. A status of `Designed` does not mean that implementation or testing has passed. `In Progress` identifies design alignment or specification work that remains outstanding. `Planned` identifies implementation, configuration, or verification work that has not yet been evidenced.

---

# 2. Architecture Summary

## 2.1 Architecture Overview

CareFlow uses a browser-based, layered client-server architecture with a data-ingestion and forecasting pipeline. The initial implementation uses a modular monolithic backend rather than independently deployed microservices.

The Web Dashboard (C1) communicates with the Backend API (C2) through HTTPS. The Backend API validates requests, coordinates authentication and authorization, and routes requests to the appropriate internal components.

The Operations Database (C5) is the persistent source of truth for department information, daily operational observations, user accounts, import batch metadata, forecast runs, forecast values, planning settings, staffing estimates, and planning flags.

The architecture contains seven logical components:

| Component | Name | Responsibility | Design Reference |
|---|---|---|---|
| C1 | Web Dashboard | Displays operational summaries, forecasts, occupancy, staffing estimates, alerts, upload reports, and accessible data-table alternatives. | D0, D2 |
| C2 | Backend API | Receives dashboard requests, validates inputs, enforces authorization, coordinates internal services, and returns standardized JSON responses. | D0, D2 |
| C3 | Authentication Module | Verifies email/password credentials, issues signed JWTs, validates tokens, and evaluates role permissions. | D0, D2 |
| C4 | Data Ingestion | Receives CSV files, validates headers and rows, creates import reports, and submits valid records for storage. | D0, D2 |
| C5 | Operations Database | Stores users, departments, observations, import batches, forecast records, planning settings, staffing estimates, and flags. | D0, D1 |
| C6 | Forecasting Service | Retrieves historical observations and generates admissions and occupied-bed forecasts for the requested horizon. | D0, D1 |
| C7 | Planning & Alerts | Evaluates forecast results against capacity and staffing settings and creates planning flags and staffing estimates. | D0, D1 |

## 2.2 Primary Data Flow

The primary system data flow is:

1. A user interacts with C1 through the browser.
2. C1 communicates with C2 through I2 over HTTPS.
3. C2 invokes C3 through I3 to authenticate the user and verify authorization for protected operations.
4. For data ingestion, an authorized Data Manager submits a CSV file through C1 and C2 to C4 using I5.
5. C4 validates the file and its rows. It creates or updates import batch metadata and submits valid observations to C5 through I6.
6. C5 enforces relational constraints and commits valid records within a database transaction.
7. After a successful import commit, C4 triggers C6 through I10.
8. C6 retrieves historical observations through I8, creates a ForecastRun, generates forecast values, and records the run status.
9. C7 evaluates successful forecast results through I12 and reads planning settings through I9.
10. C2 retrieves operational data, forecast results, and planning information and returns the results to C1.
11. C1 displays the information through dashboard components, accessible charts, equivalent data tables, and status messages.

A forecast failure does not undo a successfully committed import. A failed or incomplete forecast must not replace the most recent successful forecast.

## 2.3 Deployment Model

The initial deployment uses Docker to package the application and supporting services for a small Microsoft Azure for Students environment. PostgreSQL provides relational persistence.

Model training and development can use local CPU resources. The initial architecture does not require GPU hosting, a separate message broker, independently deployed microservices, or dedicated hardware.

Deployment and CI/CD are infrastructure rather than additional runtime components. Database credentials are stored outside the source repository, using the approved GitHub Actions secrets configuration.

## 2.4 Architecture References

The architecture diagrams are maintained in the repository's `Design_Diagrams/` directory.

- D0 is the source of truth for the high-level components, interfaces, and data flow.
- D1 is the source of truth for the relational data model, forecasting behavior, and planning calculations.
- D2 is the source of truth for detailed component behavior, role authorization, dashboard behavior, ingestion behavior, and edge cases.

The D1 ERD still requires an alignment update to show the User and ImportBatch entities described in this specification. This document defines the required logical structure; it does not claim that the existing D1 diagram has already been modified.

---

# 3. Interfaces and Data Formats

## 3.1 Interface Conventions

- Browser/API communication uses HTTPS.
- API paths are versioned under `/api/v1`.
- JSON request and response bodies use UTF-8.
- Dates use `YYYY-MM-DD`.
- Timestamps use UTC ISO 8601.
- Protected endpoints require `Authorization: Bearer <JWT>`.
- Access tokens are signed and expire no later than 60 minutes after issue.
- Upload requests use `multipart/form-data`.
- CSV files use UTF-8 encoding, contain a header row, and cannot exceed 10 MB.
- Internal component calls use in-process Python objects unless the interface is a database operation.
- Database access uses PostgreSQL over TCP and transactions for batch imports.
- Standard error responses contain an HTTP status, stable error code, human-readable message, and, where applicable, field or row-level details.
- C2 and C3 enforce authorization on the server. Hiding a control in C1 is not an authorization mechanism.

## 3.2 Component Boundary Interface Table

| Interface | Boundary | Inputs | Outputs / Format | Protocol | Error Behavior |
|---|---|---|---|---|---|
| I1 | User ↔ C1 | Login credentials, scope, date range, selected file, navigation and filtering actions. | Accessible pages, charts, equivalent data tables, KPI cards, flags, and upload results. | Browser UI over HTTPS; HTML, CSS, JavaScript. | C1 displays labeled, screen-reader-announced errors and retry options. Invalid file types and sizes are rejected before upload. |
| I2 | C1 ↔ C2 | Bearer JWT, scope, horizon, date filters, upload file, and planning requests. | UTF-8 JSON containing summaries, forecasts, staffing estimates, flags, validation reports, and standardized errors. | REST over HTTPS. | 400 invalid parameters; 401 missing/invalid/expired token; 403 insufficient role; 404 missing resource; 413 oversized upload; 422 invalid or insufficient data; 503 unavailable service/database. |
| I3 | C2 ↔ C3 | Email/password for login or JWT for protected-request verification. | Access token, user ID, role, and authentication/authorization result. | In-process Python function call. | Invalid credentials produce a generic authentication error; invalid or expired token returns 401; authenticated but unauthorized role returns 403. |
| I4 | External File Source → C1 | User-selected operational CSV file. | One-way file selection. | Browser file selection; UTF-8 CSV, maximum 10 MB. | C1 rejects unsupported formats and excessive file sizes with an accessible explanation. |
| I5 | C2 ↔ C4 | File bytes, uploader ID, and upload metadata. | Import batch ID and validation report with accepted/rejected counts and row, field, and reason details. | In-process Python objects coordinated by C2. | Missing required headers reject the entire file. Invalid rows are reported and excluded; valid rows may continue. File-level format and size failures are rejected. |
| I6 | C4 → C5 | Validated observation date, department, admissions, discharges, occupied beds, bed capacity, staff on shift, and import batch ID. | Insert result and transaction outcome. | PostgreSQL over TCP; one transaction per import batch. | Constraint or connection failure rolls back the transaction. The batch is not reported as committed. |
| I7 | C2 ↔ C5 | Read queries by authorized scope/date range and planning-setting update requests. | SQL result rows for observations, forecasts, staffing estimates, flags, settings, and users as authorized. | PostgreSQL over TCP. | Database/query failure returns a service error. C1 retains prior data when possible and marks it potentially outdated. |
| I8 | C6 ↔ C5 | Historical observations for requested departments, including admissions, discharges, occupied beds, capacity, and relevant staffing history. | ForecastRun and ForecastValue records. | PostgreSQL over TCP. | Fewer than 60 valid days prevents a forecast for the affected scope. Failed writes mark the run FAILED and preserve the previous successful forecast. |
| I9 | C7 ↔ C5 | Forecast rows, department settings, capacity threshold, patients-per-staff ratio, and available staff. | PlanningFlag and StaffingEstimate records. | PostgreSQL over TCP. | Missing capacity threshold may use the documented 90% default and label it. Missing or invalid staffing ratio makes the staffing estimate unavailable. |
| I10 | C4 → C6 | Import batch ID and affected department identifiers after successful import commit. | One-way forecast trigger; C6 creates/manages ForecastRun and status. | In-process Python call. | Forecast failure does not undo committed import data. C6 records FAILED and preserves the previous successful forecast. |
| I11 | C2 ↔ C6 | Forecast scope (`ALL` or department code) and `horizon_days` (1–7). | Run ID, status, data errors, and forecast result/status information. | In-process Python call coordinated by C2. | Missing, invalid, or insufficient data returns an appropriate error; C2 returns 422 for invalid/insufficient forecast input. |
| I12 | C6 → C7 | Successful forecast run ID. | Planning evaluation result, including flags and staffing estimates created. | In-process Python call. | C7 failure is logged. Valid forecast results remain available and planning evaluation can be retried. |
| I13 | C3 ↔ C5 | Email or user ID lookup. | User row containing user ID, email, password hash, role, and active status. | PostgreSQL over TCP. | Unknown user and incorrect password produce the same generic login error. Database unavailability fails authentication closed. |

## 3.3 Authentication and Authorization Design

Authentication and authorization are handled through C2 and C3, with account information stored in C5.

### 3.3.1 Login Process

1. The user submits an email address and password through the login interface in C1.
2. C1 sends the credentials to `POST /api/v1/auth/login` through C2.
3. C2 passes the credentials to C3.
4. C3 looks up the account through I13 in C5.
5. C3 checks that the account exists, is active, and that the submitted password matches the stored password hash.
6. If authentication succeeds, C3 creates a signed JWT containing the user identity and role.
7. C2 returns the access token, token type, expiry, user ID, and role to C1.
8. C1 uses the token in the Authorization header for subsequent protected requests.

Passwords are stored as password hashes, not plaintext passwords. Authentication errors do not reveal whether an email address exists.

### 3.3.2 Token and Authorization Behavior

- The JWT is signed and has an expiration no later than 60 minutes after issue.
- Protected API requests must include a valid Bearer token.
- C2 verifies the token and requests authorization evaluation from C3.
- C3 validates token identity, expiration, and role.
- C2 checks whether the requested operation is permitted for that role.
- Missing, invalid, or expired tokens return HTTP 401.
- Valid authenticated users attempting a prohibited action receive HTTP 403.
- The backend enforces authorization even if a user manually constructs an API request or changes frontend controls.
- Authentication and authorization failures are logged without recording passwords, full tokens, or other secrets.

### 3.3.3 Role Permission Matrix

| Capability | Administrator | Bed Manager | Charge Nurse | Data Manager |
|---|---|---|---|---|
| View hospital-wide dashboard | Yes | Yes | No | No |
| View department dashboard | Yes | Yes | Yes | No |
| View forecasts | Yes | Yes | Yes | No |
| View staffing estimates | Yes | Yes | Yes | No |
| Request forecasts | Yes | No | No | No |
| Modify planning settings | Yes | No | No | No |
| Upload operational CSV files | No | No | No | Yes |
| View upload reports | No additional permission assumed | No additional permission assumed | No additional permission assumed | Yes, for own upload workflow |

The Data Manager role is limited to CSV upload functionality in the working role matrix. It does not automatically receive dashboard or forecast access.

### 3.3.4 Authentication Design Status

The authentication flow, token behavior, server-side authorization, role matrix, and account lookup interface are specified here. The corresponding D1 User entity must still be reflected in the D1 ERD. Implementation and security tests remain separate verification activities.

## 3.4 Core Relational Data Model

The Operations Database uses PostgreSQL. The relational model is designed to preserve department-level operational data, maintain referential integrity, associate imported records with their upload batches, and keep forecast runs and planning outputs traceable.

The following logical entities and relationships are required in the D1 database design.

| Entity | Primary Key | Important Fields | Purpose and Relationships |
|---|---|---|---|
| User | `user_id` | `email`, `password_hash`, `role`, `active` | Stores authenticated user accounts. Email is unique. Referenced by ImportBatch through uploader ID. |
| Department | `department_id` | `department_code`, `name` | Represents a hospital department. Parent of DailyObservation, ForecastValue, PlanningSetting, StaffingEstimate, and PlanningFlag records. |
| ImportBatch | `batch_id` | `uploader_id`, `filename`, `status`, `submitted_at`, `completed_at`, `accepted_count`, `rejected_count`, `validation_errors` | Tracks CSV uploads and their validation/import reports. References User. One batch may contain multiple DailyObservation records. |
| DailyObservation | `observation_id` | `department_id`, `import_batch_id`, `observation_date`, `admissions`, `discharges`, `occupied_beds`, `bed_capacity`, `staff_on_shift` | Stores one aggregated daily operational observation for a department. References Department and ImportBatch. |
| ForecastRun | `run_id` | `scope`, `horizon_days`, `status`, `generated_at`, `model_version`, `data_through_date`, `error_summary` | Tracks forecast execution and its lifecycle. Parent of ForecastValue, StaffingEstimate, and PlanningFlag records. |
| ForecastValue | `forecast_value_id` | `run_id`, `department_id`, `target_date`, `predicted_admissions`, `predicted_occupied_beds`, `occupancy_pct` | Stores one forecast value per department/date/run. References ForecastRun and Department. |
| PlanningSetting | `setting_id` | `department_id`, `capacity_threshold_pct`, `patients_per_staff`, `updated_at` | Stores the current planning configuration for a department. One current setting per department. |
| StaffingEstimate | `estimate_id` | `run_id`, `department_id`, `target_date`, `required_staff`, `available_staff`, `staffing_gap` | Stores staffing calculations associated with a forecast run and department. |
| PlanningFlag | `flag_id` | `run_id`, `department_id`, `target_date`, `flag_type`, `severity`, `threshold_used`, `message` | Stores capacity and staffing warnings associated with a forecast run and department. |

### 3.4.1 Required Relationships

The logical relationships are:

- **User 1 → many ImportBatch:** One user may submit multiple CSV import batches. Each batch records one uploader.
- **Department 1 → many DailyObservation:** A department may have observations for multiple dates.
- **ImportBatch 1 → many DailyObservation:** A successfully imported batch may contribute multiple valid observations.
- **ForecastRun 1 → many ForecastValue:** One forecast run contains multiple department/date forecast values.
- **Department 1 → many ForecastValue:** A department may have forecast values across multiple dates and forecast runs.
- **Department 1 → one current PlanningSetting:** Each department has at most one current planning-setting record.
- **ForecastRun 1 → many StaffingEstimate:** A forecast run may generate staffing estimates for multiple departments and dates.
- **Department 1 → many StaffingEstimate:** A department may have staffing estimates across multiple dates and runs.
- **ForecastRun 1 → many PlanningFlag:** A forecast run may produce multiple planning flags.
- **Department 1 → many PlanningFlag:** A department may have multiple flags across forecast dates and runs.

### 3.4.2 Primary Keys, Foreign Keys, and Unique Constraints

The following database constraints are required:

| Table | Constraint | Purpose |
|---|---|---|
| User | Primary key on `user_id` | Uniquely identifies each user. |
| User | Unique constraint on `email` | Prevents duplicate login accounts. |
| Department | Primary key on `department_id` | Uniquely identifies each department. |
| Department | Unique constraint on `department_code` | Prevents duplicate department codes. |
| ImportBatch | Primary key on `batch_id` | Uniquely identifies each import batch. |
| ImportBatch | Foreign key `uploader_id` → User.`user_id` | Ensures each batch is associated with an existing user. |
| DailyObservation | Primary key on `observation_id` | Uniquely identifies an observation. |
| DailyObservation | Foreign key `department_id` → Department.`department_id` | Prevents observations for nonexistent departments. |
| DailyObservation | Foreign key `import_batch_id` → ImportBatch.`batch_id` | Associates imported observations with their source batch. |
| DailyObservation | Unique constraint on (`department_id`, `observation_date`) | Prevents duplicate daily observations for the same department. |
| ForecastRun | Primary key on `run_id` | Uniquely identifies a forecast execution. |
| ForecastValue | Foreign keys `run_id` and `department_id` | Ensures each forecast value belongs to an existing run and department. |
| ForecastValue | Unique constraint on (`run_id`, `department_id`, `target_date`) | Prevents duplicate forecast values for the same run, department, and date. |
| PlanningSetting | Foreign key `department_id` → Department.`department_id` | Ensures settings belong to an existing department. |
| PlanningSetting | Unique constraint on `department_id` | Allows only one current setting per department. |
| StaffingEstimate | Foreign keys `run_id` and `department_id` | Associates each estimate with an existing forecast run and department. |
| PlanningFlag | Foreign keys `run_id` and `department_id` | Associates each flag with an existing forecast run and department. |

Numeric and status fields must also use appropriate data types and validation constraints. For example, admissions, discharges, occupied beds, and staff counts cannot be negative; bed capacity must be positive; and planning thresholds must be within their permitted range.

### 3.4.3 Import Batch Persistence

ImportBatch is the proposed persistent record for upload status and validation-report retrieval.

It contains:

- Unique batch ID.
- Uploader ID.
- Original filename.
- Submission and completion timestamps.
- Import status.
- Accepted-row count.
- Rejected-row count.
- Structured validation errors.

The proposed status values are:

- `RECEIVED`
- `VALIDATING`
- `COMPLETED`
- `COMPLETED_WITH_ERRORS`
- `FAILED`

A batch's validation errors should preserve the row number, field name, and rejection reason. The database stores operational metadata and aggregate observations only; it must not store patient-identifiable information.

The ImportBatch entity and its relationships must be added to the D1 ERD and aligned with the D2 upload behavior before the diagrams can be considered fully synchronized. Its inclusion here is a technical design specification, not a claim that the diagram has already been updated.

### 3.4.4 Transaction and Referential Integrity Behavior

CSV import processing uses a database transaction for the valid rows in a batch.

1. C4 validates the file and identifies valid and invalid rows.
2. The system creates or updates the corresponding ImportBatch record.
3. Valid rows are submitted to C5.
4. C5 checks primary keys, foreign keys, uniqueness, and field constraints.
5. If the database transaction succeeds, valid records are committed.
6. If a database constraint or connection failure prevents the transaction from completing, the transaction is rolled back.
7. The system must not report rolled-back observations as committed.
8. The import report records the final batch outcome.

A conflict with an existing department/date observation does not silently overwrite the existing observation. The incoming row is rejected and identified in the validation report.

A successfully committed import remains committed if the forecast triggered after the import subsequently fails.

## 3.5 CSV Contract and Validation

Required UTF-8 header columns:

`date,department,admissions,discharges,occupied_beds,bed_capacity,staff_on_shift`

Validation rules:

- `date` must be a valid `YYYY-MM-DD` date.
- `department` must match an existing department.
- `admissions`, `discharges`, `occupied_beds`, and `staff_on_shift` must be nonnegative integers.
- `bed_capacity` must be a positive integer.
- `occupied_beds` must not exceed `bed_capacity`.
- Missing required headers reject the entire file.
- Invalid rows are reported and excluded; valid rows may proceed.
- Duplicate department/date rows in the same file are rejected and identified.
- A conflict with an existing observation preserves the existing record and rejects the incoming row.
- Valid records are committed in a database transaction; transaction failure rolls back the batch.
- Files must use UTF-8 encoding and cannot exceed 10 MB.

The validation report contains:

- Import batch ID.
- Batch status.
- Accepted-row count.
- Rejected-row count.
- Each rejected row's row number, field, and reason.

## 3.6 API Endpoint Table

All protected endpoints require a valid Bearer JWT unless identified as the login endpoint. JSON uses UTF-8. The endpoint contract is versioned under `/api/v1`.

| Method and Endpoint | Purpose and Inputs | Success Response | Main Errors / Authorization |
|---|---|---|---|
| `POST /api/v1/auth/login` | Login body: email and password. | 200: access token, token type, expiry, user ID, and role. | 401 generic invalid email/password; 503 authentication database unavailable. Only unauthenticated endpoint. |
| `GET /api/v1/forecasts?scope=ALL&horizon_days=7` | Retrieves latest successful forecast for ALL or an existing department; horizon 1–7. | 200: run ID, status, scope, horizon, generated time, data-through date, model version, forecast array, flags, staffing array. | 400 invalid scope/horizon; 401; 403; 404 unknown department; 503 no successful forecast or database unavailable. |
| `POST /api/v1/forecasts` | Administrator-only forecast request. JSON includes scope and horizon days. | 202: run ID, status `QUEUED`, and submission timestamp. | 400 invalid parameters; 401; 403 non-administrator; 422 insufficient history/invalid data; 503 service unavailable. |
| `GET /api/v1/forecasts/{run_id}` | Retrieves a specific forecast run by UUID. | 200: run ID, status, scope, horizon, generated time, error summary, forecast, flags, and staffing. | 400 malformed UUID; 401; 403; 404 unknown run; 503 database unavailable. |
| `GET /api/v1/planning?scope=ALL&from_date=YYYY-MM-DD&to_date=YYYY-MM-DD` | Retrieves planning settings, staffing estimates, and flags. Date range inclusive, maximum 90 calendar days. | 200: scope, generated time, settings array, staffing array, flags array. | 400 invalid scope/date order/range; 401; 403; 503 planning data unavailable. |
| `POST /api/v1/uploads` | Data Manager-only multipart upload with CSV file. | Import batch ID, import status, accepted/rejected counts, and row errors. | 400 unsupported format/missing headers; 401; 403 wrong role; 413 file exceeds 10 MB; 422 invalid upload; 503 database/ingestion failure. |
| `GET /api/v1/uploads/{batch_id}` | Retrieves upload processing status and report for a batch ID. | 200: batch ID, status, accepted/rejected counts, validation errors. | 400 invalid batch ID; 401; 403; 404 unknown batch; 503 report/status unavailable. |
| `PATCH /api/v1/planning/settings/{department_id}` | Administrator-only update to a department's planning settings. | 200: updated setting and department ID. | 400 invalid setting; 401; 403 non-administrator; 404 unknown department; 422 invalid threshold/ratio; 503 database unavailable. |

The upload endpoint is the HTTP realization of D0 I2/I5. Upload batch status must be persisted consistently with the D1 data model; C4 must not introduce a second operational database.

The team must finalize the upload endpoint's exact success status code and confirm that the batch-status persistence location is consistent across D1 and D2 before implementation is considered complete.

## 3.7 Forecasting and Planning Behavior

### Forecasting — C6

1. Retrieve valid historical observations for the requested scope.
2. Require at least 60 valid historical days for every department in scope.
3. Create a ForecastRun record.
4. Set the run status to `QUEUED`.
5. Begin processing and transition the status to `RUNNING`.
6. Generate predictions for one through seven future days.
7. Persist forecast values only for a successful, complete run.
8. Set the run status to `SUCCESS` or `FAILED`.
9. Preserve the most recent successful forecast when a new run fails.

A failed or incomplete run must not be returned as a successful forecast. A request with insufficient history must identify the affected department or scope.

### Capacity Planning — C7

Occupancy percentage is calculated as:

`Occupancy Percentage = (Predicted Occupied Beds / Bed Capacity) × 100`

A warning is generated when predicted occupancy is greater than or equal to the configured threshold. A critical flag is generated at or above 100%.

The 90% default applies only when the capacity threshold is unavailable. The dashboard must identify when the default threshold is being used.

Predicted occupancy above capacity is preserved and flagged; it is not silently capped at 100%.

### Staffing Planning — C7

Required staff is calculated as:

`Required Staff = Ceiling(Predicted Occupied Beds / Patients per Staff)`

Staffing gap is calculated as:

`Staffing Gap = max(0, Required Staff − Available Staff)`

If the patients-per-staff setting is missing, zero, or negative, the system does not invent a ratio. It marks the staffing estimate unavailable and communicates the configuration problem.

Staffing outputs are estimates for human review, not clinical staffing recommendations or automatic staffing instructions.

---

# 4. Non-Functional Design and Verification

## 4.1 Performance Targets and Test Conditions

The performance targets are measurable design requirements. They are not considered verified until the implementation has been tested under the specified workload.

The planned performance-test environment uses the selected low-cost Azure for Students deployment configuration. The environment, database tier, application version, and test dataset must be recorded with the results so that measurements are reproducible.

| Requirement | Target | Defined Test Workload | Measurement |
|---|---|---|---|
| NFR-01 | Stored operational information and previously generated forecast results returned within 3 seconds. | Three departments and one year of daily observations. Test representative dashboard and API retrieval requests using the planned dataset. | Record request start and response completion times, p95 response time, and request failures. The 3-second target is evaluated against the measured response-time results. |
| NFR-02 | A new seven-day forecast completed within 120 seconds. | Three departments and one year of daily observations. Request a seven-day forecast for the full scope using the planned model and deployment configuration. | Measure from accepted forecast request to terminal `SUCCESS` or `FAILED` status. Record completion time for repeated runs and whether the 120-second target is met. |
| NFR-03 | CSV validation and report returned within 30 seconds. | A 90-day, three-department sample CSV file no larger than 10 MB, with the required headers and representative valid and invalid rows. | Measure from upload submission to validation-report availability. Record file size, row count, accepted/rejected counts, and elapsed time. |

### 4.1.1 Performance Test Procedure

For reproducible testing:

1. Record the application version, database configuration, deployment tier, and test date.
2. Prepare the three-department, one-year observation dataset for NFR-01 and NFR-02.
3. Prepare a 90-day, three-department CSV sample for NFR-03.
4. Ensure the database and application are in a known state before each test.
5. Run the relevant API or workflow using the same test inputs.
6. Record elapsed time and any failures.
7. Repeat the test sufficiently to identify inconsistent results; retain individual measurements rather than reporting only the fastest run.
8. Compare measurements with the specified target.
9. Record the test outcome as Passed or Failed only after execution.

The targets are not claims of current system performance. NFR-01, NFR-02, and NFR-03 remain Planned in the traceability matrix until implementation-level measurements are available.

## 4.2 Accessibility Design

CareFlow must support users who navigate using a keyboard or assistive technology. Accessibility behavior applies to primary dashboard tasks and report interpretation, not only to the visual appearance of charts.

### 4.2.1 Keyboard Navigation

The following primary tasks must be operable without a mouse:

- Login and logout.
- Dashboard navigation.
- Department and date-range filtering.
- Forecast viewing and navigation.
- CSV file selection and upload.
- Upload-report viewing.
- Planning and staffing-report viewing.

Keyboard behavior must include:

1. All interactive controls are reachable through keyboard navigation.
2. Focus follows a logical order that corresponds to the page layout and task sequence.
3. The currently focused control has a visible focus indicator.
4. Users can activate buttons and links using standard keyboard controls.
5. Dropdowns, filters, and form controls can be operated using the keyboard.
6. Users are not trapped in a component or dialog.
7. Modal dialogs, if used, receive focus when opened and return focus to the invoking control when closed.
8. Form validation errors are associated with their relevant fields and can be reached and understood using the keyboard.

### 4.2.2 Chart Alternatives and Equivalent Tables

Every dashboard chart must have an equivalent labeled data-table view.

For each chart:

- Provide a descriptive title that identifies the metric and reporting scope.
- Provide an accessible text description of the chart's purpose and relevant trends.
- Provide an equivalent table containing the underlying displayed values.
- Label table columns and rows so that assistive technologies can interpret the data.
- Preserve the department and date context in the table.
- Ensure that filtering the chart also updates its equivalent table.
- Do not communicate important information through color alone.

The table must contain the information necessary to understand the chart without requiring the user to interpret a visual plot.

### 4.2.3 Labels, Status Messages, and Errors

- Form fields must have programmatically associated labels.
- Buttons and interactive controls must have meaningful accessible names.
- Headings must follow a logical structure.
- Upload status changes must be communicated in text, not only through color or icons.
- Validation errors must identify the affected row and field where applicable.
- Error messages must explain the problem and, when possible, the corrective action.
- Dynamic status and error messages must be exposed to screen readers through appropriate accessible status or alert behavior.
- Color must not be the sole way to distinguish warning, critical, success, or failure states.

### 4.2.4 Accessibility Verification

Accessibility verification must include:

1. Completing each primary task using keyboard-only navigation.
2. Checking visible focus and logical focus order.
3. Verifying that no task requires a mouse.
4. Inspecting every dashboard chart for an equivalent data table.
5. Using a screen reader to verify chart titles, table headers, control labels, upload status, and error feedback.
6. Confirming that errors and warning states remain understandable without color.

NFR-05 remains In Progress until the described behavior is implemented and verified. The design requirements above specify the intended behavior; they are not evidence that the running application has passed accessibility testing.

## 4.3 Database Integrity Design

The database design supports NFR-07 through:

- Primary keys on all entities.
- Foreign keys between related records.
- Unique email addresses for user accounts.
- Unique department codes.
- Unique department/date observations.
- Unique forecast values per run, department, and target date.
- One current planning-setting record per department.
- Valid data types and nonnegative/positive numeric constraints.
- Transactional batch imports.
- Rollback when a batch transaction fails.
- Preservation of existing observations when an incoming row conflicts.

The D1 ERD must display the User and ImportBatch entities and the relationships specified in Section 3.4. The existing D1 diagram is not considered fully aligned until those entities, keys, and relationships are reflected in the diagram.

NFR-07 remains In Progress because the diagram alignment work is outstanding. The logical database requirements are documented here; implementation of the constraints must still be verified through database tests.

---

# 5. Technology Stack

| Layer | Selected Choice | Justification Tied to Requirements and Constraints |
|---|---|---|
| Frontend | React and TypeScript | Supports interactive, filterable dashboard views, labeled controls, charts, and equivalent table alternatives (REQ-06, REQ-08, NFR-05). Both are open source and fit the budget constraint (CON-01). |
| Backend/API | Python and FastAPI | Keeps API, ingestion, and forecasting in one Python ecosystem. Supports typed request validation and REST/JSON interfaces (REQ-01–REQ-07, NFR-01–NFR-04). Open source (CON-01). |
| Relational Database | PostgreSQL | Provides relational keys, constraints, indexes, and transactions for department/day observations and forecast records (NFR-07, CON-03). Open source and suitable for low-cost hosting (CON-01). |
| Data Processing | pandas and NumPy | Supports CSV parsing, data preparation, and numerical operations for the planned dataset (REQ-02, REQ-03, NFR-03). |
| Forecast Model and Evaluation | XGBoost and scikit-learn | XGBoost is the proposed structured-data forecasting model; scikit-learn supports evaluation including MAE and baseline comparison (CON-06). Training is CPU/local to control cost (CON-01). |
| Database Access and Migrations | SQLAlchemy and Alembic | Provides structured database access and controlled schema migrations (NFR-07). |
| API Validation | Pydantic | Provides typed validation and response serialization for FastAPI requests (REQ-01–REQ-07). |
| Packaging | Docker | Provides consistent local and deployment environments and supports containerized deployment (NFR-09). |
| Hosting | Microsoft Azure for Students | Uses available student credit and small service tiers; resources can be shut down between demonstrations where practical (CON-01, NFR-09). |
| Version Control and CI Secrets | GitHub and GitHub Actions secrets | Maintains source history and stores database credentials outside the repository (CON-05). |

The initial design does not require a separate message broker, microservices deployment, GPU service, dedicated hardware, or a managed key vault/private-network tier. These options are excluded because the expected workload does not justify their additional complexity or cost.

---

# 6. Known Constraints and Design Consequences

| ID | Inherited Constraint | Technical Consequence / What It Rules Out |
|---|---|---|
| CON-01 | Limited funding: $100 Azure for Students credit per student for 12 months; free/open-source tools are required. | Use small Azure tiers, Docker, open-source libraries, local CPU model training, and resource shutdown between demonstrations. Rules out paid GPU training and premium always-on services. |
| CON-02 | Restricted real hospital data requires training, institutional approval, and a data-use agreement. | Use synthetic data initially. No restricted hospital data may be accessed or used without the required approvals and agreements. |
| CON-03 | Only synthetic aggregated department-level data is permitted; patient identifiers are excluded. | CSV and database schema remain department/day level. Rules out patient-level tables, patient names, dates of birth, and medical record numbers. |
| CON-04 | HTTPS and authenticated, role-based protected functionality are mandatory. | C2/C3 enforce role permissions on the server. Frontend control visibility is supplemental and cannot replace backend authorization. |
| CON-05 | Credentials must be stored in GitHub Actions secrets; database firewall access must be restricted to the backend address. | No secrets in source code, README, logs, or committed environment files. Restrict database ingress to the backend address. Private networking and key vault services are not assumed within the available budget. |
| CON-06 | Forecasts must show measured error against a baseline; staffing alerts require human review. | Display MAE and baseline comparison and label forecasts and staffing alerts as estimates. Rules out autonomous clinical decisions, automatic bed assignments, and automatic staffing changes. |

---

# 7. Traceability Matrix

The following matrix uses the requirement and constraint IDs from `Requirements_Document.md` v1.1.

The status values describe design-document completeness, not implementation completion:

- **Designed:** The corresponding design behavior or technical approach is specified in the design baseline.
- **In Progress:** The design is documented in this specification, but a required diagram or design artifact still needs alignment or completion.
- **Planned:** Implementation, deployment, or verification work remains to be performed and has not yet been evidenced.

The test-case identifiers are proposed identifiers for the subsequent test plan. They do not indicate that tests have already passed.

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ-01 | Email/password authentication and server-enforced role permissions. | D0 C2/C3, I2/I3/I13; D1 User account entity and C5 account storage; D2 C2/C3 authentication and role authorization matrix. | In Progress | TC-01 |
| REQ-02 | UTF-8 CSV upload with required fields and 10 MB maximum. | D0 C1/C2/C4, I2/I4/I5; D1 DailyObservation and ImportBatch data contract; D2 C4 upload and validation behavior. | Designed | TC-02 |
| REQ-03 | Upload report with accepted/rejected counts and row-level errors; missing headers reject whole file. | D0 C4, I5/I6; D1 ImportBatch and DailyObservation; D2 C4 validation report and upload edge cases EC-12–EC-20. | Designed | TC-03 |
| REQ-04 | One-to-seven-day admissions and occupied-bed forecast for ALL or department scope with at least 60 valid days. | D0 C6, I8/I10/I11; D1 ForecastRun, ForecastValue, and forecasting algorithm; D2 C6 lifecycle and API behavior. | Designed | TC-04 |
| REQ-05 | Reject insufficient-history forecast and identify affected scope. | D0 C6, I8/I11; D1 minimum-history rule; D2 C6 validation and forecast errors. | Designed | TC-05 |
| REQ-06 | Display occupancy and generate threshold-based capacity flags; label the 90% default. | D0 C1/C7, I9/I12; D1 PlanningSetting, ForecastValue, PlanningFlag, and capacity algorithm; D2 C7 planning behavior. | Designed | TC-06 |
| REQ-07 | Calculate required/available staff and staffing gap; do not invent a ratio if missing. | D0 C7, I9/I12; D1 StaffingEstimate, PlanningSetting, and staffing algorithm; D2 C7 and EC-27. | Designed | TC-07 |
| REQ-08 | Equivalent chart tables, labeled controls, accessible errors, and no color-only meaning. | D0 C1/I1; D1 forecast and planning output fields used by chart/table views; D2 C1 dashboard and accessibility behavior. | Designed | TC-08 |
| NFR-01 | Stored-data and forecast retrieval within 3 seconds under the defined workload. | D0 C2/C5, I2/I7; D1 C5 indexes and relational queries; D2 C2/I7 query behavior. | Planned | TC-09 |
| NFR-02 | Seven-day forecast completion within 120 seconds under the defined workload. | D0 C6, I8/I10/I11; D1 C6 forecasting algorithm; D2 C6 run lifecycle. | Planned | TC-10 |
| NFR-03 | CSV validation report within 30 seconds for the defined 90-day, three-department file. | D0 C4, I5/I6; D1 ImportBatch and DailyObservation; D2 C4 validation pipeline. | Planned | TC-11 |
| NFR-04 | HTTPS, signed JWT expiring within 60 minutes, and server-side authorization. | D0 C2/C3, I2/I3/I13; D1 User account entity and C5 account storage; D2 C2/C3 authentication and authorization. | In Progress | TC-12 |
| NFR-05 | Keyboard-only operation of 100% of primary dashboard tasks. | D0 C1/I1; D1 forecast/planning data outputs for accessible tables; D2 C1 dashboard interaction and accessibility behavior. | In Progress | TC-13 |
| NFR-06 | Preserve previous successful forecast and never publish incomplete/failed run as successful. | D0 C6, I8/I10/I11; D1 ForecastRun and ForecastValue; D2 C6 state machine and forecast-failure flow. | Designed | TC-14 |
| NFR-07 | Relational keys, uniqueness, and atomic transactional imports. | D0 C4/C5, I6/I7; D1 ERD, primary/foreign keys, unique constraints, ImportBatch, and transaction design; D2 C4/C5 and EC-16–EC-20. | In Progress | TC-15 |
| NFR-08 | No patient-identifiable data in initial implementation. | D0 C4/C5 data flow; D1 department-level relational schema; D2 C4/C5 data contract and logging exclusions. | Designed | TC-16 |
| NFR-09 | Containerized deployment in Azure for Students. | D0 deployment boundary and architecture rationale; D1 technology choices; D2 deployment and configuration assumptions. | Planned | TC-17 |
| CON-01 | Limited budget; open-source stack and Azure for Students credit. | D0 architecture rationale; D1 stack and deployment choices; D2 deployment configuration. | Designed | TC-18 |
| CON-02 | Restricted real data requires approval, training, and agreement. | D0 data-flow boundary; D1 synthetic department-level dataset; D2 ingestion and data model. | Designed | TC-19 |
| CON-03 | Synthetic aggregated data only; no patient identifiers. | D0 C4/C5; D1 relational schema; D2 C4/C5 data contract. | Designed | TC-20 |
| CON-04 | HTTPS and authenticated RBAC for protected functionality. | D0 C1/C2/C3, I1/I2/I3; D1 User account structure; D2 C2/C3 authorization. | Designed | TC-21 |
| CON-05 | Credentials in GitHub Actions secrets; database firewall restricted to backend address. | D0 deployment/security boundary; D1 Azure/deployment stack; D2 environment configuration and logging rules. | In Progress | TC-22 |
| CON-06 | Forecast error compared with baseline; staffing alerts require human review. | D0 C6/C7; D1 model evaluation and planning algorithms; D2 C7 informational alert behavior. | In Progress | TC-23 |

## 7.1 Traceability Gaps and Required Alignment Work

The matrix identifies design references for every requirement and inherited constraint. The following items remain outstanding and are not treated as completed implementation or diagram work.

### 1. D1 User Entity

D0 and D2 require C3/I13 to retrieve user accounts. The D1 ERD must explicitly show the User entity with:

- `user_id` as primary key.
- `email` as a unique field.
- `password_hash`.
- `role`.
- `active`.

The User entity must be related to ImportBatch through the uploader ID where upload metadata is recorded. This alignment remains In Progress under REQ-01 and NFR-04.

### 2. D1 ImportBatch Entity

The upload API supports batch identifiers and report retrieval. D1 must show ImportBatch with its primary key, uploader foreign key, status, timestamps, accepted/rejected counts, and validation-report data. DailyObservation records must reference the batch that supplied them.

The team must confirm this proposed entity and update D1/D2 consistently. This is a design-alignment task, not a claim that the current ERD already contains the entity.

### 3. Keyboard Accessibility

The technical design now specifies keyboard operation, visible focus, logical focus order, accessible chart descriptions, equivalent data tables, labels, and accessible error/status messages. Implementation and screen-reader verification remain outstanding under NFR-05.

### 4. Performance Verification

The 3-second, 120-second, and 30-second targets now have explicit workloads and measurement procedures. These remain Planned until implementation-level tests produce recorded results.

### 5. Secrets and Firewall

CON-05 requires evidence that database credentials are stored in GitHub Actions secrets and database ingress is restricted to the backend address. Deployment configuration must demonstrate these controls.

### 6. Model Evaluation

CON-06 requires measured MAE compared with a baseline and human-review labels for planning outputs. D1 identifies the evaluation approach, but the final dashboard evidence and model evaluation results must be verified during implementation.

### 7. Upload Status Persistence

D2 requires retrieval by upload batch ID. The team must finalize the persistent batch-status/report mechanism and keep it consistent across D1 and D2. The design must not introduce an undocumented second operational database.

No requirement or constraint is intentionally left without a design reference or proposed test-case identifier. The outstanding work is explicitly identified above rather than represented as completed.

---

# 8. Advisor Review Record

**Review date:** November 30, 2026  
**Reviewer:** Dr. Yu Zhao  
**Review format:** Written feedback on the requirements and technical-design documents.

This record reflects written feedback.

## 8.1 Feedback Received

The advisor found the documents generally clear, specific, and testable. The advisor considered a nine-item Must Have set reasonable and achievable, but observed that only three of the nine Must requirements were functional while six were non-functional.

The advisor recommended revisiting functional requirement priorities from the perspective of the user stories.

## 8.2 Changes Reflected in the Requirements Baseline

The nine-item Must set was retained and rebalanced in Requirements Document v1.1 to five functional Must requirements:

- REQ-01
- REQ-02
- REQ-03
- REQ-04
- REQ-06

And four non-functional Must requirements:

- NFR-04
- NFR-06
- NFR-07
- NFR-08

This prioritizes the user-facing workflows for authentication, data provision and validation, demand forecasting, and capacity warnings while retaining essential security, reliability, integrity, and privacy requirements.

## 8.3 Technical Specification Revisions in Version 1.2

This version expands the technical documentation in response to the requirements baseline and the identified alignment work:

- Authentication and authorization behavior is described through the login flow, JWT handling, backend enforcement, and role matrix.
- Performance targets include explicit datasets, workloads, and measurement procedures.
- Accessibility behavior specifies keyboard operation, visible focus, chart alternatives, table behavior, labels, and error/status communication.
- Database documentation identifies the User and ImportBatch entities, their fields, relationships, keys, and constraints.
- Transactional import behavior and rollback requirements are explicitly described.
- Traceability descriptions and test identifiers are aligned with Requirements Document v1.1.

## 8.4 Outstanding Items

- Update the D1 ERD to show User and ImportBatch and their relationships.
- Confirm the role matrix and implement server-side enforcement.
- Verify keyboard and screen-reader behavior.
- Finalize upload batch status persistence consistently across D1 and D2.
- Measure the performance targets.
- Verify database constraints and transactional behavior.
- Verify model evaluation and human-review presentation.



---

**End of Technical Specification — Version 1.2**
