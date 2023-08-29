#### Goal:
- Create a project site to store project code, documentation, and other deliverables.
- Identify a data set to use for the database.
- Develop a set of example questions that the database can answer.

#### Task 1: Create A Project Site
For this project, create a site to store code, documentation (i.e. a wiki), and other deliverables. A GitHub project with a wiki is the recommended option.

#### Task 2: Identify A Data Set
There are many resources for open source data sets - and a great one is [Kaggle](https://www.kaggle.com/datasets). Feel free to explore options on the Internet, but the goal is to identify a data set that:
- Has at least 100 records (more is better in building a database that can yield interesting results).
- Has enough fields/columns that will warrant the use of multiple tables.
- Is interesting enough that it can provide the opportunity for useful analysis.

For those interested in system, network, and or security engineering, another option is to identify log files or other data sources that can be ingested into a database for error/anomaly detection and/or threat hunting.

On this project site, see the following Kaggle [page](https://www.kaggle.com/datasets/dortmund4436/premier-league-player-stats-from-2015-to-2018) that identifies the data set to use for the project. A link to a copy of the data set (as a CSV file) may be found [here](https://github.com/CarterKruse/CS61-Final-Project/blob/main/data/final_premier_league_data.csv).

The data set is a CSV file of Premier League soccer player statistics recorded from the 2015-2016 to 2018-2019 season.

#### Task 3: Provide 4 Example "Questions"
To validate that the data set can be useful for analysis, provide 4 example questions that the data set could answer.

Questions
1) Is there a relationship between a player's market value and their success, as determined by the number of goals and assists in a given season?
2) Which players had the highest "on target" percentage, and which had the highest "scoring" percentage? Which teams had the highest "on target" percentage, and which had the highest "scoring" percentage?
3) Which teams were most successful on set pieces (free kicks, corners, penalty kicks, etc)? Does this reflect the impact of specific players?
4) Is there a relationship between a player's age and their market value? Are there outliers with respect to "success"?
5) Is there a relationship between a player's fouls (including yellow/red cards, offsides) and their position on the field?