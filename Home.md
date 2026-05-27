**Group Name:** White-Trash

**Members:** Jaimee Taylor and Lleyton Peterson

## Project Description
This project aims to produce a small-scale representation of an integrated irrigation system to be used by crop farmers. Crop farming requires an in depth knowledge of what conditions particular parts of a farm are operating under, in order to cater to the needs of different crops in different areas. Having a system which records information pertinent to optimal growth conditions assists farmers in making informed decisions about when, or if, they should be irrigating, and what levels of water they should be using. This product aims to satisfy the needs of the user based upon a balanced three-pronged approach. Via a data-muling approach, the user will be able to travel to different areas on their farm in order to collect soil moisture content, temperature, pressure, and humidity readings. Having collected the data from different areas of their farm, the user is able to travel back to a central base, onto which they can transfer their collected data. Upon transfer from the mobile node, the central base will upload the data to the blockchain in order to ensure user security. In order to display the data collected from the nodes in a useful format, an accompanying web dashboard shall pull the stored data from the blockchain in order to manufacture figures for the user. Finally, the user shall also be able to configure automation for their irrigation system. The user shall be able to toggle automation, where if a certain moisture content level is reached in an area, the irrigation system shall turn on. The “trigger” moisture level and length of irrigation time shall be configurable by the user. Users can add or delete sensor nodes at the base, nodes can be configured separately.

## Project Scenario 
A usage senario outlined.

**Data Muling**

Mobile Node Configuration

Before the user sets out to collect data from their node locations, the user shall configure the automation settings for each sensor node via the base node. Through a shell connected to the base node, the user shall specify whether automated irrigation is desired, the trigger moisture level, and the irrigation period for all or individual nodes. Upon the mobile node connecting to the base, these configuration settings shall be transmitted to the mobile node as an NUS Bluetooth data packet, to be stored in the Mobile Node's flash memory ready for delivery.

Mobile - Sensor Muling Transactions

Upon travelling to a particular node, once in acceptable broadcasting range for NUS Bluetooth, the mobile node carried by the user and the sensor node shall begin communicating with each other. The mobile node shall transmit the stored configuration packet to the sensor node, applying the automation settings configured at the base node. The sensor node shall convey to the mobile node all necessary sensor readings for that instant in time. Upon receiving that information, the mobile node shall store the readings in memory for that particular node. Subsequent Sensor Nodes may then be visited by the user.

Mobile – Base Transactions

Upon returning to the central base node, once a Bluetooth NUS connection is formed between the base and mobile node, the Mobile Node's stored sensor readings from memory for each node are immediately broadcast from the mobile to the base. Simultaneously, the base transmits any updated configuration settings for the sensor nodes to the mobile node, ready for the next muling trip. Upon receiving the sensor data from the mobile, the base node uploads the information for each sensor node to the blockchain for secure data storage.

**Irrigation Automation**

Pump Automation

A pump shall be attached to each sensor node. For the purpose of testing, this will be represented by a buzzer. Via the configurable settings sent from the base, if in automation mode, the sensor node will activate the pump when the measured soil moisture content falls below the user-specified trigger level. The pump shall run for the configured irrigation period before automatically switching off.

**Data Interpretation**

Web Dashboard

Accompanying the hardware elements of the design, the project will also include a web dashboard. At regular intervals, the web dashboard shall request data from the blockchain pertaining to each sensor node. Based upon the received data, the web dashboard shall describe, in human-readable figures, necessary sensor readings for different areas of the user's farm over recent history. The dashboard shall also indicate whether crops require watering and how much water may be needed, informing the user's decisions regarding automation configuration for their irrigation system. Configuration changes made through the dashboard shall be pushed to the base node, ready for delivery to sensor nodes on the next mobile visit.



## Equipment Required
- Up to 5x Seeduino Xiao nrf52840 devices
- 1x PC
- 3x Capacitative soil moisture sensors (v2.0)
- 3x Buzzers (pump simulation)
- 3x SHT30 QMP6988 integrated pressure, temperature and humidity I2C sensor
- 3x USBC attachable power sources

## Table of Contents
1. [System Overview and Block Diagrams](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/System-Overview-(Block-Diagrams))
2. [Key Performance Indicators](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Key-Performance-Indicators)
3. [Sensor Integration](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Sensor-Integration)
4. [System Communication](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/System-Communication)
5. [Algorithms Schemes](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Algorithms-Schemes)
6. [DIKW Pyramid Abstraction](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/DIKW-Pyramid-Abstraction)
7. [Actuator Integration](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Actuator-Integration)
8. [Member Roles and GANTT Chart](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Member-Roles-and-GANTT-Chart)
9. [Zephyr RTOS Advanced Libraries or Advanced Kernel Features](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Zephyr-RTOS-Advanced-Libraries-or-Advanced-Kernel-Features)
10. [Usage Instructions](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Usage-Instructions)


