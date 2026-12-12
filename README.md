# CareFlow | Final design report

**CS 5001 · Fall 2026 · University of Cincinnati**  
December 12, 2026 · [Team report supplied by Vaishnavi Koduri](CareFlow_Design_Report.pdf)

### Contents

1. [Team names including the advisor, and a project abstract](#s1)
2. [Project Description](#s2)
3. [User Stories and Design Diagrams](#s3)
4. [Project Tasks and Timeline](#s4)
5. [ABET Concerns Essay](#s5)
6. [PPT Slideshow](#s6)
7. [Self-Assessment Essays](#s7)
8. [Professional Biographies](#s8)
9. [Budget](#s9)
10. [Appendix](#s10)

<a id="s1"></a>

## 1. Team names including the advisor, and a project abstract

| Computer Science team | Responsibilities |
|---|---|
| Nurik Najmiddinov | Coordination, documentation, ingestion, database and forecasting |
| Vaishnavi Koduri | Architecture, dashboard, API, accessibility and QA planning |
| Gunnar Heiert | Testing, authentication, alerts and deployment |

**Instructor** · Dr. Justin Zhan  
**Faculty advisor** · Dr. Yu Zhao, Department of Computer Science

**Abstract**  
CareFlow helps hospital staff plan for demand up to seven days ahead. It uses synthetic department totals to forecast admissions and occupied beds. Staff can review capacity warnings and staffing estimates in charts or accessible tables. The design keeps staffing and bed allocation decisions with hospital staff.
<a id="s2"></a>

## 2. Project Description

Hospital administrators need a hospital-wide demand forecast. Bed managers also need to see which unit may fill first. An aggregate count can hide a shortage in one department. CareFlow separates Emergency, Medical-Surgical and Intensive Care and reports daily estimates for each.

A Data Manager uploads department totals. The service validates rows before storing them. Staff can request one to seven forecast days after each selected department has at least 60 valid days of history. At the default threshold, a forecast of 18 occupied beds out of 20 triggers a warning. The dashboard identifies the date and unit so staff can review the estimate.

The fall deliverable is a design. Spring validation will compare the model with the previous week's same-day count. Performance on synthetic records cannot establish readiness for patient care.

[Project description](Project-Description.md) · [Original team contract](Team_Contract.md) · [Three-member contract revision](https://github.com/nurick-uc/CareFlow/blob/ab689a6362c84314408d1417b8a3081470af9f67/Team_Contract.md)

<a id="s3"></a>

## 3. User Stories and Design Diagrams

[User stories and use cases](User_Stories.md) · [Requirements v1.1](Requirements_Document.md) · [Specification v1.3](Technical_Specification.md) · [Test plan](Test_Plan.md)

### Stakeholders and outcomes

| Story | Role | Outcome |
|---|---|---|
| US-01 | Administrator | Compare hospital demand across the next seven days. |
| US-02 | Bed Manager | Find the first day a unit reaches its capacity threshold. |
| US-03 | Charge Nurse | Compare scheduled staff with the estimated requirement. |
| US-04 | Data Manager | Correct rejected CSV rows using the validation report. |
| US-05 | Screen reader user | Retrieve the same values and warnings without reading a chart. |

### Architecture and conventions

D0 boxes identify components. Arrows identify the direction of data transfer and I1–I13 identify interfaces. D1 entity boxes use PK and FK for primary and foreign keys. Relationship ends indicate how many records may be linked. In D2 flowcharts, decisions branch on labeled outcomes. In the lifecycle diagram, arrows describe changes in run status.

| Component | Responsibility | Story |
|---|---|---|
| C1 Web Dashboard | Present forecasts, alerts and equivalent tables. | 01–05 |
| C2 Backend API | Validate requests and enforce permissions. | 01–05 |
| C3 Auth Module | Verify credentials and session tokens. | 01–05 |
| C4 Data Ingestion | Validate CSV fields and report row errors. | 04 |
| C5 Operations Database | Preserve accepted records and completed runs. | 01–04 |
| C6 Forecasting Service | Generate daily admissions and occupancy estimates. | 01–03 |
| C7 Planning & Alerts | Apply thresholds and compute staffing gaps. | 02–03 |

[D0 high-level design](Design_Diagrams/D0_High_Level_Design.pdf) · [D1 detailed design](Design_Diagrams/D1_Detailed_Design.pdf) · [D2 detailed design](Design_Diagrams/D2_Detailed_Design.pdf) · [Review record](Design_Diagrams/Peer_Review_Notes.md)

**Design alignment.** Requirements v1.1 and the technical specification v1.3 define the current IDs and interfaces. D2 uses earlier local numbering. Match by behavior and component when reading its tables. D1 shows the operational entities. The account entity for I13 and the storage of upload batch status remain open in the specification. Resolve these and the upload response code before integration.

The design uses one backend with separate responsibilities. An import can roll back without replacing the previous successful forecast. Staff can keep reading that forecast while the next run is pending.

### D0 · Component boundaries

![D0 · Component boundaries](Design_Diagrams/D0_Block_Diagram.png)

### D0 · Data flow

![D0 · Data flow](Design_Diagrams/D0_Data_Flow.png)

### D1 · Relational data model

![D1 · Relational data model](Design_Diagrams/D1_ERD_1.png)

### D2 · System architecture

![D2 · System architecture](Design_Diagrams/D2_Figure1_System_Architecture.png)

### D2 · Dashboard mockup

![D2 · Dashboard mockup](Design_Diagrams/D2_Figure2_Dashboard_Mockup.png)

### D2 · Authentication and access

![D2 · Authentication and access](Design_Diagrams/D2_Figure3_Authentication_RBAC_Flow.png)

### D2 · Upload error paths

![D2 · Upload error paths](Design_Diagrams/D2_Figure4_CSV_Ingestion_Error_Flow.png)

### D2 · Forecast run lifecycle

![D2 · Forecast run lifecycle](Design_Diagrams/D2_Figure5_ForecastRun_State_Machine.png)

### Traceability · Functional requirements

These tables use the specification’s requirement IDs. Each test ID refers to a procedure in the [test plan](Test_Plan.md).

| ID | Acceptance condition | Design element | Test cases |
|---|---|---|---|
| REQ-01 | Email/password authentication and server-enforced role permissions. | D0 C2/C3, I2/I3/I13 · D1 C5 account storage · D2 C2/C3 role authorization. | TC-01A, TC-01B, TC-01C |
| REQ-02 | UTF-8 CSV upload with required fields and 10 MB maximum. | D0 C1/C2/C4, I2/I4/I5 · D2 C4 upload validation. | TC-02A, TC-02B, TC-02C |
| REQ-03 | Accepted/rejected counts, row-level errors, and whole-file missing-header rejection. | D0 C4/I5 · D2 C4 validation report and EC-12–EC-20. | TC-03A, TC-03B, TC-03C |
| REQ-04 | One-to-seven-day forecast for ALL or department scope with at least 60 valid days. | D0 C6/I8/I10/I11 · D1 ForecastRun/ForecastValue and algorithm · D2 C6 lifecycle/API. | TC-04A, TC-04B, TC-04C, TC-04D |
| REQ-05 | Reject insufficient-history forecast and identify affected scope. | D0 C6/I8/I11 · D1 minimum-history rule · D2 C6 validation/errors. | TC-05A, TC-05B, TC-05C |
| REQ-06 | Occupancy display and threshold capacity flags, labeled 90% default. | D0 C1/C7, I9/I12 · D1 PlanningSetting/ForecastValue/PlanningFlag · D2 C7. | TC-06A, TC-06B, TC-06C |
| REQ-07 | Required/available staff and gap, no invented ratio if missing. | D0 C7/I9/I12 · D1 StaffingEstimate/PlanningSetting · D2 C7/EC-27. | TC-07A, TC-07B, TC-07C |
| REQ-08 | Equivalent chart tables, labeled controls, accessible errors, no color-only meaning. | D0 C1/I1 · D2 C1 dashboard/accessibility behavior. | TC-08A, TC-08B, TC-08C |

### Traceability · Quality requirements

| ID | Acceptance condition | Design element | Test cases |
|---|---|---|---|
| NFR-01 | Stored-data/forecast retrieval within 3 seconds under defined workload. | D0 C2/C5, I2/I7 · D1 C5 indexes · D2 C2/I7 query behavior. | TC-09A, TC-09B, TC-09C |
| NFR-02 | Seven-day forecast within 120 seconds under defined workload. | D0 C6/I8/I10/I11 · D1 C6 algorithm · D2 C6 run lifecycle. | TC-10A, TC-10B, TC-10C |
| NFR-03 | CSV validation report within 30 seconds for defined sample. | D0 C4/I5/I6 · D2 C4 validation pipeline. | TC-11A, TC-11B, TC-11C |
| NFR-04 | HTTPS, signed JWT within 60 minutes, server-side authorization. | D0 C2/C3, I2/I3/I13 · D2 C2/C3 authentication and authorization. | TC-12A, TC-12B, TC-12C |
| NFR-05 | Keyboard-only operation of all primary dashboard tasks. | D0 C1/I1 accessibility intent · D2 C1 dashboard interaction design. | TC-13A, TC-13B, TC-13C |
| NFR-06 | Preserve previous successful forecast, never publish failed/incomplete run as successful. | D0 C6/I8/I10/I11 · D1 ForecastRun · D2 C6 state machine/failure flow. | TC-14A, TC-14B, TC-14C |
| NFR-07 | Relational keys, uniqueness, and atomic transactional imports. | D0 C4/C5, I6/I7 · D1 ERD/constraints/transactions · D2 C4/C5/EC-16–EC-20. | TC-15A, TC-15B, TC-15C |
| NFR-08 | No patient-identifiable data in initial implementation. | D0 C4/C5 · D1 department-level schema · D2 C4/C5 data model/logging exclusions. | TC-16A, TC-16B, TC-16C |
| NFR-09 | Containerized deployment to Azure for Students. | D0 deployment boundary · D1 stack · D2 deployment/configuration assumptions. | TC-17A, TC-17B, TC-17C |

### Traceability · Inherited constraints

| ID | Acceptance condition | Design element | Test cases |
|---|---|---|---|
| CON-01 | Limited budget, open-source stack and Azure for Students credit. | D0 architecture rationale · D1 stack/deployment · D2 deployment configuration. | TC-18 |
| CON-02 | Restricted real data requires approval/training/agreement. | D0 data-flow boundary · D1 synthetic dataset · D2 ingestion/data model. | TC-19 |
| CON-03 | Synthetic aggregated data only, no patient identifiers. | D0 C4/C5 · D1 relational schema · D2 C4/C5 data contract. | TC-20 |
| CON-04 | HTTPS and authenticated RBAC for protected functionality. | D0 C1/C2/C3, I1/I2/I3 · D2 C2/C3 authorization. | TC-12A, TC-12B, TC-12C, TC-21 |
| CON-05 | Credentials in GitHub Actions secrets, database firewall restricted to backend address. | D0 deployment/security boundary · D1 Azure/deployment stack · D2 environment configuration. | TC-22 |
| CON-06 | Forecast error compared with baseline, staffing alerts require human review. | D0 C6/C7 · D1 model evaluation/planning · D2 C7 informational alerts. | TC-04D, TC-23 |

**Reverse check.** The specification and test plan agree on 62 links across 17 requirements, six constraints and 58 distinct tests. TC-04D covers forecasting and the baseline comparison. TC-12A through TC-12C also cover access control. Every listed test references a defined ID. Every ID has a design element and a planned test. All 58 cases await execution.

**Readiness.** Forecast accuracy remains the largest uncertainty. At the April 9 verification milestone, compare mean absolute error and weighted absolute percentage error across eight chronological trials with the seasonal baseline. Report the results by department. Retain the baseline if the trained model does not improve on it.

<a id="s4"></a>

## 4. Project Tasks and Timeline

[Task list](Tasklist.md) · [Milestones, risk register and buffers](Planning/Plan.md) · [Gantt chart](Planning/Gantt.png) · [Timeline CSV](Planning/timeline.csv) · [Effort CSV](Planning/effort_matrix.csv)

### Table 1. Spring 2027 timeline

The plan assigns five primary tasks per person. Dates include the task buffer. Stars mark the critical path. Protected milestone periods follow the task deadlines.

| ID | Module | Owner | Start | Finish | Depends on |
|---|---|---|---|---|---|
| T1 ★ | C5 Operations Database | Nurik | Jan 11 | Jan 20 | - |
| T3 | C2 Backend API | Vaish | Jan 11 | Jan 20 | - |
| T2 | C3 Auth Module | Gunnar | Jan 25 | Feb 2 | T1, T3 |
| T5 | C1 Web Dashboard | Vaish | Jan 25 | Feb 2 | T3 |
| T4 ★ | C4 Data Ingestion | Nurik | Feb 8 | Feb 16 | T1, T3 |
| T10 | Microsoft Azure (deployment) | Gunnar | Feb 8 | Feb 16 | T3 |
| T6 ★ | C6 Forecasting Service | Nurik | Feb 22 | Mar 2 | T4 |
| T8 | C7 Planning & Alerts | Gunnar | Feb 22 | Mar 2 | T1, T3 |
| T15 | C1 Web Dashboard | Vaish | Feb 22 | Mar 2 | T3, T5 |
| T7 ★ | C6 Forecasting Service | Nurik | Mar 8 | Mar 23 | T6 |
| T9 | C1 Web Dashboard | Vaish | Mar 8 | Mar 23 | T4, T5, T8 |
| T11 ★ | C1 to C7 (system) | Gunnar | Mar 29 | Apr 6 | T7, T9, T10 |
| T12 | C6 Forecasting Service | Nurik | Mar 29 | Apr 6 | T7 |
| T13 ★ | All modules (documentation) | Gunnar | Apr 12 | Apr 20 | T11, T12 |
| T14 | C1 Web Dashboard, C2 Backend API | Vaish | Apr 12 | Apr 20 | T11 |

| Milestone | Outcome | Date |
|---|---|---|
|  MS-A  |  Data layer and API skeleton  |  Fri, Jan 22, 2027  |
|  MS-B  |  Secure login end to end  |  Fri, Feb 5, 2027  |
|  MS-C  |  Upload path and staging deployment  |  Fri, Feb 19, 2027  |
|  MS-D  |  Synthetic dataset and alerts engine  |  Fri, Mar 5, 2027  |
|  MS-E  |  Feature-complete CareFlow  |  Fri, Mar 26, 2027  |
|  MS-F  |  Verified system  |  Fri, Apr 9, 2027  |
|  MS-G  |  Final release v1.0  |  Fri, Apr 23, 2027  |

### Table 2. Estimated spring effort in hours

Bold entries identify primary responsibility. Estimates include review and support.

| Task | Module | Nurik | Vaishnavi | Gunnar | Total |
|---|---|---|---|---|---|
| T1 | C5 Operations Database | **15** | 3 | - | 18 |
| T2 | C3 Auth Module | 3 | - | **17** | 20 |
| T3 | C2 Backend API | 3 | **20** | - | 23 |
| T4 | C4 Data Ingestion | **22** | - | 3 | 25 |
| T5 | C1 Web Dashboard | - | **22** | 2 | 24 |
| T6 | C6 Forecasting Service | **15** | - | 2 | 17 |
| T7 | C6 Forecasting Service | **30** | 3 | - | 33 |
| T8 | C7 Planning & Alerts | 3 | - | **19** | 22 |
| T9 | C1 Web Dashboard | 3 | **25** | - | 28 |
| T10 | Microsoft Azure (deployment) | - | 3 | **20** | 23 |
| T11 | C1 to C7 (system) | 5 | - | **22** | 27 |
| T12 | C6 Forecasting Service | **15** | - | 2 | 17 |
| T13 | All modules (documentation) | 5 | - | **17** | 22 |
| T14 | C1 Web Dashboard, C2 Backend API | - | **15** | 3 | 18 |
| T15 | C1 Web Dashboard | - | **17** | 2 | 19 |
| Total | All work | 119 | 108 | 109 | 336 |

The 11-hour spread reflects the work required for data ingestion and forecasting. Review workloads at each milestone and move test preparation or review tasks if the data pipeline falls behind. These estimates do not count toward fall notebook hours.

<a id="s5"></a>

## 5. ABET Concerns Essay

[Constraints essay](Constraints_Essay.md) · [Ethics statement](Ethics_Statement.md) · [Attribution](NOTICE.md)

Synthetic department counts avoid exposing patient identifiers. They also limit what the team can claim about model accuracy. CareFlow will display baseline error and label staffing estimates for human review. It will never assign staff or beds automatically.

The four-role specification limits uploads to Data Managers. The backend enforces permissions even when someone bypasses the dashboard. Equivalent tables and keyboard navigation let staff check warnings without relying on color. Local training limits cloud costs.

<a id="s6"></a>

## 6. PPT Slideshow

[Final PowerPoint](Presentation/CareFlow_Presentation_Final.pptx) · [Presentation video, 7:30](Presentation/CareFlow_Presentation_Final.mp4) · [Run sheet and rehearsal log](Presentation/Run_Sheet.md) · [Panel questions](Presentation/Anticipated_Questions.md)

Vaishnavi presented slides 1–3, Nurik covered 4–7 and Gunnar presented 8–10. The proposed Expo demonstration follows a CSV import from validation to the forecast dashboard. A separate example tests the warning at 89% and 90% occupancy.

[Reviewed slides](Presentation/CareFlow_Presentation_Draft.pptx) · [Draft PowerPoint](Presentation/CareFlow_Fall_Design_Draft.pptx) · [Draft PDF](Presentation/CareFlow_Fall_Design_Draft.pdf) · [Advisor feedback](Presentation/Advisor_Feedback.md) · [Feedback PDF](Presentation/Advisor_Feedback.pdf)

<a id="s7"></a>

## 7. Self-Assessment Essays

### Vaishnavi Koduri

Working on CareFlow has helped me understand how much planning and coordination are required to develop a software system beyond simply writing code. During this semester, I contributed primarily to the technical design, architecture, requirements alignment, and quality assurance planning. I worked on defining component responsibilities, reviewing interfaces, developing the dashboard and backend specifications, and ensuring that the design documents remained consistent with the requirements.

One of the most important decisions I contributed to was keeping the system organized around seven clearly defined components rather than treating the application as one large, undefined system. This made it easier to assign responsibilities, identify dependencies, and connect requirements to specific design elements. I am particularly proud of the work involved in developing and reviewing D2 because it required thinking through authentication, role permissions, CSV validation, error handling, and the interactions between components.

The project also helped me recognize the importance of communication and coordination in team development. Dividing assignments into separate responsibilities made it possible for members to focus on different areas, but it also created a need for regular communication and consistency checks. I made an effort to communicate what I planned to work on, ask teammates about their progress, and follow up when other parts of the project depended on their work. This helped me better understand how individual contributions affect the overall project.

If I could change something about the semester, I would establish more frequent integration and documentation reviews earlier in the process. Some design decisions that initially appeared independent eventually affected multiple documents and components. Reviewing these relationships earlier would have reduced the amount of reconciliation required later.

The part of the design I am least certain about is the accuracy and reliability of the forecasting and staffing estimates across different hospital departments. Synthetic data allows us to develop and test the application, but it cannot fully represent the complexity of actual hospital operations. The next phase should focus on evaluating the forecasting models against baseline methods, validating the planning assumptions, and obtaining feedback on the usefulness of the dashboard. Overall, this project has strengthened my technical documentation, system design, problem-solving, and teamwork skills while giving me a better understanding of how computer science can address practical healthcare challenges.

### Gunnar Heiert

I joined CareFlow on November 17 and took responsibility for the test plan. Early on, I was slow to respond to some team messages. By the end of the semester, I was following up more consistently and letting my teammates know what I could take on. When we needed a recording, I offered to combine everyone’s clips and recorded a complete version so we had one ready.

I’m proud that I recommended using our GitHub repository more consistently for shared documents. When I was writing tests, I needed to know which version of the requirements everyone was working from. Keeping the test plan, slides and recording together gave us a common place to check the latest files. Next semester, I’d start each task by posting the document link, owner and review date in a GitHub issue.

The part of the design I’m least certain about is whether our forecast can beat a simple estimate based on the same weekday last week. I plan to compare both approaches over eight weeks of synthetic data and check each department separately. That way, a poor result for the ICU won’t get lost in the hospital-wide average.

### Nurik Najmiddinov

Individual reflection pending.

<a id="s8"></a>

## 8. Professional Biographies

[Nurik Najmiddinov](Bio_Nurik_Najmiddinov.md) · [Vaishnavi Koduri](Bio_Vaish_Koduri.md) · [Gunnar Heiert](Bio_Gunnar_Heiert.md)

<a id="s9"></a>

## 9. Budget

The team has recorded no cash expenses or donated equipment to date. The available records contain no receipts or usage statements, so actual spending remains unconfirmed. The team uses existing computers, open-source software and student GitHub access.

| Resource | Source | Value and treatment |
|---|---|---|
| Student cloud credit | Microsoft Azure for Students | $100 per eligible student for 12 months, up to $300 across three accounts. The project plan budgets against one $100 allowance under CON-01. Actual usage is unverified. |
| Equipment and other donations | No donor recorded | $0 in documented donations |
| Development tools | Open-source packages and student plans | $0 in recorded purchases |

<a id="s10"></a>

## 10. Appendix

### Records and references

[CareFlow repository](https://github.com/nurick-uc/CareFlow) · [Design sources](Design_Diagrams) · [Test plan](Test_Plan.md) · [Software references](NOTICE.md) · [License](LICENSE)

**November 17.** The [team plan](Planning/Plan.md) records Gunnar joining the team. The spring plan splits the work across three members.

**November 30.** Dr. Zhao reviewed the [requirements and specification](Technical_Specification.md). The team kept nine Must requirements and shifted the balance to five functional and four quality requirements. Dr. Zhao approved the revision.

**December 2.** [Pull request 1](https://github.com/nurick-uc/CareFlow/pull/1) merged the test plan. The case IDs establish the baseline for spring verification.

**December 9.** Dr. Zhao reviewed the slides and requested no revisions. The team discussed the [feedback](Presentation/Advisor_Feedback.md). Vaishnavi and Nurik rehearsed for 50–60 minutes, with one 7:26 take.

**December 10.** All three members rehearsed for 30 minutes before presenting. Vaishnavi kept time and Gunnar shared the slides. The [run sheet](Presentation/Run_Sheet.md) records the 8:05 take and the two handoffs.

**December 12.** [Pull request 2](https://github.com/nurick-uc/CareFlow/pull/2) merged the final deck, recording and supporting files. The [D2 review log](Design_Diagrams/Peer_Review_Notes.md) records the eight earlier design actions.

### Fall effort evidence

Each member must document 45 hours. The spring estimates in Section 4 cover future implementation. The available records do not yet substantiate 45 hours for each member.

| Member | Evidence | Fall hours |
|---|---|---|
| Nurik Najmiddinov | [Test plan merge](https://github.com/nurick-uc/CareFlow/pull/1) and both rehearsals | Notebook pending |
| Vaishnavi Koduri | [Requirements revision](https://github.com/nurick-uc/CareFlow/commit/f489b3ffa3998d49b58d910952da48ff66eefd41), design report and rehearsal records | Notebook pending |
| Gunnar Heiert | [Reconstructed notebook](notebooks/heiert_notebook.md), test plan and presentation | Partial record, total unverified |

### Source files

[D0 design source](Design_Diagrams/D0_High_Level_Design.md) · [Block diagram](Design_Diagrams/D0_Block_Diagram.drawio) · [Data flow](Design_Diagrams/D0_Data_Flow.drawio) · [D1 source](Design_Diagrams/D1_Detailed_Design.docx) · [Entity model](Design_Diagrams/D1_ERD_1.drawio)

[D2 architecture](Design_Diagrams/D2_Figure1_System_Architecture.drawio) · [Dashboard](Design_Diagrams/D2_Figure2_Dashboard_Mockup.html) · [Access control](Design_Diagrams/D2_Figure3_Authentication_RBAC_Flow.drawio) · [Ingestion](Design_Diagrams/D2_Figure4_CSV_Ingestion_Error_Flow.drawio) · [Forecast states](Design_Diagrams/D2_Figure5_ForecastRun_State_Machine.drawio) · [Planning script](Planning/plan.py)
