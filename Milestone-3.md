#### Goal:
- Create and execute an SQL Script to implement to schema of the database (DDL).
- Import the data into the database.
- Execute SQL queries to answer one of the proposed questions from [Milestone 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1).

_The aim is to show that the documentation is not only correct and complete, but thorough and well-organized, highlighting a further level of detail._

---

#### Task 1: Create & Execute SQL Script
Using MySQL Workbench (or whatever tool you prefer), create an SQL script to implement the schema/structure of the database (DDL) designed in [Milestone 2](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-2).

Include the SQL file on your project site, along with embedded images/screenshots of the implemented schema in the project documentation.

---

Recall that the data set is a CSV file of Premier League soccer player statistics recorded from the 2015-2016 to 2018-2019 season. To implement the schema/structure of the database (DDL), MySQL Workbench is used. On this project site, the SQL file may be referenced using the following [link](https://github.com/CarterKruse/CS61-Final-Project/blob/main/premier_league_ddl.sql), which may be loaded into MySQL Workbench.

The following is an image of the ERD for the database that identifies tables, column names, data types, and relationships.

**Entity Relationship Diagram**
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/premier_league_erd.png" alt="entity relationship diagram" width="600px"/>
</p>

The following embedded images/screenshots demonstrate the implemented schema in the project documentation, both from the 'Schemas' tab and using the `SHOW TABLES` command in MySQL Workbench.

**Database Schema**
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/premier_league_schema.png" alt="schema information" width="500px"/>
</p>

**Database Tables**
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/premier_league_tables.png" alt="tables information" width="400px"/>
</p>

The SQL script provides comments explaining the implementation of the database schema. _The aim is to show that the creation of the database schema (via MySQL Workbench) is well-documented, appropriate, and thoroughly detailed. In this sense, the SQL script and associated documentation meets the specified requirements and demonstrates success, while highlighting a further level of detail._

---

#### Task 2: Import The Data
Using whichever method(s) you prefer, implement the data from the data set into the database.

On the project site, create a page/section that documents the approach. Include:
- Description Of The Import Method
- Import Code (If Relevant)
- Explanation Of How You Prepared Your Data
    - Did you update the data in CSV or other format before import?
    - Did you decompose data after import?
    - What, if any, data changes did you have to make to address any issues?

Include a link to the database implementation details on the project site.

---

#### Task 3: Execute SQL Queries
To demonstrate a successful database implementation, execute an SQL query to answer one of the proposed questions from [Milestone 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1). _It does not have to exactly match a question._

On the project site, document the query and the results. Provide a brief description of the findings on the project site, and include a link to the query information on the project site.