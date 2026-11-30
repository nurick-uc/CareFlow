
# CareFlow Requirements Document

**Team Members:** Vaishnavi Koduri, Nurik Najmiddinov, Gunnar Heiert  
**Advisor:** Dr. Yu Zhao  
**Version:** 1.1  
**Date:** November 30, 2026

## 1. Version and Change Log

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | November 27, 2026 | Initial requirements based on user stories, designs, constraints, and Assignment 8. | CareFlow Team |
| 0.2 | November 27, 2026 | Added D2 roles, interfaces, validation, and error handling. | CareFlow Team |
| 1.0 | November 27, 2026 | Team-reviewed requirements baseline. | CareFlow Team |
| 1.1 | November 30, 2026 | Revised priorities and measurable requirements following advisor feedback. | CareFlow Team |

## 2. Purpose and Scope

CareFlow is a hospital operations and resource-planning platform that forecasts admissions and bed occupancy for the next seven days and identifies potential capacity and staffing shortages.

The system accepts historical, aggregated operational data through CSV uploads, validates and stores the data, generates forecasts, calculates staffing estimates, and presents results through a web dashboard.

The initial system uses synthetic data representing three departments: Emergency, Medical-Surgical, and Intensive Care Unit (ICU).

**In scope:**
- User authentication and role-based access.
- CSV uploads and validation reports.
- Storage of department-level operational observations.
- Current operational summaries and department-level dashboards.
- One-to-seven-day admissions and occupied-bed forecasts.
- Forecast status tracking and capacity warnings.
- Department staffing estimates and staffing gaps.
- Accessible charts, equivalent data tables, labeled controls, and error messages.

**Out of scope:**
- Patient diagnosis or treatment recommendations.
- Patient-identifiable information and patient-level clinical records.
- Automatic bed assignments or staffing changes.
- Live EHR integration or real-time hospital-system feeds.
- Sensor or medical-device integration.
- Autonomous clinical or operational decisions.

This document establishes the requirements baseline for the CareFlow Technical Specification, implementation, and testing. Requirements are based on Week 4 user stories, D0, D1, D2, the Week 3 Constraints Essay, and Assignment 8.

## 3. Stakeholders and User Goals

| Stakeholder | Goal | User Story |
|---|---|---|
| Hospital Administrator | View seven-day admissions and occupancy forecasts to plan hospital resources. | US-01 |
| Bed Manager | Monitor current and predicted department occupancy and identify capacity problems. | US-02 |
| Charge Nurse | Compare estimated staffing requirements with available staff. | US-03 |
| Hospital Data Manager | Upload and validate operational data for accurate forecasts. | US-04 |
| Staff member using assistive technology | Independently access operational reports and forecasts. | US-05 |

## 4. Glossary

| Term | Definition |
|---|---|
| Administrator | User authorized to view hospital-wide information, forecasts, and permitted planning settings. |
| Bed Manager | User who monitors department occupancy and bed capacity. |
| Charge Nurse | User who reviews department staffing estimates and gaps. |
| Data Manager | User responsible for uploading and validating operational data. |
| Department | Hospital unit represented in CareFlow: Emergency, Medical-Surgical, or ICU. |
| Daily Observation | Aggregated department-and-date record containing admissions, discharges, occupied beds, capacity, and staff on shift. |
| Forecast | Estimate of future admissions and occupied beds based on historical observations. |
| Forecast Run | One execution of the forecasting process, with a unique identifier and status. |
| Forecast Horizon | Number of future days covered by a forecast; CareFlow supports one to seven days. |
| Capacity Flag | Warning generated when predicted occupancy reaches or exceeds the configured threshold. |
| Staffing Estimate | Estimated required staff compared with available staff. |
| Staffing Gap | Difference between required and available staff. |
| Patients-per-Staff Ratio | Configured assumption used to estimate staffing requirements. |
| Planning Setting | Department-level configuration, including capacity thresholds and staffing ratios. |
| Synthetic Data | Artificially generated operational data that does not identify real patients. |
| Authentication | Process of verifying a user's identity before granting access to protected functions. |
| Authorization | Process of determining which functions an authenticated user may access. |
| RBAC | Role-Based Access Control; restricts actions according to assigned user roles. |
| JWT | JSON Web Token; signed token used to authenticate protected API requests. |
| API | Application Programming Interface used for communication between software components. |
| HTTP | Hypertext Transfer Protocol, used for communication between web clients and servers. |
| HTTPS | Secure HTTP communication that encrypts data exchanged between a browser and server. |
| CSV | Comma-Separated Values file format used for operational-data uploads. |
| UTF-8 | Character encoding standard used to represent text in uploaded CSV files. |
| EHR | Electronic Health Record system containing patient health information. |
| ICU | Intensive Care Unit, a hospital department providing critical care. |
| MAE | Mean Absolute Error; average absolute difference between predicted and actual values. |
| Baseline Forecast | Reference forecast used to evaluate model performance. |
| Relational Database | Database that organizes information into related tables using keys and constraints. |
| Transaction | Group of database operations treated as one unit, allowing failed operations to be rolled back. |
| Containerized Deployment | Packaging an application and its dependencies into a container for consistent execution. |
| D0 / D1 / D2 | CareFlow architecture/interface design; detailed database and planning design; and dashboard, API, authentication, and ingestion design, respectively. |
| C1–C7 / I1–I13 | The seven logical software components and thirteen numbered interfaces defined in D0. |
| MoSCoW | Prioritization method: Must, Should, Could, and Won't Have. |

