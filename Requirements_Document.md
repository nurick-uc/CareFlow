# CareFlow
# Requirements Document

**Team Members:** Vaishnavi Koduri, Nurik Najmiddinov, Gunnar Heiert  
**Advisor:** Dr. Yu Zhao  
**Version:** 1.1  
**Date:** November 30, 2026  

---

## 1. Document Control

### 1.1 Version History

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | November 27, 2026 | CareFlow Team | Initial requirements based on user stories, D0, D1, and project constraints. |
| 0.2 | November 27, 2026 | CareFlow Team | Added D2 details covering components, role access, API behavior, CSV validation, and error handling. |
| 1.0 | November 27, 2026 | CareFlow Team | Established the initial team-reviewed requirements baseline. |
| 1.1 | November 30, 2026 | CareFlow Team | Revised requirement priorities and clarified essential user-story functionality based on advisor feedback. Added measurable acceptance conditions and updated the review record. |

### 1.2 Team Review

The team reviewed the revised requirements and confirmed that the proposed scope, priorities, and decisions reflect the agreed project direction.

| Team Member | Review Result | Date |
|---|---|---|
| Vaishnavi Koduri | Approved | November 30, 2026 |
| Nurik Najmiddinov | Approved | November 30, 2026 |
| Gunnar Heiert | Approved | November 30, 2026 |

## 2. Purpose and Scope

### 2.1 Purpose

This document defines the functional and non-functional requirements for CareFlow. It describes what the system is expected to do, who it supports, the constraints that guide its development, and the conditions used to verify its behavior.

The requirements are based on the CareFlow user stories, Design D0, Design D1, Design D2, and the project's documented constraints. This document serves as the requirements baseline for the technical design, implementation, and testing.

### 2.2 System Purpose

CareFlow is an AI-powered hospital operations and resource planning platform designed to help hospital personnel anticipate patient demand and plan resources.

The system uses historical, aggregated hospital operational data to generate admissions and bed-occupancy forecasts for up to seven days. It also displays current operational information, identifies potential capacity problems, and estimates staffing requirements.

The initial system uses synthetic data representing three departments:

- Emergency
- Medical-Surgical
- Intensive Care Unit (ICU)

Users provide operational data through CSV uploads. CareFlow validates the information, stores valid observations, generates forecasts, calculates planning information, and presents the results through a web dashboard.

CareFlow supports human decision-making. It does not provide diagnoses, treatment recommendations, automatic bed assignments, or automatic staff scheduling.

### 2.3 In Scope

The initial release includes:

- User authentication using email and password.
- Role-based access for Administrator, Bed Manager, Charge Nurse, and Data Manager.
- CSV uploads containing aggregated daily operational data.
- CSV validation and row-level error reporting.
- Storage of valid department-level observations.
- Current operational summaries.
- Seven-day admissions and occupied-bed forecasts.
- Forecast status tracking using QUEUED, RUNNING, SUCCESS, and FAILED.
- Capacity warnings based on configurable occupancy thresholds.
- Department-level staffing estimates and staffing-gap information.
- Accessible alternatives to charts, including data tables and labeled controls.
- Error handling for invalid requests, insufficient data, authentication failures, database failures, and forecast failures.

### 2.4 Out of Scope

The initial release does not include:

- Patient diagnosis or treatment recommendations.
- Patient-level clinical records or patient-identifiable information.
- Automatic bed assignments.
- Automatic staffing assignments or schedule changes.
- Live electronic health record (EHR) integration.
- Real-time hospital information-system feeds.
- Sensor or medical-device integration.
- Autonomous clinical or operational decisions.

These exclusions maintain the project's privacy, safety, and budget boundaries.

## 3. Stakeholders and User Goals

CareFlow supports hospital operations personnel who need to understand current capacity and anticipate future resource requirements.

| Stakeholder | System Role | Goal | Source |
|---|---|---|---|
| Hospital Administrator | Primary user | View predicted admissions and bed occupancy for the next seven days to plan hospital resources. | US-01 |
| Bed Manager | Primary user | Monitor current and predicted occupancy across departments and identify capacity problems. | US-02 |
| Charge Nurse | Primary user | Compare estimated staffing requirements with available staffing in a department. | US-03 |
| Hospital Data Manager | Supporting user | Upload and validate operational data so forecasts use accurate information. | US-04 |
| Staff member using assistive technology | Accessibility stakeholder | Access operational reports and forecast information independently. | US-05 |

### 3.1 User Stories

**US-01 — Forecast Hospital Demand**

