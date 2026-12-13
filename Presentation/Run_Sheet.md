# CareFlow | Fall presentation run sheet

**CS 5001 · Assignment 13 · December 10, 2026**  
**Presenters** — Vaishnavi Koduri, Nurik Najmiddinov and Gunnar Heiert  
**Timekeeper** — Vaishnavi Koduri  
**Screen sharing and slide transitions** — Gunnar Heiert

[Final slides](CareFlow_Presentation_Final.pptx) · [Recorded presentation (7:30)](CareFlow_Presentation_Final.mp4)

## Speaking roles and handoffs

The table uses the live speaking order and the planned slide durations from slide 17. The schedule allows 10 minutes for the talk and 5 minutes for questions.

| Slide | Topic | Speaker | Planned start | Planned duration | Suggested transition |
|---|---|---|---|---|---|
| 1 | Purpose and goal | Vaishnavi | 0:00 | 0:40 | Here’s the team working on that forecast. |
| 2 | Team and advisor | Vaishnavi | 0:40 | 0:45 | I’ll explain what data we use and what we predict. |
| 3 | Project abstract | Vaishnavi | 1:25 | 1:45 | Nurik will explain how hospital staff use these forecasts. |
| 4 | User stories | Nurik | 3:10 | 1:10 | Let’s follow an upload through the system. |
| 5 | D0 data flow | Nurik | 4:20 | 1:15 | That data flow raises questions about privacy, cost and access. |
| 6 | Constraints | Nurik | 5:35 | 0:55 | Here’s what we’ve finished and what remains to be tested. |
| 7 | Fall progress | Nurik | 6:30 | 0:55 | Gunnar will cover our remaining goals, the division of work and the Expo demo. |
| 8 | Targets for the end of term | Gunnar | 7:25 | 0:55 | We’ve divided implementation into 15 tasks. |
| 9 | Division of work | Gunnar | 8:20 | 0:45 | At Expo, we’ll show how those pieces work together. |
| 10 | Expo demo | Gunnar | 9:05 | 0:55 | Thank you. We’re ready for questions. |

## Full-group timed rehearsal log

**Thursday, December 10, 2026** · 30 minutes of practice immediately before the makeup presentation. Vaishnavi Koduri kept time.

| Speaker | Slides | Start | End | Speaking time |
|---|---|---|---|---|
| Vaishnavi Koduri | 1–3 | 0:00 | 2:55 | 2:55 |
| Nurik Najmiddinov | 4–7 | 2:55 | 5:38 | 2:43 |
| Gunnar Heiert | 8–10 | 5:38 | 8:05 | 2:27 |
| **Full team** | **1–10** | **0:00** | **8:05** | **8:05** |

The team finished 1:55 under the 10-minute limit. The longest and shortest speaking times differed by 28 seconds.

**Earlier rehearsal · Wednesday, December 9, 2026** — Vaishnavi Koduri and Nurik Najmiddinov practiced for 50–60 minutes. One timed take lasted 7:26.

## Anticipated questions and answers

The owner takes the first response. Test IDs refer to planned spring checks in [Test_Plan.md](../Test_Plan.md). The team has not run them yet.

| Panel question | Owner | Short answer | Reference |
|---|---|---|---|
| If the data is synthetic, what would a successful test actually prove? | Nurik | It would show whether our model beats a simple forecast on synthetic dates it hasn’t seen. We’d still need an independent evaluation on hospital data before claiming it works in practice. | Slide 3 · TC-04D |
| How much better does the model have to be to justify using it? | Nurik | Over eight weeks, it has to beat last week’s same-day count on both mean absolute error and weighted absolute percentage error, for admissions and occupied beds separately. We haven’t set a minimum improvement beyond that. | Slide 3 · TC-04D |
| Could a unit have a staffing shortage without a bed warning? | Gunnar | Yes. In our test, 89 occupied beds out of 100 fall below the 90% warning threshold. At four beds per staff member, we round up to 23 people. With 20 scheduled, we’re three short. | Slides 4–5 · TC-06A, TC-07A |
| How would a charge nurse find a warning without seeing the chart? | Vaishnavi | The table will give the same dates and values, with warnings identified in text. We’ll ask a screen-reader user to find the occupancy value and check that they can reach it by keyboard. | Slides 4–6 · TC-08A, TC-08B, TC-13A |
| What happens if a forecast fails halfway through saving the results? | Vaishnavi | The database rolls back the partial forecast. The dashboard keeps the last successful result, and the failed run has its own error record. We’ll force a failure after the first row to check that behavior. | Slide 5 · TC-14A, TC-14B |
| Why use 90% for every department? | Gunnar | It’s a configurable default. An administrator can change it by department. We’ll set the ICU threshold to 91% and check that 90% stops triggering a warning and 91% still does. | Slides 5 and 10 · TC-06B |
| Can an administrator bypass the upload restriction by calling the API directly? | Gunnar | The server checks the account’s role on every upload. We’ll send a valid file as an administrator and expect a 403 response with no import created. Only a Data Manager can upload. | Slide 6 · TC-12C |
| Will the $100 Azure credit last through Expo? | Gunnar | **Open.** We need measured usage before we can say. We’ll deploy the smallest planned setup, project the remaining cost against our credit and keep a local demo ready if hosting exceeds the budget. | Slides 6 and 10 · TC-17A, TC-18 |
| Will staff have to wait two minutes every time they open a forecast? | Vaishnavi | Opening a saved forecast doesn’t rerun the model. Our target is three seconds for retrieval and two minutes for generation, each in at least 19 of 20 trials. | Slides 5 and 7 · TC-09B, TC-10A |
| How will you know whether staff can use CareFlow without coaching? | Vaishnavi | **Open.** We’ll run five walkthroughs with users or advisor proxies. For example, we’ll ask a bed manager to find the first warning date and record the answer, time and any prompts they needed. | Slides 4 and 7 · Test plan §2 |
| Why switch datasets for the warning demo? Could that hide a bad prediction? | Nurik | The second dataset isolates the warning rule. It lets us check the exact boundary at 89% and 90%. We’ll report forecast accuracy separately using the eight-week comparison. | Slide 10 · TC-04D, TC-06A |
| What if the data manager fixes three rejected rows and uploads the whole file again? | Nurik | The 267 saved department-date pairs should be flagged as duplicates. Only corrected rows with valid, new keys can be added. We’ll check that the original records stay unchanged. | Slide 10 · TC-03A, TC-03B |
