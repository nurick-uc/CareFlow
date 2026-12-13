# Detailed System Design 2 (Design D2)

## 1. Header, Conventions, and D2 Overview

### 1.1 Project Title and Goal Statement

Project Title: CareFlow

Goal Statement:

CareFlow is an hospital operations and resource planning platform designed to help hospital
administrators anticipate patient demand by forecasting admissions and bed occupancy for the next
seven days and identifying potential capacity and staffing shortages. The system processes historical,
aggregated hospital operational data and presents forecasts, staffing estimates, and planning alerts
through an accessible web dashboard.

The initial system uses synthetic operational data representing three hospital departments: Emergency,
Medical-Surgical, and Intensive Care Unit (ICU). The platform supports operational planning and human
decision-making but does not provide clinical diagnoses, treatment recommendations, automatic bed
assignments, or automatic staff scheduling.

### 1.2 Design Conventions

The following conventions are used throughout the CareFlow design diagrams.

Symbol or notation                               Meaning

Rounded rectangle                A software component developed by the CareFlow team

Database cylinder                A persistent relational database

Rectangle                        A processing step, operation, or function

Diamond                          A conditional decision or branching point

Solid arrow                      Normal information or control flow

Dashed arrow                     Optional flow, dependency, or recovery path

Red arrow                        Error or failure path

Yellow decision diamond          Validation or conditional decision

Blue component identifier C1–C7 Identifies one of the seven CareFlow software components

PK                               Primary key

FK                               Foreign key

I1–I13                           Numbered interfaces established in Design D0

Each diagram includes a title, identifies the relevant components or process, and uses a legend where
needed. Database diagrams identify primary keys, foreign keys, and relationships. Process diagrams use
directional arrows to show the sequence of operations and movement of information.

Dates use the YYYY-MM-DD format. Timestamps use UTC in ISO 8601 format. Forecasted admissions are
measured in patients per day, occupied beds are measured in beds, occupancy is expressed as a
percentage, and staffing values are measured in staff members.

Interface identifiers and component names remain consistent with D0. Any proposed change to an
established interface must be reflected in the corresponding D0 and D2 specifications.

### 1.3 Two-Minute System Overview

CareFlow is a hospital operations and resource planning platform that helps hospital administrators, bed
managers, and charge nurses understand current hospital capacity and anticipate future resource
requirements.
The system receives historical operational data through CSV uploads. This information includes daily
admissions, discharges, occupied beds, bed capacity, and staff members on shift for each department.
The uploaded data is validated and stored in a relational database.

Design D0 established the high-level architecture of CareFlow, identifying seven software components,
their responsibilities, their interfaces, and the movement of information throughout the system.

Design D1 provided detailed designs for three components: C5 Operations Database, C6 Forecasting
Service, and C7 Planning and Alerts. These components define the relational data model, forecasting
algorithms, database interactions, staffing estimates, and capacity warning rules.

Design D2 completes the remaining four components: C1 Web Dashboard, C2 Backend API, C3
Authentication Module, and C4 Data Ingestion. It also specifies supporting functions for authorization,
notifications, configuration management, logging, and error handling.

The completed architecture supports an end-to-end workflow in which users authenticate, upload
operational data, request forecasts, review predicted admissions and bed occupancy, and identify
potential staffing and capacity shortages through an accessible dashboard.

The overall architecture illustrates how the seven CareFlow components interact to support hospital
operations and resource planning. C1 provides the user-facing dashboard, while C2 serves as the central
API layer. C3 handles authentication and authorization, and C4 validates and imports operational CSV
data. C5 provides persistent storage for operational observations, forecast results, user accounts, and
planning information. C6 generates seven-day admissions and bed-occupancy forecasts, while C7
evaluates forecast results and produces capacity and staffing flags.

The numbered interfaces I1–I13 identify the communication paths established in Design D0. The
architecture follows a layered client-server approach with a data-ingestion and forecasting pipeline. The
initial implementation uses a modular monolithic backend and a shared relational database rather than
independently deployed microservices.

The diagram provides a system-wide view of the component responsibilities and information flow. The
subsequent sections describe the individual components, their data models, behaviors, interfaces, and
error-handling decisions in greater detail.
![Figure 1. CareFlow Overall System Architecture and Component Interfaces](./D2_Figure1_System_Architecture.png)

**Figure 1. CareFlow Overall System Architecture and Component Interfaces**

Figure 1 provides the system-wide view of CareFlow and establishes the component boundaries and
numbered interfaces used throughout this design. The dashboard communicates with the backend API,
while the backend coordinates authentication, data ingestion, database operations, forecasting, and
planning. The Operations Database remains the persistent source of truth. The figure is intended to
orient the reader before the detailed component specifications in Section 2.

### 1.4 D2 Scope

D2 provides detailed designs for the components not fully specified in D1.

The four primary components covered in D2 are:

### 1. C1 – Web Dashboard

### 2. C2 – Backend API

### 3. C3 – Authentication Module

### 4. C4 – Data Ingestion

The designs for C5 Operations Database, C6 Forecasting Service, and C7 Planning and Alerts remain
established by D1.

D2 also completes the system-wide interface specifications, error-handling policies, requirements
traceability, and design rationale.
The architecture remains a layered client-server system combined with a data-processing and forecasting
pipeline. The application uses a modular monolithic backend rather than introducing unnecessary
independent microservices.

### 1.5 Known Gaps and Open Questions

The following limitations and open questions are recognized in the current CareFlow design and must be
considered during implementation and evaluation:

### 1. Synthetic data: The initial implementation uses synthetic, aggregated hospital operational data

rather than live hospital information systems. The results therefore demonstrate system
functionality and do not establish performance in a real hospital environment.

### 2. Forecast accuracy: Forecast quality depends on the amount, quality, and representativeness of

historical observations. Additional evaluation is required to determine whether the selected
forecasting approach performs adequately across different departments.

### 3. Staffing assumptions: Staffing estimates depend on configurable department-level planning

assumptions. They are decision-support estimates and must not be interpreted as official staffing
recommendations.

### 4. External integrations: Real-time integrations with hospital information systems are outside the

initial project scope.

### 5. User evaluation: The system requires evaluation with representative users to assess usability and

whether the dashboard supports operational planning tasks.

### 6. Accessibility verification: Screen-reader compatibility, keyboard navigation, and other

accessibility requirements must be verified through testing rather than assumed from the
interface design.

### 7. Human oversight: The application does not automatically assign beds, modify staffing schedules,

or make clinical decisions. Users remain responsible for reviewing forecasts and planning flags.

### 8. Model evaluation: Additional testing is required to determine whether the forecasting model

performs consistently across departments with different operational patterns.

### 9. Deployment constraints: The initial deployment is constrained by the available Azure for

Students credits and will use small-scale infrastructure. Deployment performance and resource
consumption must be evaluated within those limits.

These limitations define the boundaries of the initial implementation and identify areas for future
validation or improvement.

## 2. Finished Components – The D2 Diagrams

### 2.1 C1 – Web Dashboard

![Figure 2. CareFlow Hospital Operations Dashboard Mockup](./D2_Figure2_Dashboard_Mockup.png)

**Figure 2. CareFlow Hospital Operations Dashboard Mockup**

