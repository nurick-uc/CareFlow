# CareFlow Requirements Document

**Version:** 1.2
**Date:** November 30, 2026
**Team:** Vaishnavi Koduri, Nurik Najmiddinov, Gunnar Heiert
**Advisor:** Dr. Yu Zhao
**Status:** Approved by the project team and advisor

## 1. Document Control

### 1.1 Version History

| Version | Date | Description |
|---|---|---|
| 0.1 | November 27, 2026 | Initial requirements based on project user stories and design. |
| 0.2 | November 27, 2026 | Added component, role access, API, CSV validation, and error handling details. |
| 1.0 | November 27, 2026 | Established the initial team-reviewed requirements baseline. |
| 1.1 | November 30, 2026 | Revised requirement priorities and measurable acceptance conditions following advisor feedback. |
| 1.2 | November 30, 2026 | Recorded final team and advisor approval of the revised requirements baseline. |

### 1.2 Review Record

| Reviewer | Result | Date |
|---|---|---|
| Vaishnavi Koduri | Approved | November 30, 2026 |
| Nurik Najmiddinov | Approved | November 30, 2026 |
| Gunnar Heiert | Approved | November 30, 2026 |
| Dr. Yu Zhao | Approved | November 30, 2026 |

## 2. Purpose and Scope

### 2.1 Purpose

This document defines the functional requirements, quality requirements, priorities, constraints, assumptions, and verification conditions for CareFlow. It establishes the requirements baseline used by the technical specification, implementation, and testing.

### 2.2 System Purpose

CareFlow is an AI-powered hospital operations and resource planning dashboard. It uses historical, aggregated operational data to forecast admissions and occupied beds for up to seven days. It also displays department capacity information, identifies potential capacity problems, and estimates staffing requirements.

The initial system uses synthetic daily data for three departments: Emergency, Medical-Surgical, and Intensive Care Unit (ICU). A user with the Data Manager role uploads operational data through a CSV file. CareFlow validates the file, stores valid observations, generates forecasts, calculates planning information, and presents results through a web dashboard.

CareFlow is a decision-support system. It does not diagnose or treat patients, assign beds automatically, schedule staff automatically, or make autonomous clinical or operational decisions.

### 2.3 Scope

The initial release includes:

- Email and password authentication.
- Role-based access for Administrator, Bed Manager, Charge Nurse, and Data Manager.
- CSV upload of aggregated daily department data.
- File and row validation with a detailed error report.
- Storage of valid operational observations.
- Current operational summaries and department-level views.
- Admissions and occupied-bed forecasts for up to seven days.
- Forecast status tracking.
- Capacity warnings using a default occupancy threshold of 90%.
- Staffing estimates based on configured patients-per-staff assumptions.
- Staffing gap information and accessible data-table alternatives.
- Error handling for invalid data, insufficient history, authorization failures, and processing failures.

The initial release excludes patient-level records, patient identifiers, diagnosis or treatment recommendations, automatic bed assignments, automatic staffing changes, live EHR integration, real-time hospital-system feeds, and medical-device integration.

## 3. Stakeholders and User Goals

| Stakeholder | CareFlow Role | Goal | Source |
|---|---|---|---|
| Hospital Administrator | Administrator | View predicted admissions and occupancy to support hospital resource planning. | US-01 |
| Bed Manager | Bed Manager | Monitor current and predicted occupancy and identify potential capacity problems. | US-02 |
| Charge Nurse | Charge Nurse | Compare estimated staffing needs with available department staffing. | US-03 |
| Hospital Data Manager | Data Manager | Upload and validate operational data for forecasting and reporting. | US-04 |
| Staff member using assistive technology | Any authorized role | Access operational reports and forecasts independently. | US-05 |

### 3.1 User Stories

**US-01: Forecast Hospital Demand.** As a hospital administrator, I want to view predicted admissions and bed occupancy for the next seven days so that I can prepare for changes in demand and plan resources.

**US-02: Monitor Bed Availability.** As a bed manager, I want to view current and predicted occupancy across departments so that I can identify departments approaching capacity.

**US-03: Estimate Staffing Requirements.** As a charge nurse, I want to compare estimated staffing requirements with available staffing so that I can identify possible staffing shortages and inform the appropriate personnel.

