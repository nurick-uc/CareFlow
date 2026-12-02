# CareFlow Test Plan

**Team:** Nurik Najmiddinov, Vaishnavi Koduri, Gunnar Heiert\
**QA and test lead:** Vaishnavi Koduri · **Advisor:** Dr. Yu Zhao\
**December 1, 2026** · CS 5001 design deliverable · CS 5002 execution plan · v0.2

## Scope

This cycle covers the initial CareFlow release using [Requirements Document v1.1](Requirements_Document.md), [Technical Specification §§3 and 6](Technical_Specification.md), [D1](Design_Diagrams/D1_Detailed_Design.pdf), [D2 diagrams](Design_Diagrams/), and [Week 8 milestones](Planning/Plan.md). EC labels refer to the D2 cases recorded in the prior technical baseline.

| Component and case owner | Week 9 IDs and cycle coverage |
|---|---|
| C1 Dashboard and C2 API · Vaishnavi Koduri | REQ-01, REQ-04–08, NFR-01, NFR-04–05, CON-04, CON-06. Dashboard, API contracts, role enforcement, retrieval, planning and accessible interaction. |
| C3 Auth, C7 Planning and Alerts · Gunnar Heiert | REQ-01, REQ-06–07, NFR-04, CON-04, CON-06. Login, JWT lifecycle, occupancy thresholds, staffing arithmetic and alerts. |
| C4 Ingestion, C5 PostgreSQL, C6 Forecasting · Nurik Najmiddinov | REQ-02–05, NFR-01–03, NFR-06–08, CON-02–03. CSV, transactions, stored reads, forecast lifecycle, runtime, accuracy, recovery and synthetic-data handling. |
| Deployment and system integration · Gunnar Heiert | NFR-01–04, NFR-09, CON-01, CON-04–05. System timings, CI, HTTPS, Azure containers and deployment isolation. |

**Out of scope.** Requirements §§2 and 7 classify the following as Won’t Have and assign no standalone IDs. C1/C7 exclude diagnoses, treatment recommendations, automatic bed assignment, automatic scheduling and autonomous decisions because users retain planning authority (CON-06). C4/C5 exclude patient records, live EHR, live feeds and sensor/device inputs because the release uses CSV and synthetic aggregates (NFR-08, CON-02–03). Requirements §7 lists zero Could features. Stress loads beyond the planned workload, hospital production uptime, real-data model generalization and a full accessibility conformance audit are outside this cycle. PostgreSQL, FastAPI, React, Plotly, XGBoost, Docker and Azure internals are excluded. Cases cover CareFlow’s use of their interfaces and configuration.

## Verification and validation strategy

Component owners verify all in-scope IDs against Week 9, starting with C5 integrity, C3 access and C4 ingestion. Per Dr. Zhao’s feedback, verify upload permissions directly at the API and validate each user story end to end. Run isolated fault checks before staging. Vaishnavi reviews C1/C2 contracts, Nurik reviews data and models, and Gunnar assembles I1–I13 and timing evidence. Record commit, fixture, environment and result.

Vaishnavi leads five timed walkthroughs with users or advisor proxies at MS-E. Give each participant the goal only. On PREV the Administrator reads Jan 7 ICU admissions and beds (4 and 80, REQ-04). On PLAN the Bed Manager identifies the first capacity warning (Jan 2, REQ-06), the Charge Nurse states Jan 1 staffing gap (3, REQ-07), and a screen-reader user reads Jan 1 table occupancy (89%) and identifies a reversed-date error (REQ-08, NFR-05). The Data Manager uploads MIX90 and locates rejected rows 2–4 (REQ-02–03). Record correct answers, times, prompts, feedback and participant role or proxy. Dr. Yu Zhao reviews the evidence and estimate wording (CON-06).

| Layer | Approx. checks | Coverage focus |
|---|---:|---|
| Unit | 60 | Validation, authorization decisions, dates, rounding, thresholds, model inputs and error handling. |
| Integration | 30 | I1–I13 contract paths, real PostgreSQL writes, rollback, concurrent requests and failure isolation. |
| System | 18 | Deployed flows, timing, HTTPS, logs, accessibility and clean container deployment. |
| Acceptance | 5 | One observed task for each US-01 through US-05 goal. |

