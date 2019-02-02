1. The Lagom framework includes libraries and a development environment that support you from development to deployment:
    - a single command builds your project and starts all of your services and the supporting Lagom infrastructure
    - hot reload
    - offer a seamless experience for communication between microservices.
    - supports Event sourcing and CQRS (Command Query Responsibility Segregation) for persistence.
    - creates service clients for you (based on service descriptors), making it extremely easy to invoke and test endpoints.
    - can be deploy to
      - kubernetes
      - dc/os
      - any cloud and on-premise environment

2. Isolation is a prerequisite for resilience and elasticity and requires asynchronous communication between service boundaries

3. Lagom is asynchronous by default — its APIs make inter-service communication via streaming a first-class concept. All Lagom APIs use the asynchronous IO capabilities of Akka Stream for asynchronous streaming; the Java API uses JDK8 `CompletionStage` for asynchronous computation; the Scala API uses `Futures`.

4. Lagom favors distributed persistent patterns in contrast with traditional centralized databases. We encourage — but do not require — an event-sourced architecture for data persistence.

5. Lagom offers a flexible build approach that supports individual and team development, and that can grow over time. You can put all of your microservices in a single sbt or Maven build (or project), each service can be in a separate build, or multiple builds can contain groups of logically related services.
    1. Single build for multiple services:
        - Development of new features often requires simultaneous work on multiple services. Having those services in the same build makes for a frictionless development experience.
        - However, as the number of developers working on a build increases, it can slow down velocity if they get in each other’s way.
    2. Multiple builds, each with a single service or small group of services:
        - Each microservice can be changed independently and move forward faster when isolated. At release time, dependent services can upgrade and use the updated service.
        - However, multiple builds add complexity. You need to publish services to make them available to other services. The implementation needs to import all services on which an individual service depends. Splitting a system into multiple builds describes how to deal with this.

6. When starting out, it often makes sense to keep all services in the same build. A small team can easily work with one build and avoid the lag time and dependencies that arise when systems are divided into multiple builds. As a system and organization evolves, it can make sense to change your approach.

7. Lagom Persistence, Publish-Subscribe, and Cluster are implemented on top of Akka.

8. Internal and external communication: While similar in principle, inter- and intra-service communication have very different needs, and Lagom offers multiple implementation options.
    -  Inter-service communication must use loosely-coupled protocols and message formats to maintain isolation and autonomy.
      - Service calls, either synchronous or asynchronous (streaming), allow services to communicate with each other using published APIs and standard protocols (HTTP and WebSockets).
      - Publishing messages to a broker, such as Apache Kafka, decouples communication even further.
    - Nodes of a single service (collectively called a cluster) require less decoupling. They share the same code and are managed together, as a set, by a single team or individual. For this reason, intra-service communication can take advantage of mechanisms that have less overhead and better performance.
      - Many Lagom components use `Akka remoting` internally, and you can use it directly in your services.
      - `Distributed publish-subscribe` can be used for low-latency, at-most-once messaging between nodes. Limitations include:
        - Network interruptions can cause messages to be lost.
        - When a new instance starts, joins the cluster, and subscribes, it will not receive messages sent before its subscription.
      - This diagram illustrates each of these types of inter- and intra-service communication in a Lagom system distributed across three servers.
      - ![](https://www.lagomframework.com/documentation/1.4.x/java/resources/concepts/ServiceCommunication.png)

9. To be resilient and scalable, a system must support location transparency. This allows you to run instances of the same microservice on multiple hosts, to move instances from one host to another when failures occur, and to scale the number of hosts up and down as load changes.
  - Service registration:
    - A Service Registry collaborates with microservice instances to maintain an up-to-date lookup table. The table includes the host and port for each available microservice instance. As load changes, the system can spawn or destroy instances in any location while continuing to satisfy requests.
    - When booting a Lagom microservice instance, a registrar will register the name of the microservice, the URL and the names of the locatable Service Descriptors on the Service Registry so that they can be located
  - Client-side service discovery:
    - Lagom creates service clients for each Service Descriptor so that applications can interact with Lagom Services.
    - Suppose a non-Lagom app wants to consume a hello service. It can use the Welcome Service Client and simply invoke the hello method. The Welcome Service Client will use the Service Registry to find a valid URL where welcome is available and fulfill the request.
  - Server-side service discovery
    - If you can’t embed a Service Locator on every client, you can use server-side service discovery. This pattern uses a Service Gateway to allow clients to consume endpoints provided by the Service Descriptors registration.
    - For example, a browser can display a hello message to a user by requesting the /hello/steve path from the Service Gateway. The Service Gateway will know which service provides that endpoint and will ask the Service Registry for an instance of that service. The Service Registry will respond with the host and port of the instance where the request can be fulfilled. Finally the Service Gateway will perform the request and return the result to the browser.
10. An immutable object cannot be modified after it was created. Immutable objects have two great advantages:
    - Code based on immutable objects is clearer and likelier to be correct. Bugs involving unexpected changes simply can’t occur.
    - Multiple threads can safely access immutable objects concurrently.

11. In Lagom, immutable objects are required in several places, such as:
    - Service request and response types
    - Persistent entity commands, events, and states
    - Publish and subscribe messages
