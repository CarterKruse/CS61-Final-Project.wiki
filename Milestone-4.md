#### Goal:
- Enhance the database with additional features. Students can explore features that are of interest to them and some ideas are listed below.
- Ideally, use the database to answer the questions (or similar ones) that you posed in [Milestone 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1).
- Finalize the documentation and have a project site to showcase the work!

_The aim is to show that the documentation is not only correct and complete, but thorough and well-organized, highlighting a further level of detail._

---

#### Task 1: Database Features & Enhancements
Now that you have a working database, you can explore the integration of additional features that are of interest to you. These can include but are not limited to:
- **Front End**: Develop a "client" that allows users to interact with the database. This can be for queries, updates, or both. It can utilize server-side (Python, PHP, Node.js, Ruby...), client-side (JavaScript) for web apps - or a mobile app is an option too.
- **Data Analytics**: Add data analytics capabilities by integrating SQL libraries or tools like R or Python to perform statistical analysis, data mining, or predictive modeling on the database.
- **User Authentication & Authorization**: Implement a user authentication and authorization system to control access to the database. This could involve creating user roles, securing sensitive data, and managing user permissions.
- **Visualizations (Reports & Dashboards)**: Build reports and dashboards using visualization tools to provide meaningful insights into the data. This could involve generating charts, graphs, and tables to showcase trends and patterns.
- **Automation**: Implement automation tasks, such as scheduled backups, data cleanup, or sending notifications based on certain conditions.
- **Performance Optimization**: Analyze and optimize the database's performance. This could involve indexing strategies, query optimization, and normalization techniques.
- **Geospatial Data**: If relevant, incorporate geospatial data by integrating features like location-based searches, mapping, and geospatial queries.

---

