# Ethics and Responsible-Use Statement — CareFlow

**Project:** CareFlow: AI-Powered Hospital Operations and Resource Planning Platform  
**Course:** CS5001 Senior Design, University of Cincinnati · **Advisor:** Dr. Yu Zhao · **Instructor:** Dr. Justin Zhan  
**Team:** Nurik Najmiddinov (documentation lead, owner of this document), Vaishnavi Koduri, Gunnar Heiert  
**Version:** 1.0, November 2026

This statement applies the ACM Code of Ethics to CareFlow's actual design. It expands the Legal, Security, and Ethical sections of our [Constraints Essay](Constraints_Essay.md). Data items and entities refer to the D1 data model (`Design_Diagrams/D1_Detailed_Design`, section 2.2), and dependencies refer to the D1 build-versus-reuse table (section 4). Both will be replaced by the Week 9 schema and stack table when those are committed.

**Scope that shapes every answer below.** CareFlow processes only **synthetic, aggregated, department-level daily counts** for three departments (Emergency, Medical-Surgical, ICU). It stores no patient names, dates of birth, record numbers, diagnoses, or staff identities. The only personal data in the system is the login information of its own users.

## 1. Privacy summary

Every data item that crosses an arrow in D0 to D2 (Figures 1 to 6), where it is stored, who can read it, and when it is deleted. "Project end" means the CS 5002 final presentation in May 2027.

| Data item (fields) | Source (interface) | Purpose | Consent | Storage | Access | Retention and deletion |
|---|---|---|---|---|---|---|
| User email | Created by an administrator; typed at login (I1, I2, I3) | Identify the account at login | Account-creation notice and login-page notice (see below) | C5 `user_account` table, Azure PostgreSQL, encrypted at rest by Azure | C3 through I13; administrators through the admin page | Deleted by the teardown script at project end, or within 7 days of an account-removal request |
| Password | Typed at login (I1, I2, I3) | Verify identity | Same notice | **Never stored.** Only an Argon2id hash is stored in `user_account.password_hash`; HTTPS in transit | C3 only; no endpoint returns the hash | Hash deleted with the account |
| Role (admin, bed_manager, charge_nurse, data_manager) | Set by an administrator | Enforce permissions (Figure 3 matrix) | Same notice | C5 `user_account.role` | C3, C2 | Deleted with the account |
| JWT access token (user_id, role, exp) | Issued by C3 (I3, I2) | Authorize each request for 60 minutes | Covered by login notice | Browser memory only (not localStorage, not cookies); not stored on the server | The signed-in user's browser session | Expires after 60 minutes; discarded when the tab closes |
| Uploaded CSV file (observation_date, department, admissions, discharges, occupied_beds, bed_capacity, staff_on_shift) | Data manager selects file (I4, I2, I5) | Import daily operations data | Data managers confirm on the upload page that the file holds only synthetic or de-identified aggregate counts | Held in C4 memory during validation only; the raw file is never written to disk | C4 | Discarded when the request ends; valid rows become DailyObservation |
| DailyObservation (department_id, observation_date, admissions, discharges, occupied_beds, bed_capacity, staff_on_shift, import_batch_id) | C4 → C5 (I6) | Forecast input and dashboard history | Not personal data | C5 | C2 (I7), C6 (I8) | Deleted at project end; regenerable from the synthetic generator |
| Validation report and ValidationError objects | C4 → C2 → C1 (I5, I2) | Tell the uploader which rows failed | Not personal data | Response only; not persisted (only import_batch_id is kept) | The uploading user | Gone when the response is delivered |
| ForecastRun, ForecastValue | C6 ↔ C5 (I8) | Store forecasts and run status | Not personal data | C5 | C2, C6, C7 | Deleted at project end |
| PlanningSetting, StaffingEstimate, PlanningFlag | C7 ↔ C5 (I9) | Thresholds, staffing estimates, alerts | Not personal data | C5 | C2, C7; settings writable by admin role only | Deleted at project end |
| Department (code, name, active) | Seed data | Reference data | Not personal data | C5 | All components | Deleted at project end |
| Application logs (timestamp, endpoint, HTTP status, latency, user_id) | C2 | Debugging and security review | Covered by login notice | Azure App Service log store | Team members with Azure access | Retention set to 7 days; deleted with the resource group at project end. Logs never contain passwords, tokens, or CSV contents |
| Client IP address in platform access logs | Azure front end | Rate limiting and abuse detection | Covered by login notice | Azure platform logs | Team members with Azure access | Same 7-day retention |

