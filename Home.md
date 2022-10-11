```mermaid
flowchart LR
  MySQL -->|Binary Log| Debezium --> Kafka
    Kafka --> Service1
    Kafka --> Service2
    Kafka --> Service3
```

```mermaid
flowchart LR
  MySQL -->|Binary Log| EventReader
    EventReader --> Kafka --> DIL
    EventReader --> Elasticsearch
    EventReader --> Jobs
    EventReader --> ...
```