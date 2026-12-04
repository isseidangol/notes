# Data Warehousing Foundation and Concepts

## OLTP vs OLAP Systems

### Real-World Scenario
    Imagine you are booking a flight on a travel website. You enter your details, select flight, and make a payment. This is an OLTP transaction.
    Later, the airline company analyzes how many flights were booked in the last 6 months, which routes were profitable, and what days had the highest traffic. This is an OLAP in action.

### OLTP (Online Transaction Processing):
    - A system that manages real-time transactional data such as insert, update, delete.
    - Supports daily operations of an organization.
    - Examples: ATM withdrawls, flight booking, retail POS system

### OLAP (Online Analytical Processing):
    - A system that supports decision making and historical data analysis
    - Optimized for complex read (SELECT) queries and aggregations.
    - Exampels: Sales forecasting, performance dashboards, business KPIs.

### key differences:
    | Aspect | OLTP | OLAP |
    |Function| Transaction-oriented| Analysis oriented|
    |Operations| INSERT,UPDATE, DELETE| SELECT, Aggregation|
    |Data| Current, detailed| Historical, summarized|
    |Users| Frontline staff| Analysts, decision makers|
    |Speed| Fast for single records| Fast for bulk records|
    |Examples| Banking system, ERP| Sales dashboard, BI reports|

## What is a Data Warehouse? How it Connects to OLAP and OLTP
    A Data Warehouse (DWH) is a central repository that stores integrated, historical data from various OLTP systems. It supports OLAP systems to perform analysis, reporting, and business intelligence.

    - OLTP systems feed data into DWH via ETL processes
    - DWH provides data to OLAP tools for insights

## Database vs Data Warehouse
    |Aspect| Database (OLTP) | Data Warehouse (OLAP) |
    |Purpose| Manage Daily transactions| Enable historical analysis|
    |data structure| Normalized| Denormalized or Dimensional|
    |Operations| INSERT, UPDATE| SELECT, Aggregrate|
    |Users| Clerks, App users| Business Analysts, Managers|
    |Data Volume| Smaller, current| Large, Historical|
    |Example| Banking system, ERP| Sales analytics platform|

## Use case: Why and How DWH is useful
    A retail chain wants to analyze sales trends across regions.
    Challanges without DWH: Sales data exists in different OLTP systems for each store; which means there is no consolidated view.

### DWH solution:
    - Extracts data from all store system
    - Cleanes and transforms data into a common format
    - Loads intoa central warehouse for unified analysis
    - Enables management to track performance by region, product and time

## Normalization vs Denormalizaition vs Dimensional Modeling

### Normalization
    - Reduces redundancy by organizing data into multiple related tables
    - Used in OLTP systems
    - example: customer table, order table, product table - ALL linked by foreign kets.

### Denormalization
    - Combines related tables to reduce joins and improve read performance
    - Used in OLAP systems for reporting
    - Example: A sales report table with customer and product info togehter.

### Dimensional Modeling:
    - Specialized design for OLAP systems using Fact and Dimension tables.
    - Star and Snowflake schemas are common.

## Practical Examples

### Normalized Design (OLTP):
    - Tables: customers, Orders, Products, Payments
    - Use cases: Adding or updating a customer's order details

###  Denormalized/ Dimensional Model (OLAP):
    - Tables: Sales_Fact, Customer_Dim, Product_Dim, Date_dim
    - Use Cases: Monthly sales analysis per region and product

## Data Warehouse Architecture
    A typical data warehouse architecture is composed of several layers that handle data ingestion, transformation, storage, and presentation

### main components
    - **Data Source Layer** : OLTP systems, flat files, Cloud apps
    - ** ETL Layer** : Extacts, Transforms, and loads data into the warehouse
    - ** Data Warehouse Layer** : Stores structured and historical data
    - ** Data Marts (Optional) **: Focused mini-warehouses for departments
    - ** BI/Analytical Layer** : Dashboards, reports and self service analytics

     **OLTP SYSTEMS** -> **ETL (Extract, Transform, Load)** -> **DATA WAREHOUSE* -> **REPORTING** -> **OLAP**

## Modern Data Warehouse Platforms
    Today, most data warehouses are cloud-based and supprot high scalability, integration, and performance.

### Popular Platforms:
    - **Amazon Redshift**: Fully managed DWH by AWS
    - **Google BigQuery**: Serverless DWH with SQL SUpport and ML integration
    - **Snowflake**: CLoud-agnostic DWH with support for semi-structrued data
    - **Microsoft Azure Synapse Analytics**: Combines DWH and big data analytics

### Key Capabilities:
    - Handles structed and semi-structured data
    - Integrates with real-time pipeline and ML models
    - Pay-as-you-go pricing with auto-scaling

## Quering Data Warehouse
Most modern data warehouses support SQL as the primary query language. In addition, many platforms allow integration with Python, R or BI tools

### Query Langugages:
    - **SQL**: used for querying and aggregating data
    - ** Python or R**: Used via APIs or notebooks for advanced analytics
    - ** BI Tools* : Power BI, Tableau, Looker can connect directly

### Example of SQL Query:
    ** SELECT region, SUM(sales) FROM sales_fact GROUP BY region; **

### Example of DW in Action:
    **Company**: A multinational retail chain like Walmart.
    **Datasources**:
        - OLTP systems: (sales, inventory, CRM, finance, customers, employees)
        - POS Terminals across thousands of stores
        - Supplier and logistics systems

    **Usecases**:
        - Identify top-selling products by region and season
        - Forecast inventory demand based on historical trends
        - Analyze employee productivity or payroll anamolies
        - Executive dashboards for corporate strategy
         
