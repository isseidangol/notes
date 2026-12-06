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
         
## Components of Data Warehouse

### load manager:
    Load manager is also called the front component. It performs with all the operations associated with the extraction and load of data into the warehouse. These operations include transformations to prepare the data for entering into the Data warehouse.

### Warehouse manager:
    Warehouse manager performs operations associated with the management of the data int he warehouse. It performs operations like analysis of data to ensure consistency, creation of indexes and views, generation of denormalization and aggregations, transformation and merging of source data and archiving and backing-up data.

### Query Manager:
    Query manager is also known as backend component. It performs all the operations related to the management of user queries. THe operations of this data warehouse components are direct queries to the appropriate tables for scheduling the execution of queries

### End-user access tools: 
    THis is categorized into five different groups like 1. Data reporting 2. Query tools 3. Application development tools 4. EIS tools, 5. OLAP tools and data mining tools.

## APPLICATIONS
    - Airlines
    - Banking
    - Healthcare
    - Public sector
    - Telecommunication
    - Retail etc

## ADVANTAGES
    - Data warehouse helps to integrate many sources of data
    - Data warehouse helps to reduce total turnaround time for analysis and reporting
    - Restructuring and Integration make it easier for the user to use for reporting and analysis.
    - Data warehoues allows business users to quickly access critical data from all in one place
    - Data warehouse provides consistent information

## Types of Data warehouse
    There are three main types of Data warehouses (DWH):
        - Enterprise Data Warehouse (EDW):
            It provides decision support service across the enterprise.
            It offers a unified approach for organizing and representing data. 
            It also provide the ability to classify data according to the subject and give access according to those divisions
        - Operational Data store (ODS):
            An ODS iis used to store short term data or data currently in use by operational systems or applications, prior to storage in a data warehouse or datarepository. Thus, it serves as an intermediate database.
            An ODS helps clean and organize data and ensure that it meets business and regulatory requirements. It only supports low level data and allows for the application of limited queries.

## Data Mart
    A datamart is a subset of the data warehouse. It is specially designed for a particular line of busniess such as sales, finance, sales or finance.
    The primary purpose of datamart is to isolate or partition a smaller set of data from a whole to provide easier data access for the end consumer.

### Types of data marts

#### Dependent data marts
    A dependent data mart is created from an existing enterprise data warehouse. 
    It is the top down approach that begins with storing all business data in one central location, then extracts a clearly defined portion of the data when needed analysis.

#### Independent data marts
    An independent data mart is a stand-alone system, created without the use of a data warehouse. It focuses on one subject area or business function.

#### hybrid data marts
    A hybrid data mart combines data from an existing data warehouse and other operational source systems.

