**Why Is Data Modelling Necessary?**

A data model is a method by which we can organize and store data. It should help us to arrange data according to service, access and use. Appropiate models and storage environments offer the following benefits to big data:

* **Performance**: Good data models can help us quickly query the required data and reduce I/O throughput
* **Cost**: Good data models can significantly reduce unnecessary data redundancy, reuse computing results and reduce the storage and computing costs for the big data system.
* **Efficiency**: Good data models can greatly improve user experience and increase the efficient of data utilization
* **Quality**: Good data models make data statistics more consistent and reduce the possibility of computing errors.

**Relational Database Systems and Data Warehouse**
Data gets stored in tables, and relational theory is used to describe the relationship between data.

**Modeling Methodology for OLTP and OLAP Systems**<br>
The main data operation in the OLTP system is random read/write. The OLTP system mainly employs entity-relationship models that meet 3NF to store data to solve data redundancy problems and inconsistency in transaction processing.

The main data operation in the OLAP system is batch read/write. The OLAP system focuses on data integration and performance of one-off, complex big data queries, and processing instead of inconsistency in transaction processing. Therefore, the OLAP system needs to use different data modeling methods.



**Sources**
* https://dzone.com/articles/a-comparison-of-data-modeling-methods-for-big-data