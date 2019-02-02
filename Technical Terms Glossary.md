### CRUD vs REST
REST stands for "representational state transfer", which means it's all about communicating and modifying the state of some resource in a system.

REST gets quite involved, because the theory behind REST gets into leveraging media, hypermedia, and an underlying protocol to manage information on a remote system.

CRUD, on the other hand, is a mnemonic for the common operations you need for data in a database: Create Retrieve Update Delete. But it really doesn't get any deeper than that.

So that's the answer to your question, but I'll mention the common mistake I see when REST and CRUD are discussed together. A lot of developers want to map REST to CRUD directly, because REST over HTTP provides for GET PUT POST and DELETE, while CRUD provides for CREATE RETRIEVE UPDATE DELETE. It's natural to want to map the REST verbs directly to CRUD operations.

However, HTTP uses a "create or update" style, while CRUD separates create and update. That makes it impossible (!) to make a clean, general mapping between the two (!)

GET and DELETE are easy... GET === RETRIEVE, and DELETE === DELETE.

But per the HTTP spec, PUT is actually Create AND Update:

Use PUT to create a brand new object when you know everything about it, including its identifier

Use PUT to update an object (usually with a complete representation of the object)

POST is the "processing" verb, and is considered the "append" verb:

Use POST to append a new object to a collection -- that is, create a new object

POST is also used when none of the other verbs quite fit, as the HTTP spec defines it as the "data processing" verb

If your team is getting hung up on POST, remember that the entire WWW was built on GET and POST ;)

So while there is similarity between REST and CRUD, the mistake I see most teams make is to make an equivalence between the two. A team really needs to be careful when defining a REST API not to get too hung up on the CRUD mnemonic, because REST as a practice really has a lot of additional complexity that doesn't map cleanly to CRUD.

### SOAP vs. REST
SOAP and REST can't be compared directly, since the first is a protocol (or at least tries to be) and the second is an architectural style. This is probably one of the sources of confusion around it, since people tend to call REST any HTTP API that isn't SOAP.

Pushing things a little and trying to establish a comparison, the main difference between SOAP and REST is the degree of coupling between client and server implementations. A SOAP client works like a custom desktop application, tightly coupled to the server. There's a rigid contract between client and server, and everything is expected to break if either side changes anything. You need constant updates following any change, but it's easier to ascertain if the contract is being followed.

A REST client is more like a browser. It's a generic client that knows how to use a protocol and standardized methods, and an application has to fit inside that. You don't violate the protocol standards by creating extra methods, you leverage on the standard methods and create the actions with them on your media type. If done right, there's less coupling, and changes can be dealt with more gracefully. A client is supposed to enter a REST service with zero knowledge of the API, except for the entry point and the media type. In SOAP, the client needs previous knowledge on everything it will be using, or it won't even begin the interaction. Additionally, a REST client can be extended by code-on-demand supplied by the server itself, the classical example being JavaScript code used to drive the interaction with another service on the client-side.

I think these are the crucial points to understand what REST is about, and how it differs from SOAP:

REST is protocol independent. It's not coupled to HTTP. Pretty much like you can follow an ftp link on a website, a REST application can use any protocol for which there is a standardized URI scheme.

REST is not a mapping of CRUD to HTTP methods. Read this answer for a detailed explanation on that.

REST is as standardized as the parts you're using. Security and authentication in HTTP are standardized, so that's what you use when doing REST over HTTP.

REST is not REST without hypermedia and HATEOAS. This means that a client only knows the entry point URI and the resources are supposed to return links the client should follow. Those fancy documentation generators that give URI patterns for everything you can do in a REST API miss the point completely. They are not only documenting something that's supposed to be following the standard, but when you do that, you're coupling the client to one particular moment in the evolution of the API, and any changes on the API have to be documented and applied, or it will break.

REST is the architectural style of the web itself. When you enter Stack Overflow, you know what a User, a Question and an Answer are, you know the media types, and the website provides you with the links to them. A REST API has to do the same. If we designed the web the way people think REST should be done, instead of having a home page with links to Questions and Answers, we'd have a static documentation explaining that in order to view a question, you have to take the URI stackoverflow.com/questions/<id>, replace id with the Question.id and paste that on your browser. That's nonsense, but that's what many people think REST is.

### HTTP vs. REST
HTTP is a protocol used for communication, usually used to communicate with internet resources or any application with a web browser client.

REST means that the main concept you are using while designing the application is the Resource: for each action you want to perform you need to define a resource on which you usually do only CRUD operation, which is a simple task. for that its very convenient to use 4 verbs used in HTTP protocol against the 4 CRUD operations (Get for Read, POST is for CREATE, PUT is for UPDATE and DELETE is for DELETE). that's unlike the older concept of RPC (Remote Procedure Call), in which you have a set of actions you want to perform as a result of the user's call. if you think for example on how to describe a facebook like on a post, with RPC you might create services called AddLikeToPost and RemoveLikeFromPost, and manage it along with all your other services related to FB posts, thus you won't need to create special object for Like. with REST you will have a Like object which will be managed separately with Delete and Create functions. It also means it will describe a separate entity in your db. that might look like a small difference, but working like that would usually yield a much simpler code and a much simpler application. with that design, most of the app's logic is obvious from the object's structure (model), unlike RPC with which you would usually have to explicitly add a lot more logic.

