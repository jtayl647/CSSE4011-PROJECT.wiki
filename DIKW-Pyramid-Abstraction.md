## DIKW Pyramid with Scenario
Scenario: A farmer has 4 sensor nodes placed in different paddocks (A–D). It is summer and rainfall has been low.

| Layer | What the system provides | Example |
|-------|--------------------------|---------|
| **Data** | Raw sensor readings stored on the blockchain per node per mule visit | Node B: moisture=18%, humidity=41%, timestamp=2026-05-10T08:32 |
| **Information** | Dashboard aggregates readings over time; flags nodes below threshold; calculates how far below trigger level each node is | "Node B is 12% below the configured 30% trigger level. Nodes A, C are within range." |
| **Knowledge** | Dashboard identifies patterns — which paddocks dry out fastest, what time of day readings drop, correlation between humidity and moisture loss rate | "Paddock B consistently reaches critical moisture 2 days after rain stops; schedule mule visits every 48 hrs." |
| **Wisdom** | User combines system output with domain expertise to reconfigure automation triggers per-node and optimise irrigation scheduling across the whole farm | User raises Node B's trigger threshold to 35% and shortens irrigation period based on historical overshoot data |