---
title: "Study Guide: BNPL System Design Mock Interview (Payments + Notifications)"
date: 2026-12-13
status: draft
tags: [system-design, interview-prep, payments, idempotency, notifications]
---

# Study Guide: BNPL System Design Mock Interview

**Session:** Mock system design interview with Katelyn (interviewer bot), December 13, 2026
**Context:** A buy-now-pay-later (BNPL) company like Affirm. Affirm is a BNPL lender, not a credit card company. Customers take a fixed loan at checkout and repay it in scheduled installments.

**Questions covered**

1. Payment system design, never charge the same installment twice
   - Follow-up: crash recovery after the bank says "succeeded"
2. Notification system design, at scale, with no duplicates and no missed critical alerts

---

## Question 1: Payment System Design

### Scenario

A customer takes a **$500 loan** and repays it in **monthly installments**. Each installment can be paid:

- **automatically**, when the scheduler charges it on the due date, or
- **manually**, when the customer clicks "Pay now."

**The critical rule:** the same installment must **never be charged twice**. That has to hold even with:

- double-clicks on the pay button
- network retries (client → service, or service → bank)
- a manual payment overlapping with the automatic charge

### My answer

- **One shared path** for both the automatic and manual flows, so there's only one place to get the logic right.
- **Idempotency key** = `loanId + installmentNumber`.
- Write an **"initiated" record before calling the bank**.
- **Classify bank errors:**
  - *Retryable*, like network errors or timeouts
  - *Non-retryable*, like insufficient funds
- Keep the transaction **pending until the bank responds**.
- **Notify via a Kafka queue** with listeners downstream.

### Feedback from Katelyn

**1. Make the first write atomic.**
Writing an "initiated" record isn't enough by itself. Two concurrent requests could both read "no record" and both write. Use a **conditional put** so only one can win:
- a DynamoDB conditional write (`attribute_not_exists(idempotencyKey)`), or
- a **unique constraint** on the idempotency key in a relational DB.

**2. Never blind-retry a timeout.**
A timeout doesn't mean the charge failed. The bank may have processed it.
- Pass the **idempotency key to the bank or processor too**, so their side dedupes as well.
- Mark the payment **`unknown`** on timeout.
- **Check the real status** with the processor before any retry.
- Add a **cleanup / reconciliation job** for payments stuck in pending or unknown.

**3. Handle partial manual payments and keep a ledger.**
- Before the scheduler charges, **check the actual remaining balance** on the installment. A manual payment may have already covered part or all of it.
- Maintain a **ledger** that records every payment. The ledger is the source of truth for what's owed.
- Write the **`succeeded` status and the notification event together** using the **transactional outbox pattern**. Never update the DB and then publish to Kafka as two separate steps that can half-fail.

### The state machine

Every payment is in **exactly one named state** at any time, and it can only move along allowed transitions.

```
            ┌──────────── failed
            │
initiated ──► pending ──► succeeded   (final)
                 │
                 └──────► unknown ──► (reconcile) ──► succeeded / failed
```

| State | Meaning |
|---|---|
| `initiated` | Record created and key claimed. The bank hasn't been called yet. |
| `pending` | Sent to the bank and waiting for a response. |
| `succeeded` | The bank confirmed the charge. **Final.** It never changes. |
| `failed` | The bank rejected it (e.g. insufficient funds). |
| `unknown` | Timeout or no response. The real status has to be checked with the processor. |

**Rules that make it safe:**

- **Every update is conditional.** For example: "set `pending` **only if** currently `initiated`." If two workers race, exactly one update succeeds and the other gets a condition failure.
- **`succeeded` is terminal.** Nothing moves a payment out of it.
- **Reject early.** A request for an installment that's already `succeeded` or `pending` is rejected **before it ever reaches the bank**.

### Follow-up: Crash recovery

**Scenario:** The bank returns **succeeded**, but the service **crashes before saving** that result.

**My answer:** After restart, look at the failure state and reconcile.

**Feedback from Katelyn:**

1. **The record probably still says `pending`, not `failed`.** The crash happened before any update, so the recovery job has to **sweep stuck `pending` payments**, not only failed ones.
2. **You don't have the bank's result after a crash.** **Ask the processor using the idempotency key** whether the payment succeeded, failed, or was never received. Then update with a **conditional write**. **Never assume** either way.
3. **Keep anything unsettled as `pending` while recovering.** That blocks the customer's retry, since pending requests are rejected. The customer sees **"processing"** until it's settled, then gets notified through the **outbox**.

---

## Question 2: Notification System Design

### Scenario

Every important loan moment triggers a message:

