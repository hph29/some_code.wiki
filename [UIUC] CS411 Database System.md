# CS 411 Database System

## 2.1 Conceptual Data Modeling

Why modeling data?

* **What part of the world** should we capture?
* **How do we represent it** to bring useful data to computation

From Idea to Database Application
* Steps in Building a Database Application:
    * Step 0: Plan application. Understand domain/users.
    * Step 1: Conceptual data modeling.
    * Step 2: Physical data modeling.
    * Step 3: Create database. Develop application.

Why Conceptual Modeling First?
* Since we start with knowing the application and the real world, conceptual modeling allows us:
    * Focus on high-level description.
        * Think in terms of the main concepts– things and how they are related.
        * Close to how we think of the real world (and not the computer).
    * Use natural expression.
        * Sketch diagrams (and not writing in computer languages).
    * Bridge to physical modeling.
        * Easy translation/mapping to various physical data models.

## 2.3 ER Models: Basics

ER Model: Entity-Relationship Model
* Proposed by Peter Chen in 1976.
* A diagram language to specify:
    * What information the database must hold.
    * The components of that information.
    * The relationships among the components of that information.
* Output: ER diagram.

Entity Sets and Attributes
* Entity sets
    * Real-world objects distinguishable from others.
    * Characterized by using a set of attributes.
* Attributes
    * Each attribute is a property of an entity.
    * Each attribute has a simple value: string, integers, reals, etc.

Relationships
* Relates two or more entity sets for their interaction.
* **Cardinality** (or degree): Number of entity sets involved.
    * Binary: Two entity sets are related.
    * Multiway: More than two.
* A relationship can have attributes as its properties.

## 2.4 ER Model: More on Relationships
**Many-One** Relationships
* The ONE side:
    * Zero-or-one entity at the “one” side can be related from an entity at the other side.
* The MANY side:
    * Zero-or-more entities at the “many” side can be related from an entity at the other side.

Students --- *Advises* ---> Professors
(Each student can only be advised by zero or one professor, but each professor can advise zero to many students)

**One-One** Relationships
* Each entity at either side relates to **zero-or-one** entity of the other side.

Professors <--- *Teches* ---> Courses
(Each professor can teach zero or one courses, each course can be taught by zero or one professor)

**Many-Many** Relationships
* Each entity at either side relates to zero-or-more entities at the other side.

Students --- *Enrolls* --- Courses
(a student can enroll zero or many courses, a course can be enrolled by zero or many students)

