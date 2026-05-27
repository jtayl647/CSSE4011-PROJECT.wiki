The following Zephyr RTOS advanced libraries and kernel features are used across the sensor, mobile and base nodes.

| Feature | Config/API | Use in Project |
| --- | --- | --- |
| **BLE NUS** | `CONFIG_BT_ZEPHYR_NUS` | Primary data transport between all nodes. Sensor sends readings, mobile sends config, base offloads data |
| **GATT Client** | `CONFIG_BT_GATT_CLIENT` | Mobile discovers NUS handles on Sensor Node after connecting, enabling subscriptions and Sensor Node config writes |
| **ATT MTU Negotiation** | `bt_gatt_exchange_mtu()` | Increases BLE payload limit from 20 to 247, ensuring that compact messages between nodes never overflow the BLE data buffer |
| **Delayable Work Queue** | `k_work_delayable` | Defers BLE scan retry on mobile and re-advertisement on sensor after disconnection |
| **LittleFS** | `CONFIG_FILE_SYSTEM_LITTLEFS` | Mobile Node contains a flash mounted file system, where Sensor Node configurations and collected Sensor Node readings are stored in two respective files. This enables safe persistence of data between Base and Sensor Nodes|
| **NanoPb** | `CONFIG_NANOPB` | Encodes Sensor Node readings and Sensor Node configurations into compact binary packets using a `.proto` schema instead of heavy JSON formatted messages. Works together with the MTU exchange to ensure that messages between nodes never exceed the BLE buffer limit |
| **State Machine** | GPIO + kernel state | Each Sensor Node switches between automatic irrigation and data collection only mode based on received config |
| **Linked List** | `#include <zephyr/sys/slist.h>` | Base Node stores linked list containing the system's sensor nodes' configuration settings. This is mutable between muling trips, and the mobile Node is able to adapt to additional nodes added while a muling trip is conducted |