**US-04: Provide Operational Data.** As a hospital data manager, I want to upload and validate operational data so that CareFlow uses accurate information when generating forecasts and reports.

**US-05: Access Information.** As a staff member who uses assistive technology, I want accessible operational reports and forecast information so that I can independently understand information needed for my work.

## 4. Glossary

| Term | Definition |
|---|---|
| Daily Observation | Aggregated department-and-date record containing admissions, discharges, occupied beds, bed capacity, and staff on shift. |
| Forecast | Estimate of future admissions or occupied beds based on historical observations. |
| Forecast Run | One execution of the forecasting process, identified by a run ID and status. |
| Forecast Horizon | Number of future days included in a forecast, up to seven days. |
| Capacity Flag | Warning generated when predicted occupancy reaches or exceeds the configured threshold. |
| Staffing Estimate | Estimate of required staff compared with available staff. |
| Staffing Gap | Difference between estimated required staff and available staff. |
| Planning Setting | Department configuration such as capacity threshold or patients-per-staff ratio. |
| Synthetic Data | Artificially generated data that does not identify real patients. |
| JWT | Signed JSON Web Token used to authenticate protected API requests. |
| RBAC | Role-Based Access Control, which restricts actions according to user role. |
| MAE | Mean Absolute Error, a measure of average absolute prediction error. |
| D0, D1, D2 | The project's high-level architecture, detailed design, and component interaction design documents. |
| C1 to C7 | The seven logical CareFlow components. |
| I1 to I13 | The thirteen interfaces defined in D0. |
| MoSCoW | Prioritization into Must Have, Should Have, Could Have, and Won't Have. |

## 5. Functional Requirements

Each requirement has a unique identifier, a measurable statement, priority, source story, and verification method.

| ID | Requirement | Priority | Source | Verification |
|---|---|---|---|---|
| REQ-01 | The system shall authenticate users using email and password and restrict protected operations according to the user's assigned role. | Must | US-01 to US-04 | Test valid and invalid credentials and attempt protected actions using all four roles. |
| REQ-02 | The system shall accept UTF-8 CSV files no larger than 10 MB containing date, department, admissions, discharges, occupied_beds, bed_capacity, and staff_on_shift fields. | Must | US-04 | Test valid files, oversized files, missing headers, and invalid formats. |
| REQ-03 | The system shall provide a validation report for every processed upload batch, including accepted row count, rejected row count, and row-level errors identifying row number, field, and reason. | Must | US-04 | Upload files containing invalid dates, negative values, invalid departments, duplicates, and occupancy greater than capacity. |
| REQ-04 | The system shall generate and display admissions and occupied-bed forecasts for up to seven future days for a hospital-wide or selected-department scope when at least 60 days of valid historical observations are available. | Must | US-01, US-02 | Generate forecasts for hospital-wide and department scopes using at least 60 valid days. |
| REQ-05 | The system shall reject forecast requests with fewer than 60 days of valid historical observations for the requested scope and return an insufficient-data error. | Should | US-01 | Submit requests with fewer than 60 valid days and verify that no new successful forecast is published. |
| REQ-06 | The system shall display current and predicted bed occupancy by department and identify dates when predicted occupancy reaches or exceeds the configured threshold, which defaults to 90%. | Must | US-02 | Test values below, equal to, and above the configured threshold. |
| REQ-07 | The system shall calculate and display department staffing estimates using the configured patients-per-staff assumption and available staff count, including the resulting staffing gap. | Should | US-03 | Compare system calculations with independently calculated expected values and test missing settings. |
| REQ-08 | The system shall provide accessible alternatives to all dashboard charts, including equivalent data tables, labeled controls, and accessible error messages. | Should | US-05 | Inspect every chart and complete primary tasks using keyboard navigation and assistive technology. |

### 5.1 Functional Behavior

A CSV file must contain all seven required headers. A missing required header causes the file to be rejected. Invalid individual rows are identified in the validation report and are not imported. Valid rows may be imported when other rows are rejected. Duplicate department-and-date observations must not be silently combined or double counted.

