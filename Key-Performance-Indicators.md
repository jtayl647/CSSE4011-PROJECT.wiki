1) Support up 3 sensor node locations (i.e. 3 blocks on a farm) outside of cellular reception.

**Achievement Details**
Up to three Sensor Nodes can be introduced to the system. The system dynamically allows for less than that number of nodes being added to the system as well. Doing so simply results in the user gathering smaller amounts of useful information with respect to their property

**Testing Details**
Testing was first conducted via configuring the system to be able to function successfully with a data muling trip rotation where a single location's Sensor Node was visited. A successful trip first involved the Mobile Node conveying the particular Sensor Node's configuration setting. Furthermore, a successful trip also accounted for the Sensor Node successfully sending all relevant measurement data to the Mobile Node, where the Mobile Node then wrote the received information to a file. Finally, success was measured by the Mobile Node correctly reading stored Sensor Node information from the relevant file, then sending that information via BLE NUS to the Base node, which then uploaded that information to the blockchain, which was then read by the web dashboard. Having confirmed the system's success for a single Sensor Node, the same testing process was applied for incrementally adding the remaining two sensor Nodes. As part of testing the system with all 3 Sensor Nodes, we ensured that all three's specific configuration details, and readings details each were correct with respect to the individual nodes.


2) Store up to 3 reading instances during a given day on a sensor node.

**Achievement Details**
Difficulties were encountered when attempting to account for storing 3 readings per unit of time (a single day in the context of true application). In order to be able to meet the KPI 1, we limited the project to being able to store a single reading per day. This was done such that, within the data flow of the project, the data structures representing a group of Sensor Nodes did not grow so large as to dominate the memory space on a device. In particular, by minimising the number of readings "per day" that a Sensor Node took, we minimised the amount of space required by the Mobile Node to store each Sensor Node's relevant data

**Testing Details**
This KPI largely hinged on the size of the NanoPB structs which were used to hold information relevant to each Sensor Node. Maintaining the maximum in-house number of sensors as three, as required above, we began testing how many readings we could reliably store for a given day. With one reading per day, we were able to safely manage memory across the wider system, and account for potentially increasing the maximum number of Sensor Nodes that the system can support. In order to test and demonstrate the system, a "day" was delineated as 30 seconds, where every 30 seconds a reading would be stored by the Sensor Node. 

3) Store 2 days worth of past information on a sensor node and mobile node. 

**Achievement Details**
Up to 2 days worth of information can successfully be stored on a Sensor Node and a Mobile Node, and processed on the Base Node.

**Testing Details**
While testing, a single day was represented as a single reading taken every 30 seconds. For scalability, this interval would be increased. A successful test involved the Mobile Node being able to store 2 readings from each sensor node in the system, then store those readings on its file system. Having stored those on its file system, the Mobile Node was then required to be able to read the stored information from its file and convey the stored data to the base node in order for past readings to be able to be graphed visibly by the web dashboard.

4) After collection of present and past data from a sensor node, be able to delineate, to within +- 2min of accuracy, the time of day that the measurement was taken.

**Achievement Details**
Accuracy in delineating when each reading occurred on a given Sensor Node, that data having been collected by the Mobile (mule) node, the Web Dashboard was able to successfully back propagate time stamped information in order to correctly identify when each Sensor Node took its measurement.

**Testing Details**
In order to prove this, the true time on a phone was recorded when a sensor was started, such that each measurement interval could be accurately back propagated by hand, to compare with the time calculated in the web dashboard. Matching times between the true time, and measure time indicated success of the system.


5) Have accuracy in temperature measured from each node to be within +- 2 degrees Celsius of the known temperature of current location.

**Achievement Details**
Ambient Temperature readings from the integrated I2C sensor, which measured temperature, humidity and pressure, fell within the desired accuracy, such that the user could confirm that accurate information was being presented to them with respect to the different locations the Sensor Nodes were placed in.

**Testing Details**
The current weather information for the local area was loaded onto the web dashboard from an external source in order to compare against the received data from a particular node. Furthermore, the temperature recorded was also measured against the temperature on a separate, more accurate device. Either phone's weather app, or the Bureau of Meteorology website was used to compare data.
