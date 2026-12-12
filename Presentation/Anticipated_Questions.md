## Anticipated questions and answers

**CareFlow · CS 5001 · Fall design presentation**  
**Team** — Nurik Najmiddinov, Vaishnavi Koduri and Gunnar Heiert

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