## 5. Functional Requirements

| ID | Requirement: The system shall… | Priority | Source | Verification |
|---|---|---|---|---|
| REQ-01 | Authenticate users by email and password and enforce role permissions. Return HTTP 401 for missing, invalid, or expired authentication and HTTP 403 for unauthorized authenticated requests. | Must | US-01–04 | Test credentials and protected actions for all four roles; verify authorization and status codes. |
| REQ-02 | Accept UTF-8 CSV files up to 10 MB containing `date`, `department`, `admissions`, `discharges`, `occupied_beds`, `bed_capacity`, and `staff_on_shift`. | Must | US-04 | Test valid files, size limits, oversized files, and missing headers. |
| REQ-03 | Generate a validation report for each upload with accepted and rejected row counts and row-level errors identifying row, field, and reason. | Must | US-04 | Test invalid dates, negative values, invalid departments, duplicates, and occupied beds exceeding capacity. |
| REQ-04 | Generate admissions and occupied-bed forecasts for one to seven consecutive future days for hospital-wide or selected-department scopes when at least 60 valid historical days exist. | Must | US-01, US-02 | Test both forecast scopes using at least 60 valid historical days; verify dates and results. |
| REQ-05 | Reject forecast requests with fewer than 60 valid historical days and return an insufficient-data error without publishing a successful forecast. | Should | US-01 | Test insufficient historical data and verify the error and forecast history. |
| REQ-06 | Display current and predicted occupancy by department and flag dates reaching or exceeding the configured capacity threshold. The default threshold shall be 90%. | Must | US-02 | Test occupancy below, at, and above the threshold. |
| REQ-07 | Calculate required staffing and staffing gaps using the configured patients-per-staff ratio and available staff. If configuration is missing or invalid, display the estimate as unavailable with a warning. | Should | US-03 | Compare results with independent calculations; test missing and invalid configurations. |
| REQ-08 | Provide accessible alternatives for all dashboard charts through equivalent data tables, labeled controls, and accessible error messages. | Should | US-05 | Inspect every chart for an equivalent table, verify labels and error messages, and test table content against chart data. |

## 6. Non-Functional Requirements

| ID | Requirement: The system shall… | Priority | Source | Verification |
|---|---|---|---|---|
| NFR-01 | Return stored operational information and previous forecasts within 3 seconds for at least 95% of requests, using three departments and one year of daily records. | Should | US-01, US-02 | Measure repeated API/database response times using the defined dataset. |
| NFR-02 | Complete a seven-day forecast within 120 seconds for at least 95% of runs under the same workload. | Should | US-01 | Measure repeated runs from request acceptance to completion. |
| NFR-03 | Complete CSV validation and return its report within 30 seconds for at least 95% of uploads using a 90-day, three-department sample no larger than 10 MB. | Should | US-04 | Repeatedly upload the defined sample and measure response time. |
| NFR-04 | Protect non-login API endpoints with signed JWTs expiring within 60 minutes, enforce server-side authorization, use HTTPS, and never store plaintext passwords. | Must | US-01–04 | Test token validity, role permissions, HTTPS, password hashing, and expiration. |
| NFR-05 | Allow users to complete all primary dashboard tasks using keyboard navigation without requiring a mouse. | Should | US-05 | Complete login, navigation, filtering, upload, and report-viewing tasks using keyboard navigation and assistive technology. |
| NFR-06 | Preserve the latest successful forecast when a new forecast fails and never publish incomplete or failed results as successful. | Must | US-01, US-02 | Simulate processing and database failures; verify failure status and availability of the previous forecast. |
| NFR-07 | Use relational database primary keys, foreign keys, unique department/date constraints, and transactions to prevent partial commits when imports fail. | Must | US-04 | Test duplicates, invalid references, and transaction rollback. |
| NFR-08 | Store zero patient-identifiable information and exclude patient names, birth dates, medical record numbers, and other patient identifiers from operational data. | Must | US-04 | Inspect CSV contracts, database schema, test data, and logs. |
| NFR-09 | Support containerized deployment in the selected Azure for Students environment and pass application health checks after deployment. | Should | All stories | Deploy the application and verify health checks. |

