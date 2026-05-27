### Network Topology

The system uses a **data muling** topology. Sensor nodes have no direct connection to the base or internet — the farmer, or some other vehicle, physically carries the mobile node between locations, acting as the network link.

### Protocols

| Link | Protocol | Purpose |
|------|----------|---------|
| Sensor <---> Mobile | BLE NUS | Sensor data collection and config delivery |
| Mobile <---> Base | BLE NUS | Bulk transfer of all collected node data |
| Base ---> Blockchain | Hyperledger Fabric SDK | Uploading sensor records to the ledger |
| Dashboard <--- Blockchain | HTTP REST | Pulling stored records for display |

### Data Rate

Each sensor payload is small — node ID, moisture, humidity, temperature, pressure and a timestamp amounts to roughly 30–50 bytes per node. BLE NUS supports up to ~240 kbps in practice, making throughput a non-issue for this application.

### Message Protocol

**Sensor <---> Mobile**

```mermaid
sequenceDiagram
    participant S as Sensor Node
    participant M as Mobile Node

    S->>M: BLE Advertisement (broadcasting)
    M->>S: Connect
    S->>M: Send readings (soil moisture, humidity, temp, pressure)
    M->>S: Send config (soil moisture trigger, irrigation mode, ect.) 
    M->>S: DATA ACK
    M->>S: Disconnect
```

**Base <---> Mobile**

```mermaid
sequenceDiagram
    participant U as User
    participant B as Base Node
    participant PC as Computer
    participant M as Mobile Node
    participant BC as Blockchain

    M->>B: Connect
    M->>B: Send all stored Sensor Node readings from file system
    B->>PC: Create and send JSON string of information for all Sensor Nodes to serial port
    PC->>BC: Read from serial port, construct block from JSON information and post to blockchain
    loop While in range
        U->>B: Enter config via shell
        B->>M: Push config to mobile
    end
    M->>B: Disconnect (out of range)
```

**Dashboard <--- Blockchain**

```mermaid
sequenceDiagram
    participant D as Web Dashboard
    participant BC as Blockchain

    loop Every interval
        D->>BC: HTTP Request (query sensor records)
        BC->>D: Return stored readings
        D->>D: Update charts and irrigation recommendations
    end
```