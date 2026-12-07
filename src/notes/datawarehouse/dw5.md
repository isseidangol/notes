# ETL Strategies and Data Pipeline Concepts

## ETL Load Strategies

### Full Load
    Definition:
        A Full Load involves extraction all the data from the source system and reloading it entirely into the destination system everytime the ETL process run.

    Use Case Example:
        A small retail store exports daily CSV files of all customer transactions and reloads them into a reporting tool from scratch each night.

    Pros:
        - Simple to implement
        - Ensures complete data consistency
    
    Cons:
        - Highly resource intensive
        - Not scalable for large datasets

### Incremental Load
    Definition:
        Incremental Load only extracts new or changed records since the last successfull ETL run. This is more efficient for large datasets.

    Use Case Example:
        A bank processes millions of transactions daily. Each night's ETL loads only the transactions posted that day using a "Transaction_Date" filter.

    Common Techniques:
        - timestamps (e.g. Last_Modified_Date)
        - Change Data Capture(CDC)
        - Database triggers or audit columns

    Pros:
        - Efficient and faster
        - Minimizes resource usage
    
    Cons:
        - complex to manage
        - requires careful tracking and metadata

#### Change Data Capture (CDC)

    **What is CDC?**
        - CDC is a technique used to identify and capture only the data that has been changed (inserted, updated or deleted) in the source system since the last extraction.
        - It avoids scanning the entire table every time and improves ETL performance.

    ** How does CDC work? **
        There are 3 common ways:
            1. Timestamp column
                - A column like Last_Modified_Timestamp is updated every time a record changes or added.
                - ETL queries only rows where the timestamp > last ETL run.

                Example:
                Table: Customer

                | Customer_ID | Name | City | Last_Modified |
                | 1 | Mahesh babu | Chennai | 2026-12-01 10:00:00 |
                | 2 | Kamal hasan | Pune | 2026-12-05 09:00:00 |

                ETL on dec 3 runs the query:
                ** SELECT * FROM Customer
                WHERE Last_Modified > '2026-12-04 00:00:00'; **
                only kamal hasan's record is fetched as it was updated after the last run.

            2. Audit table or change log table
                - A separate table logs the changes to the base table.
                - ETL reads from this change log.

                Example:
                // CDC using a change log table
                // Source Table: Employee

                | Emp_ID | Name | Department | Salary |
                | 101 | Raj | HR | 50000 |
                | 102 | Priya | IT | 70000 --- 80000 |

                //Step 1: Create a Change Log Table

                ** CREATE TABLE Employee_Change_Log (
                    Log_ID INT AUTO_INCREMENT PRIMARY KEY,
                    Emp_ID INT,
                    Action_Type VARCHAR(10), --'INSERT','UPDATE', 'DELETE'
                    Old_Salary INT,
                    New_Salary INT,
                    Changed_By VARCHAR(50),
                    Change_TimeStamp DATETIME
                );**

                // Step 2: Add a Trigger on Employee Table to Track Updates
                **
                CREATE TRIGGER trg_employee_update
                AFTER UPDATE ON Employee
                FOR EACH ROW 
                BEGIN
                INSERT INTO Employee_Change_log(
                    Emp_ID,
                    Action_Type,
                    Old_Salary,
                    New_Salary,
                    Changed_By,
                    Change_Timestamp
                )
                VALUES(
                    OLD.Emp_ID,
                    'UPDATE',
                    OLD.Salary,
                    NEW.Salary,
                    USER(), --captures DB user
                    NOW()
                )
                END;
                **

                // Step 3: Make a Data Change
                **
                UPDATE Employee
                SET Salary = 80000
                WHERE Emp_ID = 102;
                **

                // This will insert a row in the log table:

                | Log_ID | Emp_ID | Action_Type | Old_Salary | New_Salary | Changed_By | Change_Timestamp |
                | 1 | 102 | UPDATE | 70000 | 80000 | admin_user | 2026-12-02 12:46:00 |

                // Step 4: Your ETL reads from the Change Log Table
                **
                SELECT * FROM Employee_Change_log
                WHERE Change_Timestamp > '2026-12-03 00:00:00';
                **
                
            3. Database-level CDC feature
                - Many databases( e.g. SQL Server, Oracle, PostgreSQL) have built-in CDC features that automatically track changes.

