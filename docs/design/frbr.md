# The FRBR Model

## 1. Overview

We use the International Federation of Library Associations and
Institutions' (IFLA) model, [Functional Requirements for Bibliographic Records (FRBR)](../assets/pdfs/frbr.pdf).

FRBR is a conceptual model designed to describe entities, relationships, and attributes for all types of bibliographic and electronic resources, including books, websites, films, and music.

This conceptual model serves as the foundation for T-Rex's bibliographic data structure.

### 1.1 Entity Relationship Diagrams

Entity Relationship Diagrams (ER Diagrams) are visual blueprints for databases, which show the "things" (entities) it tracks, their properties (attributes), and how they connect (relationships). Since FRBR is a conceptual framework, we will use [Chen's Notion](https://www.chartcraft.dev/chen-notation) for this page. See Figure 1.1 for an example of a one-to-many relationship. 

![Example ER Diagram](../assets/images/frbr/one-to-many.png)  
*Figure 1.1 – An example ER Diagram of a one-to-many relationship*

Diagrams on this page are purely conceptual and may not reflect the final implementation of FRBR. For example, ID numbers and other practical attribute may be excluded from conceptual diagrams of an entity. 

## 2. Model Structure

### 2.1. Basic Entities and Relationships

#### Group One

FRBR identifies four primary entities, commonly referred to as the Group 1 entities:

1. **Work** – A distinct intellectual or artistic creation. 
2. **Expression** – The intellectual or artistic realization of a work. 
3. **Manifestation** – The physical or digital embodiment of an expression. 
4. **Item** – A single exemplar of a manifestation.

The relationships between the entities in Group 1 are shown in Figure 2.1. Pay close attention to the cardinality between entities. 

* A work may be realized through one or more expressions. An expression, however, is the realization of one and only one work. 
* An expression may be embodied in one or more than one manifestation; likewise a manifestation may embody one or more than one expression. 
* A manifestation may be exemplified by one or more than one 
item; but an item may exemplify one and only one manifestation. 

![Group 1 Entity Relationships](../assets/images/frbr/group_one_entities.png)  
*Figure 2.1 – All Group 1 entities and how they relate to each other*

#### Group Two

The entities in the second group represent those responsible for the intellectual or artistic content, the physical production and dissemination, or the custodianship of the entities in the first group.

1. **Person** – An individual
2. **Corporation** – An organization or group of individuals and/or organizations

In Figure 2.2, see that all these relations are many-to-many. An entity in Group 1 must have at least one relation with an entity in Group 2. 

![Group 2 Entity Relationships](../assets/images/frbr/group_two_entities.png)  
*Figure 2.2 – All Group 2 entities and how they relate to Group 1*

#### Group Three

The entities in the third group represent an additional set of entities that serve as the subjects of works.  

The third group includes:

1. **Concept** – An abstract notion or idea (ex: a field of study)
2. **Object** – A material thing
3. **Event** – An action or occurrence
4. **Place** –  A location

Deviating from FRBR, T-Rex has additional relationships between subjects and persons/corporations. This to minimize the redundancy of duplicate tags that are associated with authors more than an individual work. For example, Saint Augustine is an author from the Patristic Era. 

![Group 3 Entity Relationships](../assets/images/frbr/group_three_entities.png)  
*Figure 2.3 – All Group 3 entities and how they relate to Group 1*

### 2.2 Aggregates

FRBR allows for aggregate and component entities. For example, a work may represent a collection of individual works brought together by an editor (e.g., works in the *The Fathers of the Church* series). Additionally, a work may represent an intellectually or artistically discrete component of a larger work, such as an article in a journal, a chapter of a book, paintings inside an art book, etc. 

Entities at the aggregate or component level operate in the same way as entities at the integral unit level; they are defined in the same terms, they share the same characteristics, and they are related to one another in the same way as entities at the integral unit level.  

For example, look at Figure 2.4. The Bible is a work; however, there are many works inside the Bible. The two testaments may be considered unique works on their own. In each testament, there are many different works, too. 

![Example Aggregate Work](../assets/images/frbr/aggregate_work.png)  
*Figure 2.4 – An example of aggregate and component works inside the Bible*

FRBR includes many aggregate and component relationship types across various forms of media. To dumb down this conceptual model, relationships here will typically be depicted in an A->B relationship, where A relatates B. For example, if A=Old_Testament, B=Genesis, relates=Includes, then Old_Testament Includes Genesis. 

To view how FRBR actually represents aggregate and component works, review Sections 5.3.1.1., 5.3.2.1, 5.3.4.1, and 5.3.6.1 in the FRBR handbook. Later sections provide additional information on aggregate and component entities.


## 3. Entities in Detail

### 3.1. Work

Review [Group One](#group-one) for details about what a Work entity is. 

![Example Aggregate Work](../assets/images/frbr/entities/work.png)  
*Figure 3.1 – The work entity*

#### Work Attributes

1. **Form** – The type of creative structure it has, such as a novel, play, poem, essay, symphony, concerto, painting, webpage, or map.
2. **Date** – When year the work was finalized. 
3. **Language** – The initial language of a work. Expressions may differ in language from an initial work. For example, there is only one *Confessions* by Saint Augustine and it is in Latin, but there are many expressions that are English translations. 
4. **Title** – The name of the work. The title should identify the work in the vernacular (i.e., Latin works should be given its translated name). 

#### Distinguishing Works

TODO

#### Aggregate Works

FRBR has a handful of different aggregate works. However, there are only a few that are relevant to T-Rex. 

| Relationship Type | Referential Work | Autonomous Work |


### Expression

TODO

### Manifestation

TODO

### Item

TODO

## Group Two Entities

TODO

## Further Resources

1. **FRBR Simplified** — Andrea Lorenz
   - Format: Video
   - Resource: [YouTube](https://www.youtube.com/watch?v=LPBpP0wbWTg)

   A introduction to the FRBR conceptual model for beginners.

2. **The FRBR Model** — Barbara B. Tillett
   - Format: Presentation / Lecture
   - Resource: [PDF](../assets/pdfs/frbreng.pdf)

   An introduction to the FRBR conceptual model, focusing on how entities relate to each other.