Figure 2 illustrates the proposed CareFlow dashboard and the information presented to hospital
operations users. The interface includes summary indicators for admissions, occupied beds, occupancy,
and staffing gaps; seven-day admissions and occupancy forecasts; department-level comparisons;
planning alerts; and recent CSV upload results.

The values displayed in the mockup are synthetic demonstration values used to illustrate the proposed
interface. They do not represent actual hospital operations or validated forecast performance. The
dashboard includes tabular information alongside graphical charts so that users can review the
underlying values without relying exclusively on visual representations.

### 2.1.1 Component Description

C1 Web Dashboard is the user-facing component of CareFlow. It provides an accessible browser interface
through which hospital administrators, bed managers, charge nurses, and data managers interact with
the system.

The dashboard displays operational summaries, historical information, admission forecasts, bed
occupancy predictions, staffing estimates, and capacity warnings.

C1 communicates with C2 Backend API to retrieve information and submit requests. It does not directly
communicate with the database.

The dashboard provides the following primary functions:

- Display current hospital operational information.

- Display admission and bed occupancy forecasts for the next seven days.
- Allow users to select hospital-wide or department-specific information.

- Display staffing estimates and potential shortages.

- Allow authorized data managers to upload CSV files.

- Display CSV validation results.

- Display system errors and forecast status.

- Provide accessible equivalents for charts and visual information.

### 2.1.2 C1 Data Model

C1 does not maintain an independent persistent database. It maintains temporary client-side state
required to display information and manage user interactions.

Data Object                           Attributes                                  Description

Represents the currently
UserSession       access_token, user_role, expires_at
authenticated session

Stores the selected dashboard
DashboardFilter scope, from_date, to_date
filters

run_id, forecast_dates, forecast_values,             Holds forecast information for
ForecastView
generated_at                                         display

department, admissions, discharges,                  Holds operational summary
OperationsView
occupied_beds, bed_capacity                          information

filename, upload_status, rows_accepted,
UploadView                                                             Holds CSV upload results
rows_rejected

ErrorView         error_code, message, request_id                      Holds user-visible error information

UIState           selected_page, loading, selected_department          Controls the current interface state

These objects represent temporary frontend state rather than additional relational database tables.

### 2.1.3 C1 Behavior

The dashboard follows this processing sequence:

### 1. The application starts in the user's browser.

### 2. C1 checks whether a valid authentication session exists.

### 3. If the user is not authenticated, C1 displays the login page.

### 4. After successful authentication, the dashboard loads.

### 5. C1 requests the user's authorized operational information through C2.

### 6. The dashboard displays available operational summaries.

### 7. The user selects a department or hospital-wide scope.

### 8. C1 sends the selected filters to C2.

### 9. C2 returns the requested operational information and forecast results.

### 10. C1 displays the information through charts, KPI cards, and accessible data tables.

### 11. If the user uploads a CSV file, C1 performs basic file type and size checks.

### 12. C1 submits the file through C2.

### 13. C1 displays the validation report returned by the system.

### 14. If an error occurs, C1 displays an accessible error message and provides an appropriate retry or

correction option.

### 15. The user can log out or return to the login page when the authentication token expires.

### 2.1.4 C1 Interface Specification
### 2.1.4 C1 Interface Specification

Interface Connection                 Input                             Output                   Protocol

Login information, department         Dashboard pages, charts,         Browser
I1        User ↔ C1 selection, date filters, file         tables, warnings, validation     interface over
selection                             results                          HTTPS

JSON responses, forecasts,
API requests, authorization                                         REST over
I2        C1 ↔ C2                                         operational summaries, error
token, filters, upload requests                                     HTTPS
messages

Browser file
I4        User → C1 Selected CSV file                     File selection result
interface

### 2.1.5 C1 Error Handling

C1 handles frontend validation failures, expired authentication sessions, unsuccessful API requests, and
unavailable services.

Invalid inputs are displayed next to the relevant field. Expired sessions return the user to the login page.
Temporary network failures display a retry option. Existing successfully retrieved information remains
visible when appropriate, with an indication that the displayed data may be outdated.

All errors must be accessible to users who rely on assistive technology.

### 2.2 C2 – Backend API

### 2.2.1 Component Description

C2 Backend API serves as the central communication layer between the web dashboard and the internal
CareFlow components.
It receives HTTPS requests from C1, validates request parameters, verifies authentication and
authorization through C3, and routes requests to the appropriate components.

C2 communicates with C4 for CSV ingestion, C5 for database operations, C6 for forecasting requests, and
C7 for planning information.

The backend uses FastAPI and Python and returns structured JSON responses.

C2 is designed as a stateless application layer. Persistent operational information remains stored in C5.

### 2.2.2 C2 Data Model

C2 does not maintain an independent persistent data model. It uses request, response, and error objects
during request processing.

Data Object                    Attributes                              Description

APIRequest       request_id, endpoint, method, user_id Represents an incoming API request

APIResponse      request_id, status_code, response_body Represents an API response

APIError         error_code, message, details, request_id Represents an application error

ForecastRequest scope, horizon_days                         Contains forecast request parameters

PlanningRequest scope, from_date, to_date                   Contains planning information filters

UploadRequest filename, file_content, uploader_id           Contains upload information

These objects are temporary application data structures and are not additional database entities.

### 2.2.3 C2 Behavior

### 1. C2 receives an HTTPS request from C1.

### 2. The API identifies the requested endpoint and HTTP method.

### 3. The request parameters and data formats are validated.

### 4. C2 extracts the authorization token when the endpoint requires authentication.

### 5. C2 sends the token to C3 for authentication and authorization verification.

### 6. If authentication fails, C2 returns HTTP 401.

### 7. If authorization fails, C2 returns HTTP 403.

### 8. If the request is valid, C2 routes it to the appropriate internal component.

### 9. C4 processes CSV upload requests.

### 10. C5 handles operational data retrieval and storage requests.

### 11. C6 processes forecast requests.

### 12. C7 provides staffing estimates and capacity flags.

### 13. C2 receives the result from the internal component.

### 14. The result is formatted into a standardized JSON response.

### 15. C2 returns the response to C1.

### 16. Unexpected errors are logged and returned using standardized error responses.

### 2.2.4   C2 API Endpoint Specification

The following endpoints define the proposed REST API contract between the dashboard and the
CareFlow backend.

Method          Endpoint                                       Description
POST /api/v1/auth/login           Authenticates a user and returns an access token
POST /api/v1/auth/logout          Ends the current client session
GET    /api/v1/operations         Retrieves current operational information
POST /api/v1/uploads              Submits a CSV file for validation and import
GET    /api/v1/uploads/{batch_id} Retrieves the processing status and validation results for an upload
POST /api/v1/forecasts            Requests a new forecast
GET    /api/v1/forecasts/{run_id} Retrieves forecast status and available results
GET    /api/v1/planning           Retrieves staffing estimates and planning flags

Protected endpoints require a valid authentication token and an authorized role. C2 performs server-
side authorization checks before forwarding a request to an internal component. The dashboard may
hide unavailable actions from users, but interface visibility does not replace backend authorization.

### 2.2.5 Forecast Request Interface

Endpoint: POST /api/v1/forecasts

Request:

{
"scope": "ICU",
"horizon_days": 7
}

Successful response:

{
"run_id": "example-run-id",
"status": "QUEUED",
"submitted_at": "2026-11-20T18:15:00Z"
}