Forecast generation requires at least 60 valid historical days for the requested scope. A forecast run follows QUEUED, RUNNING, and either SUCCESS or FAILED. If a new forecast fails, the previous successful forecast remains available. A successful data import remains committed even if the forecast triggered afterward fails.

Staffing estimates must be marked unavailable when the required department staffing configuration is missing. The system must display a configuration warning rather than inventing a staffing ratio.

## 6. Non-Functional Requirements

| ID | Requirement | Priority | Source | Verification |
|---|---|---|---|---|
| NFR-01 | The system shall return stored operational information and previous forecast results within 3 seconds for at least 95% of requests under a workload of three departments and one year of daily records. | Should | US-01, US-02 | Measure response times across repeated requests using the defined workload. |
| NFR-02 | The system shall complete a new seven-day forecast within 120 seconds for at least 95% of runs under the defined three-department, one-year workload. | Should | US-01 | Measure repeated forecast runs and calculate the percentage meeting the target. |
| NFR-03 | The system shall complete CSV validation and return its report within 30 seconds for at least 95% of uploads using the planned 90-day, three-department sample file, up to 10 MB. | Should | US-04 | Measure repeated validation runs using the defined sample file. |
| NFR-04 | The system shall protect all non-login API endpoints using signed JWT access tokens that expire within 60 minutes, enforce authorization on the backend, use HTTPS for browser communication, and never store passwords in plaintext. | Must | US-01 to US-04 | Test missing, invalid, and expired tokens, role restrictions, HTTPS, password storage, and token expiration. |
| NFR-05 | The system shall provide an equivalent data table for every dashboard chart and support keyboard access to all primary dashboard tasks without requiring a mouse. | Should | US-05 | Inspect chart alternatives and complete primary tasks using keyboard navigation. |
| NFR-06 | The system shall preserve the most recent successful forecast in all tested forecast-processing and forecast-write failure scenarios. | Must | US-01, US-02 | Simulate processing and database failures and verify the previous forecast remains available. |
| NFR-07 | The system shall use primary keys, foreign keys, unique constraints, and database transactions to prevent duplicate department-and-date observations and partial commits in tested failure scenarios. | Must | US-04 | Test duplicate records, invalid references, and transaction rollback. |
| NFR-08 | The initial implementation shall store zero patient-identifiable records and shall not accept patient names, dates of birth, medical record numbers, or other patient identifiers as operational data fields. | Must | US-04 | Inspect CSV validation, database schema, logs, and test data. |
| NFR-09 | The system shall run required application services using the documented container configuration and pass application health checks after deployment in the selected Azure for Students environment. | Should | All user stories | Deploy the application and verify service startup and health checks. |

### 6.1 Performance Test Profile

Performance testing uses three departments: Emergency, Medical-Surgical, and ICU. Dashboard and forecast tests use one year of daily records. CSV validation tests use a 90-day, three-department sample file. Uploads must not exceed 10 MB. Repeated tests are used to evaluate the 95% performance targets.

The performance values are design targets and are considered verified only after testing.

## 7. MoSCoW Prioritization

### 7.1 Must Have

- REQ-01: Authentication and role-based access.
- REQ-02: CSV upload format and file-size validation.
- REQ-03: CSV validation reports and row-level errors.
- REQ-04: Seven-day admissions and occupied-bed forecasts.
- REQ-06: Occupancy display and capacity warnings.
- NFR-04: HTTPS, JWT security, password protection, and backend authorization.
- NFR-06: Preservation of the previous successful forecast.
- NFR-07: Database integrity and transaction handling.
- NFR-08: Exclusion of patient-identifiable information.

### 7.2 Should Have

- REQ-05: Explicit insufficient-history rejection.
- REQ-07: Staffing estimates and staffing gap information.
- REQ-08: Accessible chart alternatives and controls.
- NFR-01: Stored-information response time.
- NFR-02: Forecast completion time.
- NFR-03: CSV validation completion time.
- NFR-05: Keyboard accessibility.
- NFR-09: Containerized deployment and health checks.

### 7.3 Could Have

No separate Could Have requirement is assigned in this baseline. Additional enhancements may be considered only if they do not displace the Must Have or Should Have scope.

### 7.4 Won't Have for This Release

