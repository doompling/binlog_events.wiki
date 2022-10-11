At a large scale an architecture like this may be needed:
```mermaid
flowchart LR
  MySQL -->|Binary Log| Debezium -->|unenriched msg| Kafka
    Kafka --> Service1
    Kafka --> Service2
    Kafka --> Service3
```

Normally it would include sharding which feeds multiple binary logs into Kafka.

That layout is inefficient at a smaller scale when there are no or few services. Instead, a lightweight MySQL binary log reader is embedded into the application which is deployed as an "EventReader". This instance of the application follows the binlog and responds to `create`, `update`, and `delete` changes by running callbacks defined in the application for this purpose.

Working directly in the application allows easy reuse of existing code to enrich events before writing to a system like Kafka or Elasticsearch.

```mermaid
flowchart LR
  MySQL -->|Binary Log| EventReader
    EventReader -->|enriched msg| Kafka
    EventReader --> Elasticsearch
    EventReader --> Jobs
    EventReader --> ...
```