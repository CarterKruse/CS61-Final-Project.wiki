#### Goal:
- Create a "entity relationship" design diagram for the proposed database.
- Create a plan/pseudo-code to build the database.

_The aim is to show that the documentation is not only correct and complete, but thorough and well-organized, highlighting a further level of detail._

---

#### Task 1: Create An Entity Relationship Diagram (ERD)
Using MySQL Workbench (or whatever tool you prefer), create an ERD for the database that identifies tables, column names, data types, and relationships.

Document your ERD on your project site with an embedded image/screenshot on the page and include a link to an '.mwb' (or similar) file.

---

Recall that the data set is a CSV file of Premier League soccer player statistics recorded from the 2015-2016 to 2018-2019 season. To create an entity relationship diagram, MySQL Workbench is used. The following is an image of the ERD for the database that identifies tables, column names, data types, and relationships.

**Entity Relationship Diagram**
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/premier_league_erd.png" alt="entity relationship diagram" width="600px"/>
</p>

On this project site, the embedded image provides ample description of the ERD, though the following [link](https://github.com/CarterKruse/CS61-Final-Project/blob/main/sql/premier_league_erd.mwb) provides direct access to the '.mwb' file, which may be loaded into MySQL Workbench.

**Explanation**

_The following provides an explanation of the entity relationship diagram design. The aim is to show that the ERD demonstrates appropriate and thorough decomposition with proper detail for an optimized implementation. In this sense, the ERD meets the specified requirements (by providing a correct model for the database design), while highlighting a further level of complexity/understanding._

The following specifications are met:
- Player information is separated from the other data, as a player's name, year of birth, and nationality are solely dependent on a specific player (not a season).
    - The player name is broken down into first and last name to ensure atomicity.
- Season information is encoded as a singular table, to ensure data integrity.
- Player and season information are encoded in a singular table that condenses a composite primary key to a simple primary key.
   - A player's age (during the season) is a derived attribute (from year of birth), and thus is not included in the database, to eliminate redundancy.
- Team information contains the data relating to a player's squad, position, and market value for a given season. This is because these attributes may change for a given player, depending on the season.
- Statistical information is presented by category: general, offensive, defensive, and foul.
    - This information is solely dependent on the primary key encoding a player/season ID.
- There are a few removed attributes, as they are not relevant to our analysis.
    - The previous market value of a player is removed, as it contains information that is outdated.
    - ABW and ABL (aerial battles won/lost) are difficult to quantify, thus, the validity of the data is questionable.

---

**1st Normal Form**
- The values in each column of the table are atomic (no multi-valued attributes allowed).
- Each table has a primary key, which is a minimal set of attributes which can uniquely identify a record.
- There are no repeating groups, as two columns do not store similar information in the same table.

**2nd Normal Form**
- Subsets of data that apply to multiple rows of a table are removed and placed in separate tables.
- Relationships are created between these tables and their predecessors through the use of foreign keys.
- This removes partial dependencies.

**3rd Normal Form**
- Every non-prime attribute of a given relation/table is non-transitively dependent on every superkey.
- Columns that are not dependent on the primary key are removed.
- This removes transitive dependencies.

The ERD established for this database satisfies '3rd Normal Form' as it satisfies atomicity, contains primary keys for each relation/table, and there are no partial or transitive dependencies. This promotes data integrity and optimization.

---

#### Task 2: Database Build Plan
Using pseudo-code or other descriptive methods, develop a plan of how you will build your database, including, but not limited to:
- Creation Of Schema/Tables
- Data Input Methods
    - Pre-Import Manipulation/Transformation
    - Import Processes
    - Post-Import Manipulation/Transformation

On the project site, create a page/section that documents the database build plan.

---

_The aim is to show that the database build plan demonstrates appropriate and thorough detail for an optimized implementation. In this sense, the build plan meets the specified requirements (by providing a correct approach for the database implementation), while highlighting a further level of complexity/understanding._

The plan of how the database will be built (provided using descriptive methods) is as follows.

**Creation Of Schema**

The database schema will be created using the 'reverse engineer feature' of MySQL Workbench, using the provided entity relationship diagram. Alternatively, the database schema may be manually created, using the appropriate SQL commands to create tables that match the ERD. (`CREATE DATABASE premier_league`)

**Pre-Import Manipulation/Transformation**

Fortunately, the CSV file does not need to be modified prior to importing the data set into MySQL Workbench. This means that any manipulation/transformation to the original data set may be accomplished following the import.

**Import Processes**

To import the data, select the newly created database schema (`premier_league`) and use the "Table Data Import Wizard" to import the CSV file (`premier_league_data.csv`).

**Post-Import Manipulation/Transformation**

After the data is imported to MySQL, the columns/attributes from the table that are not relevant (as described previously) will be deleted. Following this we will rename columns so they are aligned to the conventions used in the entity relationship diagram.

**Creation Of Tables**

The following steps will be taken to create the relevant tables. For reference, the table `premier_league_data` refers to that produced by `premier_league_data.csv`.

1) `CREATE` the `player_info` table that `SELECTS` the distinct player first/last name, year of birth, and nationality `FROM` the `premier_league_data` table.
    - `SET` an auto-increment integer `player_id` as the primary key of this table.
2) `CREATE` the `season` table that `SELECTS` the distinct season `FROM` the `premier_league_data` table.
    - `SET` an auto-increment integer `season_id` as the primary key of this table.
3) `CREATE` the `player_season` table that `SELECTS` the distinct player and season `FROM` the `premier_league_data` table.
    - `SET` an auto-increment integer `player_season_id` as the primary key of this table.
    - `SET` `player_id` and `season_id` as foreign keys.
4) `CREATE` the `team_info` table that `SELECTS` the squad, position, and market value `FROM` the `premier_league_data` table, according to the `player_season_id`.
    - `SET` the integer `player_season_id` as the primary and foreign key of this table.
5) `CREATE` the `general_stats` table that `SELECTS` the app (appearances), minutes, sub_on, and sub_off (substitutions) `FROM` the `premier_league_data` table, according to the `player_season_id`.
    - `SET` the integer `player_season_id` as the primary and foreign key of this table.
6) `CREATE` the `offensive_stats` table that `SELECTS` the goals, passes, assists, shots, sot (shots on target), hit_post, head_goal, pk_scored, fk_goal (free kicks), thr_ball (through balls), misses, corners, and crosses `FROM` the `premier_league_data` table, according to the `player_season_id`.
    - `SET` the integer `player_season_id` as the primary and foreign key of this table.
7) `CREATE` the `defensive_stats` table that `SELECTS` the head_clear, blocks, interceptions, last man (saves), tackles, elg (errors leading to goal), own_goal, and clears (clearances) `FROM` the `premier_league_data` table, according to the `player_season_id`.
    - `SET` the integer `player_season_id` as the primary and foreign key of this table.
8) `CREATE` the `foul_stats` table that `SELECTS` the yellow, red, offsides, and fouls `FROM` the `premier_league_data` table, according to the `player_season_id`.
    - `SET` the integer `player_season_id` as the primary and foreign key of this table.

Following this, we will `DELETE` any tables that are no longer relevant to be used in the database, namely the master `premier_league_data` table. `NULL` values are permitted in the relations/tables, except in the case where the attribute is a primary key, or referenced foreign key.