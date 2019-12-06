* ETL stands for: Extract, Transform and Load
* ELT stands for: Extract, Load, and Transform.

ETL and ELT are acronyms for the process required to migrate and transform information from one data system to another. The functional difference between ETL and ELT relates to the order of the process:

* **ETL**: You extract data, transform it into a compatible structure, and load it into a target data warehouse system—so business intelligence tools can query and analyze it. ETL generally refers to the data transformation process required to use a data warehouse system, such as Amazon Redshift.

* **ELT**: You extract data, immediately load it into the target data lake system, and then transform the data—so business intelligence tools can query and analyze it. ELT generally refers to the data transformation process required to transform data already located in a data lake or warehouse.

<u>**Overview of ETL and ELT**</u>

The ETL and ELT are necessary in data science because information sources [whether they use a structured SQL database or an unstructured NoSQL database] will rarely use the same or compatible formats. Therefore, you have to clean, enrich, and transform your data sources before integrating them into an analyzable whole. That way, your business intelligence platform (like Looker, Chartio, Tableau, or QuickSight) can understand the data to derive insights from it.

Regardless of whether it's ETL or ELT, the data transformation/integration process involves the following three steps:

* Extract: Extraction refers to pulling the source data from the original database or data source. With ETL, the data goes into a temporary staging area. With ELT it goes immediately into a data lake storage system.

* Transform: Transformation refers to the process of changing the structure of the information, so it integrates with the target data system and the rest of the data in that system.

* Load: Loading refers to the process of depositing the information into a data storage system.

<u>**ETL Process in Detail**</u>

**here image**

Online Analytical Processing (OLAP) data warehouses: whether they are cloud-based or on-premise, need to work with relational SQL-based data structures. Therefore, any data you load into your OLAP data warehouse must be transformed into a relational format before the data warehouse can ingest it. As a part of this data transformation process, data mapping may also be necessary to join multiple data sources together based on correlating information (so your business intelligence platform can analyze the information as a single, integrated unit).

That’s why data warehouses require ETL, because the transformations must happens before the loading. Here are some details to understand about ETL:

* **A continuous, ongoing process with a well-defined workflow:** ETL first extracts data from homogeneous or heterogeneous data sources. Next, it deposits the data into a staging area. Then the data is cleansed, enriched, transformed, and stored in the data warehouse.

* **Used to required detailed planning, supervision, and coding by data engineers and developers:** The old-school methods of hand-coding ETL transformations in data warehousing took an enormous amount of time. Even after designing the process, it took time for the data to go through each stage when updating the data warehouse with new information.

* **Modern ETL solutions are easier and faster:** Modern ETL, especially for cloud-based data warehouses and cloud-based SaaS platforms, happens a lot faster. By using a cloud-based ETL solution, like Xplenty, users can instantly extract, transform, and load their data from diverse sources without having programming expertise.

The Biggest Advantages of ETL

One of the biggest advantages of ETL over ELT relates to the pre-structured nature of the OLAP data warehouse. After structuring/transforming the data, ETL allows for speedier, more efficient, more stable data analysis. In contrast, ELT isn't ideal when speedy analysis is desired.

Another significant advantage for ETL over ELT relates to compliance. Often companies regulated by GDPR, HIPAA, or CCPA need to remove, mask or encrypt specific data fields to protect the privacy of their clients. This could involve transforming emails to just the domain or removing the last part of an IP address. ETL provides a more secure way to perform these transformations because it transforms the data before putting it into the data warehouse. In contrast, ELT requires you to upload the sensitive data first. That causes it to show up in logs where SysAdmins can access to it. Also, using ELT to transform data could inadvertently violate the EU's GDPR compliance standards if non-compliant data leaves the EU when uploading it to a data lake. Ultimately, ETL reduces the risk of compliance violations because non-compliant data will never accidentally find its way into a data warehouse or reports. 

Finally, as a data integration/transformation process, ETL has existed for over two decades, which means that there are many well-developed ETL tools and platforms available to assist with your data extraction, transformation, loading needs. Also, data engineers who are skilled and experienced at setting up ETL pipelines are easy to find.

... **Unfinished**

*Sources*

* https://www.xplenty.com/blog/etl-vs-elt/