1. A data-intensive application is typically built from standard building blocks that provide commonly needed functionality. For example, many applications need to:
    - Store data so that they, or another application, can find it again later (databases)

    - Remember the result of an expensive operation, to speed up reads (caches)

    - Allow users to search data by keyword or filter it in various ways (search indexes)

    - Send a message to another process, to be handled asynchronously (stream processing)

    - Periodically crunch a large amount of accumulated data (batch processing)

2. Three concerns that are important in most software systems:
    - Reliability : The system should continue to work correctly (performing the correct function at the desired level of performance) even in the face of adversity (hardware or software faults, and even human error). See “Reliability”.
      - The application performs the function that the user expected.
      - It can tolerate the user making mistakes or using the software in unexpected ways.
      - Its performance is good enough for the required use case, under the expected load and data volume.
      - The system prevents any unauthorized access and abuse.

    - Scalability : As the system grows (in data volume, traffic volume, or complexity), there should be reasonable ways of dealing with that growth. See “Scalability”.

    - Maintainability: Over time, many different people will work on the system (engineering and operations, both maintaining current behavior and adapting the system to new use cases), and they should all be able to work on it productively. See “Maintainability”.

3. The things that can go wrong are called _faults_, and systems that anticipate faults and can cope with them are called _fault-tolerant_ or _resilient_. By deliberately inducing faults, you ensure that the fault-tolerance machinery is continually exercised and tested, which can increase your confidence that faults will be handled correctly when they occur naturally.

4. For _hardware faults_, add redundancy to the individual hardware components in order to reduce the failure rate of the system. Disks may be set up in a RAID configuration, servers may have dual power supplies and hot-swappable CPUs, and datacenters may have batteries and diesel generators for backup power.

5. For _software errors_, they are harder to anticipate, and because they are correlated across nodes, they tend to cause many more system failures than uncorrelated hardware faults. The bugs that cause these kinds of software faults often lie dormant for a long time until they are triggered by an unusual set of circumstances.
    - There is no quick solution to the problem of systematic faults in software. Lots of small things can help: carefully thinking about assumptions and interactions in the system; thorough testing; process isolation; allowing processes to crash and restart; measuring, monitoring, and analyzing system behavior in production.

6. For _human_errors_, Design systems in a way that minimizes opportunities for error; Decouple the places where people make the most mistakes from the places where they can cause failures. Test thoroughly at all levels, from unit tests to whole-system integration tests and manual tests. Allow quick and easy recovery from human errors, to minimize the impact in the case of a failure. Set up detailed and clear monitoring, such as performance metrics and error rates.

7. There are situations in which we may choose to sacrifice reliability in order to reduce development cost (e.g., when developing a prototype product for an unproven market) or operational cost (e.g., for a service with a very narrow profit margin)—but we should be very conscious of when we are cutting corners.

8. In a batch-processing system such as Hadoop, we usually care about _throughput_ — the number of records we can process per second, or the total time it takes to run a job on a dataset of a certain size. In online systems, _latency_ is usually more important — the time it takes to serve a request, also known as response time.

9. Approaches for coping with load: Distributing load across multiple machines is also known as a shared nothing architecture (see (to come)). A system that can run on a single machine is often simpler, but high-end machines can become very expensive, so very intensive workloads often can’t avoid scaling out. In reality, good architectures usually involve a pragmatic mixture of approaches: for example, several fairly powerful machines can still be simpler and cheaper than a large number of small virtual machines.

10. Some systems are _elastic_, meaning that they can automatically add computing resources when they detect a load increase, whereas other systems are scaled manually (a human analyses the capacity and decides to add more machines to the system). An elastic system can be useful if load is highly unpredictable, but manually scaled systems are simpler and may have fewer operational surprises (see (to come)).

