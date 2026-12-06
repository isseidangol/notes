# Data warehouse Desing Approaches and modeling

## Kimball vs Inmon methodology

### Kimball methodology (Bottom up Apporach)
    The Kimball approach focuses on building Data Marts first using dimensional modeling. These marts are later integrated to form a complete data warehouse.

    Real-time example:
        A retail company creates a separate data marts for sales, inventory and marketing, which is later integrated using conformed dimensions like Date and Product.

    Advantages:
        - Faster delivery of analytics for deparments, quick to setup and build
        - it enables fast data retrieval from the data warehouse as data is segregated into fact tables and dimensions.
        - Easy to understand and query because of star schema, most BI tools work well with star schema.
        - The footprint of the data warehousing environement is small
        - it occupies less space in the database and it makes system management easier
        - Best suited for reporting and dashboards

    Disadvantages:
        - May lead to data redundancy, which can cause data update anaomalies over time.
        - The essesnce of the 'one source of truth' is lost, as data is not fully integrated before serving repoting needs.
        - cannot handle all the enterprise reporting needs becasue the model is oriented towards business processes rather than the enterprise as whole
        - Integration across marts can become complex

    ![kimball model](./images/kimball.png)

### Inmon Methodology (Top-Down approach)
    The Inmon approach focuses on building a centralized, normalized Enterprise Data Warehouse (EDW) first. Data Marts are created from the EDW.

    Real-time example:
        A bank builds a normalized EDW for all customer, account, and transaction data. Later, it extracts Marketing or Risk Management Data Marts as needed.

    Advantages:
        - High data consistency and integration because data update anomalies are avoided because of very low redundancy.
        - the business processes can be understood easily, as the logical model represents the detailed business entities
        - Scales well for large enterprise system because the data warehouse is very flexible to changes
        - Reports can be handled across enterprise
        - ETL process is very less prone to errors.

    Disadvantages:
        - Takes longer to deliver business value, as the intial setup and delivery will take more time
        - Complex design and development as it involves more tables and joins
        - Need resources who are experts in data modeling and of the business itself. These type of resources can be hard to find and are often expensive.
        - More ETL work is needed as the data marts are built from the data warehouse.

    ![Inmon model](./images/Inmon.png)

## Star Schema vs Snowflake Schema
    Dimensional modeling structures data into Faact and Dimension tables. Two common schemas are Star and Snowflake.

### Star Schema
    In Star Schema, Fact Table is at the center and directly connected to denormalized dimension tables.

    Example: Sales_Fact table with direct links to Product_dim, Customer_dim, Time_dim

    Advantages:
        - simple to understand and write queries
        - optimized for query performance

    Disadvantages:
        - some redundancy in dimensions

    ![Star Schema](./images/starSchemaVsSnowFlake1.png)

### Snowflake Schema
    In Snowflake Schema, dimension tables are normalized into multiple related tables.

    Example: Product_dim is split into Product -> Category -> Department

    Advantages:
        - Less redundancy in dimensions
        - Better data integrity

    Disadvantages:
        - More complex joins
        - Slower performance for large queries
    
    ![SnowFlake Schema](./images/starSchemaVsSnowFlake2.png)