Counts include checks within parameterized cases.

**ML evaluation (TC-04D).** Use T6’s two-year synthetic set. Freeze model settings before holdout. Train through Nov 5, 2026, then run eight nonoverlapping weekly forecasts from Nov 6 through Dec 31. Refit using only available history at each origin. Use CPU, seed 42 and pinned dependencies. Vary department, target (admissions/day or occupied beds) and lead (1–7 days). On identical keys, compare to the same weekday one week earlier. Each target must have 168 finite paired results and strictly lower MAE (mean absolute error) and WAPE (total absolute error divided by total absolute actuals), with zero tolerance on unrounded results. Also report RMSE, mean signed error and results by department and lead. This is the MS-F gate traced to REQ-04.

## Measurable success criteria

| Metric | Target threshold | Measurement | Week 9 ID |
|---|---|---|---|
| Authentication and authorization | All four roles match the D2 access matrix. Zero sessions for rejected logins, zero plaintext passwords/tokens in storage or logs as applicable. | API responses, password column and redacted log review. | REQ-01, NFR-04, CON-04 |
| Transport and token lifetime | All user traffic protected by HTTPS. Lifetime ≤3,600 s. Missing, invalid and expired tokens receive 401. Authenticated role denials receive 403. | Test every protected route against OpenAPI and probe HTTPS endpoints. | NFR-04, CON-04 |
| CSV envelope and reporting | Valid UTF-8 and complete headers at or below 10 MB accepted. Oversize returns 413. Mixed sample returns 267 accepted, 3 rejected, each identified by row, field and reason. | Measure raw file bytes and compare report, batch and observation rows. | REQ-02–03 |
| Forecast shape and eligibility | Horizon 1–7, exactly one row per scope department per day, with finite nonnegative values. ≥60 valid days required. 59 days returns 422. | Compare API keys, dates, counts and values to fixture. | REQ-04–05 |
| Forecast accuracy | For each target, MAE and WAPE strictly below baseline across eight holdout trials. | Match predictions and observed values by department/date and compute unrounded metrics. | REQ-04, CON-06 (MS-F) |
| Capacity and staffing correctness | Exact threshold/flag decisions, labeled 90% default, critical at ≥100%, no duplicate flags. Staffing counts and gaps match D1 integers. Missing ratio yields unavailable. | Compare C7 results and dashboard to independent arithmetic. | REQ-06–07, CON-06 |
| Accessibility and task usability | 100% chart/table equivalence and keyboard access for all primary tasks. Each of five validation tasks completed correctly, unassisted, within 5 min (proposed pilot target). | Compare chart/table values and capture observation checklist and stopwatch results. | REQ-02–04, REQ-06–08, NFR-05 |
| Stored response time | ≥95% of eligible stored reads complete in ≤3.000 s. | Time full responses and record database spans. | NFR-01 |
| Forecast runtime | ≥95% of eligible seven-day runs reach SUCCESS in ≤120.000 s. | Server timestamps from request acceptance to committed SUCCESS. | NFR-02 |
| Import report latency | ≥95% of eligible 90-day sample uploads return a report in ≤30.000 s. | Time from request start through complete validation report. | NFR-03 |
| Recovery and data integrity | Zero partial rows or duplicate keys, no failed forecast supersedes the last successful run, and committed imports survive forecast failure. | Compare DB records, run IDs and API output before and after each failure. | NFR-06–07 |
| Data and secrets | Zero patient identifiers or test identifier markers persisted or emitted. Zero tracked secrets or public database ingress. | Schema, input provenance, repo/history, authorized configuration, logs and staging connectivity checks. | NFR-08, CON-02–03, CON-05 |
| Azure and budget | Component containers start and smoke checks pass on student Azure. Recorded and projected charges fit remaining credit. Zero unapproved paid dependencies. | Image digests, deployment logs, resource usage and budget inventory. | NFR-09, CON-01 |

## Test cases

Run each row from a clean fixture unless it specifies a seeded successful run or existing record. Steps use the fixture and timing procedures in Section 5. Endpoint names omit the common `/api/v1` prefix. Use the error fields in Technical Specification §3.1. **Status values** are Pass, Fail, Blocked or Not Run.

