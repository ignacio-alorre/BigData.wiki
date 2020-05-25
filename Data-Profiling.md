It is a process of examining data from an existing source and **summarising information about** that **data**. You **profile data to determine** the **accuracy**, **completeness** and **validity** of your data. Commonly, data profiling is combined with an ETL (Extract, Transform, and Load) process to move data from one system to another.

Data profiling can be helpful in identifying what data quality issues must be fixed in the source, and what data quality issues can be fixed during the ETL process.

### Why Profile Data?

Data profiling allows you to answer the following questions about your data:

* Is the data complete? Are there blank or null values?
* Is the data unique? How many distinct values are there? Is the data duplicated?
* Are there anomalous patterns in your data? What is the distribution of patterns in your data?
* Are these the patterns you expect?
* What range of values exist, and are they expected? What are the maximum, minimum, and average values for given data? Are these the ranges you expect?

Answering these questions helps you ensure that you are maintaining quality data, which — companies are increasingly realizing — is the cornerstone of a thriving business. 

### What Types Of Analysis Are Performed?

**<u>Completeness Analysis</u>**<br>
* How often is a given attribute populated, versus blank or null?

**<u>Uniqueness Analysis</u>**<br>
* How many unique (distinct) values are found for a given attribute across all records? Are there duplicates? Should there be?

**<u>Values Distribution Analysis</u>**<br>
* What is the distribution of records across different values for a given attribute?

**<u>Range Analysis</u>**<br>
* What are the minimum, maximum, average and median values found for a given attribute?

**<u>Pattern Analysis</u>**<br>
* What formats were found for a given attribute, and what is the distribution of records across these formats?


### How Do You Profile Data?

Data profiling can be performed in different ways, but there are roughly three base methods used to analyze the data.

* **Column profiling** counts the number of times every value appears within each column in a table. This method helps to uncover the patterns within your data.

* **Cross-column profiling** looks across columns to perform key and dependency analysis. Key analysis scans collections of values in a table to locate a potential primary key. Dependency analysis determines the dependent relationships within a data set. Together, these analyses determine the relationships and dependencies within a table.

* **Cross-table profiling** looks across tables to identify potential foreign keys. It also attempts to determine the similarities and differences in syntax and data types between tables to determine which data might be redundant and which could be mapped together.

Rule validation is sometimes considered the final step in data profiling. This is a proactive step of adding rules that check for the correctness and integrity of the data that is entered into the system.

### Some Real-World Scenarios

* Data Warehousing / Business Intelligence (DW/BI) projects
  * These projects involve gathering data from disparate systems for the purpose of reporting and analysis. Data profiling 
  can help ensure project success by:
    * Identifying data quality issues that must be corrected in the source system
    * Identifying issues that can be corrected in ETL processing
    * Discovering unanticipated business rules
    * Even potentially providing a “no-go” decision on the project as a whole

* Data conversion / Migration projects
  * These involve moving data from a legacy system to a new system. Data profiling can help reduce project risk by:
    * Identifying data quality issues that must be handled in the code that moves data from the legacy system to the new system
    * Identifying data issues that may require a change to the target (new) system

* Source System Data Quality Initiative
  * These projects endeavor to assess and improve the data quality of a given source system, seeking to fix existing issues as well as avoid those issues in the future. Data profiling can help maximize project ROI by:
    * Highlighting the areas within the system suffering from the most serious and/or numerous data quality issues
    * Identifying issues that may be the result of bad user input or errant system interfaces

### Data Profiling Challenges

Data profiling is often difficult due to the sheer volume of data you’ll need to profile. This is especially true if you are looking at a legacy system. A legacy system might have years of older data with thousands of errors. Experts recommend that you segment your data as a part of your data profiling process so that you can see the forest for the trees.

If you manually perform your data profiling, you’ll need an expert to run numerous queries and sift through the results to gain meaningful insights about your data, which can eat up precious resources. In addition, you will likely only be able to check a subset of your overall data because it is too time-consuming to go through the entire data set.

**Sources**

* https://dzone.com/articles/what-is-data-profiling
* http://ds.datasourceconsulting.com/blog/data-profiling/