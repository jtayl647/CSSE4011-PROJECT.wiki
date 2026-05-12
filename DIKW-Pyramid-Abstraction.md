### Definition
The **DIKW Pyramid** is a hierarchical model that describes how raw facts are progressively transformed into meaningful and actionable understanding. At the base, Data represents unprocessed, uncontextualised measurements — numbers with no inherent meaning on their own. Information is produced when data is given context, allowing comparisons and thresholds to be applied. Knowledge emerges when patterns and trends across information are identified over time, enabling prediction and explanation. At the apex, Wisdom is the application of that knowledge to make informed, considered decisions that improve outcomes.

In the context of this irrigation system, the four layers map directly onto the pipeline from raw sensor reading to farmer decision-making, as illustrated in the scenario below.

### DIKW and Scenario
Scenario: A farmer has 4 sensor nodes placed in different paddocks (A–D). It is summer and rainfall has been low.

| Layer | What the system does | Example |
|-------|----------------------|---------|
| **Data** | Once the user returns to base, the mobile offloads collected readings and the base uploads them to the blockchain | Node B: moisture=18%, temperature=25 (degrees), pressure=1.01325 bar, humidity=41%, timestamp=2026-05-10T08:32 |
| **Information** | The dashboard pulls the stored data from the blockchain and highlights which nodes are below the irrigation trigger level | Node B moisture level is sitting 12% below the 30% trigger. Nodes A and C are fine. |
| **Knowledge** | Trends across nodes become visible — some paddocks dry out faster than others, and the dashboard can flag this | Paddock B tends to hit critical moisture around 2 days after rain. Worth muling there more often. |
| **Wisdom** | The farmer uses what the system shows them to adjust their automation settings and mule schedule per paddock | After seeing Node B consistently overshoot, the farmer bumps its trigger to 35% and cuts the irrigation run time. |