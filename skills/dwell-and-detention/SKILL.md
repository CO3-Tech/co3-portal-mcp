---
name: dwell-and-detention
description: "Where an asset's time went: how long it stood still, when and where. Use for: how long did the truck wait at the site or dock; where did it stand still; check a detention or waiting-time invoice; why was a stop missed or slow; reconstruct an asset's day; which trucks are at our depot."
metadata:
  tools: get_asset_movement, get_tracking, get_tracking_events, get_tracking_legs, find_assets_at_locations
---

# Dwell and detention

Answers **"how long did it stand still, and where?"** for one asset over a window, or along one
tracking's stops.

Read `reference/co3-rules.md` first.

## Procedure

**An asset over a window** ("how long did PO12345 wait yesterday"):
1. `get_asset_movement` with the plate and `from`/`to` (at most 7 days; default the last 24
   hours). It returns total moving and stopped minutes and every Stopped segment of at least
   `minStoppedMinutes` (default 5) with start, end, duration and where it began.
2. Lower `minStoppedMinutes` only when the user asks about short Stopped segments.

**Along a tracking** ("how long did it wait at stop 2 of ORDER-…", "why was stop 1 missed"):
1. `get_tracking` for the stops: address, planned window, actual arrival and departure, and its
   assets. Time at a stop is its departure minus its arrival, from here only.
2. For where the asset stood before or between stops, `get_tracking_events`: the latest
   Moving and Stopped segments with their durations, 30 by default and at most 200 with `limit`.
   On a long tracking the early ones are cut off; then `get_asset_movement` with the tracking's
   asset over that stretch (any window up to 7 days).
3. `get_tracking_legs` when the question is about the drive between stops: when each leg started
   and ended, and how far it went.
4. Compare: arrival against the window, time at the stop (arrival to departure), and the stopped
   periods before the window. Moving and Stopped are approximate: when one disagrees with the stop's
   arrival and departure (the truck "moving" while `get_tracking` has it at the stop), say both and
   that the arrival and departure are CO3's record of the stop. A leg's start and end can differ
   from them too; time at a stop is always departure minus arrival.

**Assets at the company's locations now** ("which trucks are at the Poznań depot"):
`find_assets_at_locations`, optionally with the location or plate. It needs asset search
enabled in CO3. On `status: not enabled`, say asset search is not part of the company's CO3
setup and their CO3 representative can enable it, and stop. When it finds no asset, say how many
locations were checked (`locationsChecked`) and pass on its note: only the company's own assets and
those of carriers that gave it the "Predefined locations" consent are counted, so this is not a fault.

## Reading the result

- A Stopped segment has a **start position**, not an address. Along a tracking, CO3 links an
  arrival and departure to a planned stop; Stopped segments do not. Say which you are
  giving.
- Stopped minutes are the asset standing still. They are not loading, queuing or a break;
  the data cannot tell those apart.
- A window with no movement at all is one long Stopped segment. Say the asset did not move, not "X
  hours of waiting".
- No movement data in a window means CO3 received none. Do not report zero waiting.

## Output

```
PO12345 — 16 Nov, 06:00–18:00 (CET)
Moving 6 h 10 min · stopped 5 h 50 min

Stopped 5 min or more:
  07:42–09:58  2 h 16 min   started at 52.401, 16.925
  12:10–12:55  45 min       started at 52.229, 21.012
```

Along a tracking:

```
Stop 2 Poznań — window 08:00–10:00
  Arrived 09:41 (in the window) · left 12:03 · 2 h 22 min at the stop
```

Times are local where the asset was, labelled with the zone once; say UTC when the place is
unclear.

## Hard rules

- Never call a period "detention". Detention is a contract term with a free period and a
  rate. Report the standing time; the user applies their contract.
- Never say why the asset stood still. A late start, a long Stopped segment or a slow drive is an
  observation; at most say it is "consistent with" something.
- Do not compare drivers or assets on standing time. A long wait is usually the site's, and
  the data cannot tell.
- Do not name a customer or site from coordinates. Give the coordinates or CO3's stop name.

## What this skill cannot answer

- **Whether the wait was agreed or billable.** A booked slot and a delay look the same.
- **Fleet-wide rankings** ("which truck waited longest last week"). Movement is read one asset
  at a time.
- **Fuel burned while standing.** Hand over to trip-efficiency.
- **Driving time against the regulations.** Hand over to driver-hours-check.