As a hospital administrator, I want to view predicted hospital admissions and bed occupancy for the upcoming seven days, so that I can prepare for changes in patient demand and plan hospital resources.

**US-02 — Monitor Bed Availability**

As a bed manager, I want to view current and predicted bed occupancy across hospital departments, so that I can identify departments approaching capacity and prepare for possible bed shortages.

**US-03 — Estimate Staffing Requirements**

As a charge nurse, I want to compare estimated staffing requirements with available staffing levels in my department, so that I can identify possible staffing shortages and inform the appropriate personnel.

**US-04 — Provide Operational Data**

As a hospital data manager, I want to upload and validate hospital operational data, so that CareFlow uses accurate information when generating forecasts and reports.

**US-05 — Access Information Using Assistive Technology**

As a hospital staff member who uses a screen reader, I want to access operational reports and forecast information in an accessible format, so that I can independently understand information needed for my work.

## 4. Glossary

| Term | Definition |
|---|---|
| Administrator | A CareFlow user authorized to review hospital-wide operational information and forecasts and manage planning settings. |
| Bed Manager | A CareFlow user who monitors bed occupancy and capacity information. |
| Charge Nurse | A CareFlow user who reviews department-level staffing estimates and possible staffing gaps. |
| Data Manager | A CareFlow user responsible for uploading operational CSV files. |
| Department | A hospital unit represented in CareFlow, initially Emergency, Medical-Surgical, or ICU. |
| Daily Observation | An aggregated record for one department and date containing admissions, discharges, occupied beds, bed capacity, and staff on shift. |
| Forecast | An estimate of future admissions and occupied beds generated from historical observations. |
| Forecast Run | One execution of the forecasting process, identified by a unique run ID and processing status. |
| Forecast Horizon | The number of future days covered by a forecast. CareFlow supports a maximum of seven days. |
| Capacity Flag | A warning produced when predicted occupancy reaches or exceeds the configured capacity threshold. |
| Staffing Estimate | An estimate of required staff compared with available staff for a department and date. |
| Staffing Gap | The difference between estimated required staff and available staff. |
| Planning Setting | A department-level configuration containing assumptions such as capacity thresholds and patients-per-staff ratios. |
| Synthetic Data | Artificially generated operational data that does not identify real patients. |
| JWT | A signed JSON Web Token used to authenticate protected API requests. |
| RBAC | Role-Based Access Control, which restricts actions according to a user's assigned role. |
| CSV | Comma-Separated Values file used for operational-data import. |
| MAE | Mean Absolute Error, a measure of average absolute prediction error. |
| Baseline Forecast | A simple reference forecast used to compare forecasting-model performance. |
| D0 | CareFlow high-level architecture and interface design. |
| D1 | CareFlow detailed database, forecasting, and planning design. |
| D2 | CareFlow detailed dashboard, API, authentication, data ingestion, and edge-case design. |
| C1–C7 | The seven logical CareFlow software components defined in D0. |
| I1–I13 | The thirteen numbered interfaces established in D0. |
| MoSCoW | A prioritization method that classifies requirements as Must, Should, Could, or Won't Have. |

## 5. Functional Requirements

Each functional requirement has a unique identifier, a measurable statement, a priority, a source user story, and a verification method.

| ID | Functional Requirement | Priority | Source Story | Verification Method |
|---|---|---|---|---|
| REQ-01 | The system shall authenticate users using email and password and restrict protected operations according to the user's assigned CareFlow role. | Must | US-01, US-02, US-03, US-04 | Test valid and invalid credentials and attempt protected actions using all four roles. Verify authorized actions succeed and unauthorized actions are rejected. |
| REQ-02 | The system shall accept UTF-8 CSV files no larger than 10 MB containing the required fields: date, department, admissions, discharges, occupied_beds, bed_capacity, and staff_on_shift. | Must | US-04 | Upload valid files, a file at the size limit, a file exceeding the limit, and files with missing required headers. |
| REQ-03 | The system shall provide a validation report for 100% of processed CSV upload batches, containing accepted-row count, rejected-row count, and row-level errors identifying the row number, field, and reason for rejection. | Must | US-04 | Upload files containing invalid dates, negative values, invalid departments, duplicate department/date records, and occupied beds greater than capacity. Verify all rejected rows are identified. |
| REQ-04 | The system shall generate and display admissions and occupied-bed forecasts for up to seven consecutive future days for a hospital-wide or selected-department scope when at least 60 days of valid historical observations are available. | Must | US-01, US-02 | Generate forecasts for hospital-wide and individual-department scopes using at least 60 valid historical days. Verify dates and predicted values are displayed. |
| REQ-05 | The system shall reject a forecast request when fewer than 60 days of valid historical observations are available for the requested scope and return an insufficient-data error. | Should | US-01 | Submit a forecast request with fewer than 60 valid historical days and verify that no new successful forecast is published. |
| REQ-06 | The system shall display current and predicted bed occupancy by department and identify dates when predicted occupancy reaches or exceeds the configured capacity threshold. The default capacity threshold shall be 90%. | Must | US-02 | Test occupancy below, equal to, and above the configured threshold. Verify that the correct capacity flags are displayed. |
| REQ-07 | The system shall calculate and display department staffing estimates using the configured patients-per-staff assumption and available staff count, including the resulting staffing gap. | Must | US-03 | Configure a department staffing ratio and compare the system's result against an independently calculated expected estimate. Test missing configuration. |
| REQ-08 | The system shall provide accessible alternatives to 100% of graphical dashboard information, including equivalent data tables, labeled controls, and accessible error messages. | Must | US-05 | Inspect every dashboard chart for an equivalent table and complete primary user tasks using keyboard navigation and assistive technology. |

