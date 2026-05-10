## Key Performance Indicators
**Hardware**

1)	Produce interpretable readings from all ADC measurements collected by humidity, soil moisture and, __INSERT OTHER MEASUREMENT HERE__,  sensors in zephyr environment

2)	Successfully implement dual Bluetooth transmitter/receiver functionality for all three sensor nodes, the mobile node and the base node

3)	Successfully read from and write to files stored in flash memory of the mobile node for each respective sensor node using a “little file system” architecture provided by zephyr

4)	Successfully implement a state machine for each sensor node which dictates whether it is in an “automatic irrigation” state, in which irrigation is triggered when soil moisture content below a certain threshold is detected, or whether it is the “data collection only” state, where no autonomous irrigation is enabled

**Software**

1)	Successfully launch a locally hosted blockchain network on the docker desktop app, hosted on the PC connected to the base node of the system

2)	Successfully write packets to the blockchain from the PC containing time, sensor node number and sensor data, having received that information from the base node. 

3)	Locally host a web dashboard, which is able to display soil moisture content, temperature, __INSERT OTHER MEASUREMENT HERE__, over time in order for the user to visualise fluctuations in the state of their crops

4)	Successfully read data packets from the blockchain to the web dashboard
