## HBase

1. **HBase** and **Hive** both are completely different Hadoop based technologies
    - Hive is a data warehouse infrastructure on top of Hadoop, Hive helps SQL savvy people to run MapReduce jobs, Hive is an ideal choice for analytical querying of data collected over the period of time.
    - HBase is a NoSQL key-value store that runs on top of Hadoop, HBase supports 4 primary operations-put, get, scan and delete. HBase is ideal for real-time querying of big data.
    
2. **Row key**: Every row in an HBase table has a unique identifier known as RowKey. It is used for grouping cells logically and it ensures that all cells that have the same RowKeys are co-located on the same server. RowKey is internally regarded as a byte array.

3. RDBMS is a schema-based database whereas HBase is schema-less data model.
   
   RDBMS does not have support for in-built partitioning whereas in HBase there is automated partitioning.
   
   RDBMS stores normalized data whereas HBase stores de-normalized data.
   
4. Record Level Operational Commands in HBase are - put, get, increment, scan and delete.
   
   Table Level Operational Commands in HBase are - describe, list, drop, disable and scan.
   
5. There are two important catalog tables in HBase, are ROOT and META. ROOT table tracks where the META table is and META table stores all the regions in the system.

6. On issuing a delete command in HBase through the HBase client, data is not actually deleted from the cells but rather the cells are made invisible by setting a tombstone marker. The deleted cells are removed at regular intervals during compaction.

7. Explain about HLog and WAL in HBase. All edits in the HStore are stored in the HLog. Every region server has one HLog. HLog contains entries for edits of all regions performed by a particular Region Server.WAL abbreviates to Write Ahead Log (WAL) in which all the HLog edits are written immediately.WAL edits remain in the memory till the flush period in case of deferred log flush.

8. The HFile is the underlying storage format for HBase. HFiles belong to a column family and a column family can have multiple HFiles. But a single HFile can’t have data for multiple column families
