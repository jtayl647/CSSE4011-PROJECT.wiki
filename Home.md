**Group Name:** White-Trash

**Members:** Jaimee Taylor and Lleyton Peterson

## Project Description
This project aims to produce a small-scale representation of an integrated irrigation system to be used by crop farmers. This product aims to satisfy the needs of the user based upon a balanced three-pronged approach. Via a data-muling approach, the user will be able to travel to different areas on their farm in order to collect soil moisture content readings and humidity readings. Having collected the data from different areas of their farm, the user is able to travel back to a central base, onto which they can transfer their collected data. Upon transfer from the mobile node, the central base will upload the data to the blockchain in order to ensure user security. In order to display the data collected from the nodes in a useful format, an accompanying web dashboard shall pull the stored data from the blockchain in order to manufacture figures for the user. Finally, the user shall also be able to configure automation for their irrigation system. The user shall be able to toggle automation, where if a certain moisture content level is reached in an area, the irrigation system shall turn on. The “trigger” moisture level and length of irrigation time shall be configurable by the user.

## Project Senario 
A usage senario outlined.

**Data Muling**

Mobile Node Configuration

Before choosing to collect data from their node locations, via the base node, the user shall configure the mobile node to transmit an NUS Bluetooth data packet telling all, or singular nodes whether automated irrigation is desired. Within that data packet, configurable settings for the trigger moisture level and irrigation period for all or singular nodes shall also be present. 

Mobile - Sensor Muling Transactions

Upon travelling to a particular node, once in acceptable broadcasting range for NUS Bluetooth, the mobile node carried by the user, and the sensor node shall begin communicating information to each other. The mobile node shall communicate its automation packet to the sensor node, configuring the node’s automation settings. The sensor node shall convey to the mobile node soil moisture and air humidity readings for that instant in time. Upon receiving that information, the mobile node shall store the readings in memory for that particular node. 

Mobile – Base Transactions

Upon returning to the central base node, once a buetooth NUS connection is formed between the base and mobile node, the stored information from memory for each sensor node is immediately broadcast from the mobile to the base. Upon receiving the information from the mobile, the base node then uploads the information for each sensor node to the blockchain for secure data storage. 

**Irrigation Automation**

Pump Automation

A pump shall be attached to each sensor node. Via the configurable settings, if in automation mode, the user will firstly be able to communicate at what point, based on the moisture content of the soil, should the pump automatically turn on. Furthermore, the user will also be able to specify how long they want the pump to be able to run for.

**Data Interpretation**

Web Dashboard

Accompanying the hardware elements of the design, the project will also include a web dashboard. At regular intervals, the web dashboard shall request data from the blockchain pertaining to each sensor node. Based upon the received data, the web dashboard shall be able to describe, in human readable figures, the moisture content and humidity readings for different areas of the user’s farm over recent history. Based upon the retrieved data, the web dashboard shall also be able to identify if the user should water their crops, and how much water is needed. This may be used by the user to inform their decisions regarding the automation of their irrigation system.



## Equipment Required
List of equipment to replicate the project.

## Table of Contents
1. [System Overview](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/System-Overview)
2. [Key Performance Indicators](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Key-Performance-Indicators)
3. [Sensor Integration](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Sensor-Integration)
4. [System Communication](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/System-Communication)
5. [Algorithms Schemes](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Algorithms-Schemes)
6. [DIKW Pyramid Abstraction](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/DIKW-Pyramid-Abstraction)
7. [Actuator Integration](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Actuator-Integration)
8. [Roles and Responsibilities](https://github.com/jtayl647/CSSE4011-PROJECT/wiki/Member-Roles)



