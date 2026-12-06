# Facts and Dimension Design

    Fact tables store quantitative metrics, while dimension tables provide descriptive context.

Example (Retail):
    - Fact table: Sales_Fact(Date_id, Store_id, Product_id, Revenue, Quantity)
    - Dimension Tables: Product_dim, Store_dim, Date_dim

Key Considerations:
    - Choose correct grain (e.g., daily sales, per product per store)
    - use surrogate keys in dimension tables
    - Apply Slowly Changing Dimensions (SCD) for tracking changes


## Fact Table Structure
    A Fact table contains the numeric measures produced by an opertional measurement event in the real world. 
    At the lowest grain, a fact table row corresponds to a measurement event and vice versa. 
    The fundamental design of a fact table is entirely based on a physical activity and is not influenced by the eventual reports that may be produced. 
    In addition to numeric measures, a fact table always contains foreign keys for each of its associated dimensions.

## Dimension Table Structure
    Every Dimension table has a single primary key column. 
    This primary key is embedded as a foreign key in any associated fact table where the dimension row's descriptive context is correct for that fact table row. 
    Dimension tables are usually wide, flat denormalized tables with many low cardinality text attributes. 
    Dimension table attributes are the primary target of constraints and grouping specification from queries and BI applications.
    The descriptive lables on reports are typically dimension attribute domain values.

## Types of Facts and Dimensions

### Part 1: Type of Dimensions
    Dimension tables store descriptive, textual information about the business. 

#### Slow Changing Dimensions (SCD)

##### SCD Type 0 - Fixed Attribute
    Definition: The value never changes once loaded into the DWH
    Used for: Immutable values like Birthdate, SSN

    Example Table:
    | Customer_ID | Name | City|
    |101| John Doe| New York|

##### SCD Type 1 - Overwrite the old value
    Definition: Only the latest value is kepy. No history is maintained.
    Used for : Typo corrections like name, email
    
    Before change:
    | Customer_ID | Name | City |
    |101| John Doe| New York|

    After change:
    | Customer_ID| Name | City|
    |101|John Doe| chicago|

##### SCD Type 2 - New Row for Each Change
    Definition: Keeps full history with start/end dates or current flag.
    Used for: Historical tracking like address changes.

    Example:
    | Cust_Key | Customer_ID | Name     | City       | Start_Date | End_Date   | Is_Current |
|----------|-------------|----------|------------|------------|------------|------------|
| 1        | 101         | John Doe | New York   | 2020-01-01 | 2023-12-01 | N |
| 2        | 101         | John Doe | Chicago    | 2023-12-02 | 2025-07-17     | N  |

##### SCD Type 3 - Previous Value in Same Row
    Definition: Adds a column for previous value. Keeps limited history
    Used for: Tracking previous city or manager

    Example:
    |Customer_ID| Name| City| Prev_City |
    |101| John Doe| Chicago| New York|

#### Junk Dimensions
    Combines several low-cardinality flags or indicators into one table.
    Example: Flags for "Is Gift Wrapped", "Express Delivery" etc.

#### Role-Playing Dimension
    Same dimension used for multiple roles like Order Date, Ship date.
    This means that the same dimension table is used for different columns in a single fact table.

    Example: Time_date_dim used for Order Date, Ship date

#### Conformed Dimension
    Shared across different fact tables. Example: Customer dimension used in both sales and service datamarts.
    The difference between Role-playing dimension and conformed dimension is that role-playing dimension is used as different columns in same table, while conformed dimension is used in different tables.

### Part 2: Types of Facts
    Facts are numeric measurements that represent business performance metrics.

#### Additive Facts
    Fully summable across all dimensions.
    Used for Sales, Quantity

    Example (Retail):
    | Date_ID | Product_ID| Store_ID| Sales_Amount|Quantity|
    |20261201| P001| S001| 1000$| 2|
    |20261202|P002|S001| 100$|3|
    |20261202|P001|S002|1000$|2|

    here we can sum the sales amount and quantity based on any of the dimensions i.e. Date_id, Product_id and Store_id.

#### Semi-Additive Facts
    Summable Across some dimensions (like location), but not time.
    Used for: Account Balances

    Example (Banking):
    |Date_ID|Account_ID|Branch_ID|Balance|
    |20261201|A123| B001|10000|
    |20261201|A123| B002|20000|
    |20261202|A123| B001|10000|

    Here the summation is possible for Branch ID dimension in order to get meaning full result of how much of total account balance on Dec 1 for the account_id of A123.
    But the summation using Date_Id will not give meaning full result as summation of same account in two different days does not equate to the actual total balance of the account.

#### Non-Additive Facts
    Cannot be summed in any dimensions. Requires average or custom calculations for the result to give some meaning.
    Used for: Profit Margin %, Conversion Rate

    Example:
    | Product_id | Sales | Profit | Profit_margin |
    |----------------|---------|-----------------|
    | P001         | 10000| 2000| 20%             |
    |P002|20000| 6000| 30% 

    if we want the overall profit margin:
        (2000+6000)/(10000+20000) *100 = 26.67%

#### Factless Fact Tables
    Contains only foreign keys. Tracks events or conditions.
    Used For: Attendance, Promotions

    Example (Attendance):
    |Student_ID|Date_ID|Class_ID|
    |ST001|20261201|C001|
    |ST002|20261201|C001|

    Example (Promotion Tracking):
    | Product_ID | Store_ID | Promo_ID |
    |------------|----------|----------|
    | P001       | S001     | PR10   |
    | P002      | S001     | PR11   |