**Performance test workload:** Dashboard and forecast tests use three departments with one year of daily records. CSV validation tests use a 90-day, three-department sample file within the 10 MB limit. All performance values are targets requiring verification through testing.

## 7. MoSCoW Summary

| Priority | Requirements |
|---|---|
| **Must Have** | REQ-01, REQ-02, REQ-03, REQ-04, REQ-06, NFR-04, NFR-06, NFR-07, NFR-08 |
| **Should Have** | REQ-05, REQ-07, REQ-08, NFR-01, NFR-02, NFR-03, NFR-05, NFR-09 |
| **Could Have** | No separate Could Have requirements in this baseline. |
| **Won't Have** | Patient diagnosis or treatment recommendations, patient-level records, automatic bed assignments or staffing changes, live EHR integration, real-time hospital-system feeds, device integration, and autonomous decisions. |

The Must Have baseline contains five functional and four non-functional requirements, reflecting the revised priority distribution following advisor feedback.

## 8. Inherited Constraints

The following constraints are inherited from the Week 3 Constraints Essay.

| ID | Constraint | Category | Design Consequence |
|---|---|---|---|
| CON-01 | Project funding is limited to team resources and the $100 Azure for Students credit for 12 months. Free/open-source tools are required. | Economic | Use small Azure tiers, open-source tools, and local CPU training; avoid paid GPUs and premium services. |
| CON-02 | Restricted hospital data requires training, institutional approval, and a data-use agreement. | Legal | Use synthetic data unless required approvals are obtained. |
| CON-03 | Initial data must be synthetic, aggregated, and department-level, without patient identifiers. | Privacy | Exclude patient-level entities and identifiers from the data model and CSV format. |
| CON-04 | Browser/API communication must use HTTPS, and protected functions require authentication and role-based access. | Security | Enforce authentication and authorization on the backend. |
| CON-05 | Database credentials must remain in GitHub Actions secrets, not source control; firewall access must be restricted to the backend. | Security | Keep credentials outside the repository and restrict database ingress. |
| CON-06 | Forecasts must be presented as estimates measured against a baseline; staffing alerts require human review. | Ethical | Label decision-support outputs clearly and prohibit autonomous operational decisions. |

## 9. Assumptions and Open Questions

| ID | Assumption or Open Question | Owner | Target Date |
|---|---|---|---|
| AQ-01 | Initial synthetic dataset represents Emergency, Medical-Surgical, and ICU. | Nurik Najmiddinov | November 30, 2026 |
| AQ-02 | Forecasts require at least 60 valid historical days for the requested scope. | Nurik Najmiddinov | November 30, 2026 |
| AQ-03 | Default capacity threshold is 90%; department-specific settings are supported. | Vaishnavi Koduri | November 30, 2026 |
| AQ-04 | The four application roles are Administrator, Bed Manager, Charge Nurse, and Data Manager. | Nurik Najmiddinov | November 30, 2026 |
| AQ-05 | Performance testing uses three departments and one year of records; CSV tests use the 90-day sample. | Vaishnavi Koduri | November 30, 2026 |
| AQ-06 | Real hospital data will not be used without institutional approval and a data-use agreement. | CareFlow Team | November 30, 2026 |
| AQ-07 | The project team consists of Vaishnavi Koduri, Nurik Najmiddinov, and Gunnar Heiert. | CareFlow Team | November 27, 2026 |
| AQ-08 | The proposed D2 role-permission matrix is the working authorization baseline. | CareFlow Team | November 27, 2026 |
| AQ-09 | Upload-batch status and validation results must be retrievable through `GET /api/v1/uploads/{batch_id}`. | Nurik Najmiddiddinov | November 30, 2026 |
| AQ-10 | The team must confirm how partial imports are represented when valid rows are committed and invalid rows rejected. | Vaishnavi Koduri | November 30, 2026 |
| AQ-11 | Staffing estimates must be unavailable when required department configuration is missing. | Vaishnavi Koduri | November 30, 2026 |