- Payment due in 3 days
- Payment succeeded / payment failed
- Loan approved

**Channels:** email, SMS, push. The channel is chosen **per customer, per message type**.

**Scale:** millions of messages per day, with **spikes on the first of the month**.

**Requirements:**

- No duplicate messages
- No missed critical messages
- Sensible **local send times**
- **Provider failure isolation**, so one provider going down doesn't break everything

### My answer

- When something triggers a message, whatever the channel, the event goes to a **central store**.
- Each channel has a **per-channel state machine** that starts as `initiated`.
- An **idempotency key rejects duplicates**.
- Send through the provider **with retries**.
- On provider failure, **update the state with the failure reason**.

### Feedback from Katelyn

**1. Scheduling is its own concern.**
- A "due in 3 days" reminder **isn't triggered by an event**. Nothing happens three days before the due date.
- A **scheduler creates jobs** with a **send-after timestamp in the customer's local timezone**.
- Use **priority lanes**:
  - **High** for failed-payment alerts
  - **Low** for reminders
  - That way first-of-month reminder spikes never delay urgent alerts.

**2. Use two-level dedup.**
- **Notification level:** the idempotency key goes on the *notification* itself (`loanId + installment + eventType`), so **the same event can't create two notifications**.
- **Delivery level:** each channel gets its **own delivery record** with its own state.
- Sending an email *and* a text is intended. Sending **the same email twice** is the bug.

**3. Exactly-once is impossible with external providers.**
- You can't control whether SendGrid, Twilio or APNs delivered a message they timed out on.
- Aim for **at-least-once delivery plus dedup**.
- **Pass your own message ID to the provider** when it supports one, so the provider dedupes too.
- **A rare duplicate beats a missed failed-payment alert.**

**4. Isolate provider failures.**
- **One queue per channel**, so a slow SMS provider doesn't back up email.
- **Exponential backoff** on retries.
- **Circuit breakers** so you stop hammering a provider that's down.
- A **dead-letter queue (DLQ)** for messages whose retries are exhausted.
- **Channel fallback** for critical alerts. For example, if push fails, send SMS.

---

## Key Takeaways

### The theme I noticed (validated by Katelyn)

Across both questions I kept reaching for the same building blocks:

- a scheduler that creates jobs with timestamps
- an idempotency key built from the business identity (loan / installment / event)
- a state machine to track progress
- at-least-once delivery to external providers
- priority queues for important messages

**Katelyn's take:** the **idempotency key + state machine + at-least-once** spine is the real, reusable pattern across both questions. **Priority queues** are specific to the notifications problem.

**The deeper theme:** *money and messages are both state you can't afford to lose or double-count.*

### Reusable patterns

1. **Idempotency key from business identity.** Build it from what makes the operation unique (`loanId + installmentNumber`, `loanId + installment + eventType`), not from a random request ID. Pass it **downstream to external systems** too.

2. **Atomic claim with a conditional write.** The first write must be a conditional put or unique-constraint insert. "Check, then write" is a race.

3. **Explicit state machine with conditional transitions.** Use named states and allowed transitions only. Every update says "only if currently X." Make success terminal. Racing workers produce exactly one winner.

4. **A timeout is "unknown," not "failed."** Never blind-retry. Ask the external system for the real status using your idempotency key, then update conditionally.

5. **Reconciliation sweeper.** A background job finds records stuck in `pending` or `unknown`, checks the real status, and settles them. Crash recovery is just this job doing its normal work.

6. **Transactional outbox.** Write the state change and the event in the same transaction, and publish from the outbox. Never do dual writes to the DB and the queue.

7. **Ledger as source of truth.** Record every money movement. Check the real remaining balance before charging, not just whether the installment is marked paid.

8. **At-least-once + dedup beats chasing exactly-once.** With external providers, accept rare duplicates and dedupe wherever you can (your side, plus the provider's message ID).

9. **Isolate failure domains.** Use a queue per channel or provider, backoff, circuit breakers, a DLQ, and fallback paths for critical work.

10. **Separate urgent from bulk.** Priority lanes keep predictable spikes (first of the month) from delaying time-critical messages.

### Quick self-check questions

- What happens if two "Pay now" requests arrive 5 ms apart?
- The bank call times out. What state is the payment in, and what do you do next?
- The service crashes right after the bank says succeeded. Walk through recovery.
- A manual payment covered half the installment yesterday. What does the scheduler charge today?
- Why is "send email + SMS" fine but "send email twice" a bug? Where does each dedup happen?
- SMS provider is down for 20 minutes on the 1st of the month. What breaks, and what doesn't?