11. For Maintainability, need to focus three points:
    - Operability: Make it easy for operations teams to keep the system running smoothly.
    - Simplicity: Make it easy for new engineers to understand the system, by removing as much complexity as possible from the system. (Note this is not the same as simplicity of the user interface.)
    - Plasticity: Make it easy for engineers in future to make changes to the system, adapting it for unanticipated use cases as requirements change. Also known as extensibility, modifiability or malleability.

12. In a complex application there may be more intermediary levels, such as APIs built upon APIs, but the basic idea is still the same: each layer hides the complexity of the layers below it by providing a clean data model.

13. The best-known data model today is probably that of SQL, based on the relational model proposed by Edgar Codd in 1970: data is organized into relations (in SQL: tables), where each relation is an unordered collection of tuples (rows).

14. There are several driving forces behind the adoption of NoSQL databases, including:
    - A need for greater scalability than relational databases can easily achieve, including very large datasets or very high write throughput;
    - Specialized query operations that are not well supported by the relational model;
    - Frustration with the restrictiveness of relational schemas, and a desire for a more dynamic and expressive data model.

15. Most application development today is done in object-oriented programming languages, which leads to a common criticism of the SQL data model: if data is stored in relational tables, an awkward translation layer is required between the objects in the application code and the database model of tables, rows and columns. The disconnect between the models is sometimes called an impedance mismatch.

16. For a _self_contained doucment_ like profiles or resumes, JSON representation can be quite appropriate.  Document-oriented databases like MongoDB, RethinkDB, CouchDB and Espresso support this data model, and many developers feel that the JSON model reduces the impedance mismatch between the application code and the storage layer.

17. The JSON representation also has better locality: if you want to fetch a profile, you need to either perform multiple queries (query each table by user_id) or perform a messy multi-way join between the users table and its subordinate tables. In the JSON representation, all the relevant information is in one
place, and one simple query is sufficient.

18. A database in which entities like region and industry are referred to by ID is called _normalized_, whereas a database that duplicates the names and properties of entities on each document is _denormalized_. Normalization is a popular topic of debate among database administrators.

19. Unfortunately, normalizing this data requires many-to-one relationships (many people live in one particular region), which don’t fit nicely into the document model. In relational databases, it’s normal to refer to rows in other tables by ID, because joins are easy. In document databases, joins are not needed for one-to-many tree structures, and support for joins is often weak.

20. Extending profiles to many-to-many relationship, normalizing certain common fields while keep one-to-many still document based. such as keep region as entity and normalized it but for each profile, people who are linked to this reagion will be assigned into the same entity or entity id

21. In a _hierarchical model_, data is organized into a tree-like structure, implying a single parent for each record. A sort field keeps sibling records in a particular order. Hierarchical structures were widely used in the early mainframe database management systems, such as the Information Management System (IMS) by IBM, and now describe the structure of XML documents.

22. The _network model_ expands upon the hierarchical structure, allowing many-to-many relationships in a tree-like structure that allows multiple parents. It was most popular before being replaced by the relational model, and is defined by the CODASYL specification.

23. The network model is able to represent redundancy in data more efficiently than in the hierarchical model, and there can be more than one path from an ancestor node to a descendant.

24. When it comes to representing many-to-one and many-to-many relationships,
relational and document databases are not fundamentally different: in both cases, the
related item is referenced by a unique identifier, which is called a foreign key in the relational model, and a document reference in the document model.

25. If your application does use many-to-many relationships, the document model becomes less appealing. It’s possible to reduce the need for joins by denormal‐ izing, but then the application code needs to do additional work to keep the denormalized data consistent.  

26. Whether to have schema or not to keep records is still debatable, the schemaless approach is advantageous if the data is heterogeneous, i.e. the items in
the collection don’t all have the same structure for some reason, for example because:
    - there are many different types of objects, and it is not practical to put each type of object in its own table, or
    - the structure of the data is determined by external systems, over which you have no control, and which may change at any time.

27. In situations like these, a schema may hurt more than it helps, and schemaless documents can be a much more natural data model. But in cases where all records are expected to have the same structure, schemas are a useful mechanism for documenting
and enforcing that structure.

