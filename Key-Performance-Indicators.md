**Hardware**

1)	Produce interpretable readings from humidity, soil moisture and barometric pressure sensors within a Zephyr environment, utilising communication with a sensor for temperature, humidity and pressure, and soil moisture content. Raw sensor values shall be converted into human-readable units (%, °C, hPa) before transmission.

2)	Successfully implement dual Bluetooth central and peripheral functionality on the mobile node, enabling it to act as a central when connecting to sensor nodes during data muling, and as a peripheral when connecting to the base node for data offload and configuration retrieval. Each sensor node shall operate as a BLE peripheral, and the base node as a BLE central.

3)	Successfully read from and write to files stored in the internal flash memory of the mobile and sensor nodes using the LittleFS file system provided by Zephyr. On the mobile node, a separate file shall be maintained per sensor node, storing the most recently collected sensor readings, to be read back and offloaded upon connection to the base node.

4)	Successfully implement a state machine on each sensor node that governs two operating modes: an automatic irrigation state, in which the pump is triggered autonomously when soil moisture content falls below a user-configured threshold for a configurable duration, and a data collection only state, in which no autonomous irrigation is performed. State transitions shall be driven by configuration packets received from the mobile node.

**Software**

1)	Successfully launch a locally hosted Hyperledger Fabric v2.5 blockchain network using Docker Desktop on the PC connected to the base node, with a deployed chaincode capable of accepting and storing sensor data transactions.

2)	Successfully write transactions to the blockchain from the PC, triggered upon receiving sensor data from the base node over USB serial. Each transaction shall contain a timestamp, sensor node identifier, soil moisture content, air humidity, temperature and barometric pressure readings.

3)	Locally host a web dashboard capable of displaying soil moisture content, air humidity, temperature and barometric pressure over time for each sensor node, allowing the user to visualise fluctuations across different areas of their farm. The dashboard shall also provide an irrigation recommendation based on current moisture readings relative to configured thresholds.

4)	Successfully query data packets from the Hyperledger Fabric blockchain to the web dashboard at regular polling intervals, ensuring displayed data reflects the most recently submitted sensor readings without requiring a manual page refresh.