### 5.1 Functional Requirement Clarifications

- The primary forecast horizon is seven days. Supported request values may range from one through seven days.
- Forecast generation requires at least 60 days of valid historical observations for the requested scope.
- A missing required CSV header causes the entire file to be rejected.
- Invalid individual rows are rejected and identified in the validation report. Valid rows may continue through the import process.
- Duplicate department/date observations are not silently combined or double-counted.
- If a new forecast fails, the most recent successful forecast remains available.
- A successful CSV import is not undone if the subsequent forecast operation fails.
- Staffing estimates must not use an invented staffing ratio when the required department configuration is missing. The estimate is marked unavailable and the user is shown a configuration warning.

## 6. Non-Functional Requirements

Each non-functional requirement includes a measurable acceptance condition.

| ID | Non-Functional Requirement | Priority | Source Story | Verification Method |
|---|---|---|---|---|
| NFR-01 | The system shall return stored operational information and previously generated forecast results within 3 seconds for at least 95% of requests under the planned workload of three departments and one year of daily records. | Should | US-01, US-02 | Run the defined workload and record response times. Verify at least 95% of requests complete within 3 seconds. |
| NFR-02 | The system shall complete a new seven-day forecast within 120 seconds for at least 95% of forecast runs under the planned workload of three departments and one year of daily records. | Should | US-01 | Run repeated forecasts using the defined dataset and verify at least 95% complete within 120 seconds. |
| NFR-03 | The system shall complete CSV validation and return the validation report within 30 seconds for at least 95% of uploads using the planned 90-day, three-department sample file, provided the file is no larger than 10 MB. | Should | US-04 | Upload the defined sample file repeatedly and measure time until the validation report is returned. |
| NFR-04 | The system shall protect 100% of non-login API endpoints using signed JWT access tokens that expire no later than 60 minutes after issue, enforce role authorization on the server, and use HTTPS for browser/API communication. Passwords shall never be stored in plaintext. | Must | US-01, US-02, US-03, US-04 | Test every protected endpoint with missing, invalid, and expired tokens; test role permissions; inspect password storage; verify HTTPS and token expiration. |
| NFR-05 | The system shall provide an equivalent data-table view for 100% of dashboard charts and allow keyboard access to 100% of primary dashboard tasks without requiring a mouse. | Should | US-05 | Inspect each chart and complete login, navigation, filtering, upload, and report-viewing tasks using keyboard navigation. |
| NFR-06 | The system shall preserve the most recent successful forecast in 100% of tested forecast-processing and forecast-write failure scenarios and shall not publish an incomplete or failed forecast as successful. | Should | US-01, US-02 | Simulate forecast-processing and database-write failures. Verify FAILED status and continued availability of the previous successful forecast. |
| NFR-07 | The system shall use primary keys, foreign keys, unique constraints, and database transactions to prevent duplicate department/date observations and partial commits in 100% of tested invalid-import and database-failure scenarios. | Should | US-04 | Test duplicate observations, invalid department references, and transaction rollback behavior. |
| NFR-08 | The initial implementation shall store zero patient-identifiable records. Patient names, dates of birth, medical record numbers, and other patient identifiers shall not be accepted as operational-data fields. | Must | US-04 | Inspect the CSV contract, database schema, logs, and uploaded test data for patient-identifiable information. |
| NFR-09 | The system shall run all required application services using the documented container configuration and shall pass the application health check after deployment in the selected Azure for Students environment. | Should | All | Deploy the application using the documented container configuration and verify that all required services start and pass their health checks. |