For integration evidence, tag I1/I2 with TC-08C, I3/I13 with TC-01B/C, I4 with TC-02C, I5 with TC-03A, I6 with TC-15B/C, I7 with TC-09A/C, I8 with TC-14B, I9/I12 with TC-06C, I10 with TC-14C and I11 with TC-04A/05A.

| ID | Description | Steps | Expected Result | Status |
|---|---|---|---|---|
| TC-01A | REQ-01 · Role permissions | 1. Sign in using each fixture account. 2. Call the OpenAPI routes for all seven actions in the D2 access matrix directly with their tokens and valid inputs. | Four correct roles. Every allowed action succeeds. Every denied action returns 403 with zero side effects. | Not Run |
| TC-01B | REQ-01 · Invalid credentials (EC-10/11) | 1. Submit a correct login and wrong password in parallel. 2. Repeat with unknown email, then omit password. | Only the correct request issues a token. Wrong/unknown credentials return the same generic 401 message. Missing field returns 4xx before hash verification. | Not Run |
| TC-01C | REQ-01 · Auth outage (EC-12) | 1. Disable the auth DB connection in the harness. 2. Submit correct Administrator credentials. 3. Restore and retry. | Outage yields 503 and zero tokens. Retry issues one token with Administrator role. | Not Run |
| TC-02A | REQ-02 · CSV acceptance | 1. As Data Manager upload BASE with the seven columns. 2. Read the report and query C5 by department/date. | Exactly one accepted row matches all seven fields and zero rows are rejected. | Not Run |
| TC-02B | REQ-02 · Size limit (EC-13) | 1. Reset and upload LIMIT. 2. Reset and upload LIMIT+ using the same role. | Exact limit accepts one row. Limit + 1 returns 413, gives smaller-file guidance and adds zero observations. | Not Run |
| TC-02C | REQ-02 · Invalid file (EC-03/15) | 1. Upload BASE missing the staff header. 2. Repeat with BADUTF8. 3. Select a .txt file in UI. | First two return HTTP 400 naming the cause and add zero rows. UI rejects .txt with a visible explanation and sends zero requests. | Not Run |
| TC-03A | REQ-03 · Mixed batch | 1. Upload MIX90 via API. 2. Retrieve the batch report by ID and count C5 rows. | Both reports agree on 267 accepted and 3 rejected. Error rows 2–4 name date, admissions and department respectively with reasons. Exactly 267 observations persist. | Not Run |
| TC-03B | REQ-03 · Duplicate record | 1. Seed BASE. 2. Upload a copy with admissions changed to 9. | Report shows 0 accepted and 1 rejected with department/date conflict on row 2. Stored admissions remains 4. | Not Run |
| TC-03C | REQ-03 · Value bounds | 1. Upload a single two-row file with BASE variants on distinct dates, occupied_beds=101 in the first and bed_capacity=0 in the second. 2. Retrieve report. | 0 accepted, 2 rejected. Report identifies rows 2 and 3, their respective fields and capacity violations. | Not Run |
| TC-04A | REQ-04 · Seven-day ALL | 1. Seed H60. 2. As Administrator POST scope ALL with horizon_days=7. 3. Poll the returned run. | 202 QUEUED then SUCCESS. Exactly 21 unique department/date rows for Jan 1–7, 2027, with finite nonnegative predictions. | Not Run |
| TC-04B | REQ-04 · Horizon boundaries (EC-05/07) | 1. Seed H60. 2. Request ICU for 1 and 7 days. 3. Request ICU for 0 and 8 days, then scope UNKNOWN for 7. | Valid runs publish 1 and 7 ICU-only rows respectively. Horizons 0 and 8 get 400. Unknown scope gets a standardized 4xx with zero new run rows. | Not Run |
| TC-04C | REQ-04 · Overlapping runs (EC-02/06/22) | 1. Pause worker after accepting an ICU/7 run. 2. Submit two more ICU/7 requests and one ED/7. 3. Resume. | ICU calls reuse one run ID and pending UI disables repeat submission. ED receives a different ID. Both runs eventually publish complete results. | Not Run |
| TC-04D | REQ-04, CON-06 · Model accuracy | 1. Run the eight holdout trials in Section 2. 2. Match both models to the holdout keys and calculate errors. | 168 paired rows per target. Model outperforms baseline on both MAE and WAPE for each target. | Not Run |
| TC-05A | REQ-05 · 59-day cutoff (EC-21) | 1. Seed H60 minus the earliest ICU row. 2. Request ICU/7. | 422 insufficient-data message and no published ICU run. | Not Run |
| TC-05B | REQ-05 · Invalid row cannot fill history | 1. Keep the 59 ICU rows. 2. Import the missing date with occupied_beds over capacity. 3. Request ALL/7. | Import accepts 0 of 1. Upload returns 422 with row error. ALL/7 returns 422 identifying ICU and adds zero successful runs. | Not Run |
| TC-05C | REQ-05 · Recover at boundary | 1. After TC-05B import the original valid ICU row. 2. Wait for any matching import-triggered run or request ICU/7. | Exactly 60 valid ICU dates. A successful ICU run contains seven consecutive rows. | Not Run |
| TC-06A | REQ-06 · Default and critical thresholds (EC-25) | 1. Seed PLAN with no ICU threshold. 2. Open ICU current/forecast occupancy and planning flags. | Current ICU occupancy is 80%. Predicted occupancy is 89%, 90%, 91%, 100% by date and the 90% default is labeled. No warning at 89%, warnings at 90% and 91%, critical at 100%. | Not Run |
| TC-06B | REQ-06 · Configured threshold (EC-29) | 1. As Administrator PUT ICU threshold 91% through /planning/settings. 2. PUT -1%. 3. Evaluate PLAN again. | HTTP 400. The last valid threshold (91%) remains stored. 90% produces no capacity warning, 91% produces one. | Not Run |
| TC-06C | REQ-06 · Flag reliability (EC-26/28) | 1. Fail the first C7 flag write. 2. Re-enable writes, run the next cycle, then repeat the same department/date inputs. | Failure logged and forecast stays SUCCESS. Retry restores the flags. Each department/date/type appears once. | Not Run |
| TC-07A | REQ-07 · Shortage | 1. Run PLAN for day 1 with ratio 4 and staff 20. 2. Read planning API and ICU dashboard. | 89 predicted beds yields required 23, available 20, gap 3 and one staffing warning. | Not Run |
| TC-07B | REQ-07 · No shortage and zero available | 1. Repeat TC-07A with staff 23, 24, then 0. | Gaps 0, 0 and 23 respectively. Only the zero-staff variant produces a shortage warning. | Not Run |
| TC-07C | REQ-07 · Missing ratio (EC-27) | 1. Clear the ICU ratio, then repeat with 0 and -1 in a C7 unit fixture. 2. Evaluate PLAN and view ICU staffing for each. | ICU estimate is marked unavailable, shows a configuration warning and publishes zero fabricated numeric staffing estimates. | Not Run |
| TC-08A | REQ-08 · Chart alternative | 1. Open each chart in the staging chart inventory. 2. Switch to its table and compare values, units, dates and filter scope. | 100% of charts have accessible tables showing equivalent values, units, dates and scope. Warnings use text or symbols as well as color. | Not Run |
| TC-08B | REQ-08 · Assistive labels | 1. Use NVDA and Tab through login, department filters, chart/table controls, forecast and upload forms as authorized roles. 2. Inspect accessible names. | Every control in the primary flows has a meaningful announced name and applicable state. | Not Run |
| TC-08C | REQ-08 · Accessible errors (EC-01/04) | 1. Submit a reversed date range. 2. During a valid refresh enable browser Offline, then restore and retry. | Range error announced with zero requests. Offline error and retry are announced, last values retained where available and retry restores data. | Not Run |
| TC-09A | NFR-01 · Operations retrieval | 1. Load PERF365. 2. Time 20 warm ALL dashboard reads through its C2 stored-operations adapter, using year dates. | Complete stored results on 20 reads, at least 19 in ≤3.000 s. | Not Run |
| TC-09B | NFR-01 · Latest forecast retrieval | 1. Load PERF365 and seed PERF-PREV. 2. Time 10 cold and 10 warm GET forecasts?scope=ALL&horizon_days=7 calls. | All return HTTP 200 and PERF-PREV’s 21 rows. At least 19 complete in ≤3.000 s. Zero new runs. | Not Run |
| TC-09C | NFR-01 · Read outage (EC-08/20) | 1. Seed PERF365 and disconnect C5. 2. Refresh stored operations. 3. Restore C5 and retry. | Dependency failure returns 503 with no false success. C1 labels cached data stale if present. Restored read returns 200. | Not Run |
| TC-10A | NFR-02 · Warm hospital forecast | 1. Load PERF365. 2. Run 20 sequential ALL/7 forecasts with warm worker. | At least 19 reach SUCCESS in ≤120.000 s. Every successful run has 21 rows. | Not Run |
| TC-10B | NFR-02 · Cold worker forecast | 1. Load PERF365. 2. Restart C6 and wait for readiness before each of 20 ALL/7 requests. | At least 19 reach SUCCESS in ≤120.000 s. Every successful run has 21 rows. | Not Run |
| TC-10C | NFR-02 · Failed run timing | 1. Load PERF365. 2. Send ALL/7 and inject one model error after acceptance. 3. Record run and inspect timing log. | FAILED with zero published results. Trial counts as a miss in the failure-control log and is excluded from the normal workload series. | Not Run |
| TC-11A | NFR-03 · Valid upload latency | 1. As Data Manager upload VALID90 20 times, resetting between trials. 2. Time each report. | Each report has 270 accepted and zero rejected. At least 19 arrive in ≤30.000 s. | Not Run |
| TC-11B | NFR-03 · Mixed upload latency | 1. Repeat TC-11A with MIX90. 2. Compare errors to TC-03A. | Each report has 267 accepted and 3 expected errors. At least 19 arrive in ≤30.000 s. | Not Run |
| TC-11C | NFR-03 · All invalid | 1. Replace all VALID90 admissions with -1. 2. Upload 20 times on reset DB. | Each returns 422, 0 accepted, 270 rejected and zero committed observations. At least 19 reports arrive in ≤30.000 s. | Not Run |
| TC-12A | NFR-04, CON-04 · Transport and signature | 1. Request staging dashboard and API via HTTP and HTTPS. 2. Sign in over HTTPS. 3. Inspect TLS certificate, signature, issue/expiry and C5 password storage. | HTTP provides no protected content and redirects to HTTPS or refuses. Trusted HTTPS, valid signature, lifetime ≤3,600 s, stored password is a hash. | Not Run |
| TC-12B | NFR-04, CON-04 · Token rejection (EC-09) | 1. For each non-login business route in OpenAPI send otherwise valid input with absent, malformed, signature-altered and expired fixture tokens. 2. Inspect resulting state. | Every attempt returns 401 and makes no protected state changes. Expired UI session prompts reauthentication. | Not Run |
| TC-12C | NFR-04, CON-04 · Backend role enforcement | 1. Complete TC-01A using direct HTTPS calls. 2. Attempt ICU forecast generation as Charge Nurse and upload as Administrator. 3. Inspect logs for fixture credentials/tokens. | Both attempts return 403 and add zero runs/import batches. All role checks match D2. Logs contain zero passwords or tokens. | Not Run |
| TC-13A | NFR-05 · Keyboard operational workflows | 1. Unplug mouse or avoid all pointer input. 2. As Administrator and Bed Manager use Tab/Shift+Tab, Enter and arrow keys to sign in, navigate, filter and view reports. | All primary workflows complete with visible focus and zero keyboard traps. | Not Run |
| TC-13B | NFR-05 · Keyboard upload and recovery | 1. As Data Manager select MIX90 using the keyboard. 2. Submit and open the report. 3. Repeat with missing header and recover. | Upload, error and retry reachable without pointer. Mixed report and error are both readable from keyboard. | Not Run |
| TC-13C | NFR-05 · Every chart table focus path | 1. Use keyboard only to open each chart’s table under two filter scopes. 2. Compare dates, units, values and column headers. | 100% of tables reachable and equivalent to their active chart. Zero inaccessible controls in these paths. | Not Run |
| TC-14A | NFR-06 · Model exception (EC-24) | 1. Seed PREV and record the dashboard run. 2. Inject a C6 model exception during new ALL/7. 3. Read both runs and dashboard. | New run is FAILED with error summary and empty arrays. PREV remains the same successful result. | Not Run |
| TC-14B | NFR-06 · Write rollback | 1. Seed PREV. 2. Fail C5 forecast write after its first row, or abort just before commit. 3. Inspect run, dashboard and C5. | New run becomes FAILED with zero committed forecast rows. Latest successful output still matches PREV. | Not Run |
| TC-14C | NFR-06 · Import survives failure (EC-23) | 1. Seed PREV. 2. Inject missing model feature in the worker. 3. Upload a valid new BASE row and wait for triggered run. | Import still reports 1 accepted and row persists. Triggered run is FAILED, names the missing feature and leaves PREV unchanged. | Not Run |
| TC-15A | NFR-07 · Relational constraints (EC-17/19) | 1. Migrate empty C5. 2. In separate transactions attempt duplicate PK, unknown department FK and a row with occupancy > capacity. | All three inserts rejected by database and rolled back. Zero invalid rows exist. | Not Run |
| TC-15B | NFR-07 · Mid-import rollback (EC-16) | 1. Upload one file with two valid BASE rows on distinct dates. 2. Inject failure on second insert. 3. Read batch status and both keys. | Import is failed with zero of the two rows committed and no success trigger. | Not Run |
| TC-15C | NFR-07 · Concurrent imports (EC-14/18) | 1. As Data Manager simultaneously upload BASE and an otherwise identical row with admissions=9. 2. Retrieve reports and query C5. | Two distinct batch IDs, exactly 1 acceptance and 1 rejection across both reports, exactly one stored key matching the winner. | Not Run |
| TC-16A | NFR-08 · Schema and data inspection | 1. Compare migration schema, CSV contract and stored observations for VALID90. 2. Review tables, logs and reports for patient fields. | All operational records are department/day aggregates. Zero patient names, birth dates, medical record numbers or per-patient fields. | Not Run |
| TC-16B | NFR-08 · Extra identifier columns | 1. Add patient_name and mrn to BASE using fake markers PATIENT-QA and QA-MRN-01. 2. Upload and search DB, retained files, response/report and logs for markers. | Both markers occur zero times in inspected output and retained storage. | Not Run |
| TC-16C | NFR-08 · Identifier in allowed field | 1. Replace BASE.department with PATIENT-QA. 2. Upload and inspect report, DB, file storage and logs. | Row rejected with department error. Zero operational rows or retained/emitted marker values. | Not Run |
| TC-17A | NFR-09 · Clean Azure deploy | 1. Deploy pinned C1, C2 and C6 images with isolated C5 on student Azure. 2. Apply migrations, sign in and run ALL/7 on H60. | All deployed services are healthy, sign-in succeeds and 21 forecast rows persist. Resource usage recorded. | Not Run |
| TC-17B | NFR-09 · Repeat deployment | 1. Redeploy the same image digests and config. 2. Check service health and retrieve the successful run. | Same digests, health checks pass, previous run returns the same 21 rows and usage is recorded. | Not Run |
| TC-17C | NFR-09 · Bad deployment config | 1. Remove the needed C5 secret from a disposable candidate. 2. Deploy and check readiness. 3. Restore secret and redeploy. | Misconfigured candidate fails readiness and records a redacted error. Restored candidate passes health and smoke checks. | Not Run |
| TC-18 | CON-01 · Student budget | 1. Inventory dependencies, Azure tiers, usage and remaining credits. 2. Estimate costs through MS-G. | Zero unapproved paid dependencies and projected charges within available credits. | Not Run |
| TC-19 | CON-02 · Data provenance and approval | 1. Check fixture manifest, seed sources and pilot inventory. 2. Trace each dataset to its generator or provenance record. | All cycle datasets trace to synthetic generators and zero restricted real datasets are present. | Not Run |
| TC-20 | CON-03 · Aggregated fixture audit | 1. Inspect all fixture headers and department/date grouping. 2. Execute TC-16A–C with synthetic input. | Release fixtures contain only synthetic aggregates and all three privacy checks pass. | Not Run |
| TC-21 | CON-04 · Protected functions | 1. Execute TC-12A–C on staging. 2. Record endpoint, role and HTTPS matrix. | All protected routes enforce HTTPS, authentication and server-side role checks. Only Data Manager may upload. | Not Run |
| TC-22 | CON-05 · Secret and ingress checks | 1. Scan tracked files and Git history with secret values redacted. 2. Verify GitHub Actions secret references without displaying values. 3. Try DB connection from a separate unauthorized staging client and the authorized backend. | Zero tracked secrets. Runtime secret references resolve. Unauthorized connection blocked and backend connection succeeds. | Not Run |
| TC-23 | CON-06 · Human review | 1. Ask advisor or pilot users to review forecast and staffing displays. 2. Inspect action inventory and logs during the walkthrough. | Dashboard labels estimates and human review, and shows model MAE beside baseline MAE from TC-04D. Zero automated scheduling or bed allocation actions occur. | Not Run |