The endpoint returns HTTP 202 Accepted when the forecast request is successfully queued.
The forecast run is processed by C6. The status endpoint returns QUEUED, RUNNING, SUCCESS, or
FAILED.

Forecast processing is asynchronous. When C2 accepts a valid forecast request, it returns HTTP 202
Accepted with a unique run identifier and the initial QUEUED status. C6 then processes the run
independently of the original HTTP request. The client retrieves the current run status and, when
available, the forecast results through GET /api/v1/forecasts/{run_id}.

A run transitions from QUEUED to RUNNING and then to either SUCCESS or FAILED. Only a successful run
publishes new forecast values for dashboard display. If a run fails, the failure is recorded and the most
recent successful forecast remains available.
### 2.2.6 Standardized API Error Responses

HTTP Status                          Meaning

400           Invalid request parameters

401           Missing or invalid authentication

403           User does not have permission

404           Requested resource not found

413           Uploaded file exceeds the maximum size

422           Invalid or insufficient operational data

429           Request rate limit exceeded, if rate limiting is enabled

500           Unexpected internal server error

503           Required service or database unavailable

Example error response:

{
"error_code": "INVALID_SCOPE",
"message": "The requested department does not exist.",
"request_id": "example-request-id"
}

### 2.2.7 C2 Error Handling

C2 validates incoming requests before forwarding them to other components. Invalid parameters return
a 400 response. Missing or invalid credentials return 401. Insufficient permissions return 403. Invalid
operational data returns 422.

If C5 or another required dependency becomes unavailable, C2 returns 503 instead of returning
incomplete or misleading information.
Unexpected exceptions are logged with a request identifier. Sensitive information, including passwords
and access tokens, is excluded from logs.

### 2.3 C3 – Authentication Module

### 2.3.1 Component Description

C3 Authentication Module verifies the identity and access permissions of CareFlow users.

It ensures that only authenticated users can access protected application functionality and that users can
perform only operations permitted by their assigned roles.

The four user roles identified in D0 are:

### 1. Administrator

### 2. Bed Manager

### 3. Charge Nurse

### 4. Data Manager

C3 communicates with C2 through I3 and retrieves account information from C5 through I13.

The initial design uses JSON Web Tokens (JWTs) with a 60-minute expiration, consistent with the D0
interface specification.

### 2.3.2 C3 Data Model

User account information is stored in C5. C3 uses the following account and authentication data.

Entity or Object                  Attributes                                Description

user_id, email, password_hash, role,
User                                                       Stores the user's account information in C5
active

token_id, user_id, issued_at,          Represents token information during
AuthenticationToken
expires_at                             authentication

AuthorizationResult user_id, role, authorized, reason        Represents the outcome of an access check

AuthenticationToken is a logical token representation. A separate persistent session table is not
introduced unless the team explicitly chooses to persist sessions.
![Figure 3. Authentication and Role-Based Access Control Flow](./D2_Figure3_Authentication_RBAC_Flow.png)

**Figure 3. Authentication and Role-Based Access Control Flow**

Figure 3 illustrates the login and authorization process. During login, C3 retrieves the user's account
information from C5, verifies the submitted password against the stored password hash, and issues a
signed JSON Web Token when authentication succeeds. For protected requests, C2 asks C3 to verify
the token and the user's role. Invalid or expired tokens result in HTTP 401, while authenticated users who lack
permission for a requested operation receive HTTP 403.

### 2.3.3 C3 Behavior

### 1. C3 receives login credentials from C2.

### 2. C3 checks that the email and password fields are present.

### 3. C3 retrieves the corresponding user account from C5.

### 4. C3 checks whether the account exists and is active.

### 5. The submitted password is verified against the stored password hash.

### 6. If credentials are invalid, C3 returns a generic authentication error.

### 7. If credentials are valid, C3 generates a signed JWT.

### 8. The token includes the user ID, assigned role, and expiration information.

### 9. C3 returns the token and associated user information to C2.

### 10. For protected requests, C3 verifies the token signature and expiration.

### 11. C3 checks whether the user's role is authorized to perform the requested operation.

### 12. C3 returns an authentication and authorization result to C2.

### 2.3.4 Role-Based Access Control

The following is the proposed access-control matrix and must be confirmed by the team.

Function            Administrator Bed Manager Charge Nurse Data Manager

View hospital-wide dashboard Yes                Yes            No            No

View department dashboard Yes                   Yes            Yes           No

View forecasts                  Yes             Yes            Yes           No

Request new forecast            Yes             No             No            No

View staffing estimates         Yes             Yes            Yes           No

Upload CSV data                 Yes             No             No            Yes

Modify planning settings        Yes             No             No            No

Authorization is enforced by the backend. Hiding a dashboard feature does not replace server-side
authorization.

### 2.3.5 C3 Interface Specification

Interface Connection             Input                                Output

I3         C2 ↔ C3     Email, password, or JWT Access token, user ID, role, authentication result

I13        C3 ↔ C5     Email or user ID         User account record and password hash

Authentication and authorization errors are returned to C2 using standardized error results.

### 2.3.6 C3 Security and Error Handling

Passwords are never stored in plaintext. Only secure password hashes are stored in C5.

The authentication module rejects expired, invalid, or incorrectly signed tokens. Invalid credentials
produce the same general login error to prevent disclosure of whether an account exists.

If C5 is unavailable, authentication fails safely rather than granting access without verification.

Authentication tokens are never written to application logs.
processing

observation_date, department,
Represents an
admissions, discharges,                                          Temporary before
ValidatedRecord                                          operational observation
occupied_beds, bed_capacity,                                     insertion into C5
that passed validation
staff_on_shift

Identifies a validation
Temporary validation
ValidationError row_number, field_name, reason           problem in an
object
individual row

Summarizes the            Returned to C2 and C1;
import_batch_id, rows_accepted,
ValidationReport                                         validation and import     persistent storage only
rows_rejected, errors
results                   if specified in D1

The ImportBatch identifier is used to correlate an upload request with its processing status and
validation results. The GET /api/v1/uploads/{batch_id} endpoint requires the system to retain or
otherwise retrieve the corresponding upload status. The implementation must use the persistence
mechanism defined in D1.

ValidatedRecord objects are created during parsing and validation. Records that pass validation are
submitted to C5 through I6. ValidationError and ValidationReport objects provide the information
needed to explain rejected rows and summarize the upload result.

C4 does not introduce a second operational database or duplicate the persistent data model owned by
C5.

### 2.4.3 C4 Validation Rules

Field                              Validation
Date                         Must use a valid YYYY-MM-DD date

Department                   Must match an existing department

Admissions                   Must be a nonnegative integer

Discharges                   Must be a nonnegative integer

Occupied beds                Must be a nonnegative integer

Bed capacity                 Must be a positive integer

Staff on shift               Must be a nonnegative integer

Occupied beds and capacity Occupied beds cannot exceed bed capacity

CSV structure                All required column headers must be present

Duplicate department/date records are not silently combined or double-counted. If more than one row
in the same uploaded file contains the same department and observation date, the conflicting rows are
rejected and identified in the validation report. If an uploaded observation conflicts with an existing
stored department/date record, the existing observation is preserved and the conflicting uploaded row is
rejected. The validation report identifies the affected row and explains the conflict.

### 2.4.4 C4 Behavior

### 1. C4 receives an uploaded CSV file from C2.

### 2. The file format and maximum permitted size are checked.

