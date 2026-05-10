## DIKW Pyramid
Scenario: A farmer has 4 sensor nodes placed in different paddocks (A–D). It is summer and rainfall has been low.

| Layer | System Role | Example |
|-------|-------------|---------|
| **Wisdom** | Farmer reconfigures thresholds based on patterns | Raises Node B trigger to 35% after observing overshoot |
| **Knowledge** | Dashboard identifies drying patterns across paddocks | Paddock B reaches critical moisture 48hrs after rain |
| **Information** | Dashboard flags nodes below threshold, calculates deficit | Node B is 12% below 30% trigger level |
| **Data** | Raw blockchain records per node per mule visit | `{node: B, moisture: 18%, humidity: 41%, ts: ...}` |