## Test environment

These versions are proposed Spring 2027 test targets. The repository is at design stage. At MS-A, pin exact patch versions and image digests in the test manifest and record any substitution before collecting comparable results.

| Environment | Hardware, versions and configuration |
|---|---|
| Development / CI | Ubuntu 24.04 LTS x86-64, minimum 4 vCPU/8 GB RAM. Python 3.12, Node.js 22, PostgreSQL 16, Docker Engine 28 with Compose v2. Run unit and integration jobs with a fresh migrated database and pinned npm/Python dependency locks. |
| Staging | Azure for Students, Ubuntu 24.04 LTS, planned 2 vCPU/8 GB RAM class. Same pinned stack, C1/C2/C6 images, isolated C5 and trusted HTTPS. Run timing with one test client and no unrelated jobs. Record actual SKU and network round-trip latency. |
| Pilot | Same candidate image digests on a separate staging deployment or isolated pilot database. Windows 11 24H2 laptop, 1920×1080, Chrome 142 and Firefox 145 test profiles. Run keyboard on both and NVDA 2025.3 with Chrome. Use fixed test profiles in the course environment. No physical sensors or hospital devices are required. |

**Network and timing.** Use one wired client without throttling. Time complete replies with a monotonic clock. Warm trials follow one untimed equivalent request. Cold reads use the first request after C2 restart and readiness. Forecast timing uses server acceptance and committed SUCCESS timestamps. Poll every second, stopping at 180 s. Keep injected faults out of normal trials. In isolated staging use test-only hooks for C5 disconnects, targeted write failures, C6 pauses and deterministic race barriers. Restore after each fault. Use browser Offline for recovery testing. Disable failure controls in pilot/release.

