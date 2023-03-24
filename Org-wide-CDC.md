```mermaid
flowchart LR
    subgraph Loop
        A[App1] -- Change --> B[Database]
        App2 -- Change --> B
        App3 -- Change --> B
        B -- Write to Kafka --> C[Binlog Reader]
        C -- Read --> D[Consumer]
        D -- Run business logic --> E[End]
    end

```




# Change Data Capture (CDC)

CDC in essence is tracking data changes so that action can be taken using the changed data.

Data changes may have multiple sources and ways of tracking changes. A direction is not implied, so tracking can take place by pushing a notification or by pulling. For example, Amazon EventBridge will send an HTTP request while a database could be tracked by watching a binary log.

A transformer consumes these event sources. It contains the business rules to transform and write the given event to the various data sinks, such as secondary datastores.

```mermaid
graph LR
    db1[(Databases)] --> Transform
    cl0{{Amazon S3}} --> cl1{{Amazon EventBridge}} --> Transform
    cl2{{Other Cloud Services}} --> Transform
    Transform --> db2>Cache Invalidation]
    Transform --> db3[(Elasticsearch)]
    Transform --> db4[(Data Warehouse)]
    Transform --> db5{{Event Bus}}
```

# Transform

The scale and complexity of the application will dictate the transform step. The properties of a monolith web application can be leveraged to simplify that process.

# Binlog Events Gem

This gem solves `Databases` -> `Transform` for Rails applications.       facilitates a simple, but reliable, interface for Rails applications to 

The goal of this gem is to facilitate simple, reliable, and cost effective Change Data Capture (CDC) for Rails applications. Benefits are found over traditional solutions, like Debezium, by removing the need for Kafka as an intermediary.

The following diagram shows a basic CDC pipeline.

- `BinlogReader` and its internals are handled by this gem.
- `BinlogReaderDB` is a dedicated database to store the binlog reader's state.
- `BinlogReaderApp` is a dedicated deployment of your application that reads from `BinlogReaderDB` instead of `AppDB`.
- `Kafka` is used an example, it could be anything.

```mermaid
sequenceDiagram
    participant AppDB
    participant BinlogReader
    participant BinlogReaderDB
    participant BinlogReaderApp
    participant Kafka

    loop
        BinlogReader->>AppDB: Poll for transaction start
        AppDB-->BinlogReader: 
        loop
            BinlogReader->>AppDB: Read rows until transaction end
            AppDB-->BinlogReader: 
        end
        BinlogReader->>BinlogReaderDB: Write changes for transaction
        BinlogReaderDB-->BinlogReader: 

        loop
            BinlogReader->>BinlogReaderApp: Send changes for each row in the transaction
            BinlogReaderApp->>BinlogReaderDB: Query related data
            BinlogReaderDB-->BinlogReaderApp: 
            BinlogReaderApp->>Kafka: Write enriched message
            Kafka-->BinlogReaderApp: 
            BinlogReaderApp-->BinlogReader: 
        end
    end
```

The `BinlogReaderApp` instance of the application follows the binlog and responds to `create`, `update`, and `delete` changes by running callbacks defined in the application for this purpose. Working directly in the application allows easy reuse of existing code to enrich events before writing to a system like Kafka or Elasticsearch.