_Guidelines_
- You should expect to spend at least 12 hours working on [Milestone 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1). A major portion of that is [Task 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-4#task-1-database-features--enhancements).
  - Tutorials and other online resources are great and should be utilized - but make sure that your features are consistent with the effort expectation.
- Document the process on the site. I recommend keeping a timeline/journal of your progress. Not only does this demonstrate the work you put in, it also highlights the process and may be a good tool for "lessons learned".
- Please cite all resources that are used on the project site. A references page, footnotes, or page specific endnotes are all fine - as long as references are included.
- Document the enhancement. Create a page (or multiple) on the enhancement that details how it was implemented and how it works.
  - Include screenshots of the enhancements on your site to demonstrate success.

---

_The aim is to create enhancements that are excellent and demonstrate significant effort and a high level of sophistication. In this sense, the enhancements meet the expectations of the assignment, including implementation and documentation, while demonstrating a further level of complexity/understanding through the sophistication and detail.

With a database established, exploration of the integration of various additional features of interest was impending. Please see the following [link](https://github.com/CarterKruse/CS61-Final-Project/wiki/Journal-&-Reflection) for a reflection on why certain enhancements were _not_ implemented.

For this project, the following enhancements were implemented:

**Front End**: A simple "client" allows users to interact with the database, primarily viewing the results of the other enhancements. Further implementation would involve querying of the database, utilizing server-side PHP and client side JavaScript for web applications.

**Data Analytics**: Data analytic capabilities are integrated using an SQL library for R, which allows for analysis and visualization. Further, Python is used to perform statistical analysis, data mining, and predictive modeling, specifically by implementing a neural network (machine learning model) that predicts player market values based on other characteristics/aspects in the database.

**Visualizations (Reports & Dashboards)**: Using a SQL library for R, alongside the front-end web application, a report/dashboard was built using visualization tools to provide meaningful insights into the data. This involved generating animated plots (bar charts) to showcase trends and patterns.

**User Authentication & Authorization**:

---

User Authentication and Authorization: Implement a user authentication and authorization system to control access to the database. This could involve creating user roles, securing sensitive data, and managing user permissions

There is not much reason to include user authentication and authorization, as we aim for the database to be manipulated by individuals, so that they can play around with it as much as they want to. In other words, there is no harm of integrity with the database, as we already have an original copy that is not able to be modified. This is the idea of open-source software.

A user authentication and authorization system to control access to the database would only limit the abilities of querying/modifying the database on this local computer. Thus, creating user roles, securing "sensistive" data, and managing user permissions would only serve to create confusion on this local computer, depending on the access control. Ideally, the person operating the local computer would simply not make a mistake, and only operate on the data they aim to.

---


These can include but are not limited to:

- **Data Analytics**: Add data analytics capabilities by integrating SQL libraries or tools like R or Python to perform statistical analysis, data mining, or predictive modeling on the database.
- **User Authentication & Authorization**: Implement a user authentication and authorization system to control access to the database. This could involve creating user roles, securing sensitive data, and managing user permissions.
- **Visualizations (Reports & Dashboards)**: Build reports and dashboards using visualization tools to provide meaningful insights into the data. This could involve generating charts, graphs, and tables to showcase trends and patterns.
- **Automation**: Implement automation tasks, such as scheduled backups, data cleanup, or sending notifications based on certain conditions.
- **Performance Optimization**: Analyze and optimize the database's performance. This could involve indexing strategies, query optimization, and normalization techniques.
- **Geospatial Data**: If relevant, incorporate geospatial data by integrating features like location-based searches, mapping, and geospatial queries.

---

_Guidelines_
- You should expect to spend at least 12 hours working on [Milestone 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1). A major portion of that is [Task 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-4#task-1-database-features--enhancements).
  - Tutorials and other online resources are great and should be utilized - but make sure that your features are consistent with the effort expectation.
- Document the process on the site. I recommend keeping a timeline/journal of your progress. Not only does this demonstrate the work you put in, it also highlights the process and may be a good tool for "lessons learned".
- Please cite all resources that are used on the project site. A references page, footnotes, or page specific endnotes are all fine - as long as references are included.
- Document the enhancement. Create a page (or multiple) on the enhancement that details how it was implemented and how it works.
  - Include screenshots of the enhancements on your site to demonstrate success.

---














#### Task 2: Answering Questions
Show that you can use the database to answer the questions (or similar ones) that you posed in [Milestone 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1).

On the project site, create a page/section that documents the approach and findings.

Include:
- The questions and the results.
- The format of the results may vary based on the enhancements you implemented in [Task 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1#task-1-database-features--enhancements).
  - If you did data analytics or visualizations, the results should highlight analytical conclusions.
  - If the enhancements were more system focused (automation, authentication), it is okay to have more raw data and explain how you might interpret the results.

Include your reflections on the process of building a database with a goal of learning from the data.

---

To demonstrate successful database implementation, the following SQL queries are executed to answer the questions posed in [Milestone 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1). On this project site, we document the approach, queries, and results, providing a description of the findings. The SQL file (containing the queries) may be referenced using the following [link](https://github.com/CarterKruse/CS61-Final-Project/blob/main/sql/premier_league_query.sql), which may be loaded into MySQL Workbench.

_The aim is to develop queries that demonstrate complexity and include thorough description. In this sense, the SQL script and associated documentation meets the specified requirements and the queries are correct and yield relevant results, without issues/errors. The sophistication and detail provided highlight a further level of complexity/understanding._

_Further, the database is correctly (and thoroughly) used to answer the proposed questions, and extensive (proper) documentation highlights a demonstration of learning._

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

| Player           | Squad              | Season     | Market Value | Goals | Assists | Total |
|------------------|--------------------|------------|--------------|-------|---------|-------|
| Mohamed Salah    | Liverpool          | 2018-2019  | 165000000    | 22    | 8       | 30    |
| Kevin De Bruyne  | Manchester City    | 2016-2017  | 165000000    | 6     | 18      | 24    |
| Kevin De Bruyne  | Manchester City    | 2017-2018  | 143000000    | 8     | 16      | 24    |
| Eden Hazard      | Chelsea            | 2018-2019  | 135000000    | 16    | 15      | 31    |
| Mohamed Salah    | Liverpool          | 2017-2018  | 135000000    | 32    | 10      | 42    |
| Harry Kane       | Tottenham          | 2018-2019  | 135000000    | 17    | 4       | 21    |
| Raheem Sterling  | Manchester City    | 2018-2019  | 126000000    | 17    | 10      | 27    |
| Christian Eriksen| Tottenham          | 2017-2018  | 110000000    | 10    | 10      | 20    |
| N'Golo Kanté     | Chelsea            | 2017-2018  | 110000000    | 1     | 1       | 2     |
| Dele Alli        | Tottenham          | 2018-2019  | 110000000    | 5     | 3       | 8     |
| Philip Billing   | Huddersfield Town  | 2018-2019  | 110000000    | 2     | 0       | 2     |
| Paul Pogba       | Man United         | 2017-2018  | 110000000    | 6     | 10      | 16    |
| Sadio Mané       | Liverpool          | 2018-2019  | 108000000    | 22    | 1       | 23    |
| Harry Kane       | Tottenham          | 2017-2018  | 108000000    | 30    | 2       | 32    |
| Dele Alli        | Tottenham          | 2016-2017  | 99000000     | 18    | 7       | 25    |
| Paul Pogba       | Man United         | 2016-2017  | 99000000     | 5     | 4       | 9     |
| Eden Hazard      | Chelsea            | 2017-2018  | 99000000     | 12    | 4       | 16    |
| Bernardo Silva   | Manchester City    | 2018-2019  | 90000000     | 7     | 7       | 14    |
| Leroy Sané       | Manchester City    | 2018-2019  | 90000000     | 10    | 10      | 20    |
| N'Golo Kanté     | Leicester City     | 2015-2016  | 88000000     | 1     | 4       | 5     |

2) Which players had the highest "on target" percentage, and which had the highest "scoring" percentage?

The following demonstrates that the players with the highest "scoring" percentage tend to be those that have the highest "on target" percentage. This naturally makes sense, though we must consider the impact of players that did not see much playing time in the respective seasons, and thus have a "scoring" percentage of 100%. To do so, we implement the condition that the number of shots taken in a given season must be greater than 10.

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
WHERE shots > 10
ORDER BY (goals / shots) DESC
LIMIT 20;
```

| Player                   | Squad                 | Season    | On Target % | Scoring % |
|--------------------------|-----------------------|-----------|-------------|-----------|
| Mesut Özil               | Arsenal               | 2018-2019 | 0.5455      | 0.4545    |
| Gareth McAuley           | West Bromwich Albion  | 2016-2017 | 0.4375      | 0.3750    |
| Pierre-Emerick Aubameyang| Arsenal               | 2017-2018 | 0.6129      | 0.3226    |
| Marcus Rashford          | Manchester United     | 2015-2016 | 0.5000      | 0.3125    |
| Olivier Giroud           | Arsenal               | 2016-2017 | 0.5128      | 0.3077    |
| Chris Smalling           | Manchester United     | 2017-2018 | 0.4615      | 0.3077    |
| Mark Noble               | West Ham United       | 2018-2019 | 0.4706      | 0.2941    |
| Cameron Borthwick-Jackson| Manchester United     | 2015-2016 | 0.4706      | 0.2941    |
| Michy Batshuayi          | Chelsea               | 2016-2017 | 0.4706      | 0.2941    |
| Gabriel Jesus            | Manchester City       | 2016-2017 | 0.5417      | 0.2917    |
| Fernando Llorente        | Swansea City          | 2016-2017 | 0.5000      | 0.2885    |
| Kelechi Iheanacho        | Manchester City       | 2015-2016 | 0.4286      | 0.2857    |
| Benik Afobe              | AFC Bournemouth       | 2015-2016 | 0.0000      | 0.2857    |
| Jamie Vardy              | Leicester City        | 2017-2018 | 0.4930      | 0.2817    |
| Aaron Lennon             | Everton               | 2015-2016 | 0.6111      | 0.2778    |
| Chicharito               | West Ham United       | 2017-2018 | 0.5517      | 0.2759    |
| Mark Noble               | West Ham United       | 2017-2018 | 0.4000      | 0.2667    |
| Harry Kane               | Tottenham             | 2016-2017 | 0.5273      | 0.2636    |
| Cenk Tosun               | Everton               | 2017-2018 | 0.4211      | 0.2632    |
| Anthony Martial          | Manchester United     | 2018-2019 | 0.5897      | 0.2564    |

2) Which teams had the highest "on target" percentage, and which had the highest "scoring" percentage?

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

| Squad                | Season    | On Target % | Scoring %  |
|----------------------|-----------|-------------|------------|
| West Ham United      | 2017-2018 | 0.60563750  | 0.22415625 |
| Manchester United    | 2017-2018 | 0.39051333  | 0.19724000 |
| Newcastle United     | 2015-2016 | 0.37083125  | 0.14557500 |
| Arsenal              | 2018-2019 | 0.35680000  | 0.14117222 |
| West Bromwich Albion | 2017-2018 | 0.38674667  | 0.13758000 |
| Crystal Palace       | 2017-2018 | 0.43785625  | 0.13757500 |
| Manchester City      | 2016-2017 | 0.31461500  | 0.13150000 |
| Liverpool            | 2017-2018 | 0.32104737  | 0.13002105 |
| Manchester City      | 2017-2018 | 0.40605000  | 0.12776875 |
| West Bromwich Albion | 2016-2017 | 0.33390000  | 0.12677692 |
| Arsenal              | 2017-2018 | 0.42471875  | 0.12548750 |
| Burnley              | 2017-2018 | 0.48784118  | 0.12254706 |
| Leicester City       | 2015-2016 | 0.29358125  | 0.11760625 |
| Watford              | 2017-2018 | 0.38170588  | 0.11702941 |
| Chelsea              | 2016-2017 | 0.39343333  | 0.11656000 |
| Liverpool            | 2018-2019 | 0.32306111  | 0.11368333 |
| Chelsea              | 2017-2018 | 0.36163333  | 0.11357222 |
| Crystal Palace       | 2016-2017 | 0.26465625  | 0.10876250 |
| AFC Bournemouth      | 2016-2017 | 0.32457222  | 0.10438889 |
| Everton              | 2017-2018 | 0.58751111  | 0.10371111 |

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

| Squad            | Season    | Free Kick Goals | PK Goals | Corner Goals | Combined |
|-----------------|------------|-----------------|----------|--------------|-----------|
| Everton         | 2016-2017  | 4               | 6        | 377          | 387       |
| Manchester City | 2017-2018  | 1               | 6        | 282          | 289       |
| Tottenham       | 2016-2017  | 0               | 7        | 254          | 261       |
| Tottenham       | 2015-2016  | 2               | 5        | 251          | 258       |
| Southampton     | 2015-2016  | 1               | 3        | 278          | 282       |
| Liverpool       | 2016-2017  | 3               | 7        | 248          | 258       |
| Manchester City | 2018-2019  | 2               | 2        | 297          | 301       |
| Chelsea         | 2016-2017  | 3               | 2        | 215          | 220       |
| Manchester City | 2016-2017  | 2               | 5        | 280          | 287       |
| Liverpool       | 2018-2019  | 1               | 7        | 249          | 257       |
| Southampton     | 2017-2018  | 1               | 3        | 221          | 225       |
| Tottenham       | 2017-2018  | 0               | 2        | 246          | 248       |
| Leicester City  | 2018-2019  | 3               | 4        | 209          | 216       |
| Liverpool       | 2015-2016  | 1               | 2        | 253          | 256       |
| Chelsea         | 2017-2018  | 2               | 3        | 229          | 234       |
| Leicester City  | 2015-2016  | 0               | 10       | 197          | 207       |
| Everton         | 2015-2016  | 0               | 4        | 215          | 219       |
| Chelsea         | 2018-2019  | 0               | 4        | 214          | 218       |
| Crystal Palace  | 2018-2019  | 1               | 10       | 205          | 216       |
| Arsenal         | 2017-2018  | 0               | 4        | 224          | 228       |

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

| Player            | Age | Squad              | Season     | Market Value   |
|-------------------|-----|--------------------|------------|----------------|
| Kevin De Bruyne   | 25  | Manchester City    | 2016-2017  | 165,000,000    |
| Mohamed Salah     | 26  | Liverpool          | 2018-2019  | 165,000,000    |
| Kevin De Bruyne   | 26  | Manchester City    | 2017-2018  | 143,000,000    |
| Eden Hazard       | 27  | Chelsea            | 2018-2019  | 135,000,000    |
| Harry Kane        | 25  | Tottenham          | 2018-2019  | 135,000,000    |
| Mohamed Salah     | 25  | Liverpool          | 2017-2018  | 135,000,000    |
| Raheem Sterling   | 24  | Manchester City    | 2018-2019  | 126,000,000    |
| Christian Eriksen | 25  | Tottenham          | 2017-2018  | 110,000,000    |
| Dele Alli         | 22  | Tottenham          | 2018-2019  | 110,000,000    |
| N'Golo Kanté      | 26  | Chelsea            | 2017-2018  | 110,000,000    |
| Paul Pogba        | 24  | Manchester United  | 2017-2018  | 110,000,000    |
| Philip Billing    | 22  | Huddersfield Town  | 2018-2019  | 110,000,000    |
| Harry Kane        | 24  | Tottenham          | 2017-2018  | 108,000,000    |
| Sadio Mané        | 26  | Liverpool          | 2018-2019  | 108,000,000    |
| Dele Alli         | 20  | Tottenham          | 2016-2017  | 99,000,000     |
| Eden Hazard       | 26  | Chelsea            | 2017-2018  | 99,000,000     |
| Paul Pogba        | 23  | Manchester United  | 2016-2017  | 99,000,000     |
| Bernardo Silva    | 24  | Manchester City    | 2018-2019  | 90,000,000     |
| Leroy Sané        | 22  | Manchester City    | 2018-2019  | 90,000,000     |
| Christian Eriksen | 24  | Tottenham          | 2016-2017  | 88,000,000     |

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
LIMIT 20;
```

| Player              | Squad                        | Season    | Position | Yellows | Reds    | Fouls  |
|---------------------|------------------------------|-----------|----------|---------|---------|--------|
| Christian Benteke   | Crystal Palace               | 2016-2017 | FW       | 10      | 0       | 81     |
| Glenn Murray        | Brighton and Hove Albion     | 2018-2019 | FW       | 5       | 0       | 80     |
| Emre Can            | Liverpool                    | 2016-2017 | MF       | 6       | 0       | 70     |
| Luka Milivojevic    | Crystal Palace               | 2017-2018 | MF       | 8       | 0       | 69     |
| Idrissa Gueye       | Aston Villa                  | 2015-2016 | MF       | 10      | 0       | 68     |
| Oriol Romeu         | Southampton                  | 2016-2017 | MF       | 11      | 0       | 66     |
| Victor Wanyama      | Tottenham                    | 2016-2017 | MF       | 10      | 0       | 66     |
| Erik Lamela         | Tottenham                    | 2015-2016 | MF       | 9       | 0       | 66     |
| Marten de Roon      | Middlesbrough                | 2016-2017 | MF       | 8       | 0       | 66     |
| Jordan Ayew         | Swansea City                 | 2017-2018 | FW       | 2       | 1       | 63     |
| Jason Puncheon      | Crystal Palace               | 2016-2017 | MF       | 9       | 0       | 62     |
| Paul Pogba          | Manchester United            | 2016-2017 | MF       | 7       | 0       | 62     |
| Claudio Yacob       | West Bromwich Albion         | 2015-2016 | MF       | 8       | 0       | 62     |
| Aleksandar Mitrovic | Fulham                       | 2018-2019 | FW       | 7       | 0       | 61     |
| James McArthur      | Crystal Palace               | 2018-2019 | MF       | 7       | 0       | 61     |
| Glenn Murray        | Brighton and Hove Albion     | 2017-2018 | FW       | 9       | 0       | 60     |
| Erik Pieters        | Stoke City                   | 2016-2017 | DF       | 4       | 0       | 60     |
| Luka Milivojevic    | Crystal Palace               | 2018-2019 | MF       | 10      | 0       | 60     |
| Wilfred Ndidi       | Leicester City               | 2017-2018 | DF       | 6       | 2       | 60     |
| Erik Pieters        | Stoke City                   | 2017-2018 | DF       | 5       | 0       | 58     |

---

While the questions and the results are provided in table format above, the following visualizations highlight analytical conclusions from the results. The transitioning visual aspect of the following plots serves to draw in an audience and highlight trends over time (by season) for each of the various queries. (That is, the format of the results varies according to the enhancement implemented in [Task 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1#task-1-database-features--enhancements)).

To create the visualizations, the R script located [here]("https://github.com/CarterKruse/CS61-Final-Project/blob/main/visualization/premier_league.R") was used. This script is responsible for creating the animated bar plots that rank various attributes across seasons, with respect to the proposed questions. The 'tidyverse', 'devtools', 'gganimate', 'magick', and 'RMySQL' packages are used for the proper formatting and animation.

1) Is there a relationship between a player's market value and their success, as determined by the number of goals and assists in a given season?

<p align="center">
  <img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/visualization/bar_animation_1.gif">
</p>

2) Which players had the highest "on target" percentage, and which had the highest "scoring" percentage?

<p align="center">
  <img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/visualization/bar_animation_2_1.gif"/>
</p>

2) Which teams had the highest "on target" percentage, and which had the highest "scoring" percentage?

<p align="center">
  <img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/visualization/bar_animation_2_2.gif"/>
</p>

3) Which teams were most successful on set pieces (free kicks, corners, penalty kicks, etc)? Does this reflect the impact of specific players?

<p align="center">
  <img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/visualization/bar_animation_3.gif"/>
</p>

4) Is there a relationship between a player's age and their market value? Are there outliers with respect to "success"?

<p align="center">
  <img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/visualization/bar_animation_4.gif"/>
</p>

5) Is there a relationship between a player's fouls (including yellow/red cards) and their position on the field?

