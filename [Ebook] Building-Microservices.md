1. What Are Microservices?
    - Microservices are small, autonomous services that work together.
      - Small, and Focused on Doing One Thing Well
      - Autonomous: It might be deployed as an isolated service on a platform as a service (PAAS), or it might be its own operating system process.

2. Benefit
    - Technology Heterogeneity: try new piece of technology without taking risk for change whole system, build only as microservices.
    - Resilience: A key concept in resilience engineering is the bulkhead. If one component of a system fails, but that failure doesn’t cascade, you can isolate the problem and the rest of the system can carry on working.
    - Scaling: With smaller services, we can just scale those services that need scaling, allowing us to run other parts of the system on smaller, less powerful hardware
    - Ease of Deployment: With microservices, we can make a change to a single service and deploy it independently of the rest of the system.
    - Organizational Alignment: Microservices allow us to better align our architecture to our organization, helping us minimize the number of people working on any one codebase to hit the sweet spot of team size and productivity.
    - Composability: we allow for our functionality to be consumed in different ways for different purposes.
    - Optimizing for Replaceability: With our individual services being small in size, the cost to replace them with a better implementation, or even delete them altogether, is much easier to manage.

3. Microservices as a specific approach for SOA in the same way that XP or Scrum are specific approaches for Agile software development

4. Other decompositional techniques:
    - Shared libraries:
      - Lose true technology heterogeneity. The library typically has to be in the same language, or at the very least run on the same platform
      - The ease with which you can scale parts of your system independently from each other is curtailed.
      - your ability to deploy changes in isolation is reduced, hard to deploy single lib without touching others
    - Modules:
      - The Open Source Gateway Initiative (OSGI)
      - even with good teams it is easy for OSGI to become a much bigger source of complexity than its benefits warrant.

5. ![](https://www.safaribooksonline.com/library/view/building-microservices/9781491950340/assets/bdms_0201.png)

6. Core responsibilities of the evolutionary architect:
    - Vision
      - Ensure there is a clearly communicated technical vision for the system that will help your system meet the requirements of your customers and organization

    - Empathy
      - Understand the impact of your decisions on your customers and colleagues

    - Collaboration
      - Engage with as many of your peers and colleagues as possible to help define, refine, and execute the vision

    - Adaptability
      - Make sure that the technical vision changes as your customers or organization requires it

    - Autonomy
      - Find the right balance between standardizing and enabling autonomy for your teams

    - Governance
      - Ensure that the system being implemented fits the technical vision
7. Loose Coupling: When services are loosely coupled, a change to one service should not require a change to another. The whole point of a microservice is being able to make a change to one service and deploy it, without needing to change any other part of the system.

8. High Cohesion: We want related behavior to sit together, and unrelated behavior to sit elsewhere.

9. Bounded Context: a specific responsibility enforced by explicit boundaries

10. Shared and Hidden Models: By thinking clearly about what models should be shared, and not sharing our internal representations, we avoid one of the potential pitfalls that can result in tight coupling (the opposite of what we want).
    - ![](https://www.safaribooksonline.com/library/view/building-microservices/9781491950340/assets/bdms_0301.png)

11. Avoid breaking changes: if a microservice adds new fields to a piece of data it sends out, existing consumers shouldn’t be impacted.

12. Keep Your APIs Technology-Agnostic: This means avoiding integration technology that dictates what technology stacks we can use to implement our microservices.

13. Make Your Service Simple for Consumers: For example, we might use client libraries to make it easy for consumers, but this can come at the cost of increased coupling.

14. Hide Internal Implementation Detail: So any technology that pushes us to expose internal representation detail should be avoided.

15. Strong cohesion and loose coupling—with database integration, we lose both things.

16. Using DB integration to access and change customer information
  - First, we are allowing external parties to view and bind to internal implementation details.
  - Second, my consumers are tied to a specific technology choice.
  - Finally, the logic to perform the same sorts of manipulation to a customer may now be spread among multiple consumers. Weak cohesion.
  - Database integration makes it easy for services to share data, but does nothing about sharing behavior.

17. Synchronous Vs. Asynchronous: These two different modes of communication can enable two different idiomatic styles of collaboration: request/response or event-based.
    - With **request/response**, a client initiates a request and waits for the response. This model clearly aligns well to synchronous communication,
      - But can work for asynchronous communication too. I might kick off an operation and register a callback, asking the server to let me know when my operation has completed.
    - Asynchronous communication can be very useful for long-running jobs, where keeping a connection open for a long period of time between the client and server is impractical. It also works very well when you need low latency, where blocking a call while waiting for the result can slow things down.
    - With an event-based collaboration, we invert things. Instead of a client initiating requests asking for things to be done, it instead says this thing happened and expects other parties to know what to do. We never tell anyone else what to do.
      - Event-based systems by their nature are asynchronous.

18. Orchestration Vs. Choreography: Imaging a customer has been created and 1. create record. 2. dispatch welcome pack. 3. send welcome email.
    - **Orchestration**: Customer service act as the central brain. On creation, it talks to the loyalty points bank, email service, and postal service, through a series of _request/response_ calls.
    - The customer service itself can then track where a customer is in this process. It can check to see if the customer’s account has been set up, or the email sent, or the post delivered.
    - Downside to this orchestration approach is that the customer service can become too much of a central governing authority
    - With a **choreographed** approach, we could instead just have the customer service emit an event in an asynchronous manner, saying Customer created. The email service, postal service, and loyalty points bank then just subscribe to these events and react accordingly. This approach is significantly more decoupled.
    - This means additional work is needed to ensure that you can monitor and track that the right things have happened
    - Synchronous calls are simpler, and we get to know if things worked straightaway.
    - If we like the semantics of _request/response_ but are dealing with longer-lived processes, we could just initiate asynchronous requests and wait for callbacks.
    - On the other hand, asynchronous event collaboration helps us adopt a choreographed approach, which can yield significantly more decoupled services—something we want to strive for to ensure our services are independently releasable.

19. **Remote procedure call** refers to the technique of making a local call and having it execute on a remote service somewhere. There are a number of different types of RPC technology out there. (SOAP, Thrift, protocol buffers)

20. Technology Coupling: Some RPC mechanisms, like Java RMI, are heavily tied to a specific platform, which can limit which technology can be used in the client and server.

21. The core idea of RPC is to hide the complexity of a remote call.

22. With RPC, though, the cost of marshalling and un-marshalling payloads can be significant, not to mention the time taken to send things over the network.