### 3. The CSV file is checked for all required column headers.

### 4. The file is parsed into individual records.

### 5. Each row is checked for valid dates and department identifiers.

### 6. Numerical values are checked for appropriate formats and ranges.

### 7. Occupied beds are checked against bed capacity.

### 8. Valid and invalid rows are separated.

### 9. If required column headers are missing, the entire file is rejected.

### 10. If individual rows contain invalid values, those rows are rejected and listed in the validation
report.

### 11. C4 submits the valid records to C5 through I6 using a database transaction.

### 12. If a database constraint or connection failure occurs during insertion, C5 rolls back the
transaction. C4 marks the import as failed and does not report the batch as successfully
committed.
### 13. If the transaction succeeds, C5 commits the valid records. The import is then recorded as
successfully committed.
### 14. C4 generates a validation report containing the accepted-row count, rejected-row count, and
validation errors.
### 15. After a successful import, C4 sends a one-way forecast trigger to C6 through I10. The trigger
identifies the import batch and affected departments. C6 creates and manages the ForecastRun
record according to the D1 forecast lifecycle.
### 16. C4 returns the import result and validation report to C2 through I5. C2 returns the result to C1 for
display. Forecast processing status is retrieved separately through the forecast-status endpoint.

A forecasting failure does not undo a successful database import. The imported operational data remains
committed, and the previous successful forecast remains available, consistent with the D0 design.

### 2.4.5 C4 Interface Specification

Interface Connection                       Input                                      Output

File bytes, uploader ID, and upload request Validation report, import batch
I5         C2 ↔ C4
metadata                                    identifier, and import result

Validated operational records and import      Database insert result and transaction
I6         C4 → C5
metadata supported by the C5 schema           outcome

Import batch identifier and affected          No direct response; C6 creates and
I10        C4 → C6
departments                                   manages the forecast run

I10 is a one-way trigger from C4 to C6. The forecast run identifier and processing status are managed by
C6 and recorded through the D1 database design. C2 retrieves forecast status and results through GET
/api/v1/forecasts/{run_id}. The run identifier is not returned directly through I10.

### 2.4.6 C4 Error Handling

A file with an unsupported format or excessive size is rejected before processing.

A file with missing required headers is rejected in full. Individual rows containing invalid values are
rejected while valid rows continue, according to the existing D0 policy.

Database failures cause the current import transaction to roll back. The user receives a failure message
and can retry after the underlying issue is resolved.

Forecast failures are recorded separately and do not reverse successful data imports.
### 2.5 Supporting Functionality: Glue Components

### 2.5.1 Authentication and Authorization

Authentication and authorization are primarily implemented by C3 and enforced by C2.

C3 verifies user credentials and token validity. C2 checks authorization before allowing access to
protected resources.

All protected operations require a valid authenticated identity and an appropriate role.

### 2.5.2 Notifications

Data Model

The notification functionality does not introduce a separate persistent database entity. It uses the
PlanningFlag records generated by C7 and stored in C5 according to D1. C1 maintains temporary
notification display state.

Data Object                       Attributes                                   Description

flag_id, department, flag_type, severity,         Represents a planning flag displayed
NotificationView
message, created_at                               to the user

Maintains temporary dashboard
NotificationState displayed_flags, unread_count, loading
notification state

Behavior

### 1. C7 evaluates forecast results against the configured capacity and staffing rules.

### 2. C7 creates planning flags and stores them in C5 through I9.

### 3. C2 retrieves planning information when C1 requests the planning endpoint.

### 4. C1 displays the available capacity and staffing notifications to authorized users.

### 5. Each notification identifies the affected department, date, flag type, severity, and relevant
planning information.

### 6. If no active flags exist, C1 displays an appropriate empty state.

### 7. If planning information cannot be retrieved, C1 displays an error and retains previously retrieved
information when available, with an indication that it may be outdated.

Notifications are informational decision-support messages. They require human review and do not
automatically modify staffing assignments or bed allocations.

Interfaces

Interface Connection                Input                                     Output

Planning flags and related
I9         C7 ↔ C5                                    Stored flag records and database operation result
identifiers

Planning-information           Planning flags, notification information, or
I2         C1 ↔ C2
request                        standardized error response

Error Handling

If flag retrieval fails, C2 returns an appropriate service error. C1 retains previously retrieved information
when possible and identifies it as potentially outdated. If C7 cannot persist a new flag, the failure is
logged and handled according to the C7 persistence policy established in D1.

### 2.5.3 Configuration Management

Data Model

Configuration management does not introduce an independent operational database. Planning
thresholds remain stored in the PlanningSetting entity in C5 according to D1. Application and
deployment settings are maintained through environment configuration.

Data Object                             Attributes                             Description

forecast_horizon, capacity_threshold,
Represents the active
ConfigurationSnapshot           minimum_history_days, csv_max_size,
application configuration
jwt_expiration

Represents the result of
setting_name, supplied_value, valid,
ConfigurationValidationResult                                                    validating a configuration
error_message
value

Behavior

### 1. Application-level settings are loaded from the configured deployment environment during
startup.

### 2. Planning settings are retrieved from C5 through the established database interface.

### 3. Configuration values are validated before use.

### 4. The forecast horizon is seven days by default, with supported request values from one through
seven days.

### 5. Forecast generation requires at least 60 days of valid historical observations.

### 6. The maximum permitted CSV upload size is 10 MB.

### 7. JWT expiration remains 60 minutes.

### 8. The default capacity threshold is 90% when a valid stored threshold is unavailable.

### 9. Staffing ratios remain department-specific configuration values. The system does not invent a
staffing ratio when the required configuration is missing.

### 10. Invalid configuration values are rejected. The last valid value is retained only where doing so is
safe and consistent with the affected operation.

Interfaces

Interface            Connection                      Input                          Output

Planning-setting retrieval or    Stored planning settings and
I7                  C2 ↔ C5
update request                   database operation result

Planning configuration
Configuration values or
I9                   C7 ↔ C5                 retrieval or flag persistence
database operation result
request

Deployment
Environment                                  Runtime settings and             Validated application
environment →
configuration                                deployment variables             configuration

Error Handling

Invalid configuration values are rejected and logged. The application uses the last valid configuration
only when it is safe to do so. If a required setting is unavailable and no approved default exists, the
affected operation is not executed. The 90% default applies to the capacity threshold only; it must not be
treated as a default staffing ratio.

### 2.5.4 Logging and Monitoring

Data Model

The initial implementation uses application-level structured logging and does not introduce a separate
operational database for logs.

Data
Attributes                                     Description
Object

timestamp, severity, component, event_type,               Represents a recorded application
LogEvent
request_id, message                                       event

timestamp, component, error_code, request_id,             Represents a recorded system
ErrorEvent
recoverable                                               failure

Represents a security-relevant user
AuditEvent timestamp, user_id, action, resource_id, outcome
action

These objects are written to the configured application logging destination. They are not operational
hospital records and are not used as forecasting input.

Behavior

### 1. Components generate structured log events for important operations and failures.

### 2. C2 assigns or propagates a request identifier for incoming API requests.

### 3. Authentication outcomes, CSV import results, validation failures, forecast requests, database
failures, and API errors are recorded.

### 4. Log events identify the component and operation involved.

### 5. Errors include a severity level and enough context to support troubleshooting.

