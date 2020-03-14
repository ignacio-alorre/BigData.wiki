### 1- What is big data?

We consider Data in the category of Big Data depending on the following three features:

**Volume**
When data is too big that needs to be distributed to be processed. Usually this happens when reaching the Terabyte.

**Velocity**
Requires to be processed a High Speed. For real time applications should be able to Extract/Transform/Load data in almost near real time. For batch applications, which usually contains bigger amount of data, they goes to the range of hours.

**Variety**
Big Data architectures should be able to handle a broad variety of data, since feeds may come from different source types. Besides structured data, we can go to unstructured text, audio or images.

### 2- What is a star schema?

It is the simplest style of data mart schema and it is used to develop data warehouses and dimensional data marts. The star schema consists of one or more fact tables referencing any number of dimension tables.

**Model**

The star schema separates business process data into:

* **Facts**: which hold the measurable quantitative data about a business. Examples: sales price, sale quantity, or physical measures as time, distance, speed and weight measurements. 

* **Dimensions** which are descriptive attributes related to fact data. Examples: product models, product colors, product sizes, geographic locations, and salesperson names

**Fact Tables**

Fact tables record measurements or metrics for a specific event. Fact tables generally consist of numeric values, and foreign keys to dimensional data where descriptive information is kept. Fact tables are designed to a low level of uniform detail (referred to as "granularity" or "grain"), meaning facts can record events at a very atomic level. This can result in the accumulation of a large number of records in a fact table over time. Fact tables are defined as one of three types:

* **Transaction fact tables**: record facts about a specific event (e.g., sales events)
* **Snapshot fact tables**: record facts at a given point in time (e.g., account details at month end)
* **Accumulating snapshot tables** record aggregate facts at a given point in time (e.g., total month-to-date sales for a product)

Fact tables are generally assigned a surrogate key to ensure each row can be uniquely identified. This key is a simple primary key.

**Dimension Tables**

Dimension tables usually have a relatively small number of records compared to fact tables, but each record may have a very large number of attributes to describe the fact data. Dimensions can define a wide variety of characteristics, but some of the most common attributes defined by dimension tables include:

* **Time dimension tables** describe time at the lowest level of time granularity for which events are recorded in the star schema
* **Geography dimension tables** describe location data, such as country, state, or city
* **Product dimension tables** describe products
* **Employee dimension tables** describe employees, such as sales people
* **Range dimension tables** describe ranges of time, dollar values or other measurable quantities to simplify reporting

Dimension tables are generally assigned a surrogate primary key, usually a single-column integer data type, mapped to the combination of dimension attributes that form the natural key.

**Benefits**

Star Schemas are denormalized, meaning the typical rules of normalization applied to transactional relational databases are relaxed during  start-schema design and implementation. The benefits are:

* **Simpler queries**: Star-schema join logic is generally simpler than the join logic required to retrieve data from a highly normalized transactional schema.
* **Simplified business reporting logic**
* **Query performance gains**: Star schemas can provide performance enhancements for read-only reporting applications
* **Fast aggregations**
* **Feeding cubes**

### 3- How do you choose the type of tools to use for big data use cases?

Things you should consider when choosing the right technology:

**1. Does your organization already have a big data platform?**

The reason is some technologies work are easier to integrate with each other, for example all those which belong to Hadoop Ecosystem. 

**2. Are you going to insert data in your system in Real Time or in Batch?

If you are expecting to receive data in Real Time you will need a pipeline similar to Kafka+Spark-Streaming+Hbase/ES.
Or in case you need to store data in hdfs directly: Kafka+Flume+HDFS

If you are expecting to receive data in batches, let's say from an Oracle Database, you can use Sqoop.

**3. How fast do you need to query/consume this information**

If the information is going to be used for analytics you can use Spark-SQL+Hive/Impala

If the information needs to be queried in almost real time the best option will be ES