**How consent is obtained.** The only people whose personal data CareFlow handles are its users: the three of us, our advisor, and invited demo reviewers. Each account is created by an administrator; the account-creation screen and the login page both show: *"CareFlow stores your email address and role to control access, and keeps request logs for 7 days. It contains synthetic data only. Your account and logs are deleted when the project ends or when you ask us to remove them."* Signing in after seeing this notice is the consent action; a user who declines simply does not sign in, and an administrator deletes the account on request.

**When the project ends.** Within 30 days after the CS 5002 final presentation, the documentation lead runs the teardown script that deletes the Azure resource group. This deletes the database (accounts, hashes, observations, forecasts) and all logs. The public repository keeps only code, documentation, and the synthetic data generator; it never contains user accounts.

**Fields removed because we could not justify them:** patient name, medical record number, and date of birth (no patient-level data at all); staff names and IDs (`staff_on_shift` is a count); user full name and phone number (email and role are enough to log in and authorize); raw uploaded files (validated rows are sufficient, and keeping files would duplicate data).

*Section checked by:* Nurik Najmiddinov (C4, C5 owner) ☑ November 28, 2026

## 2. Security summary

**The three common capstone gaps**

| Gap | How CareFlow addresses it |
|---|---|
| Default credentials | No default or shared account exists. The first administrator is created once by a seed command that reads the email and a generated password from environment variables at deployment; the seed command refuses to run if an admin already exists. PostgreSQL uses a generated password, not the default user's. |
| Unauthenticated endpoints | Every endpoint except `POST /api/v1/auth/login` and `GET /api/v1/health` requires `Authorization: Bearer <JWT>`. Authorization is deny-by-default: C2 checks the role against the Figure 3 permission matrix before any protected operation runs, so hiding a button in C1 is never the only control (401 for missing or expired tokens, 403 for wrong role). |
| Secrets in source control | `.env` and `*.env` are listed in `.gitignore`. Development secrets live in a local `.env` file; production secrets (database URL, JWT signing key) live in Azure App Service application settings and GitHub Actions encrypted secrets, as our Constraints Essay states. GitHub secret scanning and push protection are enabled on the public repository. |

**Mechanisms.** Authentication: email and password, verified against an Argon2id hash (pwdlib with argon2-cffi). Tokens: HS256-signed JWT with a 256-bit random key, **60-minute lifetime**, no refresh token. Transport: HTTPS only (Azure HTTPS-only setting and HSTS); CORS allows only the dashboard's origin. Rate limiting: login limited to 5 attempts per minute per account and per IP address, with a generic error message. Uploads: CSV only, at most 10 MB, validated before any database write. Database: reachable only from the backend's address through Azure firewall rules.

**Git history search.** On November 26, 2026 we searched all 38 commits in every branch of `nurick-uc/CareFlow` (November 10 to November 26, 2026), not only the current files, with:
`git log --all -p | grep -inE "password\s*[:=]|secret|api[_-]?key|token\s*[:=]|BEGIN (RSA|OPENSSH|PRIVATE)|AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{20,}|postgres(ql)?://"`
and listed every file name ever committed. **Result: no secrets found.** The only matches were design documents describing field names (for example, "password: string" in the D0 interface table), and no `.env`, key, or credential file was ever committed. The repository holds no application code yet, so this search will be repeated before each release tag.

**Self-audit**

| Question | Answer |
|---|---|
| Can anyone sign in with a default or published password? | No. No default account; the first admin's password is generated at deployment. |
| Is any endpoint reachable without a token? | Only login and health; both return no protected data. |
| Are secrets in the repository or its history? | No (search above). Secrets live in Azure settings and GitHub Actions secrets. |
| Are passwords stored or logged in plaintext? | No. Argon2id hashes only; request bodies are never logged. |
| Is all traffic encrypted? | Yes, HTTPS only. |
| Can a user act outside their role? | No. C2 enforces the permission matrix on every request; tested in T11. |
| Is login protected from guessing? | Yes, rate limited with generic errors. |
| What happens to data at project end? | The teardown script deletes the Azure resource group (Section 1). |

