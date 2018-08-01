## Hive

1. **Partitioning** and **Bucketing** of tables is done to improve the query performance. Partitioning helps execute queries faster, only if the partitioning scheme has some common range filtering i.e. either by timestamp ranges, by location, etc. Bucketing does not work by default.
Partitioning helps eliminate data when used in WHERE clause. Bucketing helps organize data inside the partition into multiple files so that same set of data will always be written in the same bucket. Bucketing helps in joining various columns.
In partitioning technique, a partition is created for every unique value of the column and there could be a situation where several tiny partitions may have to be created. However, with bucketing, one can limit it to a specific number and the data can then be decomposed in those buckets.
Basically, a bucket is a file in Hive whereas partition is a directory.

2. **External** table: 
       
    - External table stores files on the HDFS server but tables are not linked to the source file completely.
    
    - If you delete an external table the file still remains on the HDFS server.
        
    - External table files are accessible to anyone who has access to HDFS file structure and therefore security needs to be managed at the HDFS file/folder level.
    
    - Meta data is maintained on master node, and deleting an external table from HIVE only deletes the metadata not the data/file.
    
3. **Internal** table:
    - Stored in a directory based on settings in hive.metastore.warehouse.dir, by default internal tables are stored in the following directory “/user/hive/warehouse” you can change it by updating the location in the config file .
    - Deleting the table deletes the metadata and data from master-node and HDFS respectively.
    - Internal table file security is controlled solely via HIVE. Security needs to be managed within HIVE, probably at the schema level (depends on organization).