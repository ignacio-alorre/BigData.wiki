**<u>What is Data Warehouse?</u>**

A data warehouse is a repository for structured, filtered data that has already been transformed into information for a specific purpose. It usually storage large amounts of information designed for query and analysis instead of transaction processing.

**<u>What is Data Lake?</u>**

A Data Lake is a storage repository that can store large amount of structured, semi-structured, and unstructured data. It is a place to store every type of data in its native format with no fixed limits on account size or file. It offers high data quantity to increase analytic performance and native integration.

Data Lake is like a large container which is very similar to real lake and rivers. Just like in a lake you have multiple tributaries coming in, a data lake has structured data, unstructured data, machine to machine, logs flowing through in real-time.

**<u>Data Warehouse Concept:</u>**

Data Warehouse stores data in files or folders which helps to organize and use the data to take strategic decisions. This storage system also gives a multi-dimensional view of atomic and summary data. The important functions which are needed to perform are:

* Data Extraction
* Data Cleaning
* Data Transformation
* Data Loading and Refreshing

**<u>Data Lake Concept:</u>**

A Data Lake is a large size storage repository that holds a large amount of raw data in its original format until the time it is needed. Every data element in a Data lake is given a unique identifier and tagged with a set of extended metadata tags. It offers wide varieties of analytic capabilities.

<u>**Four key differences between a data lake and a data warehouse**</u>

There are several differences between a data lake and a data warehouse. Data structure, ideal users, processing methods, and the overall purpose of the data are the key differentiators.


| Parameters         | Data Lake                                                                                                                                                                                                    | Data Warehouse                                                                                                                                                                               |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Storage            | In the data lake, all data is kept irrespective of the source and its structure. Data is kept in its raw form. It is only transformed when it is ready to be used.                                           | A data warehouse will consist of data that is extracted from transactional systems or data which consists of quantitative metrics with their attributes. The data is cleaned and transformed |
| History            | Big data technologies used in data lakes is relatively new.                                                                                                                                                  | Data warehouse concept, unlike big data, had been used for decades.                                                                                                                          |
| Data Capturing     | Captures all kinds of data and structures, semi-structured and unstructured in their original form from source systems.                                                                                      | Captures structured information and organizes them in schemas as defined for data warehouse purposes                                                                                         |
| Data Timeline      | Data lakes can retain all data. This includes not only the data that is in use but also data that it might use in the future. Also, data is kept for all time, to go back in time and do an analysis.        | In the data warehouse development process, significant time is spent on analyzing various data sources.                                                                                      |
| Users              | Data lake is ideal for the users who indulge in deep analysis. Such users include data scientists who need advanced analytical tools with capabilities such as predictive modeling and statistical analysis. | The data warehouse is ideal for operational users because of being well structured, easy to use and understand.                                                                              |
| Storage Costs      | Data storing in big data technologies are relatively inexpensive then storing data in a data warehouse.                                                                                                      | Storing data in Data warehouse is costlier and time-consuming.                                                                                                                               |
| Task               | Data lakes can contain all data and data types; it empowers users to access data prior the process of transformed, cleansed and structured.                                                                  | Data warehouses can provide insights into pre-defined questions for pre-defined data types.                                                                                                  |
| Processing time    | Data lakes empower users to access data before it has been transformed, cleansed and structured. Thus, it allows users to get to their result more quickly compares to the traditional data warehouse.       | Data warehouses offer insights into pre-defined questions for pre-defined data types. So, any changes to the data warehouse needed more time.                                                |
| Position of Schema | Typically, the schema is defined after data is stored. This offers high agility and ease of data capture but requires work at the end of the process                                                         | Typically schema is defined before data is stored. Requires work at the start of the process, but offers performance, security, and integration.                                             |
| Data processing    | Data Lakes use of the ELT (Extract Load Transform) process.                                                                                                                                                  | Data warehouse uses a traditional ETL (Extract Transform Load) process.                                                                                                                      |
| Complain           | Data is kept in its raw form. It is only transformed when it is ready to be used.                                                                                                                            | The chief complaint against data warehouses is the inability, or the problem faced when trying to make change in in them.                                                                    |
| Key Benefits       | They integrate different types of data to come up with entirely new questions as these users not likely to use data warehouses because they may need to go beyond its capabilities.                          | Most users in an organization are operational. These type of users only care about reports and key performance metrics.                                                                      |

<u>**Data structure: raw vs. processed**</u>

Raw data is data that has not yet been processed for a purpose. Perhaps the greatest difference between data lakes and data warehouses is the varying structure of raw vs. processed data. Data lakes primarily store raw, unprocessed data, while data warehouses store processed and refined data.

Because of this, data lakes typically require much larger storage capacity than data warehouses. Additionally, raw, unprocessed data is malleable, can be quickly analyzed for any purpose, and is ideal for machine learning. The risk of all that raw data, however, is that data lakes sometimes become data swamps without appropriate data quality and data governance measures in place.

Data warehouses, by storing only processed data, save on pricey storage space by not maintaining data that may never be used. Additionally, processed data can be easily understood by a larger audience.

<u>**Purpose: undetermined vs in-use**</u>

The purpose of individual data pieces in a data lake is not fixed. Raw data flows into a data lake, sometimes with a specific future use in mind and sometimes just to have on hand. This means that data lakes have less organization and less filtration of data than their counterpart.

Processed data is raw data that has been put to a specific use. Since data warehouses only house processed data, all of the data in a data warehouse has been used for a specific purpose within the organization. This means that storage space is not wasted on data that may never be used.

<u>**Users: data scientists vs business professionals**</u>

Data lakes are often difficult to navigate by those unfamiliar with unprocessed data. Raw, unstructured data usually requires a data scientist and specialized tools to understand and translate it for any specific business use.

Processed data is used in charts, spreadsheets, tables, and more, so that most, if not all, of the employees at a company can read it. Processed data, like that stored in data warehouses, only requires that the user be familiar with the topic represented.

<u>**Accessibility: flexible vs secure**</u>

Accessibility and ease of use refers to the use of data repository as a whole, not the data within them. Data lakes have no structure and are therefore easy to access and easy to change. Plus, any changes that are made to the data can be done quickly since data lakes have very few limitations.

Data warehouses are, by design, more structured. One major benefit of data warehouses is that the processing and structure of data makes the data itself easier to decipher, the limitations of structure make data warehouses difficult and costly to manipulate.


*Sources:*

* https://www.talend.com/resources/data-lake-vs-data-warehouse/
* https://www.guru99.com/data-lake-vs-data-warehouse.html