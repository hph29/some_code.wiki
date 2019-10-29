## Hive

### HIVE vs. RDBMS

Hive is geared towards analytical processing
RDBMS is geared for transaction processing

2 specific difference

**Batch-processing**: Hive is optimal for large scale datasets (Hadoop and MapReduce)
Traditional databases improve performance using indexes, building index takes a lot of time and occupies disk space, hive use partition instead. Hive does not perform well for transactional processing, even fetching a single row will launch a map-reduce job that might take minutes to run. Hive does not allow row-level updates in its tables. 

**Schema-on-read**: HIve is not the sole owner of the files, the files can be used and modified by other clients. Because the underlying files can be changed at any time, Hive cannot enforce schema-on-write. In the hive metastore, there are instructions for hive on how to read and parse the HDFS files. In the hive metastore, the schema of a table is also stored. During load/insert operations, Hive will just dump the data into a file without checking the schema.

HiveQL vs. SQL:
  - Hive does not support any of the constraints like a foreign key, primary key, not null, unique.
  - "DELETE FROM" and "UPDATE" do not work in HIVE.
  - Hive has extensive support for joins, it allows the user to control the execution of the join to some extent.
  - Hive support EQUIJOINS only, and does not support natural joins
    - `SELECT a.firstname, b.firstname FROM employees JOIN subordinates ON a.empid = [EQUAL JOIN] b.empid` only equal sign is allowed in Hive.
    - `SELECT a.fristname, b.firsname FROM employees, subordinates` NOT ALLOWED in Hive.
  - "UNION" is supported but "INTERSECT" and "MINUS" don't exist in Hive.
  - There are some restrictions on how IN/EXISTS are used.
  - Hive has many more built-in functions than SQL for some use cases

### Useful command:

`show tables;`
`describe [TABLE];`
`select * from [TABLE];`

### What is Hadoop:
  - Hadoop = HDFS (storage) + YARN (run data processing tasks) + MapReduce (define data processing tasks)
  - Namenode manages the overall file system, contains an index of the block locations for each file.
  - In HDFS, files are broken into 64MB or 128MB

### Data types
  - Data exists in various forms: NUMBERS, TEXT, IMAGES and VIDEOS
  - Hive supports two major data types: Primitive and Collection
  - Primitive data type (each of these data types maps to a corresponding java data type):
    - BOOLEAN
    - NUMERIC (TINYINT, SMALLINT, INT, BIGINT, FLOAT, DECIMAL)
    - STRING (STRING, CHAR, VARCHAR)
       - VARCHAR(100) holds value 'abc' use 5 bytes, while CHAR(100) use 100 bytes.
       - STRING is mapped to VARCHAR(32762)
    - TIMESTAMP (TIMESTAMP [1983-12-03 12:20:20], DATE [1983-12-03])
  - Collection data type (all the collection data types are specified the way java generics are):
    - ARRAY
      - An array is a collection of variables holds the same type.
      - `ADDRESSES ARRAY<VARCHAR(1000)>`
    - MAP
      - `DICTIONARY MAP<STRING, ARRAY<VARCHAR(1000)>>`
    - STRUCT
    - UNION

1. **Partitioning** and **Bucketing** of tables is done to improve the query performance. Partitioning helps execute queries faster, only if the partitioning scheme has some common range filtering i.e. either by timestamp ranges, by location, etc. Bucketing does not work by default.
Partitioning helps eliminate data when used in WHERE clause. Bucketing helps organize data inside the partition into multiple files so that same set of data will always be written in the same bucket. Bucketing helps in joining various columns.
In the partitioning technique, a partition is created for every unique value of the column and there could be a situation where several tiny partitions may have to be created. However, with bucketing, one can limit it to a specific number and the data can then be decomposed in those buckets.
Basically, a bucket is a file in Hive whereas partition is a directory.

2. **External** table: 
       
    - External table stores files on the HDFS server but tables are not linked to the source file completely.
    
    - If you delete an external table the file still remains on the HDFS server.
        
    - External table files are accessible to anyone who has access to HDFS file structure and therefore security needs to be managed at the HDFS file/folder level.
    
    - Meta data is maintained on master node, and deleting an external table from HIVE only deletes the metadata not the data/file.
    
3. **Internal** table:
    - Stored in a directory based on settings in hive.metastore.warehouse.dir, by default internal tables are stored in the following directory “/user/hive/warehouse” you can change it by updating the location in the config file .
    - Deleting the table deletes the metadata and data from master-node and HDFS respectively.
    - Internal table file security is controlled solely via HIVE. Security needs to be managed within HIVE, probably at the schema level (depends on the organization).