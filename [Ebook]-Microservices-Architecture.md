1. Microservice is idea for i) big system, ii) goal orientated, iii) replaceability 
2. A **Service Oriented Architecture** is a software architecture pattern, which application components provide services to other components via a communications protocol over a network. 
![](https://4.bp.blogspot.com/-fT9lXcGTlOA/V0pHgkgAqNI/AAAAAAAAAzM/HuI3h70S16Ip1Mls7ffe60iblq5A1UylwCLcB/s1600/Screen%2BShot%2B2016-05-29%2Bat%2B11.33.12%2BAM.png)
3. **Enterprise Service Bus (ESB)** is a style of the integration architecture that allows communication via a common communication bus that consists of a variety of point-to-point connections between providers and consumers . In addition to above, the data storage is shared within all services in SOA.
4. **Microservices** is a software architecture pattern in which complex applications are composed of small, independent processes communicating with each other using language-agnostic APIs.      
![](https://2.bp.blogspot.com/-E2JEQbSb1lA/V0pHpG4xO7I/AAAAAAAAAzQ/aSwbz2sNatsmqUKMtn9uQJHyssPsIFpJQCLcB/s400/Screen%2BShot%2B2016-05-29%2Bat%2B11.33.39%2BAM.png)      
5. In microservices, services can operate and be deployed independently of other services, unlike SOA. So, it is easier to deploy new versions of services frequently or scale a service independently.
6. In SOA, ESB could become a single point of failure which impacts the entire application. Since every service is communicating through ESB, if one of the services slow down, could cause the ESB to be clogged up with requests for that service. On the other hand, microservices are much better in fault tolerance. For example, if there is a memory leak in one microservice then only that microservice will be affected. The other microservices will continue to handle requests.
7. In both architectures, developers must deal with the complexity of architecture and a distributed system. Developers must implement the inter-service communication mechanism between microservices (if the message queue is used in Microservice architectures) or within ESB and services.    
![](https://3.bp.blogspot.com/-HCM3fFeqVC8/V0pZkBmRdCI/AAAAAAAAAzo/9pQryZiYF2UOMiqGdm6SHwKl6Vwju1l3wCLcB/s400/Screen%2BShot%2B2016-05-29%2Bat%2B12.36.46%2BPM.png)
8. Microservice applications share some important characteristics:
 - Small in size
 - Messaging enabled
 - Bounded by contexts
 - Autonomously developed
 - Independently deployable
 - Decentralized
 - Built and released with automated processes
9. Microservice Layers
 - **Modularized** components 
 - Achieving service **cohesion** comes from defining the right service boundaries and analyzing the semantics of the system. The concept of domains is useful at this layer, whether they are business-oriented or defined by some other axis.
 - The final and most advanced layer to consider in a microservice architecture is its system elements. After breaking the system into pieces through modularization, and addressing the services’ contents through cohesion, it is time to examine the interrelationships between the services. This is where the greatest level of complexity in the system needs to be addressed, but also where the biggest and longest-lasting benefits can be realized.
10. These layered characteristics— _modularized_, _cohesive_, and _systematized_ —help to define a maturity model that serves a number of purposes. First, it classifies the benefits according to phase and goal (speed or safety) as discussed previously. Secondly, it illustrates the relative impact and priority of benefits as scale and complexity increase. Lastly, it shows the activities needed to address each architectural phase.
![](https://www.safaribooksonline.com/library/view/microservice-architecture/9781491956328/assets/msar_0201.png)
11.  A microservice design model comprised of five parts: Service, Solution, Process and Tools, Organization, and Culture.
![](https://www.safaribooksonline.com/library/view/microservice-architecture/9781491956328/assets/msar_0301.png)
12. _Service_: Implementing well-designed microservices and APIs are essential to a microservice system. In a microservice system, the services form the atomic building blocks from which the entire organism is built. If you can get the design, scope, and granularity of your service just right you’ll be able to induce complex behavior from a set of components that are deceptively simple.
13. _Solution_: A solution architecture is distinct from the individual service design elements because it represents a macro view of our solution. When designing a particular microservice your decisions are bounded by the need to produce a single output—the service itself. Conversely, when designing a solution architecture your decisions are bounded by the need to coordinate all the inputs and outputs of multiple services. This macro-level view of the system allows the designer to induce more desirable system behavior. For example, a solution architecture that provides discovery, safety, and routing features can reduce the complexity of individual services.
14. _Process and Tools_: Your microservice system is not just a byproduct of the service components that handle messages at runtime. The system behavior is also a result of the processes and tools that workers in the system use to do their job. In the microservice’s system, this usually includes tooling and processes related to software development, code deployment, maintenance, and product management.
15. _Organization_: How we work is often a product of who we work with and how we communicate.  From a microservice system perspective, organizational design includes the structure, direction of authority, granularity, and composition of teams. 
16. _Culture_: Of all the microservice system domains, culture is perhaps the most intangible yet may also be the most important. We can broadly define culture as a set of values, beliefs, or ideals that are shared by all of the workers within an organization.
17. Things to consider when state the architecture:
 - Reduce Cost
 - Increase Release Speed
 - Improve resilience
 - Enable visibility 
#### Domain-driven Design (DDD)
18.  most large systems don’t actually have a single model. The overall model of a large system is actually comprised of many smaller models that are intermingled with each other. These smaller models are organic representations of relevant business contexts—they make sense in their context and when used within the context they are intuitive for a person who is the subject matter expert of the context.
19. If our service boundaries align to the bounded contexts in our domain, and our microservices represent those bounded contexts, we are off to an excellent start in ensuring that our microservices are loosely coupled and strongly cohesive.
20. Avoiding data sharing improves our ability to treat each microservice as an independently deployable unit. And independent deployability is how we can increase our speed while still maintaining safety within the overall system.
#### API Design for Microservices
21. When considering microservice component boundaries, the source code itself is only part of our concern. Microservice components only become valuable when they can communicate with other components in the system. Communication can be done by _message-oriented_ (AVRO, Kafka, data) and _Hypermedia-driven_ (data and action)
22. _Event Sourcing_: is a great way to atomically update state and publish events. The traditional way to persist an entity is to save its current state. Event sourcing uses a radically different, event-centric approach to persistence. A business object is persisted by storing a sequence of state changing events. Whenever an object’s state changes, a new event is appended to the sequence of events. Since that is one operation it is inherently atomic. A entity’s current state is reconstructed by replaying its events.
23. _Command-Query Responsibility Segregation (CQRS)_: Split the application into two parts: the command-side and the query-side. The command-side handles create, update, and delete requests and emits events when data changes. The query-side handles queries by executing them against one or more materialized views that are kept up to date by subscribing to the stream of events emitted when data changes.
![](https://microservices.io/i/data/cqrs.jpg)
24. One of the core principles of the microservice architectural style is the principle of independent deployability—i.e., each microservice must be deployable completely independent of any other microservice. Some of the most important benefits of the architectural style rely on faithful adherence to this principle.
25. Container technology is used heavily in microservice architecture as to be able to isolate each environment, per jar/war isolation is not strong enough and one jar/war per VM is not practical as too costy.
26. While simply containerizing your application doesn’t lead you to a microservice architecture, most microservices implementations do use containers as they bring unparalleled cost savings and portability for autonomous deployment. Further, we noted that containers were not created for microservices—they have their own purpose and are actually much more widely adopted than microservice architecture. 
27. The role of the API gateway and the core capabilities it provides for the architectural style: security, routing, and transformation/orchestration. 