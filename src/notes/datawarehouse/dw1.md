# Database and Datawarehouse Design

# Part 1: Designing the database - considerations, normalization, denormalization and one end-to-end example

## Design consideration
    Database design is deciding what to store, how to structure it, and how each of the pieces relate to one another. So the data remains correct, fast to process, and easy to change.

### Desigin happens at three level
    1. Conceptual
        - Which things and relationship matters to the business? 
        - Output of the conceptual design is the ER Diagram
        - This is for the designer and the business
    2. Logical
        - Turns entities into tables, columns, and keys.
        - Decide what matters for the normalization, whether the normalization is required and to what extent the normalization needs to be done.
        - Output: Relational Schema not tied to any database
    3. Physical
        - Build it on a real database: data types, indexes, partitions, shardings, chunking
        - Ouput : CREATE TABLE scripts
        - PostgreSQL, MySQL, SQL Server
    
    Example: "A customer places an order" -> customers and order tables linked by the customer_id -> BIGINT keys plus an index on the orders.customer_id

### Eight things to consider before building the Database or datawarehouse
    1. Requirements:
        Entities, Rules, and the Questions users ask. This defines the business logic of the application and the process. Understanding of the process and the rules heavily carries the rest of the design process.
        ER models, Business rules

    2. Workload:
        Many small writes or big analytical reads?
        This is required to be considered for the designing of the database or the datawarehouse based on the requirement of the task. 
        OLTP refers to the Online Transaction Process, meaning that there is going to be large number of reads and writes in the server, that is used for running of the application.
        OLAP refers to the Online Analytical Process, meaning that the database or dw is going to store the current with the historical data, that is used for the data analysis for the business trajectory.
    
    3. Integrity:
        Rules that must never be broken
        PK, FK, UNIQUE, CHECK
    
    4. Performance:
        Which queries must return fast?
        Indexing, partitioning

    5. Scale:
        Data volume today and growth per year
        Data types, archiving

    6. Security:
        Authentication, Authorization, IAM role
        Who can see which data?
        What personal data can be stored?
        Roles, Masking, Encryption

    7. Maintainability:
        Names anyone can read, one convention.
        Using different convention and senseless column names could lead to misunderstanding while understanding database
        snake_case, data_dictionary
    
    8. Recovery:
        Data loss can occur at any time, it could be soft loss (loss of data due to network issues) or the hard loss(physical damages to the servers)
        So recovery measures like Backups, history, and an audit trail must be done in a regular basis.
        created_at, backups, logs should be maintained.

### Keys: How rows are identified and linked:

|       keys          |         Meaning        |     example using food app     |
|---------------------|------------------------|--------------------------------|
|Primary Key (PK)| Uniquely identify each row; can never be null | customer_id in customers|
|Candidate Key | Any column sets that can be primary key| customer_id, phone_number|
|Composite Key | A PK made from two or more columns| (order_id, item_id) in order_items|
|Foreign Key| Points to the PK of another table| orders.customer_id -> customers|
|Natural Key| A real-world value with meaning| phone_number, email|
|Surrogate Key| System-generated, no business meaning| auto-increment or UUID order_id|

### Functional Dependency: the idea behind normalization
    A -> B means if you know A, there is exactly one B

## Normalization

### Unnormalized
    The unnnormalized dataset hold everything in the same table. It looks convenient, however there are repeating information for the same document. so in order to change something there must be mannal syncing of the changing it into all the places. For example, in the table below if you want to change the single city name from kathmandu to pokhara, or change the phone number of annie, or add a restaurant nobody has ordered from yet, you would have to change it into every row that it is present in, and there is going to be blank spaces for the rest of the column for the restaurant nobody has ordered from.

    | order_id| date| customer| phone| city| restaurant| items|
    |101| 01-Nov| Annie| 987655444| Kathmandu| Paradise| momo, coke|
    |102| 01-Nov| Ruman| 987126412| Kathmandu| PizzaHut| pizza, pepsi|
    |103| 02-Nov| Annie| 987655444| Kathmandu| PizzaHut| pizza|

### Why is normalization necessary? 
    Redundancy causes three anomalies
    1. Update: 
        Same Facts Many copies
        Annie's phone number is same in both of the entries or all the entries of annie. but if unnormalized table had to be updated, we have to sync in all the rows of annie for just a change in the phone number.
        miss in one and the same person has two different numbers.
    2. Insert:
        No place to put it
        new restaurant cant be added until someone orders from it. there is no row to hold it.
    3. Delete:
        Losing too much
        Delete order 102 and all the information of Ruman gets deleted or disappears from the system.

    So normalization fixes all three by giving each fact: a customer, a restaurant, a price; its own table

