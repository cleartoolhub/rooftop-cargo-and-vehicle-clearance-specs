# Rooftop Cargo, Crossbar & Vehicle Clearance Specs Dataset

Normalized roof-rack geometry covering **72 vehicles**, **20 crossbar systems**, and **108 rooftop boxes, kayaks, bikes & cargo SKUs** with front hatch-clearance specs and dynamic/static OEM load limits.

> **Interactive Simulator:** Open **[RackClearance](https://rack.cleartoolhub.com)** to test side-by-side roof box + bike fit, rear liftgate swing clearance, and 7-foot garage door clearance live.

## Files

| File | Records | Description |
| --- | ---: | --- |
| `data/vehicles.{json,csv}` | 72 | Roofline heights, roof types, crossbar spreads, hatch clearance & OEM limits |
| `data/crossbar-systems.{json,csv}` | 20 | Bar lengths, usable widths, tower stack heights, and load ratings |
| `data/gear-skus.{json,csv}` | 108 | External dimensions, added height, required front clearance, and weights |

## Sample Preview (Vehicles)

| Make | Model | Height (in) | Roof Type | Dynamic Limit (lb) |
| --- | --- | --- | --- | --- |
| Subaru | Outback | 66.1 | raised_rails | 150 |
| Subaru | Outback Wilderness | 66.9 | raised_rails | 220 |
| Subaru | Crosstrek | 62.8 | raised_rails | 176 |
| Subaru | Crosstrek Wilderness | 63.6 | raised_rails | 176 |
| Subaru | Forester | 68.1 | raised_rails | 176 |
| Subaru | Forester Wilderness | 68.9 | raised_rails | 220 |
| Subaru | Ascent | 71.6 | raised_rails | 176 |
| Toyota | RAV4 (OEM Crossbars) | 67 | flush_rails | 100 |

## Validation

```bash
npm test
```

## Links & License

- **Live Simulator:** [https://rack.cleartoolhub.com](https://rack.cleartoolhub.com)
- **Studio Hub:** [https://cleartoolhub.com](https://cleartoolhub.com)
- **License:** `CC-BY-4.0` (data) / `MIT` (validation script)
