The following Zephyr RTOS advanced libraries and kernel features are used across the sensor, mobile and base nodes.

| Feature | Config/API | Use in Project |
| --- | --- | --- |
| **BLE NUS** | `CONFIG_BT_ZEPHYR_NUS` | Primary data transport between all nodes. Sensor sends readings, mobile sends config, base offloads data |
| **GATT Client** | `CONFIG_BT_GATT_CLIENT` | Mobile discovers NUS handles on Sensor Node after connecting, enabling subscriptions and Sensor Node config writes |
| **ATT MTU Negotiation** | `bt_gatt_exchange_mtu()` | Increases BLE payload limit from 20 to 247 bytes so full packets send in one operation |
| **Delayable Work Queue** | `k_work_delayable` | Defers BLE scan retry on mobile and re-advertisement on sensor after disconnection |
| **LittleFS** | `CONFIG_FILE_SYSTEM_LITTLEFS` | Mobile stores sensor readings per node in flash, persisting them between muling visits until offloaded to base |
| **nanopb** | `CONFIG_NANOPB` | Encodes sensor data and config into compact binary packets using a `.proto` schema instead of heavy JSON formatted messages |
| **State Machine** | GPIO + kernel state | Each sensor node switches between automatic irrigation and data collection only mode based on received config |
| **WiFi + HTTP Client** | `CONFIG_WIFI` / `CONFIG_HTTP_CLIENT` | Base node submits sensor data as JSON transactions to Hyperledger Fabric REST API over WiFi |
| **Linked List** | `#include <zephyr/sys/slist.h>` | Base Node stores linked list containing the system's sensor nodes' configuration settings. The mobile will maintain its own version of the linked list which will be updated with each successive visit back to the base node if the user chooses to add new nodes to a network in between muling sessions |