
# CareFlow
## Final Design Report

**Faculty Advisor:** Dr. Yu Zhao  
**Team:** Vaishnavi Koduri, Gunnar Heiert, Nurik Najmiddinov  
**Department:** Computer Science, University of Cincinnati  
**Course:** CS 5001 Senior Design

## Table of Contents

1. [Team Names, Advisor, and Project Abstract](#1-team-names-advisor-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment](#7-self-assessment)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

# 1. Team Names, Advisor, and Project Abstract

## Team Members

| Name | Major | Project Role |
|---|---|---|
| Vaishnavi Koduri | Computer Science | Lead Developer / Architect, QA / Test Owner |
| Nurik Najmiddinov | Computer Science | Coordinator, Documentation Owner |
| Gunnar Heiert | Computer Science | Testing and DevOps |

**Faculty Advisor:** Dr. Yu Zhao, Department of Computer Science, University of Cincinnati.

## Project Abstract

CareFlow is a web-based hospital operations planning platform that uses historical, aggregated operational data to forecast patient admissions and bed occupancy for one week. It identifies potential capacity and staffing shortages and presents forecasts, estimates, and alerts through an accessible dashboard. The system supports human planning decisions and does not make clinical decisions.

---

# 2. Project Description

[Project description](Project-Description.md) · [Team contract](Team_Contract.md)

## 2.1 Problem Statement

Hospitals must continuously manage patient admissions, discharges, bed occupancy, staffing levels, and departmental capacity. These operational factors change over time, and unexpected increases in patient demand can create capacity and staffing shortages.

Hospital administrators and department managers often depend on spreadsheets, historical reports, and manual estimates to understand current operations. Although traditional dashboards can display current information, they may not provide sufficient insight into upcoming demand.

Without reliable forecasts, hospital staff may have difficulty identifying potential resource shortages early enough to prepare.

## 2.2 Proposed Solution

CareFlow is an AI-powered hospital operations and resource planning platform designed to help hospital administrators anticipate operational demand.

The platform processes historical hospital operational information and generates forecasts for patient admissions and occupied beds over the next seven days. CareFlow also evaluates predicted occupancy and staffing requirements to identify possible capacity and staffing shortages.

The system provides an accessible web dashboard where authorized users can:

- Review current hospital operational information.
- Monitor department-level bed occupancy.
- View seven-day admission and occupancy forecasts.
- Compare available staffing with estimated staffing requirements.
- Identify potential capacity and staffing shortages.
- Upload and validate operational CSV files.
- Review planning alerts and forecasting results.

The platform is designed to support hospital operations and human decision-making. It does not provide medical diagnoses, treatment recommendations, automatic bed assignments, or automatic staff scheduling.

## 2.3 Target Users

CareFlow supports four primary user roles:

| User | Primary Responsibilities |
|---|---|
| Hospital Administrator | Reviews hospital-wide forecasts, monitors operational performance, requests forecasts, and manages planning settings. |
| Bed Manager | Monitors bed occupancy and identifies departments approaching capacity. |
| Charge Nurse | Reviews staffing estimates and identifies possible departmental staffing shortages. |
| Hospital Data Manager | Uploads and validates hospital operational datasets. |

The system also considers accessibility requirements for hospital staff members who use screen readers or other assistive technologies.

## 2.4 Project Scope

The initial CareFlow implementation focuses on three hospital departments:

1. Emergency
2. Medical-Surgical
3. Intensive Care Unit (ICU)

The platform uses synthetic, aggregated operational data containing:

- Daily patient admissions.
- Daily patient discharges.
- Occupied beds.
- Total bed capacity.
- Number of staff members on shift.

The initial implementation does not include electronic health record integration, real-time hospital equipment integration, patient-level information, clinical decision-making, or mobile applications.

## 2.5 Research Question

How effectively can machine learning models forecast hospital admissions and bed occupancy from historical operational data, and how can those forecasts support hospital resource planning?

Forecasting models will be evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), Weighted Absolute Percentage Error (WAPE), and forecast bias. Results will be compared against simple baseline forecasting methods.

## 2.6 Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React and TypeScript |
| Backend | Python and FastAPI |
| Database | PostgreSQL |
| Data Processing | Pandas and NumPy |
| Machine Learning | Scikit-learn and XGBoost |
| Visualization | Plotly |
| Database Management | SQLAlchemy and Alembic |
| API Validation | Pydantic |
| Containerization | Docker |
| Cloud Hosting | Microsoft Azure |
| Version Control | GitHub |
| Continuous Integration | GitHub Actions |

The architecture uses a modular monolithic backend rather than independently deployed microservices. This approach reduces infrastructure costs and implementation complexity while maintaining clear component boundaries.

---

# 3. User Stories and Design Diagrams

[User stories, use cases and acceptance criteria](User_Stories.md) · [Consolidated design packet](Design_Diagrams/Design%20Documentation.pdf)

## 3.1 Stakeholders and User Stories

CareFlow's requirements originate from five user stories identified during stakeholder analysis.

### US-01: Forecast Hospital Demand

**Stakeholder:** Hospital Administrator

As a hospital administrator, I want to view predicted hospital admissions and bed occupancy for the upcoming seven days, so that I can prepare for changes in patient demand and plan hospital resources.

### US-02: Monitor Bed Availability