<p align="center">
  <img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/visualization/bar_animation_5.gif"/>
</p>

Please see the the following [link](https://github.com/CarterKruse/CS61-Final-Project/wiki/Journal-&-Reflection) for a reflection on the process of building a database with the goal of learning from the data.

---

#### Task 3: Project Site Finalization
The goal of this task is to finalize the project site to effectively showcase the database project to potential users, collaborators, and employers. While continuing with GitHub is great for this, folks are free to use whichever platform you want, as long as it highlights the project.

_Guidelines/Suggestions_

**Repository Enhancement**: Review your repository structure and organization. If relevant, update the repository's [README.md](https://github.com/CarterKruse/CS61-Final-Project/blob/main/README.md) file to include a concise project description, key features, installation instructions, and any necessary set-up information. Ensure that any code is well-documented with comments and follows a consistent coding style.

**Documentation/Wiki**: Review and revise your documentation/wiki to ensure it provides comprehensive documentation for your project. Include sections that cover project overview, data set info, database design, implementation, and technical details from the milestone work. Including screenshots or diagrams where applicable is great to enhance understanding. Include reflection and/or troubleshooting section(s) to address issues and solutions that highlight your learning.

**Project Summary**: This is aligned with [Task 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1#task-1-database-features--enhancements) above. It is a good idea to create a separate page or section in your documentation/wiki to showcase the project's functionality and features. Provide examples of the most important queries, use cases, or scenarios that the project can handle. Using formatted code snippets, screenshots, and concise explanations demonstrates the project to users.

**Organization & Navigation**: Ensure that the pages are well-organized, with clear headings and subheadings for easy navigation. Consider creating a table of contents or navigation menu on the wiki's home page.

---

_The aim is to create a (very) thorough, well-organized site, which includes all of the required sections (with references/citations), as an outstanding showcase of the project. In this sense, _none_ of the sections are missing (and no elements are missing) and the site is highly detailed (in _all_ sections), with good navigation. The sophistication and detail provided highlight a further level of complexity/understanding._

To this end, the project site is completely finalized, and serves as an effective, outstanding showcase of the database project to potential users, collaborators, and employers. The use of GitHub (as opposed to other platforms) is used to highlight the project.

---

_Responses_

**Repository Enhancement**: The repository structure and organization is appropriate for the context of this project. The repository's [README.md](https://github.com/CarterKruse/CS61-Final-Project/blob/main/README.md) file is updated to include a concise project description, key features, installation instructions, and any necessary set-up information. All of the code is well-documented with comments and follows a consistent coding style.

**Documentation/Wiki**: The documentation/wiki has been reviewed/revise to ensure it provides comprehensive documentation for the project. There are sections that cover project overview, data set info, database design, implementation, and technical details from the milestone work. Various screenshots/diagrams are included where applicable to enhance understanding. There are reflection and troubleshooting sections to address issues and solutions that highlight learning.

**Project Summary**: There is a separate page/section in the documentation/wiki that showcases the project's functionality and features, aligned with [Task 1](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1#task-1-database-features--enhancements). Examples are provided of the most important queries, use cases, or scenarios that the project can handle. Formatted code snippets, screenshots, and concise explanations demonstrate the project to users.

**Organization & Navigation**: The pages are well-organized, with clear headings and subheadings for easy navigation. There is a table of contents/navigation menu on the wiki's home page.