[Profile](https://github.com/DVZGER/DVZGER/blob/main/README.en.md) &nbsp; / &nbsp; **CoachFlow** &nbsp; · &nbsp; [Русский](README.md)

<picture>
  <source media="(max-width: 600px)" srcset="assets/cover-m-en.png">
  <img src="assets/cover-en.png" alt="CoachFlow · Training plans, bookings and progress">
</picture>

**Telegram is the main interface for coaches and clients using CoachFlow.** Coaches use the **Telegram Mini App (TMA)** to manage their calendars and session packages and build training plans. Clients open their workouts in the same Mini App and log weights and reps for each set.

**In the chat with the bot**, clients can accept or decline a session. Coaches see the reply in their calendar and can receive Telegram notifications. Both dashboards also work in a browser.

I designed and built CoachFlow as a solo developer, including the interfaces, server logic, integrations and tests.

[Booking](#booking) · [BPMN and UML](#bpmn-and-uml) · [Features](#features) · [Analytics](#analytics) · [Architecture](#architecture) · [AI and APIs](#ai-and-integrations) · [Code quality](#code-quality)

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

## Architecture

The Mini App and the browser version share the same Next.js pages and API. I kept calculations and booking rules in separate modules.

- **Signing in through the TMA.** On launch, the Mini App sends `initData` to the server. The server verifies Telegram’s signature and checks the account link. Coaches and clients have separate sign-in flows.
- **Replying through the bot.** When a client taps “Yes” on an invitation, Telegram sends an event to the CoachFlow webhook. The webhook and the client dashboard call the same confirmation handler. Once the client has accepted, another tap cannot deduct a second session.

| Layer | Example |
| --- | --- |
| React and TypeScript | Changing a rep target recalculates the load in the builder without a model call. |
| Next.js server | Checks roles and organisation scope, receives dashboard actions and bot events. |
| PostgreSQL and Supabase | Store assignments, replies and ledger entries. A unique session and client pair prevents duplicate participation records. |
| Background jobs | Prepare digests, evaluate reminder times and handle retries. |

## AI and integrations

For the progress digest, the service computes metrics from set logs and questionnaires and counts completed workouts. The language model explains the resulting numbers. The service skips the model call when there is no data. Manual refresh requires at least one completed workout over the last seven days. If a digest already exists for that period, the service returns it. A separate weekly summary for the coach has a 24-hour refresh interval.

<details>
<summary><strong>RAG · how coaching rules inform a programme</strong></summary>

**RAG.** For a strength cycle, the service combines the coach’s universal rules with up to 20 situational candidates retrieved via PGroonga in PostgreSQL. If it recognises a goal, it restricts the search to that category and general advice. When more than ten candidates match, a model selects up to ten. If reranking fails, the service uses the first ten in retrieval order.

**Programme generation.** The model creates an outline and fills workouts in stages. This keeps individual responses smaller at the cost of more calls and waiting time. Structure and business checks produce warnings for the coach. Some warnings are advisory.

</details>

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

## Code quality

**Local checks on 25 December 2026** · 1,523 tests passed, one skipped. Type checking passed. ESLint reported seven warnings.

Load calculations and version selection can be tested without running the UI. State changes are harder to follow in the larger builder components and Telegram handlers. When splitting those modules, I would retain behavioural tests across the boundary between the interface and business rules.

<details>
<summary><strong>Vitest, TypeScript and ESLint · scope and limits</strong></summary>

| Check | Result |
| --- | --- |
| Vitest | 163 files. 1,523 of 1,524 tests passed, one skipped, zero failures. |
| TypeScript | Strict mode. Type checking passed. Some local exceptions to the lint rule for explicit `any` remain. |
| ESLint | Zero errors and seven warnings about image elements in the application source. |

The skip concerns a specific exception for an avatar operation. Test counts do not measure code coverage. The checks ran against a local working copy. They cannot establish message delivery, provider availability or performance under load.

</details>

<details>
<summary><strong>How I test changes · six scenarios</strong></summary>

I start with the result a user can observe. For a corrected meal, I check the individual entry, the daily total and what the user sees after reopening the tab.

| Condition | Expected behaviour | Verification |
| --- | --- | --- |
| A reply is repeated | No second coach notification requested | Handler test with a simulated database response |
| One of three clients is selected | Choose a separate copy | Local call to the version selection function |
| Template copy fails | The original template stays unassigned | Failure test |
| Five events on three of five steps | 60% progress, zero completions | Synthetic records |
| Revenue query fails | Failure does not appear as zero revenue | Simulated error |
| Exactly eight hours remain | The selected policy refunds the session | Review of the accounting condition |

The repeated reply test uses a mock database response. It checks that the handler does not request another coach notification. I also replayed two taps using simulated database and Telegram responses. The handler requested two messages to the client and one to the coach. I reviewed the debit rule in PostgreSQL separately.

</details>

---

The application source is private. All data and interface mockups are illustrative.

[**BPMN and five UML diagrams →**](process.en.md) &nbsp; · &nbsp; [**Dependency reference →**](dependencies.en.md)
