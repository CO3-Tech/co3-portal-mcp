---
name: trip-efficiency
description: "How much fuel a truck burned and its consumption in l/100 km over a window, or per leg of a tracking. Use for: fuel used; fuel on a tracking, order or shipment; consumption or fuel economy; how far did it drive; is this truck thirsty; compare fuel across periods. Gives no CO₂: for carbon use emissions-report."
metadata:
  tools: get_asset_fuel, get_asset_movement, get_tracking_legs, get_tracking_distance, get_asset_advanced_data
---

# Trip efficiency

Answers **"how much fuel did it use, and how far did it go?"** for one asset over a window,
from its engine's counters as CO3 received them.

Read `reference/co3-rules.md` first.

## Procedure

1. `get_asset_fuel` with the plate and `from`/`to` (at most 7 days; default the last 24
   hours). It returns `fuelUsedLitres`, `distanceKm`, `litresPer100Km` and
   `stoppedPercentOfWindow`, and may add `consumptionNote` or `counterRestarts`.
2. **Comparing periods:** one call per period, the same length each. Longer than 7 days: split
   it and say so.
3. **"How far did it drive on tracking ORDER-…?":** `get_tracking_legs`. Give each leg's
   `distanceKm` with its `distanceSource`: the asset's mileage, or a routed estimate (say "estimated"). A leg
   without a distance has none in CO3; never fill it from positions. A total is the sum of the
   legs: call it that, and say "estimated" when any leg in it is a routed estimate. For an ended tracking,
   `get_tracking_distance` may have `drivenKm`, CO3's own driven figure; give that one when it
   is there.
4. **"How much fuel did it use on tracking ORDER-…?":** `get_tracking_legs`. Give each leg's
   `consumption` (the portal's Consumption: energy source and amount, in litres for diesel; other
   energy comes without a unit). A leg without it has none in CO3. CO3 gives no fuel total for a tracking: a sum
   of the legs is your own calculation, so say so.
5. **"Where did it stand still?":** `get_asset_movement` for the Stopped segments in the same window. The
   fuel counters cannot attribute litres to a Stopped segment, and the tools do not say whether the engine
   ran while it stood.

## Reading the result

- **Use the figures as given.** Do not recompute l/100 km from positions.
- **Always state the stopped share,** and that it is approximate: it comes from the movement
  periods, the litres and km from the engine's counters. Consumption is fuel over distance. Standing with the
  engine running burns fuel and adds no kilometres, so a high stopped share can raise l/100 km
  for a reason unrelated to driving. These figures do not say whether the engine ran: present it as a
  possibility, or read the Ignition periods in the asset's Advanced data (`get_asset_advanced_data`)
  before saying it did.
- **`consumptionNote`:** relay it with the figures. A short distance or no odometer means no
  l/100 km: give the litres (and km) and say why. An unusual l/100 km goes with its note, never
  alone.
- **`counterRestarts`:** say a counter restarted at that time; the use across that moment is
  not counted.
- **No figure, with a note:** relay the note's reason (no fuel counter, counters that do not
  match the route or do not move plausibly, too many positions). Each means fuel use is not
  known. It is never zero, and never estimated. Suggest a shorter window only where the note
  says so.
- Only permanently monitored trucks with detailed telemetry have counters.

## Output

```
PO12345 — 10–16 Nov (7 days)
  412 L over 1,287 km → 32.0 l/100 km
  Stopped 38% of the window. If the engine ran while it stood, that raises l/100 km;
  CO3's figures do not show whether it did.
```

## Hard rules

- Never convert fuel into CO₂, with any factor. For carbon, hand over to emissions-report.
- Never compare drivers on consumption. Load, route, weather and waiting differ, and the data
  does not separate them.
- Never fill a missing figure with an estimate.

## What this skill cannot answer

- **CO₂.** See emissions-report.
- **Fuel per stop.** The counters give a window total; for a tracking, CO3 gives fuel per leg.
- **Refuelling events or tank level** from these figures: they give fuel used, not tank contents. The
  asset's Advanced data shows the Fuel level readings (`get_asset_advanced_data`).
- **Assets without detailed telemetry,** and trailers.