#### Database Triggers

    ** What is a Trigger?**
        A **trigger** is a special SQL object that automatically executes when an INSERT, UPDATE, or DELETE happens on a table.

        You can also use triggers to:
            1. Track changes
            2. Populate change log tables
            3. Enforce business rules

        Example:
            Let's say we want to keep a change history of updates to the Customer table.
            You create a trigger like this:

            **
                CREATE TRIGGER log_customer_update
                AFTER UPDATE ON Customer
                FOR EACH ROW
                BEGIN
                    INSERT INTO Customer_History(Customer_ID, Old_City, New_City, Changed_AT)
                    VALUES(OLD.Customer_ID, OLD.City, NEW.City, NOW());
                END;
            **

            Now, when someone changes a customer's city:

            UPDATE Customer
            SET City = 'Kathmandu'
            WHERE Customer_ID = 1;

            The trigger inserts a row in Customer_History automatically:

            | Customer_ID | Old_City | New_City | Changed_At |
            | 1 | Pokhara | Kathmandu | 2026-12-01 12:10:00 |

## ETL vs ELT

### ETL (Extract - Transform - Load)
    Data is first extracted from source systems, then transformed in an ETL tool or staging area, and finally loaded into the destination (e.g data warehouse)

    Example:
        Using SSIS to extract data from SQL Server, apply transformations, and load it into a dimensional model in a data warehouse.

### ELT (Extract - Load - Transform)
    Data is first extracted and laoded into the data warehouse directly. Then transformations are applied inside the warehouse using SQL or MPP compute power:

    Example:
        Data is loaded into Snowflake as-is, and DBT (data built tool) is used to clean and reshape the data into models.

### Comparison Table

    | Feature | ETL | ELT|
    | Where Transforms | Before loading | After loading |
    | Best For | On-premise systems | Cloud-native architectures |
    | Tools | Informatica, SSIS | Snowflake, BigQuery, Redshift |

## How to Build Data Pipelines
    A data pipeline is an end-to-end process that extracts, transforms and loads (or stores) data from source to destination.

    Steps to build a Pipelines:
        1. Identiy the data source (e.g database, APIs, files)
        2. Extract the data using connectors or agents
        3. Clean and transform data (e.g. joining, type casting, aggregations)
        4. Load into a data store (data lake, data warehousee)
        5. Schedule and monitor the job using tools like Airflow, ADF or cron

    Popular tools:
        - Apache Airflow, Talend, SSIS
        - Azure Data Factory (ADF) , AWS Glue

## Use Cases of ETL/ELT Pipeliens
    **Retail**: Merge POS transactions and product details to analyze sales by category and region.
    **Banking**: Stream transaction data into fraud detection dashboards for real-time analytics.
    **Healthcare**: Clean and aggregate EHR data from various hospitals for unified patient views.
    **E-commerce**: Integrate clickstream data, order history and product catalog for customer segmentation
    **IoT**: Stream sensor readings from devices into a data lake for anomaly detection and predictive maintenance.

### Common terminologies in azure:
    1. Resource Group:
        - A container for Azure resources (e.g. Data Factory, Blob Storage, SQL DB, etc)
        - Helps you manage, organize, and delete related resources together
    
    Example:
        You can create a Resource Group called ETL-Pipeline-Demo and keep your ADF, Blob Storage, and SQL Db under it.

    2. Blob Storage:
        - Azure's file system in the cloud stores unstructed data like:
            - CSV, JSON, XML, Images, Logs, backups, etc
        - Used to store input/output files for ETL, ML models etc
        
    3. Azure Data Factory (ADF)
        - A cloud-based ETL & data integration service
        - Helps you:
            - Extract data from various sources
            - Transform using DataFlow or extenal compute
            - Load into destinations (DB, Blob, APIs)
        
    4. ADF Terminologies
        | Term | Meaning |
        | Pipeline | A logical group of activities to perform a task (e.g. an ETL process) |
        | Activity | A single step (e.g copy, execute SQL, data flow) inside a pipeline |
        | Dataset | Points to you data source (e.g CSV file, SQL table) |
        | Linked Service | Connection configuration to a data source/destination |
        | Integration Runtime (IR) | The compute engine ADF uses to move/tranform data |
        |Trigger | Automates pipeline execution (e.g. time-based, event-based) |

    5. Transformations in ADF (inside Dataflow)
        | Transformation | Use Case |
        | Select | Keep/drop/rename columns |
        | Derived Column | Add new calculated columns |
        | Filter | Filter rows (e.g. length > 60) |
        | Join | Merge datasets (like SQL JOIN) |
        | Union | Stack datasets (like UNION ALL) |
        | Aggregate | Group by, count, sum, avg, etc |
        | Sort | Sort rows by a column |
        | Lookup | Lookup values from another dataset (like VLOOKUP) |

    6. What is Sink in ADF ?
        - **Sink** is destination where your data goes after transformation
        - It can be:
            - Azure Blob Storage (CSV, JSON)
            - Azure SQL Database
            - Data Lake
            - REST API
        Source -> Tranform -> Sink 