
# CareFlow Individual Design Notebook

**Course:** CS 5001 Senior Design  
**Project:** CareFlow Hospital Operations and Resource Planning Platform  
**Student:** Vaishnavi Koduri  
**Faculty Advisor:** Dr. Yu Zhao  
**Project Participation Period:** November 14–December 12, 2026  
**Total Individual Project Hours:** 60 hours

## Purpose and Recordkeeping

This notebook documents my individual contributions to the CareFlow design project during my participation period, beginning in mid-November 2026.

My entries are organized by the weeks in which I actively participated in the project. They cover my work on the project description, system architecture, design diagrams, requirements, technical specifications, testing documentation, team coordination, presentation preparation, and final design report.

The notebook was prepared retrospectively using project deliverables, repository activity, assignment work, project discussions, and my recollection of the work completed. The weekly hours represent my retrospective accounting of the time I spent on the project.

My total individual effort during this participation period was 60 hours.

---

## Week 1: November 14–20, 2026

**Hours: 10**

### Activities and Contributions

I began working on the CareFlow project by familiarizing myself with its purpose, intended users, and overall scope. I reviewed the hospital operations problem the project was intended to address and considered how the system could support hospital administrators, bed managers, charge nurses, and data managers.

I worked on defining the project description and user stories, focusing on the needs of different stakeholders and the functionality the system should provide.

I also participated in defining the boundaries of the project. CareFlow was designed as a hospital operations planning platform using synthetic, aggregated department-level data rather than patient-level medical records.

### Decisions and Design Considerations

- The system would focus on admissions, discharges, occupied beds, bed capacity, and staffing information.
- The system would support operational planning and decision-making rather than automatically assigning beds or staff.
- The design would avoid patient-identifiable information.
- User stories would establish the foundation for the system requirements and design diagrams.

### Evidence and Related Project Materials

- Initial user stories and use cases committed to the repository on November 14.
- Project description and stakeholder documentation.
- User stories and acceptance criteria.

### Reflection

This work helped me understand the project's purpose and establish a clearer picture of what the system should and should not do. Defining the scope early was important because hospital operations are complicated, and attempting to automate every hospital process would have made the project unrealistic.

---

## Week 2: November 21–27, 2026

**Hours: 12**

### Activities and Contributions

I worked on the system's high-level design and component responsibilities. I reviewed how the dashboard, backend API, authentication, data ingestion, database, forecasting service, and planning and alert functionality would interact.

I contributed to the system architecture and considered how information would move through the system, from uploaded operational data to validation and storage, and then into forecasting and planning features.

I also worked on the detailed design materials and reviewed the relationships between stakeholder needs, system functionality, and technical responsibilities.

During this period, I continued refining the system design so that the architecture would be understandable and realistic to implement during the following semester.

### Decisions and Design Considerations

- CareFlow would use a modular monolith architecture.
- The dashboard would communicate with the backend through defined API interfaces.
- Data ingestion and validation would be separated from forecasting and planning.
- A failed forecast run would not replace the previous successful forecast.
- Access control would be enforced by the backend rather than relying only on the user interface.

### Evidence and Related Project Materials

- D0 system architecture and component descriptions.
- D1 data model and API-related design materials.
- Repository design documentation.
- Initial Requirements Document committed on November 27.

### Reflection

This stage showed me how important it is to define component responsibilities clearly. A design diagram should not only show which components exist; it should also explain how they communicate and what responsibilities belong to each component.

---

## Week 3: November 28–December 4, 2026

**Hours: 14**

### Activities and Contributions

I continued working on the detailed design and requirements documentation. I reviewed the relationships between the requirements, technical specification, architecture, data model, and system interfaces.

I worked on refining the requirements and technical design so that the system's expected behavior was more specific and testable. This included reviewing the dashboard and backend responsibilities, data ingestion behavior, forecasting workflow, staffing calculations, and planning alerts.

I also participated in team coordination. I communicated with teammates about how work should be divided, asked what tasks they preferred to handle, and followed up on their progress. This helped clarify individual responsibilities and identify areas where separate contributions needed to fit together.

Gunnar Heiert joined the team on November 17 at the advisor's request. The team accepted the addition, and responsibilities were coordinated across the expanded team.

Dr. Yu Zhao reviewed the revised requirements and technical-design baseline on November 30. The requirements were revised to clarify priorities, interfaces, and verification expectations.

### Decisions and Design Considerations

- Requirements needed to describe observable and testable system behavior.
- Forecasting would produce seven-day predictions for admissions and occupied beds.
- Forecast quality would be evaluated using MAE, RMSE, WAPE, and forecast bias.
- A minimum of 60 valid days of data would be required for forecasting.
- Missing or invalid staffing ratios would not be invented; staffing estimates would instead be unavailable when the necessary setting was missing.
- The requirements and technical specification needed to use consistent terminology.