### 6. Passwords, plaintext credentials, authentication tokens, and patient-identifiable information are
excluded from logs.

### 7. Logging failures do not interrupt normal application operations where a safe fallback is available.

Interface

Logging is an internal supporting function used by C1–C7 and the application-level glue functionality.
Components submit structured events to the LoggingHandler. This internal interaction does not
introduce a new numbered D0 interface or a separate independently deployed microservice.

Error Handling

If the configured logging destination is unavailable, the application uses the configured local fallback
mechanism. If the fallback is also unavailable, the failure is surfaced through the available application
error-handling mechanism. Logging failures are not allowed to expose sensitive data or cause an
authentication or database operation to be treated as successful when it has failed.
## 3. Edge Cases and Error Handling

### 3.1 Overview

CareFlow must handle boundary values, timing and concurrency problems, invalid or missing inputs, and
external dependency failures.

The system must not silently generate misleading forecasts or display incomplete results as successful
operations.

Each edge case is assigned an identifier and an explicit handling decision. Decisions identify the
responsible handler and state whether recovery is possible.

### 3.2 Edge-Case Table

The edge-case analysis covers the four required categories for each major component and supporting
function. Boundary-value cases address invalid ranges and limits. Timing and concurrency cases address
simultaneous or repeated operations. Bad-input cases address missing, malformed, or inconsistent
information. External-dependency cases address unavailable databases, services, or execution
environments. Each decision identifies the handling behavior, responsible handler, and whether recovery
is possible.

ID Component          Category         Edge Case                          Design Decision

C1 validates the date range before submission and
EC-               Boundary        User selects an
C1                                                  displays a correction message. Handler:
01                values          invalid date range
DashboardFormValidator. Recoverable.

User submits          C1 disables duplicate submission while a request is
EC-               Timing and
C1                            repeated forecast     pending. Handler: ForecastRequestController.
02                concurrency
requests              Recoverable.

User selects an     C1 rejects the file before upload and displays an
EC-      Bad or missing
C1                  unsupported file    explanation. Handler: FileUploadValidator.
03       input
type                Recoverable.

C1 preserves existing displayed data, displays a
EC-      External     Backend API does
C1                                      connection error, and offers retry. Handler:
04       dependencies not respond
APIErrorHandler. Recoverable.

EC-      Boundary      Forecast horizon   C2 rejects the request with HTTP 400. Handler:
C2
05       values        exceeds seven days RequestValidator. Recoverable.

When C2 receives a forecast request, it checks
whether a forecast run with the same department
Multiple identical   scope and forecast horizon is already in QUEUED
EC-      Timing and    forecast requests    or RUNNING status. If a matching active run exists,
C2
06       concurrency   arrive               C2 returns the existing run identifier rather than
simultaneously       creating a duplicate run. If no matching active run
exists, C2 creates a new forecast request. Handler:
ForecastRequestController. Recoverable.

C2 rejects the request with a standardized
EC-      Bad or missing Department code
C2                                      validation error. Handler: RequestValidator.
07       input          does not exist
Recoverable.

PostgreSQL            C2 returns HTTP 503 and logs the request
EC-      External
C2                becomes               identifier. Handler: DatabaseExceptionHandler.
08       dependencies
unavailable           Recoverable after service restoration.

C3 rejects the token and requires the user to
EC-      Boundary
C3                 JWT has expired      authenticate again. Handler: TokenValidator.
09       values
Recoverable.

Multiple login       C3 verifies each request independently and
EC-      Timing and
C3                 requests occur       applies the same authentication policy. Handler:
10       concurrency
simultaneously       AuthenticationController. Recoverable.

C3 rejects the request without attempting
EC-      Bad or missing Email or password
C3                                      password verification. Handler:
11       input          field is missing
CredentialValidator. Recoverable.

C3 fails closed and returns a service error rather
EC-      External     User database is      than granting access. Handler:
C3
12       dependencies unavailable           AuthenticationExceptionHandler. Recoverable
after database restoration.

EC-      Boundary      Uploaded CSV         C4 rejects the upload and requests a smaller file.
C4
13       values        exceeds 10 MB        Handler: UploadSizeValidator. Recoverable.

C4 assigns a unique import batch identifier to each
upload and processes each batch independently.
Duplicate department/date observations are
detected according to the C4 duplicate-record
Two data files are
EC-      Timing and                         policy. Each batch uses its own database
C4                 uploaded
14       concurrency                        transaction. A failed transaction is rolled back
simultaneously
without partially committing the batch. Handler:
ImportBatchManager and
ImportTransactionHandler. Recoverable after
correction or service restoration.

Uploaded CSV file
C4 rejects the entire file before database
does not contain
EC-      Bad or missing                     insertion and returns a validation report
C4                  one or more         identifying the missing headers. Handler:
15       input
required column     CSVHeaderValidator. Recoverable after
headers.            correcting and re-uploading the file.

Database fails        C4 rolls back the transaction and marks the import
EC-      External
C4                during record         batch failed. Handler: ImportTransactionHandler.
16       dependencies
insertion             Recoverable.

Database constraints reject the invalid
EC-      Boundary      Occupied beds
C5                                     observation. Handler: DatabaseConstraintHandler.
17       values        exceed bed capacity
Recoverable after correction.

Two uploads
A unique constraint and transaction policy prevent
attempt to insert
EC-      Timing and                         duplicate records. Handler:
C5                 the same
18       concurrency                        DatabaseTransactionHandler. Recoverable after
department/date
reconciliation.
observation

An observation
Foreign-key constraint rejects the record. Handler:
EC-      Bad or missing references a
C5                                      DatabaseConstraintHandler. Recoverable after
19       input          nonexistent
correction.
department

Database
EC-      External                           Dependent components receive a database error
C5                connection is
20       dependencies                       and return an appropriate service-unavailable
unavailable
response. Handler: DatabaseConnectionHandler.
Recoverable after restoration.

Forecast generation is stopped for the affected
Fewer than 60 days
EC-      Boundary                          scope and a data error is returned. Handler:
C6                 of valid historical
21       values                            ForecastDataValidator. Recoverable after
data are available
additional data is provided.

Runs are tracked by unique run IDs and processed
EC-        Timing and     Multiple forecast
C6                                         according to the documented execution policy.
22         concurrency    runs overlap
Handler: ForecastRunManager. Recoverable.

C6 stops the forecast and records the missing
EC-        Bad or missing Required historical
C6                                         fields. Handler: ForecastDataValidator.
23         input          features are missing
Recoverable after correction.

Forecasting model
EC-        External                            Run status becomes FAILED and the previous
C6                  or execution
24         dependencies                        successful forecast remains available. Handler:
environment fails
ForecastExecutionHandler. Recoverable after repair.

Predicted
EC-        Boundary
C7                    occupancy reaches CapacityRuleEvaluator. Recoverable through
25         values
or exceeds 100%   human planning action.

Repeated forecast    C7 applies a deduplication rule based on
EC-        Timing and
C7                    runs generate        department, date, and flag type. Handler:
26         concurrency
duplicate flags      PlanningFlagManager. Recoverable.

If a required department staffing configuration is
missing, C7 does not invent a staffing ratio or
publish an unsupported staffing estimate. C7
records the missing configuration and identifies
the staffing estimate as unavailable. The
dashboard displays a configuration warning for the
affected department. The 90% default applies only
to the capacity threshold and is not used as a
staffing default. Handler:
EC-        Bad or missing Required staffing
C7
27         input          settings are missing
PlanningConfigurationValidator. Recoverable after
valid staffing configuration is provided.

