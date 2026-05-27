The first non-trivial algorithm requirement for this project is satisfied through the integration of **Hyperledger Fabric** as a permissioned blockchain for secure sensor data storage.

Rather than storing sensor readings in a conventional database, all data uploaded by the base node is committed to an immutable distributed ledger. This provides:

- **Tamper-evident storage** — records cannot be altered after being written to the chain
- **Auditability** — every transaction is traceable, giving the farmer a verifiable history of their sensor data
- **Security** — data is cryptographically signed before being committed, ensuring integrity between the base node and the dashboard

The web dashboard queries the blockchain directly, meaning all displayed readings are sourced from verified, immutable records rather than a mutable backend database.

The second non-trivial data manipulate process used within the project was the Mobile Node data mule. Rather than storing all readings collected from Sensor Node locations in RAM, the moble Node stores all collected information on a file system mounted in its flash memory. This way, if a mobile node became disconnected from power during the process of a muling trip, all collected information can still be recovered upon boot-up of the device.