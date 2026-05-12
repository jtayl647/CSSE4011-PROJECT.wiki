## Components
**Sensor Node —** Collects soil moisture, temperature, humidity and pressure readings at each paddock location and controls the irrigation pump.

**Mobile Node —** Carried by the farmer to mule configuration and sensor data between the sensor nodes and the base.

**Base Node —** Receives collected data from the mobile node and uploads it to the blockchain.

**Blockchain —** Stores all sensor data securely using Hyperledger Fabric.

**Web Dashboard —** Pulls data from the blockchain and displays readings and irrigation recommendations to the farmer.

## Block Diagrams
**Overview Block Diagram**

This block diagram describes the system. **Note:** more sensors can be added. 

![System Overview Diagram](https://github.com/jtayl647/CSSE4011-PROJECT/blob/main/images/Overview%20Block.png)

**Sensor Node Block Diagram**

This block diagram describes a sensor node. **Note:** this block diagrams assumes the system has a power source. 

![Sensor Node Block Diagram](https://github.com/jtayl647/CSSE4011-PROJECT/blob/main/images/Sensor%20Node%20Block.png)