### Evidence and Related Project Materials

- Requirements Document version 1.1, revised November 30.
- Technical Specification version 1.3.
- November 30 repository updates.
- Advisor-review information recorded in the technical specification.
- Team task and responsibility planning.

### Reflection

One of the most important lessons from this stage was that the requirements and technical design must agree. A requirement can appear clear by itself but still create confusion if the architecture, API contract, and test plan describe different behavior. I learned to review these documents together instead of treating them as separate assignments.

---

## Week 4: December 5–11, 2026

**Hours: 15**

### Activities and Contributions

I continued reviewing the detailed design and supporting documentation. I focused on whether the system's behavior was described consistently across the requirements, technical specification, design diagrams, and test plan.

I reviewed the testing approach to make sure important requirements had corresponding verification procedures. This included functional behavior, security, accessibility, performance, CSV validation, and forecasting accuracy.

I also contributed to presentation preparation and the explanation of the project. I worked on communicating the project's purpose, intended users, system scope, user stories, and design decisions in language that would be understandable to an audience unfamiliar with the project.

I continued communicating with teammates and checking the progress of separate workstreams. This was important because different team members were responsible for different deliverables, and those deliverables had to remain consistent.

### Decisions and Design Considerations

- Each requirement should be traceable to a design element and at least one test case.
- Test cases should use measurable expected results wherever possible.
- Implementation and verification should be distinguished from completed design work.
- The presentation should explain the problem, users, proposed solution, and major design decisions clearly.
- Open design questions should be documented rather than silently treated as completed.

### Evidence and Related Project Materials

- Test Plan added to the repository on December 1 and merged on December 2.
- Requirements and technical specification.
- Design diagrams and traceability materials.
- Presentation preparation and team coordination work.

### Reflection

This stage helped me understand the importance of traceability. A system design is more complete when the team can explain why a feature exists, which component is responsible for it, and how the team plans to verify it.

---

## Week 5: December 12, 2026

**Hours: 9**

### Activities and Contributions

I worked on reviewing and consolidating the final design-report materials. I checked that the project description, user stories, architecture, data model, detailed design, requirements, technical specification, and test plan presented a consistent description of CareFlow.

I reviewed the remaining design considerations and distinguished the work completed during CS 5001 from implementation and verification activities planned for CS 5002.

I also prepared and reviewed my individual submission materials, including this design notebook and my individual team and self-assessment.

### Decisions and Design Considerations

- The final report should represent the approved design baseline accurately.
- Planned implementation tasks should not be described as completed implementation.
- Test cases that have not been executed should remain marked as not run.
- Remaining design questions should be identified for resolution during the implementation semester.
- Individual contributions and effort should be documented separately from the team's planned effort estimates.

### Evidence and Related Project Materials

- Final CareFlow Design Report.
- Requirements Document version 1.1.
- Technical Specification version 1.3.
- Test Plan.
- Individual design notebook and assessment materials.

### Reflection

The final review helped me see how the different project deliverables fit together. I also learned that completing a design project involves more than producing diagrams and documents. The team must make sure that the documents agree, that decisions are justified, and that remaining work is clearly identified.

---

## Individual Effort Summary

| Project Work Period | Hours |
|---|---:|
| November 14–20, 2026 | 10 |
| November 21–27, 2026 | 12 |
| November 28–December 4, 2026 | 14 |
| December 5–11, 2026 | 15 |
| December 12, 2026 | 9 |
| **Total Individual Hours** | **60** |

I completed a total of 60 hours of work on the CareFlow project during my participation period beginning in mid-November 2026. The weekly allocation is a retrospective accounting of my effort based on my recollection and the activities associated with the project deliverables.

## Overall Contribution and Learning

My primary contribution to CareFlow involved the system's design and architecture, including the definition of system scope, component responsibilities, interfaces, requirements, and the relationships between the design documents. I also contributed to quality and consistency reviews, testing documentation, presentation preparation, final report preparation, and team coordination.

I took responsibility for communicating with teammates about task division, asking about their preferences, and following up on progress. This helped make responsibilities clearer and made it easier to identify dependencies between different parts of the project.

The most important thing I learned was that system design requires consistency across multiple levels. User stories, architecture diagrams, database models, API contracts, requirements, and tests must describe the same system. I also learned that coordination is an important part of technical work because individual contributions must eventually fit together into one coherent project.

CareFlow gave me experience translating a real-world operational problem into a structured software design. It also helped me improve my ability to evaluate scope, document technical decisions, identify unresolved issues, and communicate design choices to other people.