designing RESTful application is usually a lot harder because it requires you to describe complicated things in a simple manner. describing all functionalities using only CRUD functions is tricky, but after doing that your life would be a lot simpler and you will find that you will write a lot shorter methods.

One more restraint REST architecture present is not to use session context when communicating with client (stateless), meaning all the information needs to understand who is the client and what he wants is passed with the web message. each call to a function is self descriptive, there is no previous conversation with the client which can be referenced in the message. therefor a client could not tell you "give me the next page" since you don't have a session to store what is the previous page and what kind of page you want, the client would have to say "my name is yuval, get me page 2 of a specific post in a specific forum". that means a bit more data would have to transfer in the communication, but think of the difference between finding a bug reported from the "get me next page" function in oppose to "get me page 2 of question id 2190836 in stack overflow".

### JavaBean vs POJO
A JavaBean follows certain conventions. Getter/setter naming, having a public default constructor, being serializable etc. See JavaBeans Conventions for more details.

A POJO (plain-old-Java-object) isn't rigorously defined. It's a Java object that doesn't have a requirement to implement a particular interface or derive from a particular base class, or make use of particular annotations in order to be compatible with a given framework, and can be any arbitrary (often relatively simple) Java object.

All JavaBeans are POJOs but not all POJOs are JavaBeans.

A JavaBean is a Java object that satisfies certain programming conventions:

the JavaBean class must implement either Serializable or Externalizable;
the JavaBean class must have a public no-arg constructor;
all JavaBean properties must have public setter and getter methods (as appropriate);
all JavaBean instance variables should be private.

Java is coffee. Coffee comes from coffee beans. Hence the term "Java Bean".

### Symmetric vs. Asymmetric Encryption
Symmetric ciphers: Faster than asymmetric ciphers, but requires a single key that must be shared by the sender and receiver. Getting this key to both parties in a secure fashion is itself a nontrivial (complicated) problem.

Asymmetric ciphers: Slower, but solves the key distribution problem by using two keys, one of which is perfectly fine to share.

### AES Symmetric Encryption algorithm
**AES** is a symmetric encryption algorithm. It uses the same key for encryption and decryption. Large amounts of data can be encrypted using a symmetric encryption algorithm.

**Initialization Vector** (IV) is generated before encryption initialization, which is a number of bytes. Generally, it should be random or pseudorandom. This setting does not allow an attacker to get relations between encrypted messages segments, making a hack more complicate therefore.

### SRA Asymmetric Encryption algorithm
**RSA** — an asymmetric encryption algorithm, based on using public and private keys. A message is encrypted using a public key and can be decrypted only with a private key.

### RAID
RAID(Redundant Array of Independent Disks, originally Redundant Array of Inexpensive Disks) is a data storage virtualization technology that combines multiple physical disk drive components into one or more logical units for the purposes of data redundancy, performance improvement, or both.