C7 logs the failure and retries evaluation during
EC-        External     Database write for
C7                                       the next processing cycle. Handler:
28         dependencies planning flags fails
PlanningPersistenceHandler. Recoverable.

Configuration       Configuration is rejected and the last valid value is
EC-        Boundary
Glue                  contains an invalid retained. Handler: ConfigurationValidator.
29         values
threshold           Recoverable.

Multiple
EC-        Timing and                         A thread-safe or process-safe logging mechanism
Glue                  components write
30         concurrency                        is used. Handler: LoggingHandler. Recoverable.
logs simultaneously

A malformed          The malformed event is rejected without
EC-              Bad or missing
Glue                        logging event is     interrupting normal application processing.
31               input
generated            Handler: LoggingHandler. Recoverable.

The system uses available local error logging and
Logging destination
EC-              External                         surfaces critical monitoring failures. Handler:
Glue                      becomes
32               dependencies                     LoggingFallbackHandler. Recoverable if fallback
unavailable
storage is available.

Return an empty notification list and display an
EC-               Boundary      No active planning
Notifications                                    empty state. Handler: NotificationController.
33                values        notifications exist.
Recoverable.

Multiple forecast
EC-                           runs generate          Deduplicate by department, date, and flag type.
Notifications Timing and
34                concurrency identical              Handler: PlanningFlagManager. Recoverable.
notifications.

A planning flag      Reject the malformed notification and log the
EC-               Bad or
Notifications missing       contains a missing validation failure. Handler: NotificationValidator.
35
input         message or severity. Recoverable after correction.

Preserve previously retrieved notifications and
The notification
EC-               External                      identify them as potentially outdated. Handler:
Notifications              endpoint becomes
36                dependencies                  APIErrorHandler. Recoverable after service
unavailable.
restoration.

The active forecast continues using its original
Configuration
EC-               Timing and                         configuration snapshot. Changes apply to
Configuration               changes while a
37                concurrency                        subsequent runs. Handler: ConfigurationManager.
forecast is running.
Recoverable.

Do not invent a staffing ratio. Mark the affected
staffing estimate unavailable and display a
EC-               Bad or missing A required staffing
Configuration                                    configuration warning. Handler:
38                input          ratio is missing.
PlanningConfigurationValidator. Recoverable after
correction.

Use the last approved cached configuration if
The configuration     available; otherwise stop the affected operation
EC-               External
Configuration              source becomes        and report an error. Handler:
39                dependencies
unavailable.          ConfigurationManager. Recoverable after
restoration.

The edge-case decisions are designed to preserve data integrity and prevent the dashboard from
presenting incomplete or failed operations as successful. Validation failures are reported to the user,
database transactions protect committed operational data, authentication and authorization failures are
handled using appropriate HTTP responses, and forecasting failures preserve the most recent successful
forecast. Recoverable failures can be retried after the underlying issue has been corrected or the
required dependency becomes available.

### 3.3 Error-Flow Diagram: CSV Upload and Forecast Processing

The following process describes the main data ingestion workflow and its failure paths.

### 1. The data manager selects a CSV file.

### 2. C1 validates the file type and size.

### 3. C2 receives the upload request.

### 4. C4 validates the CSV headers.

### 5. If required columns are missing, the entire file is rejected and an error is returned.

### 6. If the headers are valid, C4 parses and validates individual rows.

### 7. Invalid rows are separated and reported.

### 8. Valid rows are sent to C5 through a database transaction.

### 9. If insertion fails, C5 rolls back the transaction and C4 marks the batch failed.

### 10. If insertion succeeds, the transaction is committed.

### 11. C4 generates a validation report.

### 12. C4 starts a forecasting operation through C6.

### 13. If forecasting fails, the failure is recorded and the previous successful forecast remains available.

### 14. If forecasting succeeds, C7 evaluates capacity and staffing conditions.

### 15. C1 displays the import result and available planning information.

A failed forecast does not undo a successful database import.
![Figure 4. CSV Upload, Data Validation, and Error-Handling Flow](./D2_Figure4_CSV_Ingestion_Error_Flow.png)

**Figure 4. CSV Upload, Data Validation, and Error-Handling Flow**

Figure 4 illustrates the upload workflow and separates import processing from forecast processing.
Missing required CSV headers cause the entire file to be rejected, while invalid individual rows are
reported and excluded from insertion. Valid rows are committed to C5 using a database transaction. A
transaction failure causes rollback and prevents a partial import. After a successful commit, C4 triggers
C6 through I10. A subsequent forecast failure does not undo the committed import or replace the most
recent successful forecast.

### 3.4 Forecast Run State Machine

Forecast generation has a defined lifecycle.

The states are:

- QUEUED: The request has been accepted.

- RUNNING: Forecast processing is underway.

- SUCCESS: Forecast results were successfully generated and stored.

- FAILED: Forecast processing was unsuccessful.

Valid transitions:

QUEUED → RUNNING → SUCCESS

QUEUED → RUNNING → FAILED

The system must not display an incomplete or failed forecast as a successful result. A previously
successful forecast remains available if a new run fails.
![Figure 5. ForecastRun Lifecycle State Machine](./D2_Figure5_ForecastRun_State_Machine.png)

**Figure 5. ForecastRun Lifecycle State Machine**

Figure 5 defines the lifecycle of an individual forecast run. A run begins in QUEUED, transitions to
RUNNING when C6 begins processing, and reaches either SUCCESS or FAILED. A successful run publishes
its forecast values to C5 and allows C7 to evaluate planning conditions. A failed run records the error
without publishing incomplete forecast values. The most recent successful forecast remains available to
the dashboard. A subsequent request or successful import may initiate a new run with a unique run
identifier.

## 4. Requirements Traceability

### 4.1 Purpose

The requirements traceability table establishes a connection between the CareFlow requirements and
specific design elements.

Every requirement must map to at least one entity, endpoint, algorithm, interface, or figure. The table
also identifies any requirements that are not fully implemented and explains the remaining gap.

### 4.2 Functional Requirements

The functional requirements in this section are derived from the original CareFlow user stories. The
requirement identifiers provide a consistent reference between the user-facing goals and the detailed
design. Each functional requirement is mapped to specific design elements, including dashboard
components, API endpoints, database entities, processing logic, or system interfaces. The source user
story is identified below to make the relationship explicit.

How the Design Satisfies the User Story
ID          Requirement           Priority         Design Elements
Requirement

The system shall display                                               C6 generates predictions, C5 US-01 —
C1 ForecastChart, C2 forecast
FR-01 hospital admissions and bed                                            stores the results, C2       Seven-day
High         endpoints, C5 ForecastValue,
occupancy forecasts for the                                             retrieves them, and C1       demand
C6 forecasting algorithm
next seven days.                                                       displays the forecast.       forecast

The system shall allow users             C1 DepartmentFilter, C2       Users select a department    US-02 —
FR-02 to monitor current and                   operations endpoint, C5       and view historical and      Monitor bed
High
predicted bed occupancy by                DailyObservation, C6 forecast predicted occupancy          availability
department.                              output                        information.