# CareFlow Individual Design Notebook

**Course:** CS 5001 Senior Design  
**Project:** CareFlow Hospital Operations and Resource Planning Platform  
**Student:** Vaishnavi Koduri  
**Faculty Advisor:** Dr. Yu Zhao  
**Project Participation Period:** November 14–December 12, 2026  
**Total Individual Project Hours:** 60 hours

## Purpose and Recordkeeping

This notebook documents my individual contributions to the CareFlow design project during my participation period, beginning in mid-November 2026.

My entries are organized by the weeks in which I actively participated in the project. They cover my work on the project description, system architecture, design diagrams, requirements, technical specifications, testing documentation, team coordination, presentation preparation, and final design report.

The notebook was prepared retrospectively using project deliverables, repository activity, assignment work, project discussions, and my recollection of the work completed. The weekly hours represent my retrospective accounting of the time I spent on the project.

My total individual effort during this participation period was 60 hours.

---

## Week 1: November 14–20, 2026

**Hours: 10**

### Activities and Contributions

I began working on the CareFlow project by familiarizing myself with its purpose, intended users, and overall scope. I reviewed the hospital operations problem the project was intended to address and considered how the system could support hospital administrators, bed managers, charge nurses, and data managers.

I worked on defining the project description and user stories, focusing on the needs of different stakeholders and the functionality the system should provide.

I also participated in defining the boundaries of the project. CareFlow was designed as a hospital operations planning platform using synthetic, aggregated department-level data rather than patient-level medical records.

### Decisions and Design Considerations

- The system would focus on admissions, discharges, occupied beds, bed capacity, and staffing information.
- The system would support operational planning and decision-making rather than automatically assigning beds or staff.
- The design would avoid patient-identifiable information.
- User stories would establish the foundation for the system requirements and design diagrams.

### Evidence and Related Project Materials

- Initial user stories and use cases committed to the repository on November 14.
- Project description and stakeholder documentation.
- User stories and acceptance criteria.

### Reflection

This work helped me understand the project's purpose and establish a clearer picture of what the system should and should not do. Defining the scope early was important because hospital operations are complicated, and attempting to automate every hospital process would have made the project unrealistic.

---

## Week 2: November 21–27, 2026

**Hours: 12**

### Activities and Contributions

I worked on the system's high-level design and component responsibilities. I reviewed how the dashboard, backend API, authentication, data ingestion, database, forecasting service, and planning and alert functionality would interact.

I contributed to the system architecture and considered how information would move through the system, from uploaded operational data to validation and storage, and then into forecasting and planning features.

I also worked on the detailed design materials and reviewed the relationships between stakeholder needs, system functionality, and technical responsibilities.

During this period, I continued refining the system design so that the architecture would be understandable and realistic to implement during the following semester.

### Decisions and Design Considerations

- CareFlow would use a modular monolith architecture.
- The dashboard would communicate with the backend through defined API interfaces.
- Data ingestion and validation would be separated from forecasting and planning.
- A failed forecast run would not replace the previous successful forecast.
- Access control would be enforced by the backend rather than relying only on the user interface.

### Evidence and Related Project Materials

- D0 system architecture and component descriptions.
- D1 data model and API-related design materials.
- Repository design documentation.
- Initial Requirements Document committed on November 27.

### Reflection

This stage showed me how important it is to define component responsibilities clearly. A design diagram should not only show which components exist; it should also explain how they communicate and what responsibilities belong to each component.

---

## Week 3: November 28–December 4, 2026

**Hours: 14**

### Activities and Contributions

I continued working on the detailed design and requirements documentation. I reviewed the relationships between the requirements, technical specification, architecture, data model, and system interfaces.

I worked on refining the requirements and technical design so that the system's expected behavior was more specific and testable. This included reviewing the dashboard and backend responsibilities, data ingestion behavior, forecasting workflow, staffing calculations, and planning alerts.

I also participated in team coordination. I communicated with teammates about how work should be divided, asked what tasks they preferred to handle, and followed up on their progress. This helped clarify individual responsibilities and identify areas where separate contributions needed to fit together.

Gunnar Heiert joined the team on November 17 at the advisor's request. The team accepted the addition, and responsibilities were coordinated across the expanded team.

Dr. Yu Zhao reviewed the revised requirements and technical-design baseline on November 30. The requirements were revised to clarify priorities, interfaces, and verification expectations.

### Decisions and Design Considerations

- Requirements needed to describe observable and testable system behavior.
- Forecasting would produce seven-day predictions for admissions and occupied beds.
- Forecast quality would be evaluated using MAE, RMSE, WAPE, and forecast bias.
- A minimum of 60 valid days of data would be required for forecasting.
- Missing or invalid staffing ratios would not be invented; staffing estimates would instead be unavailable when the necessary setting was missing.
- The requirements and technical specification needed to use consistent terminology.

