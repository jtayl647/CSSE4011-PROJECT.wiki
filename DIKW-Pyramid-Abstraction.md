## DIKW Pyramid with Scenario
Scenario: A farmer has 4 sensor nodes placed in different paddocks (A–D). It is summer and rainfall has been low.

| Layer | What the system does | Example |
|-------|----------------------|---------|
| **Data** | Once the user returns to base, the mobile offloads collected readings and the base uploads them to the blockchain | Node B: moisture=18%, humidity=41%, timestamp=2026-05-10T08:32 |
| **Information** | The dashboard pulls the stored data from the blockchain and highlights which nodes are below the irrigation trigger level | Node B is sitting 12% below the 30% trigger. Nodes A and C are fine. |
| **Knowledge** | Trends across nodes become visible — some paddocks dry out faster than others, and the dashboard can flag this | Paddock B tends to hit critical moisture around 2 days after rain. Worth muling there more often. |
| **Wisdom** | The farmer uses what the system shows them to adjust their automation settings and mule schedule per paddock | After seeing Node B consistently overshoot, the farmer bumps its trigger to 35% and cuts the irrigation run time. |