The system shall estimate                                              C7 compares estimated         US-03 —
C5 StaffingEstimate, C7
FR-03 staffing requirements and                                              staffing needs with available Staffing
High       staffing calculation, C1
identify possible staffing                                              staffing and stores planning estimate
StaffingPanel
shortages.                                                             results.

The system shall allow                                                                               US-04 —
C1 UploadForm, C2 upload
administrators and data                                                Authorized users submit files Upload and
FR-04                                          endpoint, C4
managers to upload and        High                                     that C4 validates before      validate
CSVSchemaValidator, C5
validate operational CSV                                               records are stored in C5.     operational
DailyObservation
files.                                                                                               data

The system shall provide                                              Dashboard information is      US-05 —
accessible operational                   C1 AccessibleTable, semantic available through labeled     Accessible
FR-05 reports and forecast          High       HTML, labeled form fields,   elements and equivalent       reports and
information for users who                keyboard-accessible controls tables rather than relying    information
rely on assistive technology.                                         only on visual charts.
defined test workload.
completion.

CSV validation reports shall be
Upload processing time will
NFR- returned within 30 seconds             C4 validation pipeline, I5
Medium                              be measured against the
07 under the defined test                   validation report
validation response target.
workload.

Users can access the same
Visual charts shall have                C1 AccessibleTable,
NFR-                                                                     underlying information
equivalent tabular             High     semantic dashboard
08                                                                       without relying exclusively on
information.                            components

The system shall support
Docker provides a consistent
NFR- containerized deployment in           Docker configuration, Azure
Medium                             deployment environment and
09 the selected Azure                      deployment design
Azure hosts the application.
environment.

### 4.4 Requirements Gaps

The current design identifies several requirements that require implementation or empirical verification.
Inclusion in the design does not mean that a requirement has already been demonstrated as satisfied.

Requirement or
Current Gap                               Planned Verification
Area

Accessible tables, labeled controls, and
FR-05              keyboard interaction are included in the design, Conduct keyboard-navigation and
Accessibility      but compatibility with assistive technology has screen-reader testing.
not yet been demonstrated.

NFR-05             The three-second information-display target has Measure API, database, and
Dashboard          not yet been measured under a defined           dashboard response time using
Performance        workload.                                       representative test data.

Evaluate chronological validation
Forecast accuracy and execution time have not
NFR-06 Forecast                                               results using MAE, RMSE, and
yet been experimentally validated across the
Performance                                                   WAPE, and measure forecast
supported departments.
execution time.

NFR-07 CSV                                                        Test CSV files of different sizes,
The 30-second validation-report target has not
Validation                                                        including files near the 10 MB
yet been demonstrated.
Performance                                                       upload limit.

Deploy using the available Azure for
NFR-09             The final Azure deployment and its resource          Students environment and
Deployment         consumption have not yet been verified.              document deployment results and
resource use.

These gaps represent areas requiring implementation or verification. A requirement is not considered
fully satisfied solely because a corresponding design element has been proposed. The team will evaluate
the requirements during implementation and testing and record any remaining limitations.

### 4.5 Reverse Traceability Check

The reverse traceability review begins with each major component and supporting function and
identifies the requirement or architectural responsibility that justifies its inclusion. This check is intended
to identify both missing design coverage and functionality that has no documented purpose.

Design Element      Related Requirement                                Justification

C1 Web Dashboard FR-01 to FR-05                 Provides user interaction and accessible information.

FR-01 to FR-04, NFR-01,
C2 Backend API                               Routes requests and enforces protected access.
NFR-02
C3 Authentication
NFR-02                      Protects user accounts and application resources.
Module

C4 Data Ingestion FR-04, NFR-03, NFR-04       Validates operational data before database storage.

C5 Operations       FR-01 to FR-04, NFR-03,
Stores operational observations and planning information.
Database            NFR-04
C6 Forecasting
FR-01, FR-02, NFR-06      Generates future admissions and occupancy predictions.
Service
C7 Planning and
FR-02, FR-03              Identifies capacity and staffing issues.
Alerts

Configuration
FR-03, NFR-06             Provides consistent planning and forecasting settings.
Management

Logging             NFR-02, NFR-04            Supports security auditing and error diagnosis.

In-dashboard
FR-02, FR-03              Communicates capacity and staffing warnings.
Notifications

Protects data integrity, prevents incomplete results from
NFR-04 and applicable
Error Handling                              being reported as successful, and provides consistent
functional requirements
responses when operations fail.

The reverse traceability review confirms that each major component supports at least one functional or
non-functional requirement or provides necessary supporting functionality for a required system
operation. The review also identifies supporting functions that are necessary for security, configuration
consistency, operational visibility, and error recovery. No additional independent software component is
introduced without a documented requirement or supporting purpose.

## 5. Design Rationale

### 5.1 Purpose

This section explains why significant architectural and technical decisions were made.

Each decision identifies the selected alternative, an alternative that was considered, and the trade-off
accepted.

Decisions carried forward from D0 and D1 are referenced rather than redesigned unnecessarily.

### 5.2 Design Decisions

DR-01: Modular Monolithic Backend

We chose a modular monolithic backend over a microservices architecture because the initial project has
a limited number of components, a small expected workload, and a limited hosting budget.
We accepted the trade-off of having multiple application responsibilities deployed together because this
reduces deployment complexity, infrastructure costs, and configuration overhead.

This continues the architectural pattern established in D0.

DR-02: React and TypeScript for the Web Dashboard

We chose React and TypeScript over a basic server-rendered interface because CareFlow requires
interactive filters, charts, and dashboard components.

We accepted the trade-off of additional frontend development complexity because React provides
reusable components and supports an interactive user experience.

DR-03: FastAPI for the Backend API

We chose FastAPI over a separate Node.js backend because Python is already used by the forecasting
and data-processing components.

We accepted the trade-off of using one primary backend language because it simplifies integration
between the API, forecasting service, and data-processing functions.

DR-04: JWT-Based Authentication

We chose signed JWT access tokens over server-side session-only authentication because tokens allow
the backend to validate authenticated requests without maintaining a separate session lookup for every
request.

We accepted the trade-off that token expiration and invalidation must be handled carefully because the
initial system requires a relatively simple authentication mechanism.

DR-05: Role-Based Access Control

We chose role-based authorization over granting every authenticated user identical permissions because
administrators, bed managers, charge nurses, and data managers perform different responsibilities.

We accepted the trade-off of maintaining permission rules because restricting access is necessary to
protect operational information and prevent unauthorized actions.

DR-06: CSV-Based Data Ingestion

We chose CSV uploads over direct integration with live hospital information systems because the initial
project uses synthetic operational data and does not have approved access to real hospital systems.

We accepted the trade-off of requiring manual data uploads because this keeps the initial
implementation feasible and avoids additional integration and privacy requirements.

DR-07: In-Dashboard Notifications

We chose in-dashboard notifications over separate email or SMS messaging because the initial CareFlow
application already provides a dashboard through which users review planning flags.

We accepted the trade-off of requiring users to access the dashboard to view notifications because this
avoids additional messaging infrastructure and service dependencies.

DR-08: Accessible Tables Alongside Charts

We chose to provide equivalent data tables alongside graphical charts because users should be able to
access operational information without relying exclusively on visual representations.

We accepted the trade-off of additional interface development because accessibility is a requirement of
the original user stories.

DR-09: Transactional Database Imports