**Stakeholder:** Bed Manager

As a bed manager, I want to view current and predicted bed occupancy across hospital departments, so that I can identify departments approaching capacity and prepare for possible bed shortages.

### US-03: Estimate Staffing Requirements

**Stakeholder:** Charge Nurse

As a charge nurse, I want to compare estimated staffing requirements with available staffing levels in my department, so that I can identify possible staffing shortages and inform the appropriate personnel.

### US-04: Provide Operational Data

**Stakeholder:** Hospital Data Manager

As a hospital data manager, I want to upload and validate hospital operational data, so that CareFlow uses accurate information when generating forecasts and reports.

### US-05: Access Information Using Assistive Technology

**Stakeholder:** Hospital Staff Member Using a Screen Reader

As a hospital staff member who uses a screen reader, I want to access operational reports and forecast information with properly labeled content and accessible navigation, so that I can independently understand and use the same important information available to other staff members.

## 3.2 System Architecture and Design Overview

CareFlow uses a seven-component architecture established in Design D0 and refined through D1 and D2.

The system follows a layered client-server architecture combined with a data-ingestion and forecasting pipeline.

The seven components are:

| Component | Name | Purpose |
|---|---|---|
| C1 | Web Dashboard | Provides the user interface for operational information, forecasts, staffing estimates, alerts, and CSV upload results. |
| C2 | Backend API | Coordinates application requests, validates inputs, enforces authorization, and communicates with internal components. |
| C3 | Authentication Module | Authenticates users, issues and verifies JWTs, and enforces role-based access. |
| C4 | Data Ingestion | Receives CSV files, validates their contents, and transfers valid operational records to the database. |
| C5 | Operations Database | Stores operational observations, departments, forecast runs, forecast values, planning settings, staffing estimates, flags, and user accounts. |
| C6 | Forecasting Service | Generates seven-day admissions and bed occupancy forecasts from historical operational information. |
| C7 | Planning & Alerts | Evaluates forecasts against capacity thresholds and staffing assumptions to generate planning flags and staffing estimates. |

## 3.3 Design D0: High-Level System Design

D0 establishes the overall architecture of CareFlow and identifies the seven software components, their responsibilities, external dependencies, and communication interfaces.

The design identifies thirteen interfaces, I1 through I13, which define how information moves between users, the dashboard, backend services, and the database.

The D0 design includes the system block diagram and data flow diagram.

[D0 report](Design_Diagrams/D0_High_Level_Design.pdf) · [Source](Design_Diagrams/D0_High_Level_Design.md)

![D0 block diagram](Design_Diagrams/D0_Block_Diagram.png)

![D0 data flow](Design_Diagrams/D0_Data_Flow.png)