### The normalization forms
    1. 1NF ( One value per cells)
        - No lists
        - No repeating columns
        - Every row has a key

    | order_id | customer | phone | restaurant | item | quantity | price |
    |101|Annie|987655444|Paradise|momo|1|150|
    |101|Annie|987655444|Paradise|coke|1|50|
    |102|Ruman|981231231|PizzaHut|pizza|1|250|
    |102|Ruman|981231231|PizzaHut|pepsi|1|50|
    |103|Annie|987655444|PizzaHut|pizza|1|250|
    
    2. 2NF (The whole key)
        - no column depends on just part of a composite key
        
        order_id -> customer, phone, restaurant . item -> price . (order_id, item) -> quantity

        Orders:
            order_id(pk)
            order_date
            customer, phone
            restaurant
        
        menu_items:
            item_id (pk)
            item_name
            price
        
        order_items:
            order_id (pk, fk)
            item_id (pk, fk)
            quantity
    
    3. 3NF (nothing but the key)
        - No column depends on another non-key column
        order_id -> customer -> phone, city (phone depends on customer, not the order)
        order_id -> restaurant -> restaurant name, area (restaurant area depends on restaurant, not the order)

        customer:
            customer_id (pk)
            name
            phone
            city
        
        restaurant:
            restaurant_id (pk)
            name
            area
        
        orders:
            order_id(pk)
            customer_id(fk)
            restaurant_id(fk)
            order_date

        rest is unchanged
    
    4. BCNF (Stricter 3NF)
        - anything that determines another column must be a candidate key

        for example:
            enrollment table: in 3NF but not in BCNF

            |student|course|professor|
            |Annie|dbms|prof.wang|
            |Ruman|DL|prof.zhang|
            |Annie|Python|prof.Rao|

            Key:(student,course). Each professor teaches only one course
        
        The problem is that professor -> course, but professor is not a candidate key.
        Delete Ruman and you lose the fact that prof.zhang teaches Deep Learning.

        The fix: split
        professor(professor PK, Course)
        enrollment(student Pk, professor Pk)

        BCNF only differs from 3NF when a table has overlapping candidate keys, which is rare but it shows up in scheduling and assignment data

## Denormalization
    Deliberately adding redundancy back to a normalized design, to make important reads faster and simpler

### Trade Off between Normalized vs denormalized

|Aspect| normalized (3NF) | Denormalized|
|Duplicate data| Minimal| deliberate copies|
|Reads|more joins|fewer joins, faster|
|Writes| Simple: one place to update| Synchorize to several places to update|
|Consistency| Guaranteed by the design| Must be kept in sync mannually|
|storage| lower as no redudancy| Higher|
|Typical home| OLTP apps: order, payments| Reports, dashboards, data warehouses|

### Six common denormalization techiniques
    1. copy column
        store restaurant_name in orders to skip a join on order lists

    2. Store derived values
        Save order_total instead of summing order_items every time
    
    3. Summary tables
        daily_restaurant_sales: one row per restaurant per day
    
    4. Materalized views
        The database stoes a query's result and refreshes it
    
    5. Flattened wide tables
        One pre-joined table for BI tools or ML features

    6. Nested data
        A JSON or array column, such as an item snapshot inside an order

### See the difference

    Normalized: Join and aggregate every time

        SELECT r.name, DATE(o.placed_at) AS day,
            SUM(oi.quantity * oi_unit_price) AS sales,
        FROM orders o
        JOIN restaurants r
            ON r.restaurant_id = o.restaurant_id
        JOIN order_items oi
            ON oi.order_id = o.order_id
        GROUP BY r.name, DATE(o.placed_at);

    This scans millions of order lines on every dashboard load

    Denormalized: read a summary table
        SELECT resturant_name, day, sales
        FROM daily_restaurant_sales
        WHERE day = CURRENT_DATE-1;

    This reads a few rows. THe cost: a nightly job must refresh daily_restaurant_sales.


### RULE OF THUMB
    Normalize first, denormalize with evidence
        1. Design to 3NF: this is the correct baseline
        2. Measure: find the specific query that is too slow
        3. Try indexes and query fixes before adding copies
        4. Denormalize the smallest thing that fixes it
        5. Decide who keep sthe copy in sync: app code, trigger or batch job and document it