- Patient diagnosis or treatment recommendations.
- Patient-level clinical records.
- Automatic bed assignments.
- Automatic staffing assignments or schedule changes.
- Live EHR integration or real-time hospital-system feeds.
- Sensor or medical-device integration.
- Autonomous clinical or operational decisions.

## 8. Constraints

| ID | Constraint | Category | Design Consequence |
|---|---|---|---|
| CON-01 | The project is limited to team resources and $100 in Azure for Students credit for 12 months. | Economic | Use free and open-source tools, small cloud tiers, and local model training. No paid GPU training or premium always-on services. |
| CON-02 | Restricted real hospital data requires appropriate training, institutional approval, and a data-use agreement. | Legal | Use synthetic data unless all required approvals are obtained. |
| CON-03 | Initial data is synthetic and aggregated by department and day. Patient identifiers are excluded. | Privacy | Keep the CSV contract and database at department-and-date level. |
| CON-04 | Browser and API communication must use HTTPS, authentication, and role-based access. | Security | Enforce authorization on the backend, not only in the frontend. |
| CON-05 | Database credentials must be stored in GitHub Actions secrets and database firewall access must be restricted to the backend. | Security | Keep secrets out of source control and restrict database ingress. |
| CON-06 | Forecasts are estimates that must be compared with a baseline. Staffing alerts require human review. | Ethical | Label forecasts and alerts as decision support. Do not automate clinical or staffing decisions. |

## 9. Assumptions and Open Questions

| ID | Assumption or Question | Owner | Target Date | Status |
|---|---|---|---|---|
| AQ-01 | The initial dataset represents Emergency, Medical-Surgical, and ICU using synthetic data. | Nurik Najmiddinov | November 30, 2026 | Approved |
| AQ-02 | Forecasting requires at least 60 valid historical days for the requested scope. | Nurik Najmiddinov | November 30, 2026 | Approved |
| AQ-03 | The default capacity threshold is 90%, with department settings supported. | Vaishnavi Koduri | November 30, 2026 | Approved |
| AQ-04 | The application roles are Administrator, Bed Manager, Charge Nurse, and Data Manager. | Nurik Najmiddinov | November 30, 2026 | Approved |
| AQ-05 | Performance tests use three departments and one year of daily records; CSV validation uses the planned 90-day sample. | Vaishnavi Koduri | November 30, 2026 | Approved |
| AQ-06 | Real hospital data will not be used without institutional approval and a data-use agreement. | CareFlow Team | November 30, 2026 | Approved |
| AQ-07 | The project team consists of Vaishnavi Koduri, Nurik Najmiddinov, and Gunnar Heiert. | CareFlow Team | November 27, 2026 | Confirmed |
| AQ-08 | The D2 role permission matrix is the authorization baseline. | CareFlow Team | November 30, 2026 | Approved |
| AQ-09 | Upload batch status and validation results are retrievable through the upload batch resource. | Nurik Najmiddinov | November 30, 2026 | Approved |
| AQ-10 | Partial imports clearly distinguish valid committed rows from rejected rows. | Vaishnavi Koduri | November 30, 2026 | Approved |
| AQ-11 | Staffing estimates are unavailable when required department settings are missing. | Vaishnavi Koduri | November 30, 2026 | Approved |

## 10. Advisor Review, Approval, and Change Control

Dr. Yu Zhao reviewed the revised requirements baseline on November 30, 2026 and approved it.

During the review, the advisor noted that the initial Must Have distribution contained too few functional requirements relative to the essential user stories. The team revised the priorities so that the core functional workflow is represented by five functional Must Have requirements and four non-functional Must Have requirements.

The approved Must Have functional requirements are REQ-01, REQ-02, REQ-03, REQ-04, and REQ-06. The approved Must Have non-functional requirements are NFR-04, NFR-06, NFR-07, and NFR-08.

The revised baseline preserves the essential CareFlow workflow: secure role-based access, operational data upload and validation, forecasting, occupancy monitoring, secure handling of data, database integrity, and preservation of successful forecast results.

Changes to requirements, priorities, constraints, or approved scope must be documented with a version update and reviewed by the project team. Changes affecting project direction must also be reviewed with the advisor.