*Section checked by:* Gunnar Heiert (C3 and deployment owner) ☑ November 28, 2026

## 3. Licensing summary

CareFlow has no application code yet, so versions are planned and will be pinned in `requirements.txt` and `package.json` when T1 to T3 begin; this table will be regenerated from those files. Licenses were checked against each project's published metadata and the SPDX license list.

| Name | Version | License (SPDX) | Type | Obligation on us |
|---|---|---|---|---|
| Python | 3.12 (planned) | PSF-2.0 | Permissive | Keep notice if redistributed (Docker image) |
| FastAPI | pin at T3 | MIT | Permissive | Keep copyright notice |
| Pydantic | pin at T3 | MIT | Permissive | Keep copyright notice |
| Uvicorn | pin at T3 | BSD-3-Clause | Permissive | Keep notice; no use of authors' names for endorsement |
| SQLAlchemy | pin at T1 | MIT | Permissive | Keep copyright notice |
| Alembic | pin at T1 | MIT | Permissive | Keep copyright notice |
| psycopg (PostgreSQL adapter) | pin at T1 | LGPL-3.0-only | **Weak copyleft** | Use unmodified as a separate library; keep its license text; let users replace it |
| PyJWT | pin at T2 | MIT | Permissive | Keep copyright notice |
| pwdlib + argon2-cffi | pin at T2 | MIT | Permissive | Keep copyright notice |
| pandas | pin at T6 | BSD-3-Clause | Permissive | Keep notice |
| NumPy | pin at T6 | BSD-3-Clause | Permissive | Keep notice |
| scikit-learn | pin at T7 | BSD-3-Clause | Permissive | Keep notice |
| XGBoost | pin at T7 | Apache-2.0 | Permissive | Keep license and NOTICE; state changes if modified |
| PostgreSQL server | 16 (Azure managed) | PostgreSQL | Permissive | Keep notice if redistributed (we do not) |
| React | pin at T5 | MIT | Permissive | Keep copyright notice |
| TypeScript | pin at T5 | Apache-2.0 | Permissive | Keep license and NOTICE |
| Vite (build tool) | pin at T5 | MIT | Permissive | Keep copyright notice |
| Plotly.js | pin at T9 | MIT | Permissive | Keep copyright notice |
| Docker Engine | team machines | Apache-2.0 | Permissive | None for use; not redistributed |
| Microsoft Azure for Students, GitHub Actions | services | Service terms (no SPDX) | Proprietary service | Follow Microsoft and GitHub terms; stay within the student credit |
| CareFlow synthetic dataset | generated at T6 | MIT (ours) | Permissive | None; generated by our own script, no real records |
| Diagrams and dashboard mockup (Figures 1 to 6) | 2026 | MIT (ours) | Permissive | None; created by the team |

**Our license.** CareFlow will be released under the **MIT License** (`LICENSE` file added to the repository root with this statement). MIT is compatible with every permissive row above, which only require keeping their notices; our `NOTICE.md` does that.

**Copyleft flag and decision.** The only copyleft dependency is **psycopg (LGPL-3.0-only)**. The LGPL lets an MIT-licensed application use the library as long as we do not modify it, keep its license text, and allow it to be replaced. We decided to keep psycopg, install it unmodified from PyPI, and record it in `NOTICE.md`. If a future release needs to avoid all copyleft, the permissive alternative is asyncpg. No GPL or AGPL dependency is planned, and any new dependency is checked against this table before it is added.

*Section checked by:* Vaishnavi Koduri (lead developer, C1 and C2 owner) ☑ November 28, 2026

## 4. Attribution list

The same list is kept in [`NOTICE.md`](NOTICE.md) and linked from README section 5.

