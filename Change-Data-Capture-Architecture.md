The goal of this gem is to facilitate simple, reliable, and cost effective Change Data Capture (CDC) for Rails applications.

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

Participants:
  - `AppDB`: Your application's database
  - `BinlogReader`: This gem's binlog reader
  - `BinlogReaderDB`: A dedicated database to store the binlog reader's state
  - `BinlogReaderApp`: A dedicated deployment of your application that is pointed at the `BinlogReaderDB` instead of `AppDB`
  - `Kafka`: As an example, this could be anything

This diagram describes a stripped down Change Data Capture (CDC) pipeline. Compared to solutions like Debezium, performance is sacrificed for simplicity and cost savings.



This gem provides a light-weight binlog reader that is embedded directly into a Rails application. 

A lightweight MySQL binary log reader is embedded into the application which is deployed as an "EventReader". This instance of the application follows the binlog and responds to `create`, `update`, and `delete` changes by running callbacks defined in the application for this purpose.

Working directly in the application allows easy reuse of existing code to enrich events before writing to a system like Kafka or Elasticsearch.
