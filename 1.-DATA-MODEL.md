# AIM
To create a clean and understandable Data Model i.e. creating an appropriate relationship between the tables within the model


## Pre-requisite 
- Power Bi desktop and clean datasets
- Divide all the tables into two categories as mentioned below:
- 1. Lookup tables: These tables contain descriptive data about our Fact tables for eg: customer info, employee info, product info, etc.
- 2. Fact tables: These tables contain factual data for eg: sales of the store, store inventory.                                         

## To create a data model using given data sets:



- Define primary key and foreign key for your understanding.
- Primary key is the column in the table having unique values for example: Staff id in the employee lockup table.
- Foreign key is a column in the table having multiple instances for example: Staff id in the sales table.

- IMP: Make relationships in the model using Primary & Foreign Key.


| Keys |image|
|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Foreign Key|                                    |
| Primary Key|                                     |











- Datasets : 
- Sample PBIX created :



# Methods

## Some of the best practices while creating the Data model are:
- Always use a one-way filter i.e. Avoid bi-directional relationships against high-cardinality columns.
- Avoid excessive bi-directional or many-to-many relationships.
- Remove data sources not referenced by any partitions.
- Avoid using too many calculated columns.
- Remove unnecessary columns.
- IMP: Define all the relationships in the model and  Make use of primary key.

- IMP: To create the relationship between two tables in the model just drag and drop the primary key column from the lookup table to the related foreign key column in the fact tables.







# Result
- Successfully made the Data model as we can observe in the snapshot

> ![ER Design]()

# References
| Category |Details|
|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1. Data modeling mini course| https://docs.microsoft.com/en-us/learn/modules/model-data-power-bi/|
| 2. Best practices| https://powerbi.microsoft.com/en-my/blog/best-practice-rules-to-improve-your-models-performance/|