28. A hybrid of the relational and document models is a good route for databases to take in future.

29. In a web browser, declarative CSS styling is much better than manipulating styles imperatively in JavaScript. Similarly, in databases, declarative query languages like SQL turned out to be much better than imperative query APIs.

30. For graph model, i) any vertex can have an edge connecting it with any other vertex. There is no schema that restricts which kinds of things can or cannot be associated. ii) Given any vertex, you can efficiently find both its incoming and its outgoing edges, and thus traverse the graph — follow a path through a chain of vertices — both forwards and backwards. iii) By using different labels for different kinds of relationship, you can store several different kinds of information in a single graph, while still maintaining a clean data model.

31. Cypher is a declarative query language for property graphs, created for the Neo4j graph database. `(Idaho) -[:WITHIN]-> (USA)` creates an edge of type `WITHIN`, with Idaho as tail node and `USA` as head node

32. ```cypher
    MATCH
     (person) -[:BORN_IN]-> () -[:WITHIN*0..]-> (us:Location {name:'United States'}),
     (person) -[:LIVES_IN]-> () -[:WITHIN*0..]-> (eu:Location {name:'Europe'})
    RETURN person.name
    ```
33. Well-chosen indexes speed up read queries, butevery index slows down writes. For this reason, databases don’t usually index everything by default,but require you—the application developer or database administrator—to choose indexesmanually, using your knowledge of the application’s typical query patterns. You can then choose theindexes that give your application the greatest benefit, without introducing more overhead thannecessary.

34. Hash Index: Key-value stores are quite similar to the dictionary type that you can find in most programming languages, and which is usually implemented as a hash map (hash table).
    - File format: CSV is not the best format for a log. It’s faster and simpler to use a binary format that first encodes the length of a string in bytes, followed by the raw string (without need for escaping).

    - Deleting records: If you want to delete a key and its associated value, you have to append a special deletion record to the data file (sometimes called a tombstone). When log segments are merged, the tombstone tells the merging process to discard any previous values for the deleted key.

    - Crash recovery: If the database is restarted, the in-memory hash maps are lost. In principle, you can restore each segment’s hash map by reading the entire segment file from beginning to end and noting the offset of the most recent value for every key as you go along. However, that might take a long time if the segment files are large, which would make server restarts painful. Bitcask speeds up recovery by storing a snapshot of each segment’s hash map on disk, which can be loaded into memory more quickly.

    - Partially written records: The database may crash at any time, including halfway through appending a record to the log. Bitcask files include checksums, allowing such corrupted parts of the log to be detected and ignored.

    - Concurrency control: As writes are appended to the log in a strictly sequential order, a common implementation choice is to have only one writer thread. Data file segments are append-only and otherwise immutable, so they can be read concurrently by multiple threads.

35. An append-only design for hash index turns out to be good for several reasons:
    - Appending and segment merging are sequential write operations, which are generally much faster than random writes, especially on magnetic spinning-disk hard drives. To some extent sequential writes are also preferable on flash-based solid state drives (SSDs) [4]. We will discuss this issue further in “Comparing B-Trees and LSM-Trees”.

    - Concurrency and crash recovery are much simpler if segment files are append-only or immutable. For example, you don’t have to worry about the case where a crash happened while a value was being overwritten, leaving you with a file containing part of the old and part of the new value spliced together.

    - Merging old segments avoids the problem of data files getting fragmented over time.

36. However, the hash table index also has limitations:
    - The hash table must fit in memory, so if you have a very large number of keys, you’re out of luck. In principle, you could maintain a hash map on disk, but unfortunately it is difficult to make an on-disk hash map perform well. It requires a lot of random access I/O, it is expensive to grow when it becomes full, and hash collisions require fiddly logic [5].

    - Range queries are not efficient. For example, you cannot easily scan over all keys between kitty00000 and kitty99999—you’d have to look up each key individually in the hash maps.