**Seed manifest.** Reset to a migrated database per independent trial. Seed admin, beds, nurse and data at `example.test` in the four spec roles, with nurse assigned to ICU. Store fixture passwords and keys in test configuration. For JWT expiry use a test clock one second past expiry. Set TZ=UTC and record exact setup commands, schema revision, configured department codes, fixture hashes and failure controls.

| Fixture | How to reproduce it |
|---|---|
| BASE / file variants | Header in order is `date,department,admissions,discharges,occupied_beds,bed_capacity,staff_on_shift`. Single row is `2027-01-01,ICU,4,3,80,100,20` with UTF-8 LF encoding. BADUTF8 replaces a byte in the data row with 0xFF. LIMIT pads BASE with empty LF lines to exactly 10,000,000 bytes. LIMIT+ adds one LF. Decimal MB is the proposed byte interpretation to confirm with the team. |
| Two-year, PERF365, H60 | Two-year is Jan 1, 2025–Dec 31, 2026, three rows per date, in ED, MEDSURG, ICU order. For zero-based day index n and department index d=0,1,2, set admissions=4+d+n mod 7, discharges=3+d+n mod 7, occupied_beds=60+5d+n mod 14, bed_capacity=100 and staff_on_shift=20. PERF365 is the 2026 slice (1,095 rows). H60 is its last 60 days (180 rows); remove the earliest ICU row to obtain 59 ICU days. Use the deterministic series for workload and functional checks. For model evaluation use T6’s two-year synthetic generator, freeze its version and seed, and document trend and seasonality. A perfect seasonal-naive baseline cannot be beaten and fails the strict MS-F gate. |
| VALID90 / MIX90 | First 90 days of PERF365, exactly 270 rows. For MIX90 replace the data in physical CSV row 2 date with `2026-02-30`, row 3 admissions with `-1`, and row 4 department with `UNKNOWN`. Row numbering counts header as row 1. |
| PREV / PLAN | PREV seeds H60 and one SUCCESS ALL/7 run with 21 rows for Jan 1–7, 2027, admissions=4 and occupied_beds=80 in every forecast row. Record its run ID and payload before mutation. PERF-PREV uses PERF365 and the same forecast payload. PLAN seeds BASE’s ICU values dated Dec 31, 2026, a successful forecast with ICU occupancy 89, 90, 91 and 100 beds on Jan 1–4 (admissions=4 throughout) and staffing ratio 4 unless overridden. |