- **Libraries:** FastAPI (github.com/fastapi/fastapi), Pydantic (github.com/pydantic/pydantic), Uvicorn (github.com/encode/uvicorn), SQLAlchemy (github.com/sqlalchemy/sqlalchemy), Alembic (github.com/sqlalchemy/alembic), psycopg (github.com/psycopg/psycopg), PyJWT (github.com/jpadilla/pyjwt), pwdlib (github.com/frankie567/pwdlib), argon2-cffi (github.com/hynek/argon2-cffi), pandas (github.com/pandas-dev/pandas), NumPy (github.com/numpy/numpy), scikit-learn (github.com/scikit-learn/scikit-learn), XGBoost (github.com/dmlc/xgboost), React (github.com/facebook/react), TypeScript (github.com/microsoft/TypeScript), Vite (github.com/vitejs/vite), Plotly.js (github.com/plotly/plotly.js), PostgreSQL (postgresql.org).
- **Code adapted from tutorials or other repositories:** none yet. Rule from now on: any adapted snippet carries a source comment (URL, author, license) and an entry here before it is merged.
- **Datasets:** CareFlow synthetic operations dataset, produced by our own Python generator: daily admissions, discharges, occupied beds, bed capacity, and staff on shift for Emergency, Medical-Surgical, and ICU, with seasonal and weekday patterns and random noise. No real hospital data was used to create it, and it carries no usage restrictions beyond our MIT license. Any real dataset would be added only after advisor approval, required training, and a data use agreement, and listed here with its terms.
- **Non-code assets:** Figures 1 to 6 and the D0 and D1 diagrams were created by the team (MIT). The dashboard mockup uses standard Unicode symbols for icons and the operating system's default fonts; no third-party icon set, font file, or image is distributed. Any font or icon added later (for example, Inter under OFL-1.1) will be listed here with its author and license.

## 5. AI-use disclosure

> "Generative AI tools may be used for drafting and code assistance but not for the design decisions or written analysis that are assessed in this course." — CS5001 syllabus

Each row was reconstructed by the member who did the work. "Generally OK" covers drafting, formatting, and code assistance. "Not a substitute for" covers design decisions and assessed analysis; for those rows we state what the team did about it.

| Tool | Used by | Task | Column | How verified |
|---|---|---|---|---|
| Claude (Anthropic) | Nurik Najmiddinov | Formatting and drafting repository files: README, Project-Description, Team Contract layout, bios | Generally OK | Content supplied by the team; read and edited line by line |
| Claude (Anthropic) | Nurik Najmiddinov | Drawing the D0, D1 (ERD), and D2 diagrams (Figures 1 to 6) from the team's written specifications | Generally OK | Each figure checked against the team's component, interface, and entity lists |
| Claude (Anthropic) | Nurik Najmiddinov | Drafting text for the Constraints Essay, User Stories, and D0 design document | Not a substitute for | Claude drafted wording from the team's direction; all three members reviewed the positions, priorities, and rationale and confirmed them as the team's own on November 28, 2026 |
| Claude (Anthropic) | Nurik Najmiddinov | Assignment 8: formatting the plan tables and proposing task owners, hour estimates, and risks | Not a substitute for | Task owners, hour estimates, and risks reviewed and accepted by all three members on November 28, 2026 |
| Claude (Anthropic) | Nurik Najmiddinov | Drafting this statement; running the git-history secret search; looking up dependency licenses | Not a substitute for (privacy and security analysis) | Search command and result recorded in Section 2; licenses checked against PyPI metadata and the SPDX list; statement reviewed and signed by all three members on November 28, 2026 |
| Claude (Anthropic) | Vaishnavi Koduri | Drafting and formatting help, including wording of the D2 figure specifications | Generally OK | Specifications written from the team's D0 to D2 design and checked against the component, interface, and entity lists |
| ChatGPT 6.2 Sol (OpenAI) | Gunnar Heiert | Drafting help (wording) | Generally OK | Drafts rewritten and checked by Gunnar; content and decisions are the team's own |

<div style="page-break-inside:avoid">

**Confirmation.** Each member signs one line confirming that CareFlow's architecture, data model, priorities, and design rationale are the team's own work.

| Statement | Member | Signature | Date |
|---|---|---|---|
| I confirm that the architecture, data model, priorities, and design rationale are the team's own. | Nurik Najmiddinov | <span class="sig">/s/ Nurik Najmiddinov</span> | November 28, 2026 |
| I confirm that the architecture, data model, priorities, and design rationale are the team's own. | Vaishnavi Koduri | <span class="sig">/s/ Vaishnavi Koduri</span> | November 28, 2026 |
| I confirm that the architecture, data model, priorities, and design rationale are the team's own. | Gunnar Heiert | <span class="sig">/s/ Gunnar Heiert</span> | November 28, 2026 |

</div>
