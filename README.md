# International Freight Forwarding – Operations, Control Tower & Decision Simulation

By Mohan Ekanathan

An interactive, browser-based operations, control tower and decision simulation of one month of door-to-door international freight into India, Tamil Nadu (courier, air, LCL, FCL and DG/bulk cargo), arriving through Chennai Port, Kamarajar Port (Ennore), V.O.C. Port (Thoothukudi) and Chennai Airport. Orders flow through Shipment Planning, Coordination, Transit, Port Terminal, Customs Clearance and Delivery, with live control-tower alerts, bottleneck detection and KPIs (order-to-POD time, on-time %, freight spend).

**Live demo:** https://mogunhan-cyber.github.io/iff-simulator/

## How to use
1. Set the monthly shipment plan, planning days, transit days and SLA targets per cargo type.
2. Set resources in the IFF Control Tower Panel (planners, coordinators, customs agents, trucks, document error rate, delay policy, forwarder allocation rule).
3. Click **Start monthly cycle** and watch the flow. Use Pause, Step 1 day, speed presets and **Customs disruption** to test scenarios. **Reset** returns the page to its starting state.

## Exception Management (operational control)
A collapsible module with an exception dashboard, a register covering 15 freight exception categories (booking rejection, vessel rollover, flight cancellation, port congestion, customs hold, document errors, DG and OOG issues, damage, missed transshipment, delivery failure, demurrage and detention, storage, delays and route disruption) and an 8-step workflow from detection to closure. Exceptions change the shipment's ETA, cost and SLA, and exceptions logged against live shipments feed the simulator's KPIs. Sample scenarios and a Rotterdam → Chennai (DAP) customs-hold demo are included.

## Incoterms & Responsibility Matrix (commercial control)
All 11 Incoterms 2020 rules with a responsibility matrix (arranges, pays, bears risk, legally obliged, executes) across seller, buyer, freight forwarder, carrier, customs broker, transport contractor and insurer; risk-transfer summary; indicative cost allocation with contract overrides; guidance and common-mistake warnings. Indicative only, based on ICC Incoterms® 2020; the sales contract always prevails. Incoterms is a trademark of the International Chamber of Commerce.

All times, costs, probabilities, shipments and parties are illustrative or fictitious and do not represent any company's actual data.

## Running locally
It is a single self-contained `index.html` with no dependencies — open it in any modern browser.

## Copyright
© 2026 Mohan Ekanathan. All rights reserved. No part of this simulator may be copied, reproduced, distributed or used commercially without prior written permission.

[Connect on LinkedIn](https://www.linkedin.com/in/mohanekanathan/)
