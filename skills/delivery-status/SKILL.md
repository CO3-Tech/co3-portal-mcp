---
name: delivery-status
description: "Where a delivery is and whether it will be late. Use for: where is my load or tracking; has it arrived; is it late; when will it get there; ETA; missed window; which deliveries are late today; which trackings need attention or have no plate; daily counts. Not for temperature (cold-chain-check, cold-chain-journey), driver hours (driver-hours-check) or why a stop took long (dwell-and-detention)."
metadata:
  tools: search_trackings, get_tracking, get_tracking_eta, investigate_tracking, count_trackings
---

# Delivery status

Answers **"where is it and will it be late?"** for the company's trackings in CO3.

Read `reference/co3-rules.md` first.

## Procedure

**One tracking the user names** (a reference such as `ORDER-2024…`):

1. `investigate_tracking`. It returns in one call the details (stops with actual arrival and
   departure, last positions while ongoing), the latest Moving and Stopped segments and CO3's
   ETA. Use it before calling the single tools. Where it is and whether it is late come from the
   details and the ETA; the periods only add how it got there.
2. If the user asks only when it will arrive, `get_tracking_eta` is enough. Whether it has
   arrived is in `get_tracking`.

**A tracking the user describes but does not name** ("the Warsaw delivery", "the one with
PO12345"): `search_trackings` with what they gave (name, reference, carrier, licence plate,
dates). One match: continue as above. Several: list them (reference, first and last stop,
planned times) and ask which.

**"Which deliveries are late today?"**

1. `search_trackings` with `statuses: ["ongoing"]`: under way now, whenever they started. Add
   start dates only when the user means trips starting today. Narrow by carrier, licence plate
   or name if the user gave one.
2. Check at most **10** of them. For each, use `get_tracking`, which gives every stop's planned
   window, actual arrival and CO3's punctuality, and also `get_tracking_eta` when the company is
   the tracking's shipper.
3. Say how many matched and how many were not checked, and offer to narrow by carrier, licence
   plate or name.
4. Report the late ones first: a stop with no arrival after its window ended, a stop CO3 marks
   late, or an ETA after the window's end.

**"Which trackings need attention?"** (the portal's Needs attention: a plate, carrier or stop
problem the company can fix, or an AI plate suggestion to decide): `search_trackings` with
`needsAttention: "all"`, or one kind when the user names it. "How many?": `count_trackings`,
its `now.needsAttention`. **"Which plate did the AI propose?"**: `search_trackings` with
`needsAttention: "license_plate_suggestion"`, then each tracking's `pendingPlateSuggestion`: a
suggestion waiting for the shipper's decision in the portal, not the tracking's asset, so never use it
for a position, ETA or temperature. `assetsAddedByAi` are plates the AI already put on it. Only the
shipper sees either; their absence for a carrier is not "none". "How many suggestions wait for me?":
`count_trackings`, its `now.licensePlateSuggestionsToReview` (null: suggestions are off and none
waits; absent: CO3 does not report it here, so give no number).
**"How many trackings on a day?"**: `count_trackings`, its `perDay`: trackings by the UTC day of their
planned start, each in its state now. `total` includes cancelled ones: give the states, never `total`
as deliveries. The portal Home chart "Completed trackings traceability" counts completed trackings on
their planned end day, so it can show other numbers; "Trackings activity" shows these.
**"Which have no plate?"**: `search_trackings` with `missingPlate: true` and
`statuses: ["scheduled", "ongoing"]`, unless the user asks about past trips.

## Reading the result

- **Stops reached.** Whether and when a stop was reached is its `arrivedAt` and `departedAt` in
  `get_tracking` (also in `investigate_tracking`'s details). A stop with no `arrivedAt` after its
  `plannedTo` leads the answer: say no arrival was recorded by the end of its window.
- **Where it is now.** `lastPositions` in the details, only while the tracking is ongoing: give
  the position with its `time`, and say when `stale` (older than an hour) that it is the last
  one CO3 received, not where the truck is now.
- **Stops ahead.** The ETA lists only stops still ahead. Each carries CO3's `eta`, or a `reason`
  when there is none (the reason `not tracked`: no asset CO3 can follow). A stop whose *status* is
  `not tracked` is one where CO3 expects no arrival (a waypoint, for example): it has neither, and
  never report it as late or missing an arrival.
- **The ETA.** `eta` is CO3's arrival time. `remainingDrivingMinutes` and `remainingDistanceKm`
  are what is left to that stop. Compare `eta` with `plannedFrom`/`plannedTo`: after
  `plannedTo` is late; inside the window is on time.
- **`calculatedAt`** is when CO3 computed it. Always say it. CO3 recalculates on its own
  schedule, so asking again does not refresh it.
- **`driver`** on a stop means the ETA accounts for the driver's remaining drive time and
  planned breaks. Say so once when the ETA looks long for the distance, because it explains why.
- **No stop ahead** (a finished tracking) means no ETA. That is normal, not a problem.
- **"CO3 shows the ETA only to the tracking's shipper"**: say so, and give what the company can
  see from `get_tracking`: stops, actual arrivals, punctuality and the last position with its
  time. Do not say when it will arrive or whether it will be late: whatever you say about it reads
  as CO3's.
- **Punctuality** from `get_tracking` is CO3's verdict for each visited stop. Report it as
  CO3's.

## Output

```
ORDER-2024… — running late

Stop 1 Wrocław: no arrival recorded; the window 08:00–10:00 has passed.

Next, stop 2 Poznań
   ETA         tomorrow 07:20 (window 06:00–08:00)
   Remaining   738 km, about 9 h 30 min of driving
   Asset       PO12345 (PL)
Then stop 3 Berlin, ETA tomorrow 13:05 (window 12:00–16:00)
   ETA calculated 6 minutes ago; it includes the driver's required breaks.
```

For a healthy tracking, one line per stop is enough. For "late today", a short table:
reference, next stop, ETA or arrival against the window, and how late.

## Hard rules

- A stop with no arrival after its window is the headline. The ETA comes second.
- Never present an ETA as live. Say "ETA …, calculated … ago".
- Never print UUIDs. Name assets by licence plate.
- A tracking that is not found: "I can't find a tracking with that reference in this company in
  CO3". Never "your delivery is missing".

## What this skill cannot answer

- **Why a stop was missed.** The data gives the fact, not the cause. Hand over to
  dwell-and-detention, which shows where the asset stood still before the window.
- **An ETA for a carrier.** CO3 shows it to the shipper only; the carrier gets actual arrivals
  and punctuality.
- **Checking more than 10 trackings in one answer.** Narrow the search or go in batches.
- **Searching by stop or customer.** The tracking search takes a name, reference, carrier,
  licence plate, status and dates.