### 6.1 Performance Test Workload

The following test profile will be used to evaluate performance:

- Three departments: Emergency, Medical-Surgical, and ICU.
- One year of daily operational records for dashboard and forecast performance tests.
- A 90-day, three-department sample CSV for the initial validation timing test.
- CSV uploads no larger than 10 MB.
- At least 20 repeated requests or runs for each timing test when practical, so that the 95% target can be evaluated.

The 3-second, 30-second, and 120-second values are design targets. They must be demonstrated through testing before being marked as verified.

### 6.2 Security and Reliability Clarifications

- Passwords must never be stored in plaintext.
- Authentication uses signed JWTs with a maximum expiration of 60 minutes.
- Backend authorization is required even when the frontend hides an unavailable action.
- Authentication must fail safely if the user database is unavailable.
- Passwords, plaintext credentials, access tokens, and patient-identifiable information must not appear in logs.
- A failed import transaction must roll back rather than leave partially committed data.
- A failed forecast must not replace the most recent successful forecast.
- A successful import remains committed even if the forecast triggered afterward fails.

## 7. MoSCoW Prioritization

### 7.1 Must Have

These requirements provide the essential functionality needed to support the primary user goals in the initial release.

- **REQ-01** — User authentication and role-based access.
- **REQ-02** — Required CSV upload format and 10 MB file-size limit.
- **REQ-03** — CSV validation reports with accepted/rejected counts and row-level errors.
- **REQ-04** — Seven-day admissions and occupied-bed forecasting.
- **REQ-06** — Current and predicted occupancy display and capacity warnings.
- **REQ-07** — Staffing estimates and staffing-gap information.
- **REQ-08** — Accessible chart alternatives, controls, and error messages.
- **NFR-04** — HTTPS, signed JWT authentication, password protection, and server-side role authorization.
- **NFR-08** — No patient-identifiable information in the initial implementation.

### 7.2 Should Have

These requirements improve performance, reliability, and completeness but can be implemented after the essential user-facing functionality.

- **REQ-05** — Explicit insufficient-history rejection.
- **NFR-01** — Stored information returned within 3 seconds under the defined workload.
- **NFR-02** — Forecast completed within 120 seconds under the defined workload.
- **NFR-03** — CSV validation report returned within 30 seconds.
- **NFR-05** — Keyboard accessibility for primary dashboard tasks.
- **NFR-06** — Preserve the previous successful forecast when a new forecast fails.
- **NFR-07** — Relational database integrity and transaction handling.
- **NFR-09** — Containerized deployment in the selected Azure environment.

### 7.3 Could Have

No separate Could Have requirement is assigned in this baseline. A useful enhancement may be added later if it does not displace Must Have or Should Have functionality.

### 7.4 Won't Have for This Release

The following functionality is intentionally excluded:

- Patient diagnosis or treatment recommendations.
- Patient-level clinical records.
- Automatic bed assignment.
- Automatic staff scheduling or schedule changes.
- Live EHR integration.
- Real-time hospital information-system feeds.
- Sensor or medical-device integration.
- Autonomous clinical or operational decisions.

Changes to these exclusions require a documented scope change.

## 8. Constraints

The following constraints are inherited from the project's documented constraints.

| ID | Constraint | Category | Design Consequence |
|---|---|---|---|
| CON-01 | The project has no funding beyond team resources and the Azure for Students allowance of $100 in credit for 12 months. The project must use free/open-source tools and the student Azure environment. | Economic | Use small Azure deployment tiers, free/open-source software, and local model training. Avoid paid GPU training and premium always-on services. |
| CON-02 | Access to restricted real hospital data requires appropriate training, institutional approval, and a data-use agreement. | Legal | Use synthetic data for the initial implementation. Do not use restricted hospital records without required approval. |
| CON-03 | The initial system uses synthetic, aggregated department-level operational data. Patient names, dates of birth, medical record numbers, and other patient identifiers are excluded. | Privacy | Keep the CSV contract and database schema at department/day level. Do not introduce patient-level entities or identifiers. |
| CON-04 | Browser/API communication must use HTTPS, and protected application functionality must require authentication and role-based access. | Security | Enforce authentication and authorization on the backend. Frontend visibility alone is not an access-control mechanism. |
| CON-05 | Database credentials must be stored in GitHub Actions secrets rather than committed to the repository. Database firewall rules must restrict access to the backend address. | Security | Keep credentials outside source control and restrict database ingress. Avoid paid private networking or managed key-vault services if they exceed the project budget. |
| CON-06 | Forecasts must be presented as estimates with measured error compared with a baseline. Staffing alerts are estimates that require human review. | Ethical | Clearly label forecasts and alerts as decision-support information. Do not implement autonomous clinical decisions, automatic bed assignments, or automatic staffing changes. |

