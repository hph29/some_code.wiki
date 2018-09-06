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
