[Profile](https://github.com/DVZGER/DVZGER/blob/main/README.en.md) &nbsp; / &nbsp; **CoachFlow** &nbsp; · &nbsp; [Русский](README.md)

<picture>
  <source media="(max-width: 600px)" srcset="assets/cover-m-en.png">
  <img src="assets/cover-en.png" alt="CoachFlow · Training plans, bookings and progress">
</picture>

**Telegram is the main interface for coaches and clients using CoachFlow.** Coaches use the **Telegram Mini App (TMA)** to manage their calendars and session packages and build training plans. Clients open their workouts in the same Mini App and log weights and reps for each set.

**In the chat with the bot**, clients can accept or decline a session. Coaches see the reply in their calendar and can receive Telegram notifications. Both dashboards also work in a browser.

**Development team size — 1.** My role covers business rules, architecture, frontend and backend development, AI integrations, testing and releases.

[Booking](#booking) · [PostgreSQL](#concurrent-requests-in-postgresql) · [Architecture](#architecture) · [BPMN and UML](#bpmn-and-uml) · [Features](#features) · [Analytics](#analytics) · [AI and APIs](#ai-and-integrations) · [Operations](#operations) · [Code quality](#code-quality)

## Booking

**A client confirms twice. How many sessions are deducted?**

One. In this example the coach sets up an eight-session package that charges on confirmation. The client taps “Yes” twice on the same Telegram invitation.

<picture>
  <source media="(max-width: 600px)" srcset="assets/booking-m-en.png">
  <img src="assets/booking-en.png" alt="Eight sessions at first, seven after confirmation, still seven after the second tap.">
</picture>

I modelled the **calendar session**, **participant reply** and **package entry** separately. The bot replies to the client again. Participation stays unchanged, so there is no second debit or second coach notification. If the coach reschedules, the service rejects a reply to the old invitation.

<details>
<summary><strong>What happens if the client cancels exactly eight hours ahead?</strong></summary>

The session starts at 18:00. In this example the late window starts less than eight hours before the session. A client cancelling at 10:00 gets the session back. At 10:01 the debit stands. If the coach cancels at 10:01, the session is refunded.

</details>

### Concurrent requests in PostgreSQL

Repeated taps and simultaneous requests were tested separately. The integration test used independent connections to a local PostgreSQL 16.16 instance. The run log from 29 November 2026 records three batches.

| Operation | Concurrent calls | Observed result |
| --- | --- | --- |
| Booking the same slot for two clients | 8 | One session was created. The test also verified four conflict responses. |
| Claiming the right to send the invitation | 6 | One worker acquired the claim. |
| Accepting the same invitation | 6 | One call changed the participation status. |

This test checks data consistency. It does not measure message delivery or count debits under concurrency.

<details>
<summary><strong>Protecting the balance and detecting stale invitations</strong></summary>

The bot and the dashboard use the same operation to record a reply. Inside a transaction, PostgreSQL locks the session and participant rows with `SELECT … FOR UPDATE`, then checks the invitation revision and participant state. A concurrent request for the same session waits for the lock and sees the previous change.

On a status transition, a trigger applies the package rules. The debit state and operation history distinguish charges, refunds and repeated replies. The service requests a coach notification only when the status changes.

**Separate sequential balance test.** Three of eight sessions had already been used. After confirmation and a repeated confirmation, four remained. The test moved the session forward an hour and then back to the original time. A decline using the original invitation was rejected as stale. After a decline using the current revision and a repeated decline, five sessions remained.

Comparing start times alone would miss this case. The two reschedules restored the original time but advanced the invitation revision twice.

</details>

## Architecture

<picture>
  <source media="(max-width: 600px)" srcset="assets/architecture-m-en.png">
  <img src="assets/architecture-en.png" alt="The Mini App and web browser call the API, Telegram sends events to the webhook, and the scheduler triggers background jobs. The Next.js application uses PostgreSQL, Supabase and external APIs.">
</picture>

The Mini App and the browser version share the same Next.js pages and API. I kept calculations and booking rules in separate modules.

- **Signing in through the TMA.** On launch, the Mini App sends `initData` to the server. The server verifies Telegram’s signature and checks the account link. Coaches and clients have separate sign-in flows.
- **Replying through the bot.** When a client taps “Yes” on an invitation, Telegram sends an event to the CoachFlow webhook. The webhook and the client dashboard call the same confirmation handler. Once the client has accepted, another tap cannot deduct a second session.

<details>
<summary><strong>Five architecture decisions and when to revisit them</strong></summary>

| Decision | Benefit | Trade-off and reason to reconsider |
| --- | --- | --- |
| Next.js for dashboards and server handlers | The browser and Mini App share pages and APIs. Programme assignment rules can be tested independently of React. | Releases are coupled. Consider a separate API if clients need independent release cycles and contract versions. |
| PostgreSQL for participation and accounting | One transaction can coordinate status, package balance and operation history. | Requests for the same session wait on a shared resource. If latency grows, measure lock waits and transaction duration first. |
| Supabase Auth and Storage | Existing services handle sessions and files. Access to data and materials is checked for each user. | Role changes require testing both row access and the ability to retrieve the file itself. |
| Scheduled jobs | Clients can receive a reply without waiting for a digest or the next reminder. | Scheduling frequency limits timing precision. Consider a dedicated queue if delays and retries grow persistently. |
| PGroonga with optional reranking | Text search runs alongside the coach’s data. Short candidate lists require no model call. | Keyword search can miss paraphrases. Compare hybrid search on queries where a required rule is missing from the first 20 results. |

</details>

## BPMN and UML

Coaches need to know who confirmed a booking and whose package was charged. In a group, one client may accept while another declines. I tied each debit to the individual’s participation and package rules.

<details>
<summary><strong>BPMN · how a repeated confirmation is handled</strong></summary>

![The first reply changes participation and triggers accounting. A repeat goes straight to the client reply.](assets/booking-process-en.png)

The client taps “Yes” twice on the same valid invitation. The first tap deducts a session under the package rules. CoachFlow then starts reminder updates and the coach notification in parallel. On a repeat the status stays the same. The bot replies to the client again. The balance stays unchanged and the coach gets no second alert.

The invitation and coach notification depend on Pro access, linked Telegram accounts and each recipient’s settings. The invitation may be deferred outside the client’s local notification window. Notifications in these examples denote send attempts. Delivery and read status were not verified.

</details>

<details>
<summary><strong>UML · how clients, sessions, packages and entries relate</strong></summary>

![Coach, session, client, participation, package and ledger entry](assets/domain-en.png)

Participation links one client to one session. Each group member responds individually. A participation record can reference one assigned package or remain unlinked. Debits and refunds are stored as separate entries.

For an unlinked participation record the service looks for eligible packages. With one match it checks the billing rule. With several matches it waits for the coach to choose. With no match, participation can be confirmed without a debit.

</details>

## Features

The client profile connects programmes, schedules, reports and payments. A coach can edit a shared plan for one participant. The service creates a copy for that client and keeps the remaining assignments intact.

<details>
<summary><strong>Client onboarding, questionnaires and exercise library</strong></summary>

- **Accounts.** The coach invites a client. Clients see their assignments on the web or in the Telegram Mini App. Telegram linking and product access are separate checks.
- **Intake.** Questionnaire responses, notes and exercise history inform the next plan. The strength profile combines manual measurements with workout logs.
- **Materials.** Coaches have an exercise library with instructions and media. Exercise video access is limited. Client video uploads are paused.

</details>

<details>
<summary><strong>Programme builder, imports and selective edits</strong></summary>

Coaches can start from scratch, reuse a template, import a plan or request an AI draft. The builder combines exercises, sets and workouts into cycles. Each set can override load or reps.

| Task | Approach | Check |
| --- | --- | --- |
| Bring in an existing plan | Extract text and rows from DOCX, PDF or a spreadsheet before parsing the structure | Check workouts and units |
| Set training load | Use a share of the estimated maximum or a rep target, then apply equipment increments | Check the rounded result |
| Preserve a template | Create a personal copy for a direct assignment | Failed copying must leave the template unassigned |
| Build a cycle | Distribute sessions across microcycles and specify progression | Keep an override for an individual week |

**Editing a programme for one of three clients**

Sharing a plan saves time while everyone follows the same version. Before saving, the coach selects who should receive the edit.

- **All three.** Update the shared version.
- **One client.** Create a copy for that client. The other two retain the previous version.
- **Explicitly empty selection.** The server asks for at least one client.

The trade-off is extra copies and reassignment work. Coaches avoid duplicating every plan upfront. Editing an assigned programme and assigning a template are separate operations.

</details>

<details>
<summary><strong>Workout logs, voice commands and nutrition</strong></summary>

Clients open a workout, log weight and reps, complete steps and add comments. A coach can change the load by voice. A weight-only edit preserves sets and reps.

Clients add meals as text or photos and can correct the ingredients. Recalculation updates the meal and daily totals. Image-based nutrition values are estimates and carry a different level of certainty from recorded exercise results.

Coach voice commands in Telegram require consent to transcription. If transcription fails, the coach can type the command. Automatic nutrition estimates depend on Pro access, permissions, settings and quota. Once the quota is reached, the app still saves the meal without an estimate.

</details>

<details>
<summary><strong>Scheduling, reminders, products and payments</strong></summary>

The coach defines working hours, exceptions and session length. The service accounts for busy periods and time zones. Coach invitations and client requests follow separate paths. Group participants respond independently. Reminders depend on the current session status and settings.

The platform can prepare morning plans, evening activity summaries and weekly reports. Generating a message does not establish that it was delivered.

Client reminders are scheduled after confirmation. The coach can have reminders scheduled while still waiting for a reply.

A product links its term, session package, materials and access to training or nutrition. Direct programme assignments are also supported. Assignment history explains which terms apply to a specific client.

The coach’s dashboard tracks client payments. A separate billing module manages the coach’s platform subscription. The owner reviews coach applications. Administrators manage Pro access and monitor model usage.

Free products have a public catalogue. For a paid product the coach can create a single-use invitation for a new client. After signing in via Telegram, the client can access any assigned programme and files. Granting access does not establish payment.

The coach can pause programme access and calorie tracking independently when a product ends. Another active product outside a public offer preserves both product permissions. PDF access depends on the specific assignment, its dates and the client’s organisation.

</details>

## Analytics

**Five events, three steps, zero completed workouts.** Completion counts alone would hide a client who stopped at step three. The coach also sees the share of steps with activity. In this example it is 60%.

<picture>
  <source media="(max-width: 600px)" srcset="assets/screens-m-en.png">
  <img src="assets/screens-en.png" alt="Mockups. The client logged 62.5 kg for eight reps. The coach sees three of five steps. One workout started and none finished.">
</picture>

The plan says 70 kg × 8. The client enters 62.5 kg × 8. In the verified example the profile uses 62.5 kg. A simple tick against the plan carries less weight than an explicitly logged result for that exercise. Timed sets do not count as strength measurements. With multiple measurements, the profile uses the best estimated one-rep maximum from the latest month with data for that exercise.

<details>
<summary><strong>How five log entries become 60% progress</strong></summary>

| Input from one example | Treatment |
| --- | --- |
| The workout has five steps | The denominator is five |
| Reports exist for steps 1, 2 and 3 | Three steps show activity |
| Two more sets are logged against step 2 | Five events still represent three distinct steps |
| No completion record exists | One workout started and none finished |

**The local fixture returned 3 / 5 = 60%.** The client profile averages the percentages of started workouts across the full history. This example has one workout. A workout with just a completion record can also enter the sample. A workout with no steps receives zero percent.

</details>

<details>
<summary><strong>Calculating the load for 12 reps</strong></summary>

**Example from a calculation test.** A set of 60 kg × 10 produces an estimated one-rep maximum of 80 kg using the Epley formula. For a target of 12 reps and a 0.1 kg increment, the inverse calculation returns 57.1 kg. The coach can change the increment or override an individual set. This example illustrates software behaviour.

</details>

<details>
<summary><strong>Activity, progress digest and 30-day revenue</strong></summary>

| Metric | Interpretation |
| --- | --- |
| Daily activity | Event types, counts and the latest action help the coach pick a log to review. Multiple events may relate to one workout. |
| Weekly change | The report includes up to 15 exercises logged in the last seven days. Where earlier records exist, the service compares each exercise’s heaviest working set with its maximum over the preceding seven weeks. Body weight comes from the two latest questionnaires that include it, regardless of date. |
| Revenue | Eligible confirmed payments from today and the previous 29 calendar days in the coach’s time zone. A failed query must not display zero revenue. |

The platform also estimates model costs from usage and rates. Actual invoices and private client metrics are outside the scope of this case study.

</details>

## AI and integrations

For the progress digest, the service computes metrics from set logs and questionnaires and counts completed workouts. The language model explains the resulting numbers. The service skips the model call when there is no data. Manual refresh requires at least one completed workout over the last seven days. If a digest already exists for that period, the service returns it. A separate weekly summary for the coach has a 24-hour refresh interval.

### RAG for training programmes

**Why keywords alone fell short.** Squats and presses occur in plans with different goals. Strength plans picked up rep ranges intended for other goals. When the goal is recognised, PostgreSQL now filters by category before the model sees the candidates.

1. The service loads up to 60 active universal rules for the coach separately. PGroonga retrieves up to 20 active situational rules from the same coach, ordered by relevance. A recognised goal restricts results to its category and general advice. An unknown goal leaves the category filter off.
2. With ten or fewer candidates, the service uses the entire list. For a longer list, the service asks DeepSeek to select up to ten rules by index if access is configured. The application removes duplicates and out-of-range indices.
3. If model access is unconfigured, the model fails or it returns no valid indices, the service takes the first ten search results. Reranking cannot recover a rule missing from the candidate list.

<details>
<summary><strong>RAG checks and the economics of an extra model call</strong></summary>

**Verified behaviour.** Nine tests cover response parsing and context assembly. Eight additional local checks with database and model stubs cover the call threshold, result limit, fallback and query parameters.

| Input | Observed result |
| --- | --- |
| 0 or 10 candidates | No reranking call. |
| 11 candidates with duplicate and out-of-range indices in the response | Two distinct valid rules retained in model order. |
| 20 candidates, all returned in reverse order | The first ten from the model response were selected. |
| Model error or no valid indices | The first ten rules in the original retrieval order were kept. |
| Strength goal or unknown goal | The first query requested strength and general categories. The second had no category restriction. |

**Proposed evaluation.** A coach labels required and prohibited rules for each task in advance. Include paraphrases, ambiguous goals and cases with no applicable rules. Both variants receive the same candidate list. A uses the first ten results. B adds model reranking.

First-stage recall is the number of required rules retrieved divided by the number of required rules in the reference set for that task. For tasks with no required rules, measure unwanted suggestions separately. Compare final recall at ten, prohibited rule counts, the share of programmes accepted without edits and the 95th percentile of time to a complete draft.

**Cost per accepted programme** is the sum of model calls, retries and review time at the coach’s hourly rate, divided by the number of accepted programmes. Prefer the lower-cost variant if quality and latency meet the agreed thresholds. The actual benefit of reranking has yet to be measured.

</details>

**Programme generation.** The model creates an outline and fills workouts in stages. This keeps individual responses smaller at the cost of more calls and waiting time. Structure and business checks produce warnings for the coach. Some warnings are advisory.

<details>
<summary><strong>REST API and webhooks · verifying a YooKassa payment</strong></summary>

A coach pays for the platform subscription. This is separate from payments made by the coach’s clients.

1. **Create.** The server calls YooKassa’s `POST /payments` with an idempotency key and receives a checkout URL.
2. **Wait.** A link does not establish payment. The user may close the window.
3. **Receive.** YooKassa sends a webhook. The server retrieves the current state via `GET /payments/{id}`.
4. **Replay.** For an already processed payment the internal handler returns the stored record. The successful HTTP response only acknowledges the webhook. Concurrent requests require separate verification.

This example describes the implemented exchange. It involved no live payment.

</details>

<details>
<summary><strong>Telegram, Deepgram, DeepSeek, Gemini, Qwen, Google Calendar and Supabase</strong></summary>

| Service | Purpose and limit |
| --- | --- |
| Telegram Mini App (TMA) | Opens the dashboard inside Telegram. The app adapts to the available viewport height and handles Telegram’s Back button. |
| Telegram Bot API | Invitations, replies, voice commands and reminders. Linking an account and delivering a message are checked separately. |
| Deepgram | Transcribes voice commands. Separate logic determines what should change. |
| DeepSeek | Programme drafts, parsing, summaries and nutrition estimates. Outputs may require review. |
| Gemini and Qwen | The code includes Gemini OCR and an optional Qwen fallback for meal estimates. |
| Google Calendar and ICS | The service reads busy intervals and updates events. It skips voice-booked sessions when syncing to Google Calendar. A failed availability query leaves external busy intervals out of the result. ICS is read-only. |
| Supabase Auth and Storage | User sessions and stored materials. Access depends on the operation. |

The table describes implemented integrations. The availability of every external service in a live deployment was not tested.

</details>

## Operations

**Programme list.** Opening the list used to trigger three correlated subqueries per programme. On a set of 446 programmes, three grouped aggregates replaced the per-row subqueries. An `EXCEPT` comparison found no differences in results. On 11 September 2026, the SQL query time fell **from 65 to 8 ms** on an otherwise idle server. Full page load time also includes network and rendering costs.

<details>
<summary><strong>Releases, diagnostics and rollback</strong></summary>

**December 2026 · Vercel.** The 25 December release was checked against a file manifest. After the traffic switch, checks covered application availability, the sign-in page and denial of access to private video without a session. The previous deployment was recorded for rollback. Playback on a phone still required separate verification at that stage.

**September 2026 · VPS and Docker Compose.** This environment used a manually triggered GitHub Actions workflow. It checks the branch and verifies the review status of sensitive changes. An archive of the selected commit is transferred to the server. Before extraction, the workflow checks the archive checksum and verifies that the Docker Compose file, Dockerfile and `package.json` are present. A separate tag preserves the previous image for rollback.

After Docker Compose builds and starts the application, the workflow waits for HTTP `200` from the health check. On failure it prints the last container log entries and fails the step. Background job checks and requests to the entry pages provide additional diagnostic signals.

Reverting the image requires checking compatibility with the current database schema. An application rollback leaves database migrations in place. HTTP `200` alone cannot establish successful sign-in or notification delivery.

</details>

<details>
<summary><strong>Rehearsing a migration on a restored PostgreSQL database</strong></summary>

On 21 December 2026, a backup was restored in a network-isolated container before a schema change. The objects were restored, but the pre-created database had a different owner. The normal migration role lacked the required permissions.

After aligning database ownership on the copy, the migration was applied and rolled back. Checks covered the exercise count, row-level security (RLS) on both tables, denial of direct access and the permitted operation through a server function.

**Acceptance criteria** include matching control totals, a successful migration under the intended role and preserved access restrictions. The rehearsal covered PostgreSQL. Storage files and full service recovery time were outside its scope.

</details>

## Code quality

**Before implementation**, I document what should change and which behaviour must stay intact. For an API, that includes inputs, permissions, the operation’s result and error responses. These requirements guide the acceptance checks.

**During code review**, I trace the change from the UI to the database write. I check where each decision belongs, which handlers rely on the same rule and how the operation handles retries. I extract calculations and selection rules from React components into standalone functions so I can test boundary values without a browser or database.

**Before a commit**, a local Husky hook automatically runs `tsc --noEmit`. TypeScript strict mode is enabled. A type error stops the commit.

### How I decide whether to release

ESLint, Vitest and the build run separately from the commit hook.

1. **Static analysis.** I compare the ESLint report with the baseline. Next.js, TypeScript and React rules flag unused variables, explicit `any` and incorrect use of React hooks. I fix new errors and review warnings and rule exceptions separately.
2. **Regression testing.** I run the affected Vitest tests and related scenarios, then the full suite. Transactions and locks have separate PostgreSQL checks. When a check fails, I isolate the smallest reproducible case and rerun it after the fix.
3. **Build and acceptance.** I build the application with `next build`. For UI changes, I check the main flow, failure handling and retries in the browser. Changes to access controls get a separate security review.
4. **Release.** I hold the release if the build fails, access control breaks or an acceptance criterion is unmet. After the fix, I rerun the affected checks. Once deployed, I check availability, logs and the steps of the user journey that I can verify in that environment.

<details>
<summary><strong>How code review changed programme assignment</strong></summary>

**Finding.** The rule preventing direct assignment of a shared template lived in the direct assignment handler. Assigning a programme as part of a product took a different path. Fixing one handler left the other entry point without the same check.

**Change.** Both paths use a shared server function that enforces the rule before inserting a programme assignment. For direct assignments, the UI requests a copy only when the server returns the template-specific error code. Other `409` responses do not trigger copying.

**Regression checks.** Server tests use a database stub to count attempted writes. A template or another client’s personal programme must trigger zero inserts. An eligible programme must trigger exactly one. Client tests check the request sequence. A failed copy must stop the assignment retry.

</details>

<details>
<summary><strong>Turning a video delivery defect into a regression test</strong></summary>

1. **Reproduce.** All 62 existing video tests passed. A local check used a simulated Telegram response and the same MP4 file. A path with a file extension returned HTTP `200`. A path without one returned `503`.
2. **Isolate.** Both path variants were added to the test fixtures. Three tests reproduced the defect in video delivery, format validation and draft storage before the fix.
3. **Fix.** The handler now accepts both path variants. It still validates the file’s format and size.
4. **Retest.** All 69 video tests passed. In a local build with Telegram and the database simulated, both paths returned identical bytes. Separate requests verified access denial for a missing session and for another user’s account.

These results are from 25 December 2026. Playback on a physical device requires a separate acceptance check.

</details>

---

The application source is private. All data and interface mockups are illustrative.

[**BPMN and five UML diagrams →**](process.en.md) &nbsp; · &nbsp; [**Dependency reference →**](dependencies.en.md)
