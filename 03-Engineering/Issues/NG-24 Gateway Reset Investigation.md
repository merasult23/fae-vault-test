---
id: ISSUE-001
type: issue
status: investigating
synthetic: true
customer: "[[02-Customers/Northbridge Controls]]"
project: "[[03-Engineering/Projects/NG-24 Industrial Sensor Gateway]]"
source: "[[Archive/Customers/Northbridge Controls/2026-12-15]]"
updated: 2026-12-15
---

# NG-24 Gateway Reset Investigation

## Observations
- [explicit | customer-reported] Two prototype boards reset when a nearby motor starts ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).
- [explicit | customer-reported] The reset was observed at the customer site but not on the laboratory bench ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).
- [explicit | customer-reported] Maya measured the 3.3 V rail dipping to approximately 2.85 V during one motor-start event ([[Archive/Customers/Northbridge Controls/2026-12-15]], 2026-12-15).
- [explicit | customer-reported] The MCU reset-cause register showed a brownout flag on one event ([[Archive/Customers/Northbridge Controls/2026-12-15]], 2026-12-15).
- [explicit | customer-reported] The screenshot was provided but probe grounding, bandwidth limit, timing accuracy and instrument settings were not documented ([[Archive/Customers/Northbridge Controls/2026-12-15]], 2026-12-15).
- [explicit | customer-reported] Two other reset events were not captured ([[Archive/Customers/Northbridge Controls/2026-12-15]], 2026-12-15).
- [explicit | customer-reported] Maya says the reset mechanism is not confirmed and has not provided register dumps, MCU model, threshold settings or firmware logs ([[Archive/Customers/Northbridge Controls/2026-12-15]], 2026-12-15).

## Hypotheses
- [explicit | customer-reported] Maya suspects supply dip or conducted EMI as possible causes ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).
- [explicit | customer-reported] A rail dip and brownout flag are consistent with a power disturbance but do not establish the root cause; EMI and reset-pin coupling remain unexcluded ([[Archive/Customers/Northbridge Controls/2026-12-15]], 2026-12-15).
- [inference | customer-reported] Possible causes may include input droop, regulator transient response, reset-pin coupling or firmware watchdog behavior ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08; rationale: these are the source-listed unresolved possibilities).
- [inference | colleague-reported] Pilot timing could slip if the reset issue remains unresolved, according to Sean's interpretation rather than a customer-confirmed risk ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).

## Evidence and tests
- One screenshot recorded an approximately 2.85 V dip on the 3.3 V rail during a motor-start event, with measurement setup details undocumented.
- One MCU brownout flag was reported but register dumps, MCU model, threshold settings and firmware logs were not provided.
- EMI and reset-pin coupling remain unexcluded.
- Two other reset events were not captured.

## Unresolved questions
- Is the failure caused by input droop, regulator transient response, reset-pin coupling or firmware watchdog behavior?
- What is the buck regulator part number and footprint?
- What are the reset threshold and reset-cause behavior?
- What evidence distinguishes a brownout reset from EMI-induced reset behavior?

## Verified conclusions
- No technical root cause has been verified.

## Next actions
- [x] [follow-up] Send Sean a generic checklist for capturing supply rail transients | Sean | due 2026-12-11 | [[Archive/Customers/Northbridge Controls/2026-12-15]]
- [ ] [commitment] Request measured digital and analog load data from Maya's team | Maya Patel | due 2027-01-08 | [[Archive/Customers/Northbridge Controls/2026-12-15]]
- [ ] [suggested] Ask whether the voltage dip preceded the reset, whether input voltage dipped, whether the MCU brownout threshold applied, and whether reset-pin or watchdog activity was recorded | owner unresolved | no due date | [[Archive/Customers/Northbridge Controls/2026-12-15]]
- [ ] [follow-up] Share the rail waveform, power-tree schematic or reset log subject to customer internal approval | Maya Patel | owner unresolved | [[Archive/Customers/Northbridge Controls/2026-12-08]]

## Sources
- [[Archive/Customers/Northbridge Controls/2026-12-08]]
- [[Archive/Customers/Northbridge Controls/2026-12-15]]
