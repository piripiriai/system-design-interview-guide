# System design interview guide

Practice two designs with opposite priorities. A seat reservation has to reject conflicting writes. A dashboard can often show slightly older results. Start by asking which mistakes a user can tolerate.

## A 35-minute whiteboard plan

| Time | Deliverable |
| --- | --- |
| 0–5 min | One user action, a success condition and a failure you must prevent |
| 5–10 min | Rough traffic estimate, peak assumptions and data ownership |
| 10–20 min | Draw the main path and trace a single request |
| 20–30 min | Introduce a timeout or concurrent request and defend your recovery plan |
| 30–35 min | Name one cost, one metric and the first change you would make at ten times the load |

## Case A · Reserve the last seat

**Prompt** — A theater opens 500 seats to 12,000 people in one minute. A buyer gets five minutes to pay. Prevent double bookings.

**Size the problem.** One attempt per person gives an average of 200 requests per second over the minute. Ask about bursts. Many requests may compete for the very same seat.

| Buyer | → Reservation service | → Seat database |
| --- | --- | --- |
| Choose a seat | Check request ID and ask for a hold | Atomically mark an available seat held with an owner and expiry |
| Pay | Send the hold reference to the payment provider | Confirm only if the hold still belongs to this buyer and is valid |
| Retry after a timeout | Look up the original operation | Return the recorded outcome |

**Walk through a race.** Ari and Bo see seat 12 as available. Ari's conditional update wins. Bo's update affects no seats, so Bo sees a refreshed map. The map can be slightly stale because the database decides who owns the hold.

**Twist** — A payment arrives after expiry and the seat has a new owner. Preserve the new hold. Record the late payment for reconciliation and initiate a reversal if appropriate. Make duplicate payment notifications safe to process.

**Test** — Send simultaneous requests for seat 12, then replay the successful payment event. Expect one confirmed owner and a single recorded payment outcome. Monitor conflicting holds, expired payments and unresolved charges.

## Case B · Show yesterday's order totals

**Prompt** — 2,000 stores each produce 500 orders per day. Managers want a fast daily report. Updates may lag by 15 minutes.

> Order events → Durable queue → Aggregation worker → Daily totals → Reporting screen
>
> Original order records → Reconciliation job → Corrected daily totals

That is one million orders per day, about 12 per second on average. Ask about the busiest hour. A daily batch alone would miss the freshness target.

- Define a reporting day using each store's time zone. Decide whether refunds amend the sale date or appear on the refund date.
- Group by store, date and currency. Process a repeated event once. Commit the processed event marker and total change together.
- Show the last successful update. If processing stalls, flag the delay and retain the last known total.
- Compare a sample of totals with original records. Recompute a day if a late correction changes the result.

**Twist** — A manager sees a total from 45 minutes ago. Trace the newest event at each stage. Check the age of the oldest unprocessed event before adding workers.

## Debrief

Draw a box around the authority for each decision. Explain why an old seat map can be tolerable, why an old ownership check is dangerous and how a report tells its reader that data is incomplete. Try the [partner exercise](https://github.com/piripiriai/mock-interview-kit) next.

Try explaining the trade-off in 90 seconds. Pick a follow-up from the [interview question bank](https://github.com/piripiriai/interview-questions) or browse the [PiriPiri AI](https://piripiriai.com/) [practice library](https://piripiriai.github.io/).