We chose database transactions over inserting CSV records individually without transaction control
because a failed import should not leave the database in an inconsistent state.

We accepted the trade-off of rolling back the current batch when a transaction fails because preserving
data integrity is more important than retaining a partially completed import.

DR-10: Synthetic Aggregated Operational Data

We chose synthetic, department-level operational data over patient-level hospital records because
access to real patient data would introduce privacy, legal, security, and approval requirements.

We accepted the trade-off that synthetic data may not represent all real-world hospital conditions
because it allows the system to be developed and evaluated without exposing protected health
information.

This decision is consistent with the D0 constraints and the D1 data model.

The decisions documented in this section build upon the architecture and constraints established in D0
and D1. The modular monolithic architecture, relational database, seven-day forecast horizon, minimum
historical-data requirement, and use of synthetic aggregated operational data are carried forward from
the earlier design stages.

D2 adds detail to the remaining component designs, including dashboard behavior, API contracts,
authentication, role-based authorization, CSV validation, notifications, configuration management, and
logging. These decisions preserve the original system boundaries while specifying the behavior needed
for implementation.

The team will maintain consistency between these decisions and the D0 interface definitions and D1
database and forecasting designs. Any change that affects an earlier design will be reflected in the
corresponding earlier design artifact.

## 6. Peer Design Review Notes

### 6.1 Feedback Received and Action Items

The following table documents the peer-review observations, the criteria associated with each
observation, and the actions taken to address the identified issues.

Review Feedback /                                                                  Due
ID Criterion                                 Action Taken             Owner           Date
Identified Issue                                                                   Priority

Supporting components,
Expanded the
particularly configuration
component
management, logging,
specifications and edge-
and notifications, needed                                                     End
case coverage to
PR-              more detailed design                                Backend                   of
Completeness                            address boundary                        Must-fix
01               specifications. Their                               Developer                 Week
conditions, concurrent
behavior under different                                                      8
operations, invalid
operating conditions was
inputs, and external
not described
dependency failures.
consistently.

The forecasting             Documented minimum
component depends on data expectations,
sufficient historical data insufficient-data
and available               handling, forecast                               End
PR-               computational resources. failure behavior, and  Forecasting                  of
Feasibility                                                                     Must-fix
02                The design needed to        preservation of the Developer                    Week
explain what happens        previous successful                              8
when the available data is forecast when a new
insufficient or forecasting forecast cannot be
cannot be completed.        generated.

Clarified the interaction
The relationship between between C6
forecasting, planning    Forecasting, C7 Planning
flags, and dashboard     and Alerts, and C1 Web
End
notifications needed     Dashboard, including
PR-                                                                  System Design Worth       of
Clarity       clearer explanation. The how forecast results are
03                                                                   Lead          considering Week
flow of information      evaluated, how
8
between these            planning flags are
components was not       generated, and how
sufficiently explicit.   notifications are
displayed.

Invalid or incomplete CSV Specified CSV header
uploads could introduce validation, invalid-row
unreliable data or        handling, rejection of                             End
PR-               interrupt the data        improperly formatted     Data Ingestion            of
Risk                                                                            Must-fix
04                ingestion process. The    uploads, and             Developer                 Week
design needed more        transaction rollback                               8
explicit validation and   behavior when an
recovery behavior.        import fails.

PR-               Database failures and     Documented failure        Backend       Worth       End
Risk
05                unavailable forecasting   handling, retry behavior, Developer     considering of
services could interrupt and preservation of the                                   Week
system operations or     previous successful                                       8
prevent updated planning forecast when a new
information from         forecast operation fails.
becoming available.

The requirements
Expanded reverse
traceability section
traceability to identify
needed more specific                                                          End
specific components
PR-              connections between                                 Documentation Worth       of
Completeness                            and design elements
06               individual requirements                             Lead          considering Week
associated with each
and the design elements                                                       8
functional and non-
responsible for satisfying
functional requirement.
them.

Documented
Configuration
configuration validation
management needed
and specified that
explicit behavior for                                                                End
staffing estimates must
PR-              missing or invalid staffing                          Backend                         of
Completeness                             be marked unavailable                       Must-fix
07               configuration values to                              Developer                       Week
when required
prevent the system from                                                              8
configuration values are
producing unsupported
missing rather than
staffing estimates.
using assumed values.

Documented how
Concurrent forecast
concurrent requests are
requests and                                                                      End
handled and specified
PR-                configuration changes                               Forecasting       Worth       of
Risk                                      that an active forecast
08                 could result in                                     Developer         considering Week
operation uses a
inconsistent processing or                                                        8
consistent configuration
conflicting results.
snapshot.

### 6.2 Summary of Peer Review Feedback

The most frequently identified criterion was completeness. Feedback emphasized the importance of
providing sufficiently detailed specifications for every system component, including supporting
components such as configuration management, logging, and notifications.

Several observations also addressed feasibility and risk. These focused on the system's ability to operate
reliably when historical data is insufficient, uploaded CSV files contain invalid information, configuration
values are missing, or external services become unavailable.

Clarity was another area of consideration, particularly regarding the relationships and information flow
between forecasting, planning, and dashboard components.
The feedback was addressed through revisions to the component specifications, edge-case table, error-
handling behavior, and requirements traceability section. These changes were intended to make the
design more complete, consistent, and implementable.

### 6.3 Issues Identified While Reviewing Other Teams

During the review of other teams' system designs, our team identified the following issues:

### 1. Incomplete component specifications: Some designs described the primary functionality of their

components but did not consistently provide corresponding data models, interfaces, behavioral
descriptions, and error-handling decisions. This made it difficult to determine whether all components
were sufficiently specified for implementation.

### 2. Insufficient failure and edge-case handling: Some designs did not fully explain how the system would

respond to invalid or missing inputs, unavailable external dependencies, concurrent operations, or failed
processing. More explicit handling of these scenarios would improve implementation clarity and system
reliability.

### 6.4 Peer Review Outcomes

The peer-review process identified areas where the CareFlow design could be strengthened before
implementation. The resulting revisions focused on:

- Improving the completeness of supporting component specifications.

- Expanding edge-case coverage across system components.

- Clarifying component interactions and data flow.

- Defining behavior for invalid inputs and unavailable dependencies.

- Improving requirements-to-design traceability.

- Documenting consistent failure recovery and data preservation behavior.

These revisions were incorporated into the D2 design documentation to improve its completeness,
clarity, feasibility, and reliability.

## 7. Conclusion

Design D2 completes the detailed design of the CareFlow architecture by specifying the remaining
system components, their data models, behaviors, interfaces, and error-handling decisions. Combined
with D0 and D1, the design describes the complete seven-component system: the Web Dashboard,
Backend API, Authentication Module, Data Ingestion, Operations Database, Forecasting Service, and
Planning and Alerts.

The design defines how users interact with the platform, how operational CSV data is validated and
stored, how forecast requests are processed, and how planning flags are generated and presented. The
edge-case analysis identifies how the system responds to invalid input, boundary conditions, concurrent
operations, and unavailable dependencies.

The requirements traceability section connects the functional and non-functional requirements to
specific design elements. The design rationale documents the technical decisions and trade-offs that
guide implementation. The peer design review records external feedback, the team's corrective actions,
and the most important observations made while reviewing other teams.

Together, D0, D1, and D2 provide a consistent technical foundation for implementing, integrating, and
testing CareFlow in the following project phase.