## Pass and fail criteria

Pass a case when evidence meets its expected results. Incorrect data, missing errors, unexpected side effects and missed thresholds fail the case. For timing, 19 of 20 trials must meet the inclusive limit. Count timeouts and unexpected failures as misses. Use Blocked when setup is unavailable and Not Run before execution. Log failures and blockers and preserve the original result on retest.

The cycle passes when every in-scope case and metric passes, all five pilot tasks meet the usability target, I1–I13 have evidence and QA and advisor sign off. Any missing result, mandatory failure or open critical/high defect blocks release. Changes to in-scope Should requirements require a documented team/advisor scope revision.

## Test schedule

Dates are Week 8 internal milestones for Spring 2027. Component owners add unit cases during implementation and run contract checks during each sprint. Check the core data and access flows before broader dashboard and pilot work.

| Milestone | Test activity | Owner | Evidence |
|---|---|---|---|
| MS-A · Jan 22 · Data layer/API | Unit/integration. Clean migrations, DB constraints, schema privacy and OpenAPI I2/I7. | Nurik and Vaishnavi | Migration output, TC-15A/16A results, contract review. |
| MS-B · Feb 5 · Secure login | Unit/integration. C3 issue/expiry and auth outage, four-role login/API checks and advisor demo. | Gunnar and Vaishnavi | CI auth report, role matrix and demo notes. |
| MS-C · Feb 19 · Upload/staging | Unit/integration. CSV validation, import races and rollback, deploy via CI, measure mixed 90-day upload. | Nurik and Gunnar | TC-02/03/11/15 logs, row report and first Azure deploy. |
| MS-D · Mar 5 · Dataset/alerts review | Unit/integration. Validate synthetic data provenance and seed, test planning rules at 89/90/91/100% and staffing boundaries before review. | Nurik and Gunnar | Fixture profile, TC-06/07 evidence and advisor notes. |
| MS-E · Mar 26 · Feature-complete demo | Integration/system. Forecast, recovery, forecast timing and accessible tables. Run UC-01/02 dry run and begin role acceptance before the advisor demo. | Nurik, Vaishnavi and Gunnar | Forecast runs, browser checklist and observed task notes. |
| MS-F · Apr 9 · Verified system | Integration/system. Run I1–I13 matrix, load timings, privacy, fault recovery and eight model trials before milestone review. | Gunnar and Nurik | System run report, redacted timing/fault logs and model report. |
| MS-G · Apr 23 · Release v1.0 | System/acceptance. Retest fixes and pilot tasks on candidate before final presentation. Capture QA, team and advisor sign-off. | Vaishnavi (QA), all owners, Dr. Yu Zhao | Regression results, task scores, defect register and tagged release. |

## Definition of done

**Feature**

- [ ] Component owner links Week 9 requirements, traceability IDs, fixture and evidence.
- [ ] Unit, integration and applicable system cases pass, including edge and failure cases.
- [ ] A teammate reviews the implementation and confirms a case can be repeated from the steps.
- [ ] API, user and setup documentation reflect the behavior. No open critical/high feature defect.
- [ ] QA records approval in the feature issue or pull request.

**Project**

- [ ] All Section 6 release gates are met and every in-scope case has a recorded result.
- [ ] CI, clean staging deploy, timing, model and pilot evidence refer to the release commit.
- [ ] Team reviews open issues. Zero critical/high defects. Every remaining lower-severity issue has a named owner, disposition and QA approval.
- [ ] Final Design Report appendix links the plan and summarizes execution evidence when available. README, traceability, version history, user guide and deployment notes match the release.
- [ ] All three team members and Dr. Yu Zhao record sign-off before the release presentation.
