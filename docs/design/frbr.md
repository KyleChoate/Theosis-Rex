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
4. **Place** – A location

The entities in all three groups are connected to the work entity by a **subject 
relationship**. 

Subject relationships allow for *any of the entities in all three groups*, including a work itself, to be the subject of a work. A work may be about a concept, an object, an event, or place; it may be about a person or corporate body; it may be about an expression, a manifestation, or an item; it may be about another work. 

The logical connection between a work and a related subject entity serves as the basis both for identifying the subject of an individual work and for ensuring that all works relevant to a given subject are linked to that subject.

![Subject Relationship Example](../assets/images/frbr/relationships/subject.svg)  
*Figure 2.3 – A diagram of the subject relationship*




### 2.2 Aggregate and Component Entities

FRBR allows for aggregate and component entities. When discussing recursive relationships, there are a few important definitions:

* **Aggregate** – A whole entity formed by bringing together multiple independent, self-contained works (or expressions/manifestations) into a single collective resource, such as a monograph series (e.g. *The Fathers of the Church*), an anthology, or a collected edition.
* **Component** – An intellectually or artistically distinct part that belongs to, and is dependent upon, a larger whole entity, such as a chapter of a book or an article in a journal.

Entities at the aggregate or component level operate in the same way as entities at the integral unit level; they are defined in the same terms, they share the same characteristics, and they are related to one another in the same way as entities at the integral unit level.  

For example, look at Figure 2.4. The Bible is one work; however, the two testaments may be considered unique works on their own. In each testament, there are many different, unique works with their own authors, as well. Furthermore, if a publisher produces a study Bible with scholarly footnotes at the bottom of each page, that edition is distinct from a standard Bible, forming an aggregate work by combining the biblical text with the separate work of the footnotes.

![Example Aggregate Work](../assets/images/frbr/aggregate_work.png)  
*Figure 2.4 – An example of aggregate and component works inside the Bible*

## 3. Entities in Detail

### 3.1. Work

Review [Group One](#group-one) for details about what a Work entity is. 

![Example Aggregate Work](../assets/images/frbr/entities/work.svg)  
*Figure 3.1 – The work entity*

#### Work Attributes

The following are the attributes associated with works under FRBR. This does not represent the database's implementation, but the conceptual design of FRBR. 

1. **Title of Work** – The name given to a Work. A Work may have several titles, particularly if it has appeared under different names or in different languages. For consistency, one title is generally selected as the *uniform title*, while other titles can be recorded as variants. For example, a Latin work may be identified by the title most commonly used to refer to it in modern scholarship.

2. **Form of Work** – The general kind of creative work it is. Examples include a novel, play, poem, essay, biography, symphony, concerto, sonata, map, drawing, painting, or photograph.

3. **Date of Work** – When the Work was originally created. This is usually recorded as a year, though it may be a range of years. If the date of creation is unknown, the date of its first publication or release may be used instead.

4. **Other Distinguishing Characteristics** – Additional information that helps distinguish a Work from another Work with the same or a similar title. For example, the place of origin might distinguish two medieval plays that share the same title.

5. **Intended Termination** – Whether the Work was conceived as having a definite ending or was intended to continue indefinitely. For example, a completed novel has a definite ending, while an ongoing periodical is intended to continue.

6. **Intended Audience** – The group of people for whom the Work was created. This may be described by age group, educational level, or another relevant characteristic. Examples include children, young adults, adults, and university students.

7. **Context for the Work** – The historical, social, intellectual, artistic, or other circumstances in which the Work was originally conceived. For example, a Work might have been written in response to a particular political movement or within a particular artistic tradition.

8. **Medium of Performance (Musical Works)** – The instruments, voices, or other means for which a musical Work was originally composed. Examples include piano, violin, orchestra, or men's voices.

9. **Numeric Designation (Musical Works)** – A number or identifying code assigned to a musical Work by its composer, publisher, or a musicologist. Examples include an opus number, serial number, or thematic catalogue number, such as the Köchel numbers assigned to Mozart's works.

10. **Key (Musical Works)** – The musical key in which the Work was originally composed. For example, D major or C minor.

11. **Coordinates (Cartographic Works)** – The geographical or celestial coordinates defining the boundaries of the area represented by a map, chart, or other cartographic Work.

12. **Equinox (Cartographic Works)** – The year used as a reference point for a celestial chart or model.


#### Distinguishing Works

TODO

#### Work Relationships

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