The complete D0 design documentation and editable diagram files are included in the [CareFlow Design Diagrams directory](https://github.com/nurick-uc/CareFlow/tree/main/Design_Diagrams).

## 3.4 Design D1: Detailed Database, Forecasting, and Planning Design

[D1 report](Design_Diagrams/D1_Detailed_Design.pdf) · [Editable design](Design_Diagrams/D1_Detailed_Design.docx)

![D1 relational model](Design_Diagrams/D1_ERD_1.png)

D1 provides detailed designs for C5, C6, and C7.

### C5: Operations Database

The relational database organizes operational information by department and date.

The D1 data model defines seven core entities:

1. Department
2. DailyObservation
3. ForecastRun
4. ForecastValue
5. PlanningSetting
6. StaffingEstimate
7. PlanningFlag

The database uses primary keys, foreign keys, uniqueness constraints, and relationships to maintain data integrity.

The authentication design also references user accounts. Adding the User entity to the D1 ERD is a remaining design-alignment item documented in the technical specification.

### C6: Forecasting Service

The forecasting service retrieves historical operational observations and generates predictions for admissions and occupied beds for up to seven days.

The proposed forecasting approach uses XGBoost and compares its performance with a seasonal-naive baseline.

Forecast runs follow four states:

- QUEUED
- RUNNING
- SUCCESS
- FAILED

A failed forecasting run must not replace previously successful forecast results.

### C7: Planning & Alerts

The planning component evaluates predicted occupancy against configurable capacity thresholds and estimates staffing requirements.

The capacity calculation is:

**Occupancy Percentage = (Predicted Occupied Beds / Bed Capacity) × 100**

The staffing calculation is:

**Required Staff = Ceiling(Predicted Occupied Beds / Patients-per-Staff Ratio)**

**Staffing Gap = Maximum(0, Required Staff − Available Staff)**

The system uses a labeled 90% default when a capacity threshold is missing. A missing or invalid staffing ratio does not produce an invented staffing estimate.

The detailed D1 design document is available in the [CareFlow Design Diagrams directory](https://github.com/nurick-uc/CareFlow/tree/main/Design_Diagrams).

## 3.5 Design D2: Detailed Dashboard, API, Authentication, and Ingestion Design

[D2 report](Design_Diagrams/D2_Detailed_Design.pdf) · [D2 source](Design_Diagrams/D2_Detailed_Design.md) · [Peer review actions](Design_Diagrams/Peer_Review_Notes.md)

D2 completes the remaining four components: C1, C2, C3, and C4. It also defines supporting authorization, configuration, logging, notification, and error-handling behavior.

### Figure 1: Overall System Architecture

![Figure 1: Overall System Architecture](Design_Diagrams/D2_Figure1_System_Architecture.png)

The architecture illustrates the relationships between all seven components and their interfaces. It shows how the dashboard communicates with the backend and how the backend coordinates authentication, ingestion, database operations, forecasting, and planning.

### Figure 2: Dashboard Mockup

![Figure 2: Dashboard Mockup](Design_Diagrams/D2_Figure2_Dashboard_Mockup.png)

The dashboard mockup presents operational summary indicators, seven-day forecasts, department comparisons, planning alerts, and CSV upload results. Charts are accompanied by accessible data-table alternatives. Values shown in the mockup are synthetic demonstration values.

### Figure 3: Authentication and Role-Based Access Control

![Figure 3: Authentication and Role-Based Access Control](Design_Diagrams/D2_Figure3_Authentication_RBAC_Flow.png)

The authentication design describes how users submit credentials, how C3 verifies account information through C5, and how JWTs are issued and validated.

The system supports four roles: Administrator, Bed Manager, Charge Nurse, and Data Manager. Authorization is enforced by the backend rather than relying on frontend visibility.

### Figure 4: CSV Ingestion and Error Handling

![Figure 4: CSV Ingestion and Error Handling](Design_Diagrams/D2_Figure4_CSV_Ingestion_Error_Flow.png)

The ingestion design describes how uploaded CSV files are received, validated, and processed. It also defines how invalid records and file-level errors are handled and reported.

### Figure 5: ForecastRun State Machine

![Figure 5: ForecastRun State Machine](Design_Diagrams/D2_Figure5_ForecastRun_State_Machine.png)

The state machine defines the lifecycle of a forecasting request through QUEUED, RUNNING, SUCCESS, and FAILED. It ensures that failed or incomplete forecasts are not presented as successful results and that previous successful forecasts remain available.

The complete D0, D1, and D2 diagrams and editable source files are maintained in the [CareFlow Design Diagrams directory](https://github.com/nurick-uc/CareFlow/tree/main/Design_Diagrams).

## 3.6 Design Conventions

The design documents use consistent conventions across D0, D1, and D2.

| Symbol or Notation | Meaning |
|---|---|
| Rounded rectangle | Software component |
| Database cylinder | Persistent relational database |
| Rectangle | Processing operation or function |
| Diamond | Conditional decision |
| Solid arrow | Normal information or control flow |
| Dashed arrow | Optional flow, dependency, or recovery path |
| Red arrow | Error or failure path |
| PK | Primary key |
| FK | Foreign key |
| C1–C7 | CareFlow software components |
| I1–I13 | Defined component interfaces |

Dates use YYYY-MM-DD format. Timestamps use UTC in ISO 8601 format.

Forecasted admissions are measured in patients per day, occupied beds in beds, occupancy in percentages, and staffing in staff members.

## 3.7 Requirements, Technical Specification, and Test Plan

The following documents define the requirements and implementation specifications that guide the design:

- [Requirements Document v1.1](https://github.com/nurick-uc/CareFlow/blob/main/Requirements_Document.md)
- [Technical Specification v1.3](https://github.com/nurick-uc/CareFlow/blob/main/Technical_Specification.md)
- [Test Plan](https://github.com/nurick-uc/CareFlow/blob/main/Test_Plan.md)

The requirements document defines what CareFlow must accomplish. The technical specification establishes how the components, interfaces, data structures, and APIs will support those requirements. The test plan defines how the resulting functionality and constraints will be verified.

## 3.8 Requirements Traceability Matrix

The following traceability matrix is based on Technical Specification v1.3, dated December 1, 2026, and Requirements Document v1.1, dated November 30, 2026. It connects each functional requirement, non-functional requirement, and project constraint to the relevant CareFlow components, interfaces, design elements, and test cases.

The matrix contains all 23 requirement and constraint IDs: REQ-01 through REQ-08, NFR-01 through NFR-09, and CON-01 through CON-06.

| ID | Requirement | Design Components | Test Cases |
|---|---|---|---|
| REQ-01 | Email/password authentication and server-enforced role permissions. | C2, C3, C5; I2, I3, I13 | TC-01A, TC-01B, TC-01C |
| REQ-02 | UTF-8 CSV upload with required fields and 10 MB maximum. | C1, C2, C4; I2, I4, I5 | TC-02A, TC-02B, TC-02C |
| REQ-03 | Accepted/rejected counts, row-level errors, and whole-file missing-header rejection. | C4; I5, I6 | TC-03A, TC-03B, TC-03C |
| REQ-04 | One-to-seven-day forecast for ALL or department scope with at least 60 valid days. | C2, C5, C6; I8, I10, I11 | TC-04A, TC-04B, TC-04C, TC-04D |
| REQ-05 | Reject insufficient-history forecasts and identify affected scope. | C2, C5, C6; I8, I11 | TC-05A, TC-05B, TC-05C |
| REQ-06 | Occupancy display and threshold capacity flags, including labeled 90% default. | C1, C5, C7; I9, I12 | TC-06A, TC-06B, TC-06C |
| REQ-07 | Required/available staff and staffing gap; no invented ratio if missing. | C1, C5, C7; I9, I12 | TC-07A, TC-07B, TC-07C |
| REQ-08 | Equivalent chart tables, labeled controls, accessible errors, and no color-only meaning. | C1; I1 | TC-08A, TC-08B, TC-08C |
| NFR-01 | Stored-data and forecast retrieval within 3 seconds under defined workload. | C2, C5; I2, I7 | TC-09A, TC-09B, TC-09C |
| NFR-02 | Seven-day forecast within 120 seconds under defined workload. | C6; I8, I10, I11 | TC-10A, TC-10B, TC-10C |
| NFR-03 | CSV validation report within 30 seconds for defined sample. | C4, C5; I5, I6 | TC-11A, TC-11B, TC-11C |
| NFR-04 | HTTPS, signed JWT within 60 minutes, and server-side authorization. | C2, C3, C5; I2, I3, I13 | TC-12A, TC-12B, TC-12C |
| NFR-05 | Keyboard-only operation of all primary dashboard tasks. | C1; I1 | TC-13A, TC-13B, TC-13C |
| NFR-06 | Preserve previous successful forecasts and never publish failed runs as successful. | C5, C6; I8, I10, I11 | TC-14A, TC-14B, TC-14C |
| NFR-07 | Relational keys, uniqueness, and atomic transactional imports. | C4, C5; I6, I7 | TC-15A, TC-15B, TC-15C |
| NFR-08 | No patient-identifiable data in the initial implementation. | C4, C5 | TC-16A, TC-16B, TC-16C |
| NFR-09 | Containerized deployment to Azure for Students. | C1–C7; deployment environment | TC-17A, TC-17B, TC-17C |
| CON-01 | Limited budget, open-source stack, and Azure for Students credit. | C1–C7; deployment architecture | TC-18 |
| CON-02 | Restricted real data requires approval, training, and a data-use agreement. | C4, C5; synthetic data pipeline | TC-19 |
| CON-03 | Synthetic aggregated data only; no patient identifiers. | C4, C5 | TC-20 |
| CON-04 | HTTPS and authenticated RBAC for protected functionality. | C1, C2, C3; I1, I2, I3 | TC-12A, TC-12B, TC-12C, TC-21 |
| CON-05 | Credentials in GitHub Actions secrets and database firewall restricted to backend address. | C2, C5; deployment configuration | TC-22 |
| CON-06 | Forecast error compared with baseline; staffing alerts require human review. | C1, C6, C7 | TC-04D, TC-23 |

**Traceability coverage:** All 23 requirement and constraint identifiers are represented in the matrix. Every listed identifier maps to at least one design element and at least one test case. Test execution status remains governed by the Test Plan.

The current design documents provide mappings between requirements, design components, and test cases. The test plan defines the corresponding verification procedures, but its test cases are currently marked Not Run. Therefore, the matrix demonstrates design and test coverage, not successful implementation or verification.

---

# 4. Project Tasks and Timeline

[Task list](Tasklist.md) · [Milestones and risks](Planning/Plan.md) · [Schedule](Planning/Gantt.png) · [Timeline](Planning/timeline.csv) · [Effort matrix](Planning/effort_matrix.csv)

CareFlow's work was organized into two major phases: the initial system design completed during CS 5001 and the planned implementation and verification phase for CS 5002.

During the design phase, the team progressed from defining the project scope and stakeholder needs to producing system architecture, detailed diagrams, requirements, technical specifications, and a test plan. The project was divided into seven logical components, C1 through C7, with thirteen defined interfaces, I1 through I13.

## 4.1 Team Responsibilities

The team divided responsibilities across the major system components and project deliverables.

| Team Member | Project Role | Assigned Implementation Tasks |
|---|---|---|
| Vaishnavi Koduri | Lead Developer / Architect; QA / Test Owner | T3, T5, T9, T14, T15 |
| Nurik Najmiddinov | Coordinator; Documentation Owner | T1, T4, T6, T7, T12 |
| Gunnar Heiert | Testing and DevOps | T2, T8, T10, T11, T13 |

The assignments reflect the planned ownership of the implementation work. Vaishnavi's responsibilities focus on the backend API, dashboard, administration features, and quality assurance. Nurik's responsibilities focus on the database, data ingestion, synthetic data, forecasting, and model evaluation. Gunnar's responsibilities focus on authentication, planning and alerts, deployment, integration testing, and documentation.

Gunnar joined the team on November 17, 2026, at the advisor's request. His addition required the team to distribute the remaining work across three members and establish responsibilities for testing and deployment.

## 4.2 CS 5001 Course Deliverable Progress

| Assignment | Deliverable | Documented Progress |
|---|---|---|
| A1 | Professional biographies | Completed; biographies are included in the repository. |
| A2 | Team formation and project description | Completed; project scope and description are documented. |
| A3 | Advisor selection and design constraints | Completed; Dr. Yu Zhao is identified as advisor, and the constraints essay is included. |
| A4 | User stories and use cases | Completed; five user stories, use cases, acceptance criteria, and elicitation planning are documented. |
| A5 | High-level system design (D0) | Completed; architecture, components, and interfaces are documented. |
| A6 | Detailed system design (D1) | Completed; relational data model and ER diagram are included. |
| A7 | Detailed system design (D2) and peer review notes | D2 design artifacts were completed and added to the repository. |
| A8 | Task list, milestones, timeline, and effort matrix | Completed; planning documents and Gantt chart are included. |
| A9 | Requirements and technical specification | Requirements Document v1.1 and Technical Specification v1.3 are present. The revised baseline was approved by Dr. Zhao on November 30, 2026. |
| A10 | Test and validation plan | Test Plan is present in the repository, with its test cases and verification procedures. |
| A11 | Ethics and responsible-use statement | Ethics Statement is present in the repository. |
| A12 | Presentation draft and advisor feedback | Presentation materials were prepared separately from the repository report. |
| A13 | Team oral presentation, recording, and peer reviews | Presentation-related course materials are maintained separately from the repository report. |
| A14 | Final design report, notebook, and assessments | The report and Vaishnavi's design notebook are included in the December 12 submission materials. |
| A15 | Project advisor assessments | Individual advisor assessment documentation is submitted separately. |
| A16 | ABET teamwork survey | Individual teamwork assessment materials are submitted separately. |

## 4.3 Implementation Task Breakdown

The implementation plan contains fifteen tasks distributed across the seven CareFlow components.

| Task | Description | Owner |
|---|---|---|
| T1 | Develop the C5 Operations Database schema, migrations, and seed accounts. | Nurik |
| T2 | Develop C3 authentication, password hashing, JWT issue and verification, and role checks. | Gunnar |
| T3 | Develop the C2 Backend API skeleton, OpenAPI contract, and database access layer. | Vaishnavi |
| T4 | Develop C4 CSV upload, validation, transactional imports, and validation reports. | Nurik |
| T5 | Develop the C1 dashboard shell, sign-in page, navigation, and operational views. | Vaishnavi |
| T6 | Generate and validate the synthetic dataset and forecasting feature set. | Nurik |
| T7 | Develop C6 seven-day forecasting models, baseline, and forecast lifecycle. | Nurik |
| T8 | Develop C7 capacity and staffing planning rules and alerts. | Gunnar |
| T9 | Develop dashboard forecast, alert, and upload pages with Plotly charts and accessible tables. | Vaishnavi |
| T10 | Develop Docker deployment, GitHub Actions CI, and Azure staging environment. | Gunnar |
| T11 | Perform integrated system, interface, role-access, and performance testing. | Gunnar |
| T12 | Validate forecasting models against baseline methods using evaluation metrics. | Nurik |
| T13 | Document the user guide, deployment guide, and final design report. | Gunnar |
| T14 | Refine C1 and C2 based on defects, accessibility, and usability findings. | Vaishnavi |
| T15 | Develop dashboard settings, capacity thresholds, staffing ratios, and user role management. | Vaishnavi |

The task assignments provide individual ownership while retaining shared responsibility for system integration, documentation review, and project completion.

## 4.4 Planned CS 5002 Implementation Milestones

The following milestones represent the planned Spring 2027 implementation schedule. They are future implementation targets, not completed system achievements.

| Milestone | Target Date | Expected Outcome |
|---|---|---|
| MS-A | January 22, 2027 | Database schema, migrations, API skeleton, and OpenAPI contract. |
| MS-B | February 5, 2027 | Secure login, JWT authentication, and role-based access. |
| MS-C | February 19, 2027 | CSV upload and validation path with Azure staging deployment. |
| MS-D | March 5, 2027 | Synthetic dataset and capacity/staffing alert functionality. |
| MS-E | March 26, 2027 | Seven-day forecasting and feature-complete dashboard. |
| MS-F | April 9, 2027 | Integration testing, performance evaluation, and model comparison. |
| MS-G | April 23, 2027 | Final release, documentation, and project presentation. |

## 4.5 Planning and Effort Allocation

The project plan uses fifteen implementation tasks, a Gantt chart, a risk register, and a three-point effort estimation method with an 18% buffer.

The effort matrix estimates 336 total hours across the three team members:

| Team Member | Planned Effort Estimate |
|---|---:|
| Nurik Najmiddinov | 119 hours |
| Vaishnavi Koduri | 108 hours |
| Gunnar Heiert | 109 hours |
| **Total** | **336 hours** |

The complete task allocation, milestone schedule, Gantt chart, work breakdown structure, and risk register are maintained in the repository's Planning directory.

---

# 5. ABET Concerns Essay

[Constraints essay](Constraints_Essay.md) · [Ethics statement](Ethics_Statement.md) · [Attribution](NOTICE.md)

CareFlow incorporates engineering considerations involving economic feasibility, legal responsibilities, security, ethics, accessibility, and the potential impact of technology on society.

## 5.1 Economic Considerations

CareFlow is developed with limited financial resources. The team therefore selected free and open-source technologies, including React, FastAPI, PostgreSQL, scikit-learn, XGBoost, and Docker.

Microsoft Azure for Students provides $100 in credit per student for twelve months. This limits the project's ability to use expensive cloud infrastructure, GPU-based model training, or premium always-on hosting services.

To remain within the available budget, the forecasting models will be trained locally using CPU resources. The dashboard, API, and database will use small Azure deployment configurations.

The team selected a modular monolithic architecture instead of microservices because independently deployed services would introduce additional hosting and maintenance costs without providing a meaningful benefit for the expected workload.

These decisions demonstrate consideration of economic constraints while maintaining the functionality required by the project.

## 5.2 Legal Considerations

Hospital operational data can contain protected health information governed by HIPAA and other privacy requirements.

Accessing real hospital records may require institutional approval, appropriate training, and signed data-use agreements. Such agreements may also restrict how data can be stored, shared, and processed.

CareFlow initially uses Python-generated synthetic operational data representing Emergency, Medical-Surgical, and ICU departments.

The database stores department-level daily counts rather than patient names, dates of birth, medical record numbers, or other patient identifiers.

No real patient information is required for the initial implementation. Any future use of real hospital data would require the appropriate approvals and agreements.

## 5.3 Security Considerations

Although CareFlow uses synthetic data, the system is designed with security controls appropriate for an application handling sensitive operational information.

Authentication and authorization are enforced through C3 and C2. Users must authenticate before accessing protected functions, and permissions are determined by assigned roles.

The design includes:

- Password hashing rather than plaintext password storage.
- Signed JWT authentication tokens with a 60-minute expiration.
- Server-side role-based access control.
- HTTPS communication.
- Database firewall restrictions.
- Secure storage of credentials through GitHub Actions secrets.
- Exclusion of passwords and authentication tokens from application logs.

Security decisions also consider the project's financial limitations. The initial deployment uses a restricted database connection and a small hosting configuration rather than introducing expensive infrastructure beyond the available budget.

## 5.4 Ethical Considerations

CareFlow produces forecasts and staffing estimates that could influence hospital resource-planning decisions. Incorrect predictions could lead to poor resource allocation or inadequate staffing preparation.

For this reason, CareFlow is designed strictly as a decision-support platform.

It does not make clinical decisions, recommend treatments, automatically assign beds, or modify staffing schedules.

Forecasting results will be evaluated against a simple baseline using measurable error metrics. Staffing estimates and capacity alerts are presented as planning information that requires human review.

The platform also considers accessibility as an ethical responsibility. Users who rely on screen readers or keyboard navigation should have access to the same important information as other users.

These safeguards are intended to ensure that the system supports responsible operational planning without replacing professional judgment.

## 5.5 Diversity and Accessibility

Hospital employees have different responsibilities, technical experience, and accessibility needs.

CareFlow addresses these differences through role-based dashboards and accessible presentation of operational information.

The system includes labeled controls, accessible error messages, keyboard navigation, and data-table alternatives to graphical charts.

The project also considers the different needs of hospital administrators, bed managers, charge nurses, and data managers when defining requirements and user permissions.

## 5.6 ABET Learning Outcomes

CareFlow supports the following ABET student outcomes:

**Student Outcome 2 — Engineering Design**

The team applies engineering design principles to develop a system that addresses hospital operational planning needs. Requirements, architecture, interfaces, data models, and test cases establish a foundation for implementation.

**Student Outcome 3 — Communication**

The project requires technical documentation, design reports, presentations, diagrams, and communication between team members and the faculty advisor.

**Student Outcome 5 — Teamwork**

The project requires team members to divide responsibilities, coordinate development activities, review technical work, and integrate independently developed components into a complete system.

Through these activities, CareFlow demonstrates the importance of engineering design, professional communication, teamwork, and responsible technology development.

The team also used AI assistance during preparation of project documentation. AI-generated material was reviewed and incorporated as appropriate, with responsibility for the final design decisions and submitted work remaining with the team.

---

# 6. PPT Slideshow

[Final slides](Presentation/CareFlow_Presentation_Final.pptx) · [Recording](Presentation/CareFlow_Presentation_Final.mp4) · [Run sheet and rehearsal log](Presentation/Run_Sheet.md) · [Panel questions](Presentation/Anticipated_Questions.md)

[Reviewed deck](Presentation/CareFlow_Presentation_Draft.pptx) · [Revised draft](Presentation/CareFlow_Fall_Design_Draft.pptx) · [Draft PDF](Presentation/CareFlow_Fall_Design_Draft.pdf) · [Advisor feedback](Presentation/Advisor_Feedback.md) · [Team review update](Presentation/Design_Review_Update.md) · [Review PDF](Presentation/Design_Review_Update.pdf)

The CareFlow project presentation communicates the project's problem, proposed solution, target users, system requirements, architecture, and implementation plan.

The presentation covers:

1. Introduction to CareFlow and the hospital operations problem.
2. Project goals and proposed solution.
3. Stakeholders and user stories.
4. High-level architecture and component responsibilities.
5. D0, D1, and D2 design diagrams.
6. Database and forecasting design.
7. Authentication, CSV ingestion, and error handling.
8. Requirements traceability and testing strategy.
9. Technology stack and implementation timeline.
10. Ethical, legal, security, and accessibility considerations.

The presentation demonstrates how CareFlow translates hospital operational needs into a structured technical design.

---

# 7. Self-Assessment

## Vaishnavi Koduri

Working on CareFlow has helped me understand how much planning and coordination are required to develop a software system beyond simply writing code. During this semester, I contributed primarily to the technical design, architecture, requirements alignment, and quality assurance planning. I worked on defining component responsibilities, reviewing interfaces, developing the dashboard and backend specifications, and ensuring that the design documents remained consistent with the requirements.

One of the most important decisions I contributed to was keeping the system organized around seven clearly defined components rather than treating the application as one large, undefined system. This made it easier to assign responsibilities, identify dependencies, and connect requirements to specific design elements. I am particularly proud of the work involved in developing and reviewing D2 because it required thinking through authentication, role permissions, CSV validation, error handling, and the interactions between components.

The project also helped me recognize the importance of communication and coordination in team development. Dividing assignments into separate responsibilities made it possible for members to focus on different areas, but it also created a need for regular communication and consistency checks. I made an effort to communicate what I planned to work on, ask teammates about their progress, and follow up when other parts of the project depended on their work. This helped me better understand how individual contributions affect the overall project.

If I could change something about the semester, I would establish more frequent integration and documentation reviews earlier in the process. Some design decisions that initially appeared independent eventually affected multiple documents and components. Reviewing these relationships earlier would have reduced the amount of reconciliation required later.

The part of the design I am least certain about is the accuracy and reliability of the forecasting and staffing estimates across different hospital departments. Synthetic data allows us to develop and test the application, but it cannot fully represent the complexity of actual hospital operations. The next phase should focus on evaluating the forecasting models against baseline methods, validating the planning assumptions, and obtaining feedback on the usefulness of the dashboard. Overall, this project has strengthened my technical documentation, system design, problem-solving, and teamwork skills while giving me a better understanding of how computer science can address practical healthcare challenges.

## Gunnar Heiert

I joined CareFlow on November 17 and took responsibility for the test plan. Early on, I was slow to respond to some team messages. By the end of the semester, I was following up more consistently and letting my teammates know what I could take on. When we needed a recording, I offered to combine everyone’s clips and recorded a complete version so we had one ready.

I’m proud that I recommended using our GitHub repository more consistently for shared documents. When I was writing tests, I needed to know which version of the requirements everyone was working from. Keeping the test plan, slides and recording together gave us a common place to check the latest files. Next semester, I’d start each task by posting the document link, owner and review date in a GitHub issue.

The part of the design I’m least certain about is whether our forecast can beat a simple estimate based on the same weekday last week. I plan to compare both approaches over eight weeks of synthetic data and check each department separately. That way, a poor result for the ICU won’t get lost in the hospital-wide average.

---

# 8. Professional Biographies

[Vaishnavi Koduri](Bio_Vaish_Koduri.md) · [Nurik Najmiddinov](Bio_Nurik_Najmiddinov.md) · [Gunnar Heiert](Bio_Gunnar_Heiert.md)

The following professional biographies describe the academic backgrounds, experience, and technical interests of the CareFlow team members.

## Vaishnavi Koduri

Computer Science student at the University of Cincinnati with experience in biomedical research, healthcare, computational data analysis, and software development. Her interests include healthcare technology, artificial intelligence, machine learning, and predictive analytics.

## Nurik Najmiddinov

Computer Science student at the University of Cincinnati with experience in machine learning research, software development, data processing, and technical collaboration. His background includes research involving computer vision and machine learning applications.

## Gunnar Heiert

Computer Science student at the University of Cincinnati with professional experience in software engineering, embedded systems, C++, LabVIEW, automated testing, and software integration.

---

# 9. Budget

CareFlow was designed to operate within the financial limitations of a student senior design project. The team selected free and open-source technologies and planned to use Azure for Students credits for cloud deployment.

## 9.1 Available Resources and Estimated Costs

| Resource | Estimated Cost or Available Value | Source |
|---|---:|---|
| React and TypeScript | $0 | Open-source software |
| Python and FastAPI | $0 | Open-source software |
| PostgreSQL | $0 | Open-source database |
| Pandas and NumPy | $0 | Open-source libraries |
| Scikit-learn and XGBoost | $0 | Open-source libraries |
| Plotly | $0 for the planned open-source usage | Open-source library |
| Docker | $0 for the planned student development usage | Docker |
| GitHub and GitHub Actions | $0 for the planned student repository and CI usage | GitHub |
| Azure for Students | $100 credit per student for 12 months; $300 total available across three members | Microsoft Azure for Students |

The Azure credits represent available student cloud resources, not cash income or a direct project payment. Actual Azure consumption and remaining credit balances are not recorded in the supplied project documentation.

## 9.2 Actual Project Expenses

The repository does not contain receipts, invoices, or an expense ledger establishing actual project spending. No paid software purchases, cloud charges, or hardware purchases are recorded in the supplied project files.

Accordingly, actual expenses are not established by the available records. The project budget was planned around free software, existing student resources, and the available Azure credits.

## 9.3 Donated and In-Kind Resources

No donated equipment, paid services, or other in-kind contributions are documented in the supplied repository. The project plan relies on the team's existing computing resources and student access to software and cloud services.

## 9.4 Budget Considerations

The limited budget influenced several technical decisions. The team selected open-source technologies, planned to train forecasting models locally using CPU resources, and avoided paid GPU services and premium always-on cloud infrastructure. Azure deployment was planned around the student credit allowance, with the intention of limiting resource usage.

These choices allow the team to develop and demonstrate the CareFlow design without requiring a dedicated project budget.

---

# 10. Appendix

## 10.1 References and Repository Resources

**CareFlow GitHub Repository:**  
https://github.com/nurick-uc/CareFlow

**Design Diagrams:**  
https://github.com/nurick-uc/CareFlow/tree/main/Design_Diagrams

**Requirements Document:**  
https://github.com/nurick-uc/CareFlow/blob/main/Requirements_Document.md

**Technical Specification:**  
https://github.com/nurick-uc/CareFlow/blob/main/Technical_Specification.md

**Test Plan:**  
https://github.com/nurick-uc/CareFlow/blob/main/Test_Plan.md

The repository contains the project description, user stories, design diagrams, requirements, technical specification, test plan, ethics statement, planning documents, team contract, and professional biographies.

## 10.2 Repository Activity and Development History

The GitHub repository provides a dated record of the development and refinement of the CareFlow design.

| Date | Repository Activity | Significance |
|---|---|---|
| November 14, 2026 | Initial user stories and use cases committed. | Established the stakeholder needs, user stories, use cases, and acceptance criteria. |
| November 14, 2026 | User stories and stakeholder descriptions refined. | Improved the clarity of stakeholder responsibilities and requirements. |
| November 27, 2026 | Initial requirements document committed. | Established the first formal functional and non-functional requirements. |
| November 30, 2026 | Technical specification revised. | Refined component responsibilities, interfaces, and technical design. |
| November 30, 2026 | Requirements Document revised to version 1.1. | Updated requirement priorities and clarified the requirements baseline. |
| November 30, 2026 | Requirements version history and advisor-review alignment updated. | Incorporated the revised design baseline and advisor feedback. |
| November 30, 2026 | Project task list updated. | Added and organized the implementation tasks across CareFlow components. |
| December 1, 2026 | Test Plan added. | Established test cases, verification procedures, performance targets, and model evaluation criteria. |
| December 2, 2026 | Test Plan pull request merged. | Integrated the test-plan contribution into the main repository. |

The technical specification records that Dr. Yu Zhao reviewed the revised requirements and technical-design baseline on November 30, 2026. The revised baseline was approved after the team adjusted the Must Have requirements and clarified the system's interfaces and verification targets.

The repository's commit history provides additional evidence of the progression of the design documents and their revisions.

## 10.3 Team Meetings and Coordination

Dr. Zhao reviewed the presentation on December 3 and 9. Vaishnavi and Nurik practiced on December 9. The team rehearsed for 30 minutes on December 10, including an 8:05 timed run. The [rehearsal log](Presentation/Run_Sheet.md) records attendance and individual speaking times.

The Team Contract establishes a weekly Friday team meeting on Zoom and advisor meetings with Dr. Yu Zhao at least once every two weeks. These meetings were intended to review progress, discuss blockers, assign responsibilities, and validate technical direction.

The team's coordination process included dividing work by deliverable and component ownership, communicating about task preferences, following up on assignment progress, and reviewing dependencies between related documents.

Gunnar Heiert joined the team on November 17, 2026, at the advisor's request. His addition expanded the team to three members and led to the distribution of implementation, testing, deployment, and documentation responsibilities across the team.

The repository contains the Team Contract and planning records. It does not contain a dated collection of meeting minutes.

## 10.4 Design Notebook and Individual Effort

| Member | Fall hours | Evidence |
|---|---|---|
| Vaishnavi Koduri | 60 | [Design notebook](notebooks/vaish_notebook.md) |
| Gunnar Heiert | 50 | [Reconstructed notebook](notebooks/heiert_notebook.md) |
| Nurik Najmiddinov | Pending | [Test plan merge](https://github.com/nurick-uc/CareFlow/pull/1) and rehearsal log. Individual notebook and reflection unavailable. |

The individual design notebook records each student's individual contributions and project effort. The notebooks are reconstructed from available project artifacts, assignment milestones, repository history, and documented project discussions.

The project effort matrix estimates the following planned hours:

| Team Member | Planned Effort Estimate |
|---|---:|
| Nurik Najmiddinov | 119 hours |
| Vaishnavi Koduri | 108 hours |
| Gunnar Heiert | 109 hours |
| **Total** | **336 hours** |

These estimates describe the planned distribution of project work. They are not equivalent to actual logged hours.

Vaishnavi Koduri's individual design notebook records 60 hours of work during her participation period from November 14 through December 12, 2026.

The GitHub commit history provides dated evidence of document creation and revision, while the individual notebooks provide a weekly record of project activities. Together, these materials document the progression of the project, the design decisions, and the responsibilities assigned to each member.

## 10.5 Verification and Remaining Design Considerations

The Test Plan contains test procedures for functional requirements, non-functional requirements, system constraints, accessibility, security, performance, and forecasting accuracy.

The test cases are currently marked Not Run, because the planned implementation and verification phase is scheduled for CS 5002 in Spring 2027.

The Technical Specification records several remaining design-alignment considerations:

- Adding the User entity to the D1 ERD to align the database design with authentication and interface I13.
- Confirming keyboard-only and screen-reader behavior for the primary dashboard workflows.
- Measuring the specified data-retrieval, forecasting, and CSV-validation performance targets.
- Verifying GitHub Actions secret usage and database firewall restrictions.
- Comparing forecasting performance against the baseline model.
- Finalizing the upload-batch persistence and success-response contract across the design documents.

These items distinguish the completed design baseline from the implementation and verification work planned for the following semester.

## 10.6 Final Project Documentation

[December 12 team report](CareFlow_Design_Report.pdf)

The CareFlow repository contains the project description, user stories, D0, D1, and D2 design artifacts, requirements document, technical specification, test plan, ethics statement, planning documents, team contract, and professional biographies.

The December 12 report and design notebook consolidate these materials into the final CS 5001 design record. Presentation and individual assessment materials are maintained separately from the shared repository report.