### Evidence and Related Project Materials

- Requirements Document version 1.1, revised November 30.
- Technical Specification version 1.3.
- November 30 repository updates.
- Advisor-review information recorded in the technical specification.
- Team task and responsibility planning.

### Reflection

One of the most important lessons from this stage was that the requirements and technical design must agree. A requirement can appear clear by itself but still create confusion if the architecture, API contract, and test plan describe different behavior. I learned to review these documents together instead of treating them as separate assignments.

---

## Week 4: December 5–11, 2026

**Hours: 15**

### Activities and Contributions

I continued reviewing the detailed design and supporting documentation. I focused on whether the system's behavior was described consistently across the requirements, technical specification, design diagrams, and test plan.

I reviewed the testing approach to make sure important requirements had corresponding verification procedures. This included functional behavior, security, accessibility, performance, CSV validation, and forecasting accuracy.

I also contributed to presentation preparation and the explanation of the project. I worked on communicating the project's purpose, intended users, system scope, user stories, and design decisions in language that would be understandable to an audience unfamiliar with the project.

I continued communicating with teammates and checking the progress of separate workstreams. This was important because different team members were responsible for different deliverables, and those deliverables had to remain consistent.

### Decisions and Design Considerations

- Each requirement should be traceable to a design element and at least one test case.
- Test cases should use measurable expected results wherever possible.
- Implementation and verification should be distinguished from completed design work.
- The presentation should explain the problem, users, proposed solution, and major design decisions clearly.
- Open design questions should be documented rather than silently treated as completed.

### Evidence and Related Project Materials

- Test Plan added to the repository on December 1 and merged on December 2.
- Requirements and technical specification.
- Design diagrams and traceability materials.
- Presentation preparation and team coordination work.

### Reflection

This stage helped me understand the importance of traceability. A system design is more complete when the team can explain why a feature exists, which component is responsible for it, and how the team plans to verify it.

---

## Week 5: December 12, 2026

**Hours: 9**

### Activities and Contributions

I worked on reviewing and consolidating the final design-report materials. I checked that the project description, user stories, architecture, data model, detailed design, requirements, technical specification, and test plan presented a consistent description of CareFlow.

I reviewed the remaining design considerations and distinguished the work completed during CS 5001 from implementation and verification activities planned for CS 5002.

I also prepared and reviewed my individual submission materials, including this design notebook and my individual team and self-assessment.

### Decisions and Design Considerations

- The final report should represent the approved design baseline accurately.
- Planned implementation tasks should not be described as completed implementation.
- Test cases that have not been executed should remain marked as not run.
- Remaining design questions should be identified for resolution during the implementation semester.
- Individual contributions and effort should be documented separately from the team's planned effort estimates.

### Evidence and Related Project Materials

- Final CareFlow Design Report.
- Requirements Document version 1.1.
- Technical Specification version 1.3.
- Test Plan.
- Individual design notebook and assessment materials.

### Reflection

The final review helped me see how the different project deliverables fit together. I also learned that completing a design project involves more than producing diagrams and documents. The team must make sure that the documents agree, that decisions are justified, and that remaining work is clearly identified.

---

## Individual Effort Summary

| Project Work Period | Hours |
|---|---:|
| November 14–20, 2026 | 10 |
| November 21–27, 2026 | 12 |
| November 28–December 4, 2026 | 14 |
| December 5–11, 2026 | 15 |
| December 12, 2026 | 9 |
| **Total Individual Hours** | **60** |

I completed a total of 60 hours of work on the CareFlow project during my participation period beginning in mid-November 2026. The weekly allocation is a retrospective accounting of my effort based on my recollection and the activities associated with the project deliverables.

## Overall Contribution and Learning

My primary contribution to CareFlow involved the system's design and architecture, including the definition of system scope, component responsibilities, interfaces, requirements, and the relationships between the design documents. I also contributed to quality and consistency reviews, testing documentation, presentation preparation, final report preparation, and team coordination.

I took responsibility for communicating with teammates about task division, asking about their preferences, and following up on progress. This helped make responsibilities clearer and made it easier to identify dependencies between different parts of the project.

The most important thing I learned was that system design requires consistency across multiple levels. User stories, architecture diagrams, database models, API contracts, requirements, and tests must describe the same system. I also learned that coordination is an important part of technical work because individual contributions must eventually fit together into one coherent project.

CareFlow gave me experience translating a real-world operational problem into a structured software design. It also helped me improve my ability to evaluate scope, document technical decisions, identify unresolved issues, and communicate design choices to other people.
