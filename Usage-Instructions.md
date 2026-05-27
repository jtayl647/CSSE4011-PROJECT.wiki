**System Configuration**

1) Flash a chosen Xiao-nrf52840 with the built .uf2 file from CSSE4011-PROJECT/base-node/build/zephyr/zephyr.uf2

2) Launch the block chain for storage of data. For explicit instructions, please refer to fabric/USAGE.txt

3) Launch the web-dashboard for visualisation of collected data. For explicit instructions, please refer to web-dashboard/USAGE.txt

4) Open a serial terminal connected to the COM port associated with the attached base node in order to begin configuring the remaining nodes for the system

4.1) To see the list of sensor relevant commands, type "sensor" into the shell terminal, and press enter

4.2) To add a Sensor Node, use the "sensor add" command with the following fields:

4.2.1) name: A user chosen name to represent the node being added, ie, "farm_block_1"

4.2.2) type: either "1" or "0" for whether this node is currently actively contributing data to the system, or passively collecting data, and not intended for use

4.2.3) MAC address: In little endian format, add the MAC address in 8-bit hexadecimal partitions, with spaces in between each partition. 
E.g: "B8 75 G6 3S K9 A7"

4.3) To remove a Sensor Node from the system, use the command "sensor remove" with the following fields:

4.3.1) name: The user configured name for the Sensor Node when adding it to the system, ie, "farm_block_1"

4.4) To add Sensor Node configuration details, use the "sensor config" command with the following fields:

4.4.1) name: The name of the sensor node to be configured, such as the persistent example, "farm_block_1"

4.4.2) automate: the configuration option for whether the Sensor Node should begin irrigating automatically upon sensing a soil moisture level below a certain threshold

4.4.3) period: the length of time that, if in automation mode, the Sensor Node should irrigate for, in seconds

4.4.4) trigger: The soil moisture reading which shall trigger the automated irrigation, if configured

4.4.5) value: The numerical value associated with each of the configuration fields listed in 4.4.2), 4.4.3) and 4.4.4).

4.4.5.1) "automate" takes boolean values "0" or "1", period takes the number of seconds the pump simulation should operate for in seconds and "trigger" takes a percentage "0-100"

4.5) To view the full list of configured Sensor Nodes within the system, use the command "sensor list"

5) After building for Xiao-nrf52840 in CSSE4011-PROJECT/sensor_node, deploy up to 3 Sensor Nodes by flashing the built .uf2 file present in CSSE4011-PROJECT/sensor_node/build/zephyr/zephyr.uf2

5.1) Place each Sensor Node in the desired location, attached to a USB-C power source port

6) Deploy a Mobile Node by flashing a desired Xiao-nrf52840 with the built .uf2 file present in CSSE4011-PROJECT/mobile_node/build/zephyr/zephyr.uf2

6.1) Attach a computer with a serial terminal open on the COM port for the Mobile Node, in order to visualise transmission confirmation

6.2) Hold the Mobile Node near the Base Node, and observe on the Mobile Node serial screen when a "Connected to Base Node" message appears

6.3) Walk away from the base node once a "disconnected" message has appeared

6.4) Walk toward a Sensor Node, and stand near it, until a "Connected to Sensor Node" message appears

6.5) Confirm that "number of readings to write" > 0 on the serial screen attached to Mobile Node

6.6) Walk to the next sensor Node and repeat 6.5)

6.7) Walk back towards the Base Node

6.8) Confirm that a valid connection was made by seeing "Connected to Base Node" on the serial Terminal

6.9) Once disconnected from the Base Node, another muling trip may be conducted with the Mobile Node

7) Having transferred information from the Mobile Node to the Base Node, open the Web Dashboard to visualise data for each named Sensor Node

7.1) Please note, there may be a delay in data being transferred to the Web-Page due to blockchain reading times

