# CareFlow | Peer design review notes

**Team** — Vaishnavi Koduri, Nurik Najmiddinov and Gunnar Heiert  
**Source** — [D2 Detailed Design](D2_Detailed_Design.pdf), section 6 (consolidated packet, pages 77–81).

## Feedback received and action items

The original review table identifies responsible roles and a deadline of the end of Week 8 for all eight actions. It does not identify the reviewing teams. The actions below describe documented design changes. Implementation and test results are outside this review.

| ID | Criterion | Reviewing team | Issue | Action recorded in D2 | Owner | Priority | Due |
|---|---|---|---|---|---|---|---|
| PR-01 | Completeness | Unrecorded | Configuration, logging and notifications lacked failure behavior. | Expanded the specifications and edge cases for boundaries, concurrent operations, bad inputs and unavailable dependencies. | Backend Developer | Must-fix | End of Week 8 |
| PR-02 | Feasibility | Unrecorded | Forecasting may lack history or computing resources. | Defined the minimum history, how to report insufficient data and how to retain the last successful forecast after failure. | Forecasting Developer | Must-fix | End of Week 8 |
| PR-03 | Clarity | Unrecorded | The path from a forecast to a dashboard warning was unclear. | Explained how C7 evaluates C6 forecasts and how C1 displays the resulting flags. | System Design Lead | Worth considering | End of Week 8 |
| PR-04 | Risk | Unrecorded | Invalid CSV uploads could corrupt data or interrupt imports. | Specified header checks, row errors, file rejection and transaction rollback. | Data Ingestion Developer | Must-fix | End of Week 8 |
| PR-05 | Risk | Unrecorded | Database or forecasting outages could interrupt planning updates. | Documented retries and preservation of the previous successful forecast. | Backend Developer | Worth considering | End of Week 8 |
| PR-06 | Completeness | Unrecorded | Requirements lacked specific links to design elements. | Expanded the reverse traceability check for functional and non-functional requirements. | Documentation Lead | Worth considering | End of Week 8 |
| PR-07 | Completeness | Unrecorded | Missing staffing settings could yield unsupported estimates. | Added configuration checks and marked staffing estimates unavailable when required values are missing or invalid. | Backend Developer | Must-fix | End of Week 8 |
| PR-08 | Risk | Unrecorded | Simultaneous requests and settings changes could produce inconsistent results. | Documented concurrent request handling and a consistent configuration snapshot for each active forecast. | Forecasting Developer | Worth considering | End of Week 8 |

## Summary of feedback

Completeness and risk tied for the most comments, with three each. Feasibility and clarity received one each. Four actions were marked must-fix. They covered supporting components, forecast failure, CSV validation and missing staffing settings.

## Two issues CareFlow raised while reviewing other teams

1. Some components lacked data models, interface definitions, behavior or error handling. These omissions made it difficult to judge whether another developer could implement the design.
2. Some designs left recovery unclear when inputs were invalid, external dependencies failed, requests overlapped or processing stopped.

## Review outcomes

The team documented changes to component specifications, edge cases, failure recovery and traceability. The revised design preserves successful forecasts after a failed run and withholds staffing estimates when required settings are unavailable.
