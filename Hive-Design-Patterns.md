[TODO] - Move this to Hive section

Typically the data ingestion process involves following scenarios to add new set of data to the Hadoop layer.

* **Complete Load**: In this method, entire table/partition is truncated and then added with new full set of data.

* **Append Load**: New data is appended to existing data for each batch of data refresh.

* **Insert or Update Ingestion**: In this method, data with new key is inserted to the table, whereas if the relevant key already exists in partition/table then record is updated with latest info.

For the demonstration we will use a table named Orders. Orders table is in JSON format and contains below fields:

```
ID
Order_ID
Product_ID
Product_Name
Quanity
Product_Price
Customer_Id
Customer_Name
Order_Date
```

**<u>Step 1: Create Hive Stage</u>**

First step in creating data pipelines is preparing and ingesting data to stage table. Data from source system is fetching using Hadoop API and then stored in HDFS stage location. An external stage table is created pointing to this location.

In the following examples, the stage table for ```order``` data is defined in "/user/dks/datalake/orders_st", is HDFS landing location where incremental data is stored.

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS orders_stg (
id string,
customer_id string,
customer_name string,
product_id string,
product_name string,
product_price string,
quantity string,
order_date string,
src_update_ts string
);

ROW FORMAT SERDE 'org.apache.hive.hcatalog.data.JsonSerDe'LOCATION '/user/dks/datalake/orders_stg'; //source data location
```

# Alter Table
Primary Key
```sql
ALTER TABLE tbl_kunde ADD PRIMARY KEY (id_kunde);
CREATE TABLE msg;
CREATE EXTERNAL TABLE IF NOT EXISTS orders_stg (
id string,
customer_id string,
customer_name string,
product_id string,
product_name string,
product_price string,
quantity string,
order_date string,
src_update_ts string
);
```