### 8.1 Stakeholder Terminology

The earlier project description identifies two broad stakeholder groups: hospital administrators and department managers. D0 and D2 define four specific application roles: Administrator, Bed Manager, Charge Nurse, and Data Manager.

The four application roles are used when specifying system permissions. The two broader stakeholder groups remain useful when describing the overall audience.

The role-to-endpoint permissions are based on the D2 role-access matrix. Backend enforcement and testing are required.

## 9. Assumptions and Open Questions

| ID | Assumption or Open Question | Owner | Target Date | Status |
|---|---|---|---|---|
| AQ-01 | The initial dataset will remain synthetic and represent Emergency, Medical-Surgical, and ICU departments. | Nurik Najmiddinov | November 30, 2026 | Defined; verify final data generator and sample dataset. |
| AQ-02 | Forecast generation requires at least 60 days of valid historical observations for the requested scope. | Nurik Najmiddinov | November 30, 2026 | Defined in D0/D1/D2; verify implementation behavior. |
| AQ-03 | The default capacity threshold remains 90%, with department-specific planning settings supported. | Vaishnavi Koduri | November 30, 2026 | Defined in D1/D2; verify configuration behavior. |
| AQ-04 | The four application roles are Administrator, Bed Manager, Charge Nurse, and Data Manager. | Nurik Najmiddinov | November 30, 2026 | Defined in D0/D2; verify endpoint permissions. |
| AQ-05 | Performance tests will use three departments and one year of daily records; CSV validation tests will use the planned 90-day sample. | Vaishnavi Koduri | November 30, 2026 | Test profile defined; confirm dataset and execution environment. |
| AQ-06 | Real hospital data will not be introduced unless required institutional approvals and a data-use agreement are obtained. | CareFlow Team | November 30, 2026 | Consistent with CON-02. |
| AQ-07 | The project team consists of Vaishnavi Koduri, Nurik Najmiddinov, and Gunnar Heiert. | CareFlow Team | November 27, 2026 | Confirmed. |
| AQ-08 | The proposed D2 role-permission matrix is the working authorization baseline. | CareFlow Team | November 30, 2026 | Team accepted the proposed matrix. |
| AQ-09 | The system must retain or retrieve upload-batch status and validation results for GET `/api/v1/uploads/{batch_id}`. | Nurik Najmiddinov | November 30, 2026 | Persistence details must remain consistent with D1 and implementation. |
| AQ-10 | Partial CSV imports must clearly represent valid rows committed and invalid rows rejected. | Vaishnavi Koduri | November 30, 2026 | Batch-status vocabulary must remain consistent with implementation. |
| AQ-11 | Staffing estimates must be displayed as unavailable when the required department staffing configuration is missing. | Vaishnavi Koduri | November 30, 2026 | Defined in D2; implementation must preserve this behavior. |

## 10. Review Record

### 10.1 Team Review

All three listed CareFlow team members confirmed that they were comfortable with the revised requirements, priorities, scope, and project decisions.

| Reviewer | Review Result | Date |
|---|---|---|
| Vaishnavi Koduri | Approved | November 30, 2026 |
| Nurik Najmiddinov | Approved | November 30, 2026 |
| Gunnar Heiert | Approved | November 30, 2026 |

### 10.2 Advisor Feedback and Changes

Dr. Yu Zhao reviewed the earlier requirements and technical documents and provided feedback that the requirements were generally clear, specific, and testable. He noted that nine Must Have requirements were reasonable, but that the original priority distribution placed only three functional requirements in the Must Have category.

He recommended revisiting functional requirement priorities from the perspective of the user stories and ensuring that the essential functionality needed by each user is included in the initial implementation. He also emphasized that role permissions, including restricting CSV uploads to the Data Manager, must be enforced and tested by the backend.

The November 30 revision addresses this feedback by:

- Prioritizing the essential functions supporting all five user stories.
- Moving CSV validation reports, occupancy monitoring, staffing estimates, and accessibility into Must Have.
- Clarifying that forecasts must be generated and displayed for the user-facing demand-planning goal.
- Keeping backend authorization and its verification explicit.
- Adding measurable acceptance conditions to the requirements.

---
