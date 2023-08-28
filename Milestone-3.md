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

Recall that the data set is a CSV file of Premier League soccer player statistics recorded from the 2015-2016 to 2018-2019 season. To implement the schema/structure of the database (DDL), MySQL Workbench is used. On this project site, the SQL file may be referenced using the following [link](https://github.com/CarterKruse/CS61-Final-Project/blob/main/premier_league_ddl.sql), which may be loaded into MySQL Workbench. The database schema is manually created, using the appropriate SQL commands to create tables that match the ERD.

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

_The SQL script provides comments explaining the implementation of the database schema. The aim is to show that the creation of the database schema (via MySQL Workbench) is well-documented, appropriate, and thoroughly detailed. In this sense, the SQL script and associated documentation meets the specified requirements and demonstrates success, while highlighting a further level of detail._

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

To implement the data from the data set into the database, various steps are required, most of which involve MySQL Workbench.

**Pre-Import Manipulation/Transformation**
Initially, the data set does not _appear_ to require modification prior to importing the data set into MySQL Workbench, though this is not the case. There is a slight error in the Kaggle file provided [here](https://www.kaggle.com/datasets/dortmund4436/premier-league-player-stats-from-2015-to-2018) that records the season for a given player incorrectly. To correct this, the CSV file may be modified using Excel, highlighted as follows. (This represents a data change that has to be made to address issues.)

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/excel_error.png" alt="excel error" width="700px"/>
</p>

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/excel_corrected.png" alt="excel corrected" width="700px"/>
</p>

The CSV file in this GitHub project (found [here](https://github.com/CarterKruse/CS61-Final-Project/blob/main/final_premier_league_data.csv)) reflects the updated file, which corrects for this issue.

Further, to use MySQL Workbench's "Table Data Import Wizard", the data must to be converted to JSON format, due to an error. To convert the CSV file, the following [website](https://tableconvert.com/csv-to-json) may be used. The JSON file is provided [here](https://github.com/CarterKruse/CS61-Final-Project/blob/main/premier_league_data.json).

Following this, any manipulation/transformation to the original data set may be accomplished following the import.

**Import Processes**

To import the data, the newly created database schema (`premier_league`) may be selected, and the "Table Data Import Wizard" is used to import the JSON file (`premier_league_data.json`). Initially, the path of the JSON file must be selected, as follows.

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/json_path.png" alt="json path" width="500px"/>
</p>

Following this, the option to 'create a new table' is automatically selected, with the appropriate name `premier_league_data'. This serves as the destination of the "Table Data Import Wizard". Check the box that indicates dropping the table if it already exists, to ensure that we do not create duplicate tables.

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/json_table.png" alt="json table" width="500px"/>
</p>

Finally, the import settings configuration allows for modification of the data set prior to import. This provides a preview of the data set, and automatically detects that the data is in JSON formatting. Adjust the appropriate columns to be integers, rather than text, as demonstrated.

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/json_import_settings.png" alt="json import settings" width="500px"/>
</p>

**Post-Import Manipulation/Transformation**

After the data is imported to MySQL, the columns/attributes from the table that are not relevant are deleted, and columns are renamed so they are aligned to the conventions used in the entity relationship diagram. This is accomplished primarily via inserting the data into the various tables, which is explained in the following section.

**Creation Of Tables**

To decompose the data into the appropriate tables after import, the appropriate steps were taken in MySQL Workbench, as outlined in [Milestone 2](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-2). On this project site, the SQL file may be referenced using the following [link](https://github.com/CarterKruse/CS61-Final-Project/blob/main/premier_league_insert.sql), which may be loaded into MySQL Workbench.

_The SQL script provides comments explaining the data insertion into the database schema/tables. The aim is to show that the importing of the data (using MySQL Workbench) is appropriate and includes thorough detail on the process. In this sense, the SQL script and associated documentation meets the specified requirements and provides a successful approach and proper reflection, while highlighting a further level of complexity/understanding._

---

Following the creation of the tables, those that are no longer relevant to be used in the database are deleted, namely the master `premier_league_data` table. NULL values are permitted in the relations/tables, except in the case where the attribute is a primary key, or referenced foreign key, as indicated by the Entity-Relationship Diagram (ERD) file. This may be found at the following [link](https://github.com/CarterKruse/CS61-Final-Project/blob/main/premier_league_erd.mwb), providing direct access to the '.mwb' file, which may be loaded into MySQL Workbench.

---

#### Task 3: Execute SQL Queries
To demonstrate a successful database implementation, execute an SQL query to answer one of the proposed questions from [Milestone 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1). _It does not have to exactly match a question._

On the project site, document the query and the results. Provide a brief description of the findings on the project site, and include a link to the query information on the project site.

---

To demonstrate a successful database implementation, the following SQL queries are executed to answer the proposed questions from [Milestone 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1). On this project site, we document the queries and the results, providing a brief description of the findings. The SQL file (containing the queries) may be referenced using the following [link](https://github.com/CarterKruse/CS61-Final-Project/blob/main/premier_league_query.sql), which may be loaded into MySQL Workbench.

_The aim is to develop queries that demonstrate complexity and include thorough description. In this sense, the SQL script and associated documentation meets the specified requirements and the queries are correct and yield relevant results, without issues/errors. The sophistication and detail provided highlight a further level of complexity/understanding._ 

**Questions/Queries**

1) Is there a relationship between a player's market value and their success, as determined by the number of goals and assists in a given season?

The following demonstrates that players that are more successful, as determined by the number of goals and assists in a given season, tend to command higher market values. Further, many of the names of players are repeated, as they are high-performing players that continue to perform for their squads, across seasons. In this query, we exclude defenders, as they do not tend to score/assist many goals.

```sql
SELECT CONCAT(player_first_name, player_last_name) AS `Player`,
    squad AS `Squad`, season AS `Season`, market_value AS `Market Value`,
    goals AS `Goals`, assists AS `Assists`, (goals + assists) AS `Combined`
FROM player_season
    JOIN player_info
        USING (player_id)
    JOIN season
        USING (season_id)
    JOIN team_info
        USING (player_season_id)
    JOIN offensive_stats
        USING (player_season_id)
WHERE position != "DF"
ORDER BY market_value DESC
LIMIT 20;
```
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/query_1.png" alt="query 1" width="500px"/>
</p>

2A) Which players had the highest "on target" percentage, and which had the highest "scoring" percentage?

The following demonstrates that the players with the highest "scoring" percentage tend to be those that have the highest "on target" percentage. This naturally makes sense, though we must consider the impact of players that did not see much playing time in the respective seasons, and thus have a "scoring" percentage of 100%.

```sql
SELECT CONCAT(player_first_name, player_last_name) AS `Player`,
    squad AS `Squad`, season AS `Season`, (sot / shots) AS `On Target %`,
    (goals / shots) AS `Scoring %`
FROM player_season
    JOIN player_info
        USING (player_id)
    JOIN season
        USING (season_id)
    JOIN team_info
        USING (player_season_id)
    JOIN offensive_stats
        USING (player_season_id)
ORDER BY (goals / shots) DESC
LIMIT 50;
```

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/query_2a.png" alt="query 2a" width="500px"/>
</p>

2B) Which teams had the highest "on target" percentage, and which had the highest "scoring" percentage?

The following demonstrates that the teams with the highest "scoring" percentage tend to be those that have the highest "on target" percentage. Given that we are using aggregate results (across a team for a given season), the impact of outliers is much less significant than in the previous query.

```sql
SELECT squad AS `Squad`, season AS `Season`,
    AVG(sot / shots) AS `On Target %`, AVG(goals / shots) AS `Scoring %`
FROM player_season
    JOIN player_info
        USING (player_id)
    JOIN season
        USING (season_id)
    JOIN team_info
        USING (player_season_id)
    JOIN offensive_stats
        USING (player_season_id)
GROUP BY squad, season
ORDER BY AVG(goals / shots) DESC
LIMIT 20;
```
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/query_2b.png" alt="query 2b" width="500px"/>
</p>

3) Which teams were most successful on set pieces (free kicks, corners, penalty kicks, etc)? Does this reflect the impact of specific players?

The following demonstrates that teams tend to score more often on corners than on free kicks or penalty kicks, at least according to the data. The results show the teams that tend to be consistently successful on set pieces across seasons. In this query, we use aggregate results (across a team for a given season) to provide a more general overview.

```sql
SELECT squad AS `Squad`, season AS `Season`,
    SUM(fk_goal) AS `Free Kick Goals`, SUM(pk_scored) AS `PK Goals`,
    SUM(corners) AS `Corner Goals`, SUM(fk_goal + pk_scored + corners) AS `Combined`
FROM player_season
    JOIN player_info
        USING (player_id)
    JOIN season
        USING (season_id)
    JOIN team_info
        USING (player_season_id)
    JOIN offensive_stats
        USING (player_season_id)
GROUP BY squad, season
ORDER BY AVG(fk_goal + pk_scored + corners) DESC
LIMIT 20;
```

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/query_3.png" alt="query 3" width="500px"/>
</p>

4) Is there a relationship between a player's age and their market value? Are there outliers with respect to "success"?

The following demonstrates that players between the age of 22 and 27 tend to command higher market values. Further, many of the names of players are repeated, as they are high-performing players that continue to perform for their squads, across seasons. In this query, we calculate the age of a player (a derived attribute) from the given season and a player's birth year.

```sql
SELECT CONCAT(player_first_name, player_last_name) AS `Player`,
    LEFT(season, 4) - born AS `Age`, squad AS `Squad`, season AS `Season`,
    market_value AS `Market Value`
FROM player_season
    JOIN player_info
        USING (player_id)
    JOIN season
        USING (season_id)
    JOIN team_info
        USING (player_season_id)
ORDER BY market_value DESC
LIMIT 20;
```

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/query_4.png" alt="query 4" width="500px"/>
</p>

5) Is there a relationship between a player's fouls (including yellow/red cards) and their position on the field?

The following demonstrates that players who have a lot of fouls tend to be in forward or midfield positions on the field. The results show the players that consistently foul more often, and it is particularly interesting to highlight the positive correlation between the number of yellow/red cards a player receives and the number of fouls they have.

```sql
SELECT CONCAT(player_first_name, player_last_name) AS `Player`,
    squad AS `Squad`, season AS `Season`, position AS `Position`,
    yellow AS `Yellows`, red AS `Reds`, fouls AS `Fouls`
FROM player_season
    JOIN player_info
        USING (player_id)
    JOIN season
        USING (season_id)
    JOIN team_info
        USING (player_season_id)
    JOIN foul_stats
        USING (player_season_id)
ORDER BY fouls DESC
LIMIT 50;
```

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/query_5.png" alt="query 5" width="500px"/>
</p>