**4. What type of data are you expecting to receive?**
If you are planning to receive semi-structured data, you can store it in ES/HBase

If you are planning to receive structured data you can use Hdfs+Hive

**5. Are you expecting Updates/Insert?**

If you are planning to update the partially records it is better to go for technologies like ES/Hbase

**6. Are you going to analyse data based on complex filters?**

In the case you need to use the data for complex analysis where you need to filter the returned records based on the value of one or more columns, then Hive can be your better option

[TODO: Continue here, maybe segregating the technologies in types, ETL]


### 4- Types of Data Models

There are mainly three different types of data models:

* **Conceptual**: This Data Model defines **WHAT** the system contains. This model is typically created by Business stakeholders and Data Architects. The purpose is to organize, scope and define business concepts and rules.

* **Logical**: Defines **HOW** the system should be implemented regardless of the DBMS. This model is typically created by Data Architecs and Business Analysts. The purpose is to develop technical map of rules and data structures.

* **Physical**: This Data Model describes **HOW** the system will be implemented using specific DBMS system. This model is typically created by DBA and developers. The purpose is actual implementation of the database.


**<u>Conceptual Model</u>**

The main aim of this model is to establish the entities, their attributes, and their relationships. In this Data modeling level, there is hardly any detail available of the actual Database structure. The 3 basic tenants of Data Model are:

* **Entity**: A real-world thing
* **Attribute**: Characteristics or properties of an entity
* **Relationship**: Dependency or association between two entities

For example:

* Customer and Product are two entities. Customer number and name are attributes of the Customer entity
* Product name and price are attributes of product entity
* Sale is the relationship between the customer and product

**<u>Characteristics of a conceptual data model</u>**

* Offers Organisation-wide coverage of the business concepts.
* This type of Data Models are designed and developed for a business audience.
* The conceptual model is developed independently of hardware specifications like data storage capacity, location or software specifications like DBMS vendor and technology. The focus is to represent data as a user will see it in the "real world."

Conceptual data models known as Domain models create a common vocabulary for all stakeholders by establishing basic concepts and scope.

**<u>Logical Data Model</u>**

Logical data models add further information to the conceptual model elements. It defines the structure of the data elements and set the relationships between them.

The advantage of the Logical data model is to provide a foundation to form the base for the Physical model. However, the modeling structure remains generic.

At this Data Modeling level, no primary or secondary key is defined. At this Data modeling level, you need to verify and adjust the connector details that were set earlier for relationships.

**Characteristics of a Logical data model**

* Describes data needs for a single project but could integrate with other logical data models based on the scope of the project.
* Designed and developed independently from the DBMS.
* Data attributes will have datatypes with exact precisions and length.
* Normalization processes to the model is applied typically till 3NF.

**<u>Physical Data Model</u>**

A Physical Data Model describes the database specific implementation of the data model. It offers an abstraction of the database and helps generate schema. This is because of the richness of meta-data offered by a Physical Data Model.

This type of Data model also helps to visualize database structure. It helps to model database columns keys, constraints, indexes, triggers, and other RDBMS features.

**Characteristics of a physical data model:**

* The physical data model describes data need for a single project or application though it maybe integrated with other physical data models based on project scope.
* Data Model contains relationships between tables that which addresses cardinality and nullability of the relationships.
* Developed for a specific version of a DBMS, location, data storage or technology to be used in the project.
* Columns should have exact datatypes, lengths assigned and default values.
* Primary and Foreign keys, views, indexes, access profiles, and authorizations, etc. are defined.

## 5- Describe the analytics pipelines you manage and the components?

Once we model the data, we expose it using Hive and Impala tables. On top of them the BI team create Dashboards and Reports using Microstrategy



**Sources**

* https://en.wikipedia.org/wiki/Star_schema
* https://www.computerworld.com/article/2475840/8-considerations-when-selecting-big-data-technology.html
* https://www.guru99.com/data-modelling-conceptual-logical.html
