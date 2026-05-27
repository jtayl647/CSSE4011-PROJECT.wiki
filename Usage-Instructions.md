**System Configuration**

1) Flash a chosen Xia-nrf52840 with the built .uf2 file from the "base-node" folder
2) Launch the block chain for storage of data. For explicit instructions, please refer to fabric/USAGE.txt
3) Launch the web-dashboard for visualisation of collected data. For explicit instructions, please refer to web-dashboard/USAGE.txt
4) Open a serial terminal connected to the COM port associated with the attached base node in order to begin configuring the remaining nodes for the system

---> To see the list of sensor relevant commands, type "sensor" into the shell terminal, and press enter

---> To add a Sensor Node, use the "sensor add" command with the following fields:

-------> name: A user chosen name to represent the node being added, ie, "farm_block_1"

-------> type: either "1" or "0" for whether this node is currently actively contributing data to the system, or passively collecting data, and not intended for use

-------> MAC address: In little endian format, add the MAC address in 8-bit hexadecimal partitions, with spaces in between each partition. 
E.g: "B8 75 G6 3S K9"

---> 

