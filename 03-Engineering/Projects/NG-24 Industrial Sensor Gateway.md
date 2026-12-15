---
id: PROJ-001
status: unknown
synthetic: true
customer: "[[02-Customers/Northbridge Controls]]"
source: "[[Archive/Customers/Northbridge Controls/2026-12-15]]"
updated: 2026-12-15
---
# NG-24 Industrial Sensor Gateway

## Application and design context
- [explicit | customer-reported] NG-24 is a battery-backed industrial sensor gateway for warehouse monitoring ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).
- [explicit | customer-reported] The gateway uses a nominal 24 V industrial input and a 3.3 V digital rail ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).

## Requirements and constraints
- ~~[explicit | customer-reported] Peak digital load is estimated at 420 mA but remains to be measured ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08)~~
- [explicit | customer-reported] Maya estimates peak digital current at 510 mA from an early load calculation, not a measurement ([[Archive/Customers/Northbridge Controls/2026-12-15]], 2026-12-15).
- [explicit | customer-reported] The previous 420 mA estimate is superseded for planning purposes only ([[Archive/Customers/Northbridge Controls/2026-12-15]], 2026-12-15).
- ~~[explicit | customer-reported] An LDO is being considered for a noise-sensitive analogue sensor rail, but target voltage and load current are unconfirmed ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08)~~
- [explicit | customer-reported] The analog rail is provisionally 3.0 V at 35 mA and subject to validation ([[Archive/Customers/Northbridge Controls/2026-12-15]], 2026-12-15).
- [explicit | customer-reported] A second wireless-module source is under consideration because lead time has been unpredictable ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).
- [explicit | customer-reported] The annual volume estimate is 1,500 units if the pilot succeeds; Oliver described this as planning information, not a purchase forecast ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).

## Components
- [explicit | customer-reported] The prototype currently uses an unnamed buck regulator; no part number was provided ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).
- [explicit | customer-reported] The wireless module is sourced from a fictional placeholder, Supplier A ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).
- [explicit | customer-reported] No manufacturer or device was selected for the possible analogue LDO ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).

## Issues and opportunities
- [[03-Engineering/Issues/NG-24 Gateway Reset Investigation]]
- [[04-Opportunities/Northbridge Controls NG-24 Technical Review]]

## Milestones
- [explicit | customer-reported] Pilot is planned for March 2027 ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).
- [explicit | customer-reported] Pilot remains targeted for March 2027 and a schedule review is planned for January ([[Archive/Customers/Northbridge Controls/2026-12-15]], 2026-12-15).
- [explicit | customer-reported] Production is targeted for September 2027 ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).
- [explicit | customer-reported] The pilot and production dates are customer estimates, not commitments ([[Archive/Customers/Northbridge Controls/2026-12-08]], 2026-12-08).

## Sources
- [[Archive/Customers/Northbridge Controls/2026-12-08]]
- [[Archive/Customers/Northbridge Controls/2026-12-15]]
