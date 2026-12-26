[← CoachFlow](README.en.md) &nbsp; · &nbsp; [Русский](process.md)

# From invitation to package debit

**Scenario.** A coach schedules a private one-to-one session for 18:00 in advance. The client has a single eligible eight-session package that charges on confirmation. Both parties use the same time zone. There are no manual adjustments, top-ups or other debits.

[BPMN](#bpmn) · [Repeated confirmation](#repeated-confirmation) · [Data model](#data-model) · [Cancellation](#cancellation)

## BPMN

![The first reply changes participation and triggers accounting. A repeat goes straight to the client reply.](assets/booking-process-en.png)

The client taps “Yes” twice on the same valid invitation. The first tap deducts a session under the package rules. CoachFlow then starts reminder updates and the coach notification in parallel. On a repeat the status stays the same. The bot replies to the client again. The balance stays unchanged and the coach gets no second alert.

The invitation and coach notification depend on Pro access, linked Telegram accounts and each recipient’s settings. The invitation may be deferred outside the client’s local notification window. Notifications in these examples denote send attempts. Delivery and read status were not verified.

[BPMN model for an editor](models/booking-en.bpmn) · A descriptive process model.

## Repeated confirmation

**UML sequence diagram.** Creating a calendar session and getting a client’s decision are separate events. The coach first sees that the session was created. A later Telegram message can report the client’s reply.

![The coach schedules a session. The first “Yes” can trigger one coach notification. The bot replies to the client on both taps.](assets/sequence-en.png)

1. **Creation.** The coach schedules a session in the calendar. The service saves the session and participation, initiates an invitation and returns the session ID. This example starts more than a day in advance. If less than 24 hours remain, the coach can also get a separate scheduling alert.
2. **First “Yes”.** PostgreSQL checks the invitation revision, time and participation status. A status change triggers the accounting rule. The database returns the status, whether participation changed and whether the session was cancelled. The service calculates the balance by subtracting sessions used from the package limit.
3. **Coach notification.** The `opt` fragment shows the conditional “Client confirmed the session” alert. At the same time the service updates reminders and attempts to sync the event with a connected Google Calendar. A notification failure does not undo the saved reply.
4. **Second “Yes”.** When the two taps on one invitation are processed in sequence, the bot replies to the client twice. Only the first confirmation requests a coach alert. Seven sessions remain.

This is one possible processing order. Both taps occur before the session starts while the invitation remains valid. Telegram delivery times can differ.

## Data model

**UML class diagram.** Key relationships between sessions, participants and assigned packages.

![Coach, session, client, participation, package and ledger entry](assets/domain-en.png)

Participation links one client to one session. Each group member responds individually. A participation record can reference one assigned package or remain unlinked. Debits and refunds are stored as separate entries.

For an unlinked participation record the service looks for eligible packages. With one match it checks the billing rule. With several matches it waits for the coach to choose. With no match, participation can be confirmed without a debit.

<details>
<summary><strong>UML · use cases</strong></summary>

![The coach schedules a session, learns the client’s decision and checks the balance. The client responds.](assets/roles-en.png)

The coach can check the package balance on the client profile. Low-balance alerts depend on settings and are available at two, one and zero sessions left. A balance of seven out of eight does not trigger a low-balance alert.

In self-booking, the client requests a time and the coach accepts or declines. The decision alert is addressed to the client.

</details>

<details>
<summary><strong>UML · participation states</strong></summary>

![Accepting, declining, rescheduling and cancelling participation in a private one-to-one session](assets/states-en.png)

When the sole client taps “No” on a private one-to-one booking, the session is cancelled and the slot becomes available. A changed reply triggers an attempt to notify the coach of the refusal. One participant’s refusal does not by itself cancel an open or group session.

**Rescheduling.** A time change returns a confirmed participant to the invited state. The old button is rejected. Confirming the new time changes the status and can notify the coach again. An existing debit stays in place without another charge.

</details>

## Cancellation

**UML activity diagram.** Each row is a separate cancellation of a confirmed session before it starts, with no rescheduling. The starting balance is seven out of eight. In this example a cancellation is late only when less than eight hours remain.

![A coach cancellation restores the session. A client cancellation depends on the time remaining.](assets/cancel-en.png)

| Cancelled by | Time | Time remaining | Balance |
| --- | --- | --- | --- |
| Client | 10:00 | 8 h | 8 of 8 |
| Client | 10:01 | 7 h 59 min | 7 of 8 |
| Coach | 10:01 | 7 h 59 min | 8 of 8 |

When the coach cancels, the service attempts to notify confirmed participants. When a client cancels through the dashboard, the service updates reminders and requests a coach alert. Repeating that cancellation does not trigger another alert. Booking status, package accounting and exercise logs record distinct events.

The diagrams describe implemented scenarios. [Back to CoachFlow](README.en.md)
