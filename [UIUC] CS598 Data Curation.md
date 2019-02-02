# Data Curation

## What is data science?
_Data Science_: concerned with all aspects of the **creation, management, analysis, and communication** of data focusing particularly on the application of computational methods to digital data.  

**Objective** of Data Science: extracting useful knowledge from data.  

**Data Science = Data Curation + Data Analytics**

_Data Curation_: Ensuring that data can be efficiently and reliably found and used; is concerned primarily with the management of data in order to better support the analysis of data.  
_Data analytics_: Employing specific techniques to extract knowledge from data  

## What is data curation?

The _science_ of data curation: research and development on new methods of data management and use; draws on mathematical and engineering methods, but also on methods from social science, law, economics, and other disciplines.   

The _practice_ of data curation: the use and adaptation of data management methods to meet user needs and support data analytics  

Data analytics values: Extraction should be novel, fast, precise, accurate.

Data curation values: Data should be efficient and reliable: findable, useable, legal (thereby supporting novelty, speed, precision, accuracy.)

Data curation is the larger part of data science

## Objectives, activities and methods
Areas of curatorial activities
- Collection: Support the collection and acquisition of data
- Organization: Employ an appropriate data model and use appropriate standards
- Storage:  Support reliable and effective storage
- Preservation: Ensure that data will be understandable and useable in the future
- Discoverability: Support the ability to search for and locate relevant data
- Access: Support the ability to retrieve and distribute data
- Workflow: Support the ability to systematize data workflows
- Identification: Support the ability to identify, authenticate, and validate data
- Integration: Support integration of data from different sources using different data models
- Reformatting: Support reformatting for use by different tools or to match new format standards
- Reproducibility: Support ability to reproduce results, ensuring scientific validity and reliability
- Sharing: Support sharing data between researchers, teams, and institutions
- Communication: Support representation, publishing, and visualizations that provide insight
- Provenance: Support .identifying what inputs, processes, and calculations are responsible for data values
- Modification: Support management of corrections and updates
- Compliance: Ensure compliance to legal, regulatory, and local policy requirements
- Security: Ensure that data is secure from tampering or inappropriate access and distribution.

Methods of curatorial action
- Analysis: To determine needs, and develop relevant data models and metadata, and reformat, correct, or update data.
- Documentation: To record essential information (typically via metadata)
- System design and implementation: To support all data curatorial activities To support the generation and use of data documentation and processing documentation
- Policy: To specify objectives, procedures, practices, and formats.
- Process: To ensure success and efficiency by managing the development of appropriate organizational units and roles, providing training, advocating for change, and managing curatorial activities.

## Data Model
The relational model  
Here a relational model is being used:
 - Relations (tables) are well-suited for data that conceptualized as attribute/value pairs.
 - This particular relational model includes the attributes Title and Date.
 - It is modeling a state of affairs where a novel, Moby Dick, was published in 1851.  

The tree model
 - This particular tree is serialized in XML.
 - tree models are well-suited for data that has a tree-like or hierarchical structure, such as documents. But they can also be used to serialize relations and other model instances.

The entity/relationship model  
  - ER models operate at a high of abstraction, representing the things and relationships of a domain.
  - In this ER schema there are two entity classes: Person and Work; each entity class has several attributes, and there is a relationship (Authored) that obtains between entities in those classes.
  - Both relation and tree data models and be used to implement ER models.

What is data model?
The phrase “data model” has three common senses:  
  1. A type of framework for representing information
  2. A particular framework for representing information (typically specified by a schema)
  3. The application of a particular framework to represent information

Data models typically have three sorts of components:
  1. Structure: sets and tuples, nodes and arcs, …
  2. Things: values, labels, entities, relationships …
  3. Constraints: datatypes, grammars, cardinality …

Often the specification of operations is considered essential:
“A data model is a mathematical formalism with two parts:
  1. A notation for describing data
  2. A set of operations used to manipulate that data” — Ullman, 1988

Data model relationship:
  1. Conceptual Level: Conceptual models, UML or ER models, ontologies.
  2. Logical Level: Relations, Tress, and Triples.
  3. Physical Level: files, records, delimiters, data structures, indexies, etc.

## The problem
What’s The Problem?
  - The situation (circa 1960)
    - Data is stored in radically different ways
    - Interaction with data is immediately and directly via storage methods
    - Explicit and formal conceptualization of data as data is rare (and typically only in human memory)
  - Why is this a problem?
    - Huge operational inefficiencies
    - Lack of functionality
    - Lack of data independence

What’s the Problem?
  - Imagine a large company with many divisions
  - Left to itself each division will probably:
    - (i) conceptualize their domain in different ways
    - (ii) develop different methods of representation and storage
    - (iii) mix processing instructions with data when convenient
  - There will typically be
    - no clear separation between storage methods and the intrinsic structure of the information being represented
    - no general abstract understanding of the nature of the information being represented [other than what is in the memories of staff and programmers]

Storage representations
  - Variable-length fields, delimited
  - Fixed-length fields.

Problem this causes:

With no formally defined general approach application development is arduous.
  - Many different unique access subroutines must be developed, tested, and maintained.
  - Tools developed for different divisions are not interoperable.
  - There cannot be a sustainable 3rd party industry of common applications and tools.
  - Specialized applications (searching, analysis, etc.) must be custom developed, cannot reference high level constructs
  - All tools must be modified often as storage formats change.

There are more problems caused by a lack of a general conception of data:
  - Workflow and transformation cannot be usefully tracked, audited, or logged
  - Documentation cannot exploit a conceptual understanding of the data
  - Documentation must be updated frequently for changes in storage format or processing changes.
  - Data validation and quality assurance is difficult as standard tools for syntax checking, typing, constraint management, etc., cannot   be used.
  - Schemas, if they exist, focus only on storage and do not help us with general data
  management.

As a result, systems and practices are:
Inefficient
  - Error-prone
  - Untrustworthy
  - Difficult to document
  - Difficult to repurpose and reuse
  - Difficult to preserve for future use
  - Dependent on memory and workplace practices
  - Dependent on custom tools and applications

Data Independence
One significant consequence of this chaos is a failure of data independence.
This failure comes in two varieties:
  - Type 1: If the storage method changes, then the end user programs accessing the data will fail to perform as expected. (If the physical storage method changes, then the end user programs accessing the data will fail to perform as expected. For instance, if the storage method switches from a fixed field approach to a delimited field approach then the access programs (and other tools) will return the wrong results.)
  - Type 2: If new kinds of data need to be represented, then again end user programs may fail or give the wrong result. (For instance, if a new attribute is accommodated by adding a delimited field to the right side of a record, then any program or other tool that has been identifying fields by counting delimiters right to left will probably return the wrong result)

## The relational model

The problem, again
We have just described two fundamental problems facing data management:
  - Programs and users interact with data directly via its storage structure (And those storage structures vary wildly).
  - The intrinsic nature of the information is not reflected in the management systems. These systems to not explicitly reflect the attributes, relationships, etc. that are the genuine components of the information being stored and managed.

The solution
  _Conceptualize data as relations (tables) and then map those relations to whatever storage methods are being used_

Relations (aka Tables)

Why it works
  1. The relational model is a simple single high-level abstraction for conceptualizing information;
  2. It is indifferent to the details of physical storage and processing
  3. All interactions with the data are in relational (tabular) terms, such as attributes, values, tuples. Those interactions are translated into instructions expressed in terms of storage data instructions.
  4. Operations on data are based on formally defined, well understood operations from logic
and set theory.

How it works
Many of the problems described earlier are solved or mitigated by this approach
  - Programmers and other users need know nothing about storage methods
  - Programmers can learn a common language and approach to data management
  - Documentation will have a common structure and organization
  - Established mathematical methods may be used (such as set theory and logic)
  - Data from different sources can be integrated more easily
  - Data will be easier to check for validity and quality
  - Data independence is supported:
    - storage methods can be changed without impacting programs
    - new data constructs can be added without impacting programs

Simple and relentless
Conceptualize all information in terms of relations (rows, columns, values)
Whenever you say anything , say it in relations
Whenever you do anything, do it with relations
Whenever you talk, talk in relations
Whenever you think, think in relations
Rows, columns, and values. Nothing else. Ever!
Upload your data in rows and columns, query your data in rows and columns, receive your query
results in rows and columns, only buy software that works on rows and columns, eat, drink and
sleep rows and columns
Pay no attention to how the information is stored— that’s not your problem!
relations, relations, relations, relations
The end

_Whatever you do in the privacy of your own CPU is your business, but the interface you present in public must be: relations._

Relations, from a mathematical POV
  - An n-ary relation on sets A1, A2, …,An is any subset R of A1 x A2 x … x An.
  - Where each set A1, A2, …,An is the set of possible values for an attribute
  - And A1 x A2 x … x An. is the cartesian product of those sets and so is the set of all sets of ntuples (relations) for those attribute values. And R will thus be one of those sets of n-tuples.
The sets Ai are the _domains_ of the relation, and n is the _degree_ of the relation.

Two key principles: abstraction and indirection
Abstraction
  - Our data model is an abstraction; it abstracts away from the transient and varying details of
storage and processing and focuses on the essential features of the data itself.
Indirection
  - Relational data management systems do not directly interact with the stored data
representations, instead they interact indirectly with the stored data representations, via the
relational representation that is mapped to the actual storage representation.

## How is the relational model implement?
The Relational Model In More Detail
  - Terminology
  - Schemas
  - Normalization
  - Constraints
  - Query languages

Relation name, Attributes, Tuples, and Values

Schemas (generally)
Schema: a general term for a specification of how data is or will be organized they may also specify: vocabulary, syntax, data types, attributes, value ranges, etc.
Schemas are written in a schema language.
Most schemas can themselves be processed by software.
Schemas can be used to:
  - configure access and retrieval
  - map between levels of abstraction
  - support validation
  - create structured interfaces for input
  - support inferencing and analysis
  - support format conversions
  - support documentation

Schemas for relations
A simple table schema (or relation schema):
  `AuthorTable (authorID, last, first)`
A simple relational database schema:
  `{
    AuthorTable (authorID, last, first)
    WorkTable (workID, authorID, title, date)
  }`

Functional dependency:
Suppose that whenever two tuples agree on `Author`, they will also agree on `Last_Name`
Then `(WorkId, Author, Title, Date, Last_Name, First_Name)` can be decomposed into `(WorkId, Author, Title, Date)` and `(Author, Last_Name, First_Name)`

Key:
Primary key: Each value for Work attribute identifies one work. Each value for Person attribute identifies one person.
Foreign key: Author references primary key “Person” of “People” table

Normalization and data curation
Understanding functional dependencies is important to data curation because they
  - allow the use of normalization to reduce redundancies that cause error and inconsistency, as well as degrade efficiency of updates and validation
  - allow a developer, user, or analyst to reason about how data may be manipulated or reorganized

Constraints such as key constraints, data types, data ranges, referential integrity, etc. are critical to data curation.
  - They help to model the real world, real states of affairs, with greater complexity and expressiveness than relational model alone
  - They support validation and consistency
  - They reflect what may be assumed by users, application developers, storage structures, curators… etc.

Query languages and data curation
  The relational model supports the use of well-understood query languages, rather than idiosnycratic language based on unique structures.
  This not only supports shared learning, training, documentation, and tools, but ensures that retrieval, views, and calculations have well-defined semantics and will perform as expected.

## Abstraction, indirection, and data independence

Adjusting the mapping manages data independence

Physical data independence
   - The physical schema (storage method) can change without affecting interactions with the data.
   - The problem with direct interactions: if the storage method switches from a fixed field approach to a delimited field approach then the access programs (and other tools) will return the wrong results.
   - The solution: The physical schema - logical schema mapping is adjusted to accommodate the changes.

Adjusting the mapping manages data independence

Logical data independence
  - The logical schema can change without affecting interactions with the data.
  - For instance, if a new attribute is accommodated by adding a delimited field to the right side of a record, then any program or other tool that has been identifying fields by counting delimiters right to left will probably return the wrong result.
  - The solution: Again, the physical schema - logical schema mapping is adjusted to accommodate the changes.

Abstraction implemented with indirection supports data independence

## Text and Document
- Relational databases seem a natural fit for certain kinds of data:
Particularly where the data has this form: something has a value for an attribute
- But most the information in the world is contained not in databases, but in the text of
documents.
- This poses challenges for the relational model:
    1. In the text of a document is not obvious, and may require considerable human
    analysis, to see what is being said about what.
    2. The document’s text itself often needs to be organized and managed (as in
    publishing applications), rather than the data being asserted by the text; most
    documents do not appear to be tabular in nature.

- The promise of digital documents
- This is the grand old dream of radical new functionality. (cf Paul Otlet, Vannevar Bush, Douglas Engelbart, and Ted Nelson)
    - computationally available data items accessible with discipline-specific tools
    (chemical formulae, proteins, equations, etc.)
    - advanced navigation and viewing optimized for domain-specific browsing and analysis,
    - typed hypertext linking with links as first class objects,
    - data-driven interactive diagrams and graphics
    - computable equations,
    - supportive ontological inferencing
    - thoroughgoing interoperability with other tools
    - and so on, and on, and on.

- Are we achieving the promise of digital documents? We are not!!!

Problem is:
    - Huge operational inefficiencies
    - Lack of functionality
    - Lack of data independence
- Creating complex, high-performance documents remains arduous and the results are hardly the sophisticated high-performance information environments we were promised.
- There are so many ways to present text in Documents

The problem results that:
    - Training does not transfer
    - Tools are not interoperable
    - Data from multiple sources cannot be integrated
    - Application development is arduous
    - Documentation is Difficult
    - Validation and assurance is Difficult
    - Specialized application are not supported
    - Schemas are typically not existent or unhelpful.

## solution
A macro is defined to identify the logical component of the text itself not the the intended processing, or the appearance of the that component
Abstraction from storage

In explicitly identifying recurring logical objects (like titles) we abstract away from the varied
and varying details of processing and storage
We then exploit this abstraction by using indirection:
  - Mapping object instances to storage locations
  - Mapping types of objects to processing rules.

Descriptive Markup
- Descriptive markup describes the logical components of documents.
It does not specifiy processing.

Advantages of descriptive markup
Authoring, Editing, Transcribing:
- Composition is simplified
- Writing tools are supported
- Alternative views and links facilitated
Publishing:
- Formatting generically specified and modified
- Apparatus automated
- Output device support enhanced
- Portability maximized
Retrieval and Analysis:
- Information retrieval supported
- Analytical procedures supported
How does this help with data curation
Descriptive markup makes digital documents...
- easier to create
- easier to maintain
- easier to convert (new formats, new delivery software)
- better integrated with workflow in organization
- better integrated with other applications and tools (databases, word processing templates,
indexes,)etc.
- more accessible to varied audiences
- easier to accommodate different technological circumstances (varying hardware, operating
systems, browser software (brands and versions both), connectivity (bandwidth), etc.
- Easier to accommodate different perceptual abilities ( blindness, other sight disabilities, dyslexia,
etc.)
