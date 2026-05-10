## Algorithm & Complexity

The non-trivial algorithm requirement for this project is satisfied through the integration of **Hyperledger Fabric** as a permissioned blockchain for secure sensor data storage.

Rather than storing sensor readings in a conventional database, all data uploaded by the base node is committed to an immutable distributed ledger. This provides:

- **Tamper-evident storage** — records cannot be altered after being written to the chain
- **Auditability** — every transaction is traceable, giving the farmer a verifiable history of their sensor data
- **Security** — data is cryptographically signed before being committed, ensuring integrity between the base node and the dashboard

The web dashboard queries the blockchain directly, meaning all displayed readings are sourced from verified, immutable records rather than a mutable backend database.