"Exactly-One" in a relationship (round arrow)
Professor (--- *Teches* --- Courses
(a course can only be teached by exactly one professor)

Roles in Relationships
* When an entity set is involved multiple times in a relationship.
* Label each involvement with a **role**.

Drinkers(Husband) <--- *Marries* ---> Drinkers(Wife)

## 2.5 ER Model: Subclasses
Why Subclassing?
* Natural to think of real-world entities as specialization of others.
    * Graduate student is a specialization of student.
    * Ale is a specialization of beer.
* Specialization implies additional attributes.
    * Graduate student has research topic and research adviser.
    * Ale has (different) colors.
* Specialization implies fewer members.
    * Every grad student is a student, but not vice versa.
    * Every ale is a beer, but not vice versa.

Subclasses in ER: IsA Relationships
* An IsA triangle indicates a subclass relationship.
    * Directed– from subclass pointing to the superclass.
* Subclass inherits all attributes of superclass and some more.
* Assume subclasses form a tree.
    * I.e., no multiple inheritance.

## 2.6 ER Model: Constraints

Constraints
* An assertion about the database that must be true at all times.
* Part of the data modeling (and database “schema”).
* Important in database design.

Various Types of Constraints
* Keys: Unique identifier
    * The “netid” at UIUC uniquely identifies a member of it.
* Referential integrity: A referenced entity must exist
    * If a drinker frequents a bar, the bar must exist.
* Many other constraints
    * Domain constraints: Grade ∈{A, B, C, D}. Price ∈ [0, 100].
    * General constraints: BirthDate < EmploymentDate.

Why Constraints Are Important?
* Give more semantics to the data.
* So we can check correctness (consistency) of data.
* So we can enable efficient storage, data lookup, etc.

Keys
* A key can consist of one or more attributes.
    * {id} identifies a student.
    * {name, major} identifies a student.
* Every entity set must have a key.
    * At least the entire set of attributes would form a key.
    * We must capture sufficient attributes to distinguish entities.
* There can be more than one key.
    * We designate one key as the **primary key**, by **underlining** its attributes.
    * No formal way to specify multiple keys other than the primary.
    
Students {**id**, name, major, birthday}

Referential Integrity Constraint
* In a relationship, expressed by a round arrow:
    * A “referencing” entity must reference exactly-one “referenced” entity.
    * A referenced entity must exist.
* I.e., no “dangling pointer” (segmentation fault in programming).

## 2.7 Beyond ER Model: UML

Other Models Exist, but Concepts Similar
* ER model is simple and natural.
* ER model corresponds well to relational model.
    * Relational model is a physical data model, used by relational databases.
    * ER model thus
        * becomes popular conceptual design before concretizing to relational model.
        * provides semantic interpretation for physical “relations”.
* ER model is graphical-- intuitive to create and view.
* Concepts of other models are similar.
* We will contrast with UML (Unified Modeling Language).

ER Model vs. UML:
Relationship → Association and Association Classes

K-way Can Be Expressed as K Binaries
* A multiway relationship is just a combination of (zero or) one entity from each entity set.
* We can represent that combination as an entity.
* That new entity will connect to each entity set with arrows. 

ER Relationship vs. UML Association


|                      | ER Model                     | UML          |
| -------------------- | --------                     | --------     |
| Cardinality          | binary, multiway             | binary       |
| Multiplicity         | arrow, round arrow, <= n     | m..n         |

![](https://i.imgur.com/Gtx3BKV.png)


1. Question 1
Any pair of entities in an E/R diagram can be joined by _____ relationship(s) between them.


exactly one


at most one


**zero or more**

Question 21
point
2. Question 2
The same entity set cannot appear more than once in a given relationship.


**False**


True

Question 31
point
3. Question 3
You are asked to design the database structure for an international hotel chain. The following is a list of requirements for the design that you have to model.

The hotel chain owns many hotels.
Each hotel has the following attributes: a unique building ID (bID), a name that is not necessarily unique, country, state, city and street address.
A hotel contains a set of rooms, each with a room number. Different hotels can have rooms with the same number, but within a hotel the number is unique.
For each room, we associate with it the maximum number of possible occupants.
A room can be occupied by hotel guests between a given check-in and check-out date.
Each guest has a guest ID and a name that is not necessarily unique.
The guest who pays for the room is designated as the payer. This person has an attribute, credit card number, associated with him/her for the credit card that is used to pay for the stay.
If we model hotels using an entity set, hotel, where each entity (i.e., hotel) has the attributes given above, then how many possible non-overlapping keys (i.e., sets of attributes that are disjoint) are there for the entity set hotel? Is it possible to uniquely determine a minimal set of attributes to be the key for hotel? (Note: a set of attributes that form a key is minimal if no smaller set of attributes that also form a key exists.)


(1, no)


(2, no)


(3, yes)


**(2, yes)**

Question 41
point
4. Question 4
Let |C| be the cardinality of a class C, i.e., the number of objects in the class. The following UML diagram imposes some constraints on the cardinalities of classes C1, C2, and C3. Select the combination of cardinalities that is possible.



|C1| = 5, |C2| = 10, |C3| = 1


**|C1| = 10, |C2| = 5, |C3| = 1**


|C1| = 1, |C2| = 5, |C3| = 10


|C1| = 5, |C2| = 1, |C3| = 10


|C1| = 10, |C2| = 1, |C3| = 5

Question 51
point
5. Question 5
You are asked to design the database structure for an international hotel chain. The following is a list of requirements for the design that you have to model.

A hotel contains a set of rooms, each with a room number. Different hotels can have rooms with the same number but within a hotel the number is unique.
The hotel chain owns many hotels
Each hotel has the following attributes: a unique building ID (bID), a name that is not necessarily unique, country, state, city and street address.
For each room, we associate with it the maximum number of possible occupants.
A room can be occupied by hotel guests between a given check in and check out date.
Each guest has a guest ID (gID) and a name that is not necessarily unique.
The guest who pays for the room is designated as the payer.
This person has an attribute, creditCardNumber, associated with him/her for the credit card that is used to pay for the stay.
Guests are modelled using an entity set guest. They are related to room via a relationship reservedBy. What is a good way to model payer? What is/are the attribute(s) for payer? What is/are its key(s)?


As a role payer of guest. Add creditCardNumber as an attribute to guest. Attributes: gID, name, creditCardNumber. Key: gID.


As a role payer of guest. Add creditCardNumber as an attribute to guest. Attributes: gID, name, creditCardNumber. Key: gID, creditCardNumber.


As an entity set payer connected to guest using a many-to-one relationship paid_by. Add creditCardNumber as an attribute to payer. Attributes: creditCardNumber. Key: creditCardNumber.


As a subclass of guest with creditCardNumber as an attribute. Attributes: gID, name, creditCardNumber. Key: gID, creditCardNumber.


As an entity set payer connected to guest using a one-to-many relationship paid_by. Add creditCardNumber as an attribute to payer. Attributes: creditCardNumber. Key: creditCardNumber.


**As a subclass of guest with creditCardNumber as an attribute. Attributes: gID, name, creditCardNumber. Key: gID.**

Question 61
point
6. Question 6
You are asked to design the database structure for an international hotel chain. The following is a list of requirements for the design that you have to model.

The hotel chain owns many hotels
Each hotel has the following attributes: a unique building ID (bID), a name that is not necessarily unique, country, state, city and street address.
A hotel contains a set of rooms, each with a room number. Different hotels can have rooms with the same number but within a hotel the number is unique.
For each room, we associate with it the maximum number of possible occupants.
A room can be reserved by hotel guests between a given check in and check out date.
Each guest has a guest ID and a name that is not necessarily unique.
The guest who pays for the room is designated as the payer. This person has an attribute, credit card number, associated with him/her for the credit card that is used to pay for the stay.
Suppose we have an entity set room related to an entity set guest through a relationship reservedBy. If we wish to record the duration of the guests' stay, i.e., record (checkInDate, checkOutDate), what is the best way to model this?


Add attributes checkInDate and checkOutDate to room.


**Add attributes checkInDate and checkOutDate to the relationship reservedBy.**

Add a relationship stay with attributes checkInDate and checkOutDate connecting room and guest.


Add attributes checkInDate and checkOutDate to guest.

Question 71
point
7. Question 7
We can associate a key with each relationship in an E/R model.

Let  be a relationship among entity sets .

A key for relationship  is defined as a set  consisting of attributes chosen from the attributes of  such that if  and  are two different tuples in , then these two tuples cannot agree on all the attributes of .

Consider the following E/R diagram. What is the smallest possible set of attributes that can make up the key of ?



A9, A10


A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12


**A5, A6, A9, A10**


A1, A2, A3, A5, A6


A1, A5, A9

Question 81
point
8. Question 8
Is it possible for an entity set to have more than one set of keys? Is it possible to have more than one candidate for the primary key?


Yes. No.


**Yes. Yes.**


No. No.


No. Yes.

Question 91
point
9. Question 9
Select the statement that can be inferred from the following E/R diagram. Note that the correct statements need not agree with your common sense.



**Each book can have many writers.**


Each book can have only one writer.


A writer can write more than one book.


All writers have written at least one book.

Question 101
point
10. Question 10
If an entity set F is a subclass of another entity set E, then is every entity in F also an entity in E?


**Yes.**


No.

## 3.1 Physical Data Modeling

Data Modeling Process
Real world --> ER Model Diagrams --> Relational Model(Tables) --> DBMS
               (Conceptual)          (Physical)
               
Physical Data Model is a model used by an actual database system

Conceptual vs. Physical ~ ER Model vs. Relational Model
* Both are used to model data
* ER model
    * Has more concepts: entities, relationships
    * Close to how we view the real world, and thus good for conceptualizing.
    * Does not have computation/operations on its structures
* Relational model
    * Just one concept: relation
    * Good for efficient storage/manipulations on computers
    * Equipped with algebra/operations to define computation on data

## 3.2 Physical Data Modeling

Physical Data Models
* Pre-relational
    * (1960s) Hierarchical Model
        * First database model. Greated in 1960s at IBM
        * Records connected in hierarchies
        * Data Accessed by traversing the hierachies
        * E.g. IBM IMS 1968~Present!
        * ![Image result for Hierarchical Model](https://upload.wikimedia.org/wikipedia/commons/thumb/e/eb/Hierarchical_Model.svg/360px-Hierarchical_Model.svg.png)
    * (1960s) Network Model
        * Inspired by hierarchical model, addressing many resitrictions
        * Extending tree-like hierarchies to more general networls
        * Data accessed by navigation the networks, from any node.
        * Invented by Charlse Backman, winning 1973 Turing Awards
        * Standardized by CODASYL(Conference on Data Systems Languages Consortium) 1969
        * ![](https://i.imgur.com/hx5Gej2.png)
* (1970s) Relational Model
    * By Edgar Codd at IBM Labs, 1969, winning 1981 Turing Award.
    * Motivation: network model encodes access paths fragile inefficient
    * Records stores in relations without fixed inter-connections.
    * Data access by computing over relations
    * Most popular: MySQL, PostgreSQL
    * ![](https://i.imgur.com/o210zeA.png)

* Post-relational
    * (1980s) Object-Oriented
    * (1980s) Object-Relational Model
    * (1990s) Document Model
    * (1990s) Key-Value Model
    * (2000s) Graph Model

Post-Relational Models: Two Driving Forces
* Meeting programming paradigms
    * Driven by the "impedance mismatch" with object-oriented programming
    * (1980s) Object-Oriented
    * (1980s) Object-Relational Model
* Dealing with data in various new settings
    * Driven by applications beyond enterprise data management
    * (1990s) Document Model
    * (1990s) Key-Value Model
    * (2000s) Graph Model

## 3.3 Relational Model

![](https://i.imgur.com/4VzOlG6.png)

Domains

* Each attribute has a **data type**, called its **domain**
* Must be **atomic** type -- simple values, no further structure
* Common types: integer, string, real, ...
* The exact domains supported depend on the system used.
* Example:
    * SQLite: text, integer, real, blob.
    * MySQL: char, varchar, int, float, data, time, year

Schemas of Relations and Databases
* Schema of a RELATION
    * Relation name, attribute names, and their domains
        * Students(id: string, name: string, major: enum(’cs', ’ece', ’ss', ’music’), birthdate: date)
    * May omit domains in notation if they are clear
        * Students(id, name, major, birthdate)
* Schema of a DATABASE
    * A set of relation schemas
    * Students(id, name, major, birthdate)
    * Professors(id, name, dept, course)
    * Courses(number, title, credit
    
Constraints: Part of a Schema
* Key constraint
    * Unique: Attributes must be unique among tuples in the table
    * Primary key: Attributes are the primary key of the table.
* Null constraints
    * Not NULL: Attributes cannot be missing/unspecified.
* Default contraints
    * The default value will be added to records if no other value is specified

Spicifying and Showing Schemas
* Using the SQL language to create tables
* E.g. MySQL
    * Specifying schema for a table
    * Showing schema for a table
![](https://i.imgur.com/tdFm7sq.png)
![](https://i.imgur.com/PCPxPDX.png)

Update: Changing Schemas
* Updates to shcema: Infrequent.
    * Add/delete an attribute
    * Change domains of an attribute
    * Add/delete a table.
* Think of it as coluns vs. rows of a table
    * Rows change much more frequently than columns.
![](https://i.imgur.com/B7jFuJP.png)

## 3.4 From ER to Relational Model

***RULE 1: Entity Set --> Relation***

![](https://i.imgur.com/MT1ZBxO.png)

Rule: Translating entity set E to relation R
* Attribute of R = attributes of E.
* Key of R = key of E

***RULE 2: Relationship -> Relation***
![](https://i.imgur.com/LmbpANU.png)
![](https://i.imgur.com/0N0tSB3.png)

Rule: Translating relationship X of E1...,En to relation R
* Attributes of R = Key attributes of E1...,En plus attributes of X
* Key of R = key of E1,...,En except those "arrowed" (1-1 relationship) eneitites
![](https://i.imgur.com/9x6aSCe.png)

***RULE 3: Combining Many-one Relationship***
Rule: Combine the relation of a many-one relationship with the relation of the "many"-side entitiy set.
![](https://i.imgur.com/BBPn2Gh.png)

## 3.5 Translating Subclasses

Expressing Subclasses in Relations

* Relational model is not object-oriented.
* Object features were motivation for new models.
    * Object-oriented
    * Object-relational

* Several Options for convesion - None perfect
    * ER Approach
    * Object-oriented approach
    * Null-value approach
    * Consider them by critieria:
        * Perfermance for common queries?
        * Space need for typeical data?

Option 1: ER approach
* Subclass entity-set has its own "additional" attributes.
* Relate to superclass via IsA
* Storing subclass as a relation:
    * With only addtional attributes
    * Link to superclass-relation via its key.
* Ex: Beers(**name**, brewer, alcohol), Ales(**name**, color)

![](https://i.imgur.com/oGnYRnA.png)
![](https://i.imgur.com/LQGxB6A.png)

Option 2: The "OO Approach" Store Subclass with OO Inheritance
* Inheritance: Subclass would inherit attributes from superclass
* Store subclass as a relation:
    * With also attributes from the superclass.
* Ex: 
    * Beer(**name**, brewer, alcohol)
    * Ales(**name**, brewer, alcohol, color)

![](https://i.imgur.com/dmGrVMW.png)
![](https://i.imgur.com/XrC3Qwz.png)

![](https://i.imgur.com/0u16fzy.png)

## 3.6 Post-relational: Object-based Modeling

Impedance Mismatch: Database vs. Application Programming

Object-relational impedance mistach--
**Object** (of class) vs. **Tuple** (of relation):
    * **Object identifiers**: Object referenced by identifiers(pointers) while tuples by values.
    * **Nesting**: Object can be nested to contain objects while tuple contains only simple values as attributes.
    * **Methods**: Object has methods while tuple contains only attributes.
    * **Inheritance**: Classes can form subclass hierarchy while relations cannot.
    * **Encapsulation**: Object can hide internal representation

Programming Paradigms --> Object-based

* Object-oriented data model:
    * Extending OO programming languages with database functions
* Object-Relational Data model:
    * Extending RDBMS with object features.
    * Current systems: PostgreSQL
        * Most RDBMS support object festure to various extends

"Object-Relational" Example: Table Inheritance

Table inheritance in PostgreSQL
Beers-Ales scenario, in Object-Relational way:
* Superclass
```
CREATE TABLE Beers(
    name text,
    brewer text,
    alcohol float,
)
```
* Subclass
```CREATE TABLE Ales(color char(10)) INHERITES (Beers)```

Table Inheritance: Interesting complications
* When querying about "Beers", what tables should match?
    * Default is to match not only Beers but also Alse.
* When inserting into "Beers", what tables should match?
    * Seems natural to only insert into Beers.
* How do I limit matching to only tuples in Beers?
    * You say "ONLY Beers" E.g.
        `SELECT name, alcohol FROM ONLY Beers`
* How to expand matching to not only Beers but also Ales?
    * You say "Beers*"

## 3.7 Post-relational: NoSQL Modeling

Dealing with Data in Various New Settings --> NoSQL

* New kinds of data: Web data, social networks, scientific data.
* New requirements
    * Volume --> Scalability
        * Handling extremely large data.
        * Handling extremely many users.
    * Variety --> One model may not fit all
        * Handling very simple to very complex data.
    * NoSQL databases
        * Originally "non SQL" or "non relational"
        * Now "not only SQL"

NoSQL Data Models
* Key-value Model
    * Berkeley DB, Redis
* Document model
    * MongoDB, CouchDB
    * JSON is a popular document model
* Graph Model
    * Neo4j, OrientDB

Key-Value Model
* DB = key-value pairs.
* Key: Any binary sequence given/named by programmers.
* Value: String, or more complex types list, hash, set (as in redis).
* Data model is effectively managed at applications.
* Good for simple data with mostly simple look-up queries.
* e.g., collection of users, look-up password for logging in.

![](https://i.imgur.com/OsIOIoe.png)

Graph Model
* Database = Graph.
* Node = Entities. Edges = Relationships.
* Key concept: Relationship as first class concept.
"Think of the ease and beauty of a well-done, normalized entity relationship diagram: a simple, easy to understand model you can quickly whiteboard with your colleagues and domain experts. A graph is exactly that: a clear model of the domain, focused on the use cases you want to efficiently support.” -- Neo4j Blog, 2016.
* Network data model coming back?
* Subtle differences, but similar in spirit.

Document Model
* DB = Collections of Documents.
* Document encoded in nested structure, e.g., XML, JSON.
* Documents do not necessarily share the same schema.
* But you can enforce a schema (or document validation rules).

JSON: JavaScript Object Notation
* Standard for serializing data object in human-readable format.
* Popularized as common format for browser server data exchange.
* Then backend databases start to store data as JSON too.
* And the idea of document databases emerged.
* Used by different languages/systems beyond JavaScript.

JSON Documents
* Human readable.
* Value: basic types are strings, numbers, booleans, null.
* Object: { field-value pair }, i.e., set of field-value pairs.
* Array: [ value ]
* Nesting: Value can be an embed objects or referenced objects (by object id).
* ![](https://i.imgur.com/Z71Hu7n.png)
![](https://i.imgur.com/MSjh6a6.png)


JSON Schema
* We can mix different kinds of documents in a collection.
* We can also specify the structure of JSON data– by a JSON schema.
* In JSON format. Human readable
* Define structures
    * Set of properties (fields).
    * Type for each property.
    * Constraint for each property.
![](https://i.imgur.com/QWgqmRM.png)


## 4.1 Computing on data

What is "Computation"? Why Computing on Data?

Computation is a process that transforms one or more inputs to one or more oputputs following a well-defined "model" or "algorithm"

Why computation on data?
* cannot use data as is, what we want from data is vary in different situations

Computing on data depends on
What data?
* relation
* key-value pair
* documents
* graph

Examples of data computing framework
* relational data
    * relational algebra: foundation of the SQL query language
    * datalog: popular machanism for interencing with relational data
* graph data
    * graph is well-studied data structure, before it became a database model
    * finding neighbors, nodes matching paths, shortest paths, etc.
* key-value data
    * mapreduce

## 4.2 Relational Algebra

Algebra

Mathematical system with:
* **Operands**: Values to be operated upon 
* **Operators**: Symbols denoting operations that compute over operands and produce new values;

Example:
* Arithmetic algebra
    * Operands: Numbers
    * Operators: Addition, subtraction, multiplication, division, etc.
* Boolean algebra
    * Operands: Truth values false and true
    * Operators: And, Or, Not

Relational Algebra
Operands: relations
Operators: what do we want to computer over one or multiple relations?

Relational Operators
* Operators: relations as input, new relation as output
* Basic operators
    * Reduction: Make one table smaller
        * Selection
        * Projection
    * Combination: combine two tables
        * Set Operation
            * Union, Difference
        * Cartesian Product
    * Renaming: change attribute names
* Derived operations
    * Intersection, complement
    * Join(natural, equi-join, theta-join, semi-join)

## 4.3 - 4.5 Relational Algebra - Basic Operators 

RASQL : Relational Algebra Sql

Operators Operate upon Operands
* Relational algebra computs on relations
* We refer to a relation as operand by its name
* A relation name is an operand, and a RA expression
* What is the simplest relational algebra expression?

Basic Operators:
* Reduction: Make a table smaller.
    * Selection σ (Reduce rows) σ_(subject = "database")_(Books)
    * Projection π (Reduce column) ∏subject, author (Books)
* Combination: combine two table.
    * Set Union ∪
    * Set Difference -
    * Cartesian Product X (Useful for collecting data into one table)
* Renaming ρ:  Change attribute name



If relation R has r unique tuples and relation S has s unique tuples, what are the minimum and maximum numbers of tuples in R∪S ?

Min: min(r, s) ; Max: max(r, s) 

Min: min(r, s) ; Max: r+s 

Min: max(r, s) ; Max: r+s 

Correct 

Min: one is the subset of the other. Max: the two sets are disjoint.

Question 2

_Correct_

1 / 1 points

2. Question 2
-------------

Given the relation **Enrolls(id, number, term)**, how do you find those courses (by their number) that have been taught for _exactly_ one term using relational algebra?

πnumber Enrolls−πnumber (Enrolls ⋈number=number2AND term≠term2 ρid2, number2, term2 Enrolls) 

Correct 

First get all the courses that have been taught for at least one terms. Then find those that have been taught for at least two students. When you take the difference of the two, you get the set of courses that have been taught for exactly one student.

πnumber Enrolls 

πnumber (Enrolls ⋈number=number2 AND term≠term2ρid2, number2, term2 Enrolls)−πnumber Enrolls 

Question 3

_Correct_

1 / 1 points

3. Question 3
-------------

Given the relation **Sells(beer, bar, price)**, how do you use relational algebra to find the most expensive beer across all bars?

πbeer (Sells ⋈price>price2 ρbeer2, bar2, price2Sells) 

πbeer Sells−πbeer (Sells ⋈price>price2ρbeer2, bar2, price2 Sells) 

πbeer Sells−πbeer (Sells ⋈price<price2ρbeer2, bar2, price2 Sells) 

Correct 

First find the beers which are not the most expensive beer. Subtract them from the set of all beers across all bars, we get the set of beers which are the most expensive beer.

Question 4

_Incorrect_

0 / 1 points

4. Question 4
-------------

One popular application of the MapReduce framework is social network analysis. Let (u,v) denote that user u follows user v , and we want to, given a large set of such (u,v) pairs as input, find all the pairs who follow each other in the network. Hint: (a,b) and (b,a) should be considered the same pair. Try to write the map function and the reduce function to compute this information. Recall that the input of the reduce function must be in the form (key, vals), where vals is a list of values. How many items can vals contain for any of your reduce tasks (a reduce task is an instance of calling your reduce function)?

Exactly two.

This should not be selected 

To avoid duplicate pairs, a common approach is to sort them, and use the sroted pair as the key, so that (a, b) and (b, a) will be grouped together. However, in a social network, it is common that the pairs are "asymmetric" such that only one of the two follows the other. So the grouping result may only have one item.

Zero or more, but at most two.

At least one, but at most two.

Question 5

_Correct_

1 / 1 points

5. Question 5
-------------

Given two relations, R(A,B,C) and S(B,D) , which of the following relational algebra expressions is equivalent to σD>3 AND A<8AND D<A (R ⋈ S) ?

πA,B,C,D σD>3 AND A<8 AND D<A AND R.B=S.B (R×S) 

Correct 

Natural join ensures that the output pairs agree on the common attributes and the duplicate attributes are merged in the final projection. Thus there is R.B=S.B in the selection and a projection of A,B,C,D 

πA,B,C,D (R ⋈D>3 AND A<8 AND D<A S) 

σA<8 R ⋈D<A σD>3 S 

Question 6

_Incorrect_

0 / 1 points

6. Question 6
-------------

For this question, consider the following database:

**Employee(EmpID, Ename, Salary, DeptID)**

**Department(DeptID, Dname, MgrEmpID, Budget)**

**Project(ProjID, Pname, DeptID)**

**Works(ProjID, EmpID, Hours)**

Consider the following instance of the database:

![](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/lRzfEvlLEeetIhICvTHYsg_babece073057765f16320dd63e1fedcc_Quiz-3-6-2.png?expiry=1518393600000&hmac=NOCkyp-Lyxlp6hTqqjApkHo3HJ2tGETuY8AkZZuW_z0)

How many tuples will be returned by the following relational algebra? πProjID(Works×Employee) 

4

25

This should not be selected 

Note that Cartesian Product "× " will output all pairs of each tuple from other relation and each tuple from the other. And duplicates won't be kept in projection.

20

5

Question 7

_Correct_

1 / 1 points

7. Question 7
-------------

Which of the following is the correct way to derive intersection R1∩R2 from difference?

R1−R2 

Un-selected is correct 

R1−(R1−R2) 

Correct 

 

R2−(R2−R1) 

Correct 

 

R2−R1 

Un-selected is correct 

Question 8

_Correct_

1 / 1 points

8. Question 8
-------------

Given the relations **Bar****(barName, owner)**, and **Sells(barName, beerName),** how do you use relational algebra to find the pairs of bars (name1, name2) which have the same owner but which never sell the same kind of beer?

**Note** \- For each output pair, it is expected that name1 > name2. This way, no two pairs will contain the same information.

πname1,name2(ρname1,owner1(Bars)⋈name1>name2 AND owner1=owner2ρname2,owner2(Bars)) 

− (πname1,name2(ρname1,owner1,beer1(Bars⋈Sells) 

⋈name1>name2 AND owner1=owner2 AND beer1≠beer2ρname2,owner2,beer2(Bars⋈Sells))); 

πname1,name2(ρname1,owner1(Bars)⋈name1>name2 AND owner1=owner2ρname2,owner2(Bars)) 

− πname1,name2(ρname1,beer1(Sells)⋈name1>name2 AND beer1=beer2ρname2,beer2(Sells)); 

Correct 

The first half (before the difference operator) outputs the pairs of bars that have the same owner.

The second half (after the difference operator) outputs the pairs of bars that sell the same kind of beer.

Take the difference, which outputs the pairs of bars that in the output of the first half but not in the output of the second half. We have the pairs of bars which have the same owner but never sell the same kind of beer.

πname1,name2(ρname1,beer1(Sells)⋈name1>name2 AND beer1=beer2ρname2,beer2(Sells)) 

− πid1,id2(ρname1,owner1(Bars)⋈name1>name2 AND owner1=owner2ρname2,owner2(Bars)); 

πname1,name2(ρname1,owner1,beer1(Bars⋈Sells) 

⋈name1>name2 AND owner1=owner2 AND beer1≠beer2ρname2,owner2,beer2(Bars⋈Sells)); 

Question 9

_Correct_

1 / 1 points

9. Question 9
-------------

Given the relation **Sells(bar, beer)**, how do you use relational algebra to find the bar that sells 2 or more kinds of beer?

πbarσbeer≠beer2(Sells⋈ρbar,beer2(Sells)) 

Correct 

This option uses self-join to find bars that sell more than one kind of beers.

πbar(Sells)−πbar(Sells⋈bar=bar2 AND beer>beer2ρbar2,beer2(Sells)) 

πbar(Sells)−πbar(Sells⋈bar=bar2 AND beer=beer2ρbar2,beer2(Sells)) 

πbar(Sells⋈beer≠beer2ρbar2,beer2(Sells)) 

Question 10

_Correct_

1 / 1 points

10. Question 10
---------------

Given the relation **Sells****(bar, beer)**, how do you use relational algebra to find the bar that sells _exactly_ 2 kinds of beer?

πbar(Sells⋈bar=bar2 AND beer≠beer2ρbar2,beer2(Sells)) 

− πbar(σbar=bar2 AND bar2=bar3 AND beer≠beer2 AND beer2≠beer3 

(Sells⋈(ρbar2,beer2(Sells))⋈(ρbar3,beer3(Sells)))) 

πbar(Sells⋈bar=bar2 AND beer≠beer2ρbar2,beer2(Sells)) 

− πbar(σbar=bar2 AND bar2=bar3 AND beer≠beer2 AND beer≠beer3 AND beer2≠beer3 

(Sells⋈(ρbar2,beer2(Sells))⋈(ρbar3,beer3(Sells)))) 

Correct 

We find the bars that sells at least 2 kinds of beer, then subtract the bars that sells at least 3 kinds of beer.

πbar(σbar=bar2 AND bar2=bar3 AND beer≠beer2 AND beer≠beer3 AND beer2≠beer3 

(Sells⋈(ρbar2,beer2(Sells))⋈(ρbar3,beer3(Sells)))) 

− πbar(Sells⋈bar=bar2 AND beer≠beer2ρbar2,beer2(Sells)) 

πbar(Sells) \[Math Processing Error\]

− πbar(σbar=bar2 AND bar2=bar3 AND beer≠beer2 AND beer≠beer3 AND beer2≠beer3 

(Sells⋈(ρbar2,beer2(Sells))⋈(ρbar3,beer3(Sells))))


1. Question 1
-------------

If relation R has r unique tuples and relation S has s unique tuples, what are the minimum and the maximum numbers of tuples in (σCR) × S , for an arbitrary condition C ?

Min: 1 ; Max: r∗s 

Min: 0 ; Max: r∗s 

Min: s ; Max: r∗s 

This should not be selected 

Note that an empty table's Cartesian product with any table is empty, it is important to examine the size of the tables after every operation.

Question 2

_Correct_

1 / 1 points

2. Question 2
-------------

Given the relation **Enrolls(id, number, term)**, how do you find those courses (by their number) that have been taught for _exactly_ one term using relational algebra?

πnumber Enrolls 

πnumber (Enrolls ⋈number=number2 AND term≠term2ρid2, number2, term2 Enrolls)−πnumber Enrolls 

πnumber Enrolls−πnumber (Enrolls ⋈number=number2AND term≠term2 ρid2, number2, term2 Enrolls) 

Correct 

First get all the courses that have been taught for at least one terms. Then find those that have been taught for at least two students. When you take the difference of the two, you get the set of courses that have been taught for exactly one student.

Question 3

_Correct_

1 / 1 points

3. Question 3
-------------

Given the relation **Sells(beer, bar, price)**, how do you use relational algebra to find the most expensive beer across all bars?

πbeer Sells−πbeer (Sells ⋈price<price2ρbeer2, bar2, price2 Sells) 

Correct 

First find the beers which are not the most expensive beer. Subtract them from the set of all beers across all bars, we get the set of beers which are the most expensive beer.

πbeer Sells−πbeer (Sells ⋈price>price2ρbeer2, bar2, price2 Sells) 

πbeer (Sells ⋈price>price2 ρbeer2, bar2, price2Sells) 

Question 4

_Incorrect_

0 / 1 points

4. Question 4
-------------

In Assignment 3 you had the chance to implement theta join using MapReduce. Now can you implement natural join using MapReduce? Given the two relations shown in the figure, write the map function and the reduce function. Although we have to reformat the input into key-value pairs for MapReduce, keep in mind that the actual attributes of the two relations are still beer, brewer, and price. Assume that every beer has one price only. For simplicity you only need to project the join result to the beer attribute. Recall that the input of the reduce function must be in the form (key, vals), where vals is a list of values. What is the condition under which the reduce function should output the beer?

![](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/Q5H_ifWAEee21A6Q39E2fg_621fadddbd320a201a36bd567014234d_q3q4v3.png?expiry=1518393600000&hmac=TEUdAx5y9SqXn8JX_6rMk1j3m8Rtf-EOhXPS3CHcW_E)

Regardless of any condition, the beer should be output.

If vals contains exactly two items.

If vals contains at least one item.

This should not be selected 

Map outputs with the same key are grouped and sent to the same reducer. If vals contains only one item, one tuple in either Brewer or Price is missing, there should be join output in this case.

Question 5

_Correct_

1 / 1 points

5. Question 5
-------------

Given two relations, R(A,B,C) and S(B,D) , which of the following relational algebra expressions is equivalent to σD>3 AND A<8AND D<A (R ⋈ S) ?

σA<8 R ⋈D<A σD>3 S 

πA,B,C,D σD>3 AND A<8 AND D<A AND R.B=S.B (R×S) 

Correct 

Natural join ensures that the output pairs agree on the common attributes and the duplicate attributes are merged in the final projection. Thus there is R.B=S.B in the selection and a projection of A,B,C,D 

πA,B,C,D (R ⋈D>3 AND A<8 AND D<A S) 

Question 6

_Correct_

1 / 1 points

6. Question 6
-------------

For this question, consider the following database:

**Employee(EmpID, Ename, Salary, DeptID)**

**Department(DeptID, Dname, MgrEmpID, Budget)**

**Project(ProjID, Pname, DeptID)**

**Works(ProjID, EmpID, Hours)**

Consider the following instance of the database:

![](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/lRzfEvlLEeetIhICvTHYsg_babece073057765f16320dd63e1fedcc_Quiz-3-6-2.png?expiry=1518393600000&hmac=NOCkyp-Lyxlp6hTqqjApkHo3HJ2tGETuY8AkZZuW_z0)

How many tuples will be returned by the following relational algebra? πprojID(σEmpID=102 OR EmpID=104(Works)) 

4

2

Correct 

The selection outputs three tuples (10, 102, 40), (20, 102, 20) and (20, 104, 10), and then the projection outputs (10), (20) and (20). However, there won't be duplicate in the output relation of any operator, thus the final output only has two tuples: (10) and (20).

3

5

Question 7

_Correct_

1 / 1 points

7. Question 7
-------------

Which of the following is the correct way to derive intersection R1∩R2 from difference?

R2−R1 

Un-selected is correct 

R2−(R2−R1) 

Correct 

 

R1−(R1−R2) 

Correct 

 

R1−R2 

Un-selected is correct 

Question 8

_Correct_

1 / 1 points

8. Question 8
-------------

Given the relations **Students(sID, major)**, and **Enrolls(sID, cID),** how do you use relational algebra to find the pairs of students (id1, id2) who have the same major but who have never taken the same course?

**Note** \- For each output pair, it is expected that id1 > id2. This way, no two pairs will contain the same information.

πid1,id2(ρid1,cID1(Enrolls)⋈id1>id2 AND cID1=cID2ρid2,cID2(Enrolls)) 

− πid1,id2(ρid1,major1(Students)⋈id1>id2 AND major1=major2ρid2,major2(Students)); 

πid1,id2(ρid1,major1(Students)⋈id1>id2 AND major1=major2ρid2,major2(Students)) 

− (πid1,id2(ρid1,major1,cID1(Students⋈Enrolls) 

⋈id1>id2 AND major1=major2 AND cID1≠cID2ρid2,major2,cID2(Students⋈Enrolls))); 

πid1,id2(ρid1,major1(Students)⋈id1>id2 AND major1=major2ρid2,major2(Students)) 

− πid1,id2(ρid1,cID1(Enrolls)⋈id1>id2 AND cID1=cID2ρid2,cID2(Enrolls)); 

Correct 

The first half (before the difference operator) outputs the pairs of students that have the same major.

The second half (after the difference operator) outputs the pairs of students that have taken the same course.

Take the difference, which outputs the pairs of bars that in the output of the first half but not in the output of the second half. We have the pairs of students who have the same major but have never taken the same course.

πid1,id2(ρid1,major1,cID1(Students⋈Enrolls) 

⋈id1>id2 AND major1=major2 AND cID1≠cID2ρid2,major2,cID2(Students⋈Enrolls)); 

Question 9

_Correct_

1 / 1 points

9. Question 9
-------------

Given the relation **Sells(bar, beer)**, how do you use relational algebra to find the bar that sells 2 or more kinds of beer?

πbar(Sells)−πbar(Sells⋈bar=bar2 AND beer>beer2ρbar2,beer2(Sells)) 

πbar(Sells⋈beer≠beer2ρbar2,beer2(Sells)) 

πbarσbeer≠beer2(Sells⋈ρbar,beer2(Sells)) 

Correct 

This option uses self-join to find bars that sell more than one kind of beers.

πbar(Sells)−πbar(Sells⋈bar=bar2 AND beer=beer2ρbar2,beer2(Sells)) 

Question 10

_Correct_

1 / 1 points

10. Question 10
---------------

Given the relation **Sells****(bar, beer)**, how do you use relational algebra to find the bar that sells _exactly_ 2 kinds of beer?

πbar(Sells⋈bar=bar2 AND beer≠beer2ρbar2,beer2(Sells)) 

− πbar(σbar=bar2 AND bar2=bar3 AND beer≠beer2 AND beer2≠beer3 

(Sells⋈(ρbar2,beer2(Sells))⋈(ρbar3,beer3(Sells)))) 

πbar(Sells⋈bar=bar2 AND beer≠beer2ρbar2,beer2(Sells)) 

− πbar(σbar=bar2 AND bar2=bar3 AND beer≠beer2 AND beer≠beer3 AND beer2≠beer3 

(Sells⋈(ρbar2,beer2(Sells))⋈(ρbar3,beer3(Sells)))) 

Correct 

We find the bars that sells at least 2 kinds of beer, then subtract the bars that sells at least 3 kinds of beer.

πbar(Sells) 

− πbar(σbar=bar2 AND bar2=bar3 AND beer≠beer2 AND beer≠beer3 AND beer2≠beer3 

(Sells⋈(ρbar2,beer2(Sells))⋈(ρbar3,beer3(Sells)))) 

πbar(σbar=bar2 AND bar2=bar3 AND beer≠beer2 AND beer≠beer3 AND beer2≠beer3 \[Math Processing Error\]

(Sells⋈(ρbar2,beer2(Sells))⋈(ρbar3,beer3(Sells)))) 

− πbar(Sells⋈bar=bar2 AND beer≠beer2ρbar2,beer2(Sells))