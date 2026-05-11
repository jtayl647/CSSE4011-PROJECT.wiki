### Bluetooth NUS (Nordic UART Service)
Config: CONFIG_BT_ZEPHYR_NUS

Used on all nodes as the primary data transport over BLE. The sensor node uses NUS to send sensor readings to the mobile and receive configuration packets. The mobile uses NUS to deliver configuration to sensor nodes and offload stored readings to the base node.

### Bluetooth GATT Client
Config: CONFIG_BT_GATT_CLIENT

Used on the mobile node to discover NUS characteristics on the sensor node after connecting. The mobile discovers the RX and TX handles via bt_gatt_discover(), subscribes to notifications via bt_gatt_subscribe(), and writes configuration via bt_gatt_write().

### ATT MTU Negotiation
Feature: bt_gatt_exchange_mtu()

The default BLE ATT payload limit is 20 bytes. The mobile node explicitly negotiates a larger MTU (up to 247 bytes) immediately after connecting, allowing full sensor data and configuration packets to be sent in a single operation without fragmentation.

### Delayable Work Queue
Feature: k_work_delayable / k_work_schedule()

Used on the mobile node to reschedule BLE scanning 30 seconds after a disconnection. Used on the sensor node to defer re-advertisement by 1 second after disconnection, ensuring the BLE stack fully releases connection resources before a new advertising set is allocated.

### LittleFS Flash File System
Config: CONFIG_FILE_SYSTEM_LITTLEFS

Used on the mobile node to persist sensor readings across BLE connections. A separate file is maintained per sensor node, written when data is received during a muling visit and read back when connecting to the base for offload. LittleFS handles flash wear levelling and protects against data corruption from power loss.

### nanopb Protocol Buffer Encoding
Config: CONFIG_NANOPB

Used to serialise and deserialise structured sensor data and configuration packets transmitted over BLE NUS. A .proto schema defines SensorReading and Config message types. nanopb generates C encode/decode functions from the schema, replacing plain text strings with compact binary packets, reducing payload size and removing the need for manual string parsing.

### Sensor Node State Machine
Feature: Zephyr GPIO + kernel state management

Each sensor node implements a two-state machine. In data collection only mode the node advertises, exchanges data with the mobile, and remains idle. In automatic irrigation mode the node periodically samples soil moisture and activates the pump via GPIO when the reading falls below the configured threshold, running for the configured duration. State transitions are driven by the configuration packet received from the mobile over NUS.

### WiFi Networking Stack
Config: CONFIG_WIFI / CONFIG_NET_SOCKETS / CONFIG_HTTP_CLIENT

Used on the base node to connect to the local network and submit sensor data directly to the Hyperledger Fabric REST API. Zephyr's TCP/IP socket layer and HTTP client library are used to package received sensor data as JSON transactions and POST them to the Fabric gateway, removing the need for a connected PC.