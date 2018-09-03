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
  3. Physical Level: files, records, delimiters, data strucutures, indexies, etc.