### End-to-end Principle
The **end-to-end principle** is a design framework in [computer networking](https://en.wikipedia.org/wiki/Computer_network "Computer network"). In [networks designed](https://en.wikipedia.org/wiki/Network_planning_and_design "Network planning and design") according to this principle, application-specific features reside in the communicating [end nodes](https://en.wikipedia.org/wiki/End_node "End node") of the network, rather than in intermediary nodes, such as [gateways](https://en.wikipedia.org/wiki/Gateway_(telecommunications) "Gateway (telecommunications)") and [routers](https://en.wikipedia.org/wiki/Router_(computing) "Router (computing)"), that exist to establish the network.

### Idempotence
In  [computer science](https://en.wikipedia.org/wiki/Computer_science "Computer science"), the term  _idempotence_  may have a different meaning depending on the context in which it is applied:
  - In [imperative programming](https://en.wikipedia.org/wiki/Imperative_programming "Imperative programming"), a  [subroutine](https://en.wikipedia.org/wiki/Subroutine "Subroutine")  with  [side effects](https://en.wikipedia.org/wiki/Side_effect_(computer_science) "Side effect (computer science)")  is idempotent if the system state remains the same after one or several calls, in other words if the function from the system state space to itself associated to the subroutine is idempotent in the mathematical sense given in the  [definition](https://en.wikipedia.org/wiki/Idempotence#Definition);
  - In [functional programming](https://en.wikipedia.org/wiki/Functional_programming "Functional programming"), a  [pure function](https://en.wikipedia.org/wiki/Pure_function "Pure function")  is idempotent if it is idempotent in the mathematical sense given in the  [definition](https://en.wikipedia.org/wiki/Idempotence#Definition).

###  Request-response
Request–response is a message exchange pattern in which a requestor sends a request message to a replier system which receives and processes the request, ultimately returning a message in response. This is a simple, but powerful messaging pattern which allows two applications to have a two-way conversation with one another over a channel. This pattern is especially common in client–server architectures.

For simplicity, this pattern is typically implemented in a purely synchronous fashion, as in web service calls over HTTP, which holds a connection open and waits until the response is delivered or the timeout period expires. However, request–response may also be implemented asynchronously, with a response being returned at some unknown later time.

### Clicksteam  
On a Web site, clickstream analysis (also called clickstream analytics) is the process of collecting, analyzing and reporting aggregate data about which pages a website visitor visits -- and in what order. The path the visitor takes though a website is called the clickstream.

### PUT vs. POST
PUT is idempotent: if the network is botched and the client is not sure whether his request made it through, it can just send it a second (or 100th) time, and it is guaranteed by the HTTP spec that this has exactly the same effect as sending once.

### De-identification
De-identification is the process of removing identifying information from data. The API detects sensitive data such as personally identifiable information (PII), and then uses a de-identification transformation to mask, delete, or otherwise obscure the data. For example, de-identification techniques can include any of the following:
  - "Masking" sensitive data by partially or fully replacing characters with a symbol, such as an asterisk (\*) or hash (#).
  - Replacing each instance of sensitive data with a "token," or surrogate, string.
  - Encrypting and replacing sensitive data using a randomly generated or pre-determined key.

### Open Services Gateway initiative
OSGi is a Java framework for developing and deploying modular software programs and libraries.
  - The **OSGi specification** describes a modular system and a service platform for the Java programming language that implements a complete and dynamic component model, something that does not exist in standalone Java/VM environments. Applications or components, coming in the form of bundles for deployment, can be remotely installed, started, stopped, updated, and uninstalled without requiring a reboot; management of Java packages/classes is specified in great detail. Application life cycle management is implemented via APIs that allow for remote downloading of management policies. The service registry allows bundles to detect the addition of new services, or the removal of services, and adapt accordingly.

### Zero-day Vulnerability
A zero-day (also known as 0-day) vulnerability is a computer-software vulnerability that is unknown to those who would be interested in mitigating the vulnerability (including the vendor of the target software).
  - In the jargon of computer security, "Day Zero" is the day on which the interested party (presumably the vendor of the targeted system) learns of the vulnerability. Up until that day, the vulnerability is known as a zero-day vulnerability.

### Java RMI
The Java Remote Method Invocation (RMI) system allows an object running in one Java virtual machine to invoke methods on an object running in another Java virtual machine.

### Bounded Context
Bounded Context is a central pattern in _Domain-Driven Design_. It is the focus of DDD's strategic design section which is all about dealing with large models and teams. DDD deals with large models by dividing them into different Bounded Contexts and being explicit about their interrelationships.
![](https://martinfowler.com/bliki/images/boundedContext/sketch.png)

### Event Sourcing
Event sourcing is just the observation that events (i.e., state changes) are a core element of any system. So, if they are stored, immutably, in the order they were created in, the resulting event log provides a comprehensive audit of exactly what the system did. What’s more, we can always rederive the current state of the system by rewinding the log and replaying the events in order.
    - No object relational impedance mismatch (complexity of bridging object model to a mutable row in a relational database)
    - The event sourcing model treats the database as an append-only log of serialized events. It does not attempt to model the state of each entity or the relationships between them directly in the database schema to simplifies the code that writes to and reads from the database.
    - Consistency between transactional data and audit data is assured, because these are actually the same data.
    - Have the ability to analyze the event stream and derive important business information from it.
    - It improves write performance, since all types of events are simply appended to the data store.
    - Event-sourced systems are easy to test and debug.

### CQRS (Command Query Responsibility separation)
 _**Command–query separation** (**CQS**) is a principle of [imperative](https://en.wikipedia.org/wiki/Imperative_programming "Imperative programming")  [computer programming](https://en.wikipedia.org/wiki/Computer_programming "Computer programming")._: It states that every [method](https://en.wikipedia.org/wiki/Method_(computer_science) "Method (computer science)") should either be a _command_ that performs an action, or a _query_ that returns data to the caller, but not both.
    - With the CQRS pattern, the write-side entities focus on the updating commands and you can optimize the read-side for different types of queries and reporting jobs. This separation enables better scalability, since the read-side can be scaled out to many nodes independently of the write-side, and its typically on the read-side that you need massive scalability.

### Reactive Programming
As opposed to something like imperative programming–imperative programming, just as an example, you would have maybe an equation like A = B + C. And as time progresses, B and C change, but A does not. In a reactive programming model, A would change. As B and C were updated, that update would be propagated to A.

### Reactive Architecture
The architecture in and of itself has to provide the tools so that you can program reactively. And in our world, that's being resilient and being elastic, you know, automatically scaleable, and resilience -- not just fault tolerance, but being able to self-heal.

### Facade pattern
The facade pattern (also spelled façade) is a software-design pattern commonly used with object-oriented programming. Analogous to a facade in architecture, a facade is an object that serves as a front-facing interface masking more complex underlying or structural code.