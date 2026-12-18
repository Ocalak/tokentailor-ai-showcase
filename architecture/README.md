# Conceptual architecture

This diagram communicates broad responsibilities, not the actual private deployment topology.

```mermaid
flowchart LR
    A[Usage and cost inputs] --> B[Backend and aggregation]
    B --> C[(Relational storage)]
    C --> D[Forecasting and anomaly analysis]
    C --> E[Budget and optimization analysis]
    D --> F[Dashboard]
    E --> F
```

The public description deliberately omits endpoint names, credentials, hostnames, network design, customer identifiers, database schemas and internal security configuration.
