## Kafka 

#### Message Model
1. Messaging traditionally has two models: **queuing** and **publish-subscribe**. 

2. In a queue, a pool of consumers may read from a server and each record goes to one of them;
 
3. In publish-subscribe the record is broadcast to all consumers. 

4. The strength of queuing is that it allows you to divide up the processing of data over multiple consumer instances, which lets you scale your processing. Unfortunately, queues aren't multi-subscriber—once one process reads the data it's gone. 

5. Publish-subscribe allows you broadcast data to multiple processes, but has no way of scaling processing since every message goes to every subscriber.

6. The consumer group concept in Kafka generalizes these two concepts. As with a queue the consumer group allows you to divide up processing over a collection of processes (the members of the consumer group). As with publish-subscribe, Kafka allows you to broadcast messages to multiple consumer groups.

#### Ordering
1. A traditional queue retains records in-order on the server, and if multiple consumers consume from the queue then the server hands out records in the order they are stored. 

2. However, although the server hands out records in order, the records are delivered asynchronously to consumers, so they may arrive out of order on different consumers. This effectively means the ordering of the records is lost in the presence of parallel consumption. 

3. Messaging systems often work around this by having a notion of "exclusive consumer" that allows only one process to consume from a queue, but of course this means that there is no parallelism in processing.

4. Kafka only provides a total order over messages within a partition, not between different partitions in a topic.

5. In Kafka, assigning the partitions in the topic to the consumers in the consumer group so that each partition is consumed by exactly one consumer in the group. By doing this we ensure that the consumer is the only reader of that partition and consumes the data in order.

#### As Storage System

1. Data written to Kafka is written to disk and replicated for fault-tolerance. 

2. Kafka allows producers to wait on acknowledgement so that a write isn't considered complete until it is fully replicated and guaranteed to persist even if the server written to fails.

3. The disk structures Kafka uses scale well—Kafka will perform the same whether you have 50 KB or 50 TB of persistent data on the server.
   
4. As a result of taking storage seriously and allowing the clients to control their read position, you can think of Kafka as a kind of special purpose distributed filesystem dedicated to high-performance, low-latency commit log storage, replication, and propagation.

#### As Streaming System

![](https://docs.confluent.io/current/_images/streams-architecture-overview.jpg)

1. A **topology** is a graph of stream processors (nodes) that are connected by streams (edges).

2. **Source Processor**: A source processor is a special type of stream processor that does not have any upstream processors. It produces an input stream to its topology from one or multiple Kafka topics by consuming records from these topics and forward them to its down-stream processors.

3. **Sink Processor**: A sink processor is a special type of stream processor that does not have down-stream processors. It sends any received records from its up-stream processors to a specified Kafka topic.

4. Kafka Streams provides two APIs to define stream processors:
    - The declarative, functional DSL is the recommended API for most users – and notably for starters – because most data processing use cases can be expressed in just a few lines of DSL code. Here, you typically use built-in operations such as map and filter.
    - The imperative, lower-level Processor API provides you with even more flexibility than the DSL but at the expense of requiring more manual coding work. Here, you can define and connect custom processors as well as directly interact with state stores.
    
5. Any stream processing technology must therefore provide **first-class support for streams and tables**.

6. The **stream-table duality** describes the close relationship between streams and tables.
   
   - **Stream as Table**: A stream can be considered a changelog of a table, where each data record in the stream captures a state change of the table. A stream is thus a table in disguise, and it can be easily turned into a “real” table by replaying the changelog from beginning to end to reconstruct the table. Similarly, aggregating data records in a stream will return a table. For example, we could compute the total number of pageviews by user from an input stream of pageview events, and the result would be a table, with the table key being the user and the value being the corresponding pageview count.
   - **Table as Stream**: A table can be considered a snapshot, at a point in time, of the latest value for each key in a stream (a stream’s data records are key-value pairs). A table is thus a stream in disguise, and it can be easily turned into a “real” stream by iterating over each key-value entry in the table.
   
7. A **KStream** is an abstraction of a **record stream**, where each data record represents a self-contained datum in the unbounded data set. Using the table analogy, data records in a record stream are always interpreted as an **“INSERT”**

8. A **KTable** is an abstraction of a changelog stream, where each data record represents an update. More precisely, the value in a data record is interpreted as an **“UPSERT”**

9. KTable also provides an ability to look up current values of data records by keys.

10. Like a KTable, a **GlobalKTable** is an abstraction of a **changelog stream**, where each data record represents an update.
    
    A GlobalKTable differs from a KTable in the data that they are being populated with, i.e. which data from the underlying Kafka topic is being read into the respective table. Slightly simplified, imagine you have an input topic with 5 partitions. In your application, you want to read this topic into a table. Also, you want to run your application across 5 application instances for maximum parallelism.
    
    If you read the input topic into a KTable, then the “local” KTable instance of each application instance will be populated with data from only 1 partition of the topic’s 5 partitions.
    If you read the input topic into a GlobalKTable, then the local GlobalKTable instance of each application instance will be populated with data from all partitions of the topic.
    
11. Kafka Streams supports the following notions of **time**:
    - Event-time: The point in time when an event or data record occurred, i.e. was originally created “by the source”. 
    - Processing-time: The point in time when the event or data record happens to be processed by the stream processing application
    - Ingestion-time: The point in time when an event or data record is stored in a topic partition by a Kafka broker. 