#### Project Description/Overview

This project analyzes a Premier League soccer dataset from 2015-2019 to find insights into player statistics, team performance, and market valuation. An entity relationship diagram guided the creation of a structured SQL database. Queries were executed to determine relationships between market value and player success metrics, top performers in shooting accuracy, impact of set pieces, age and value correlations, and foul tendencies by position.

A neural network model was developed to predict player market value. An authentication-protected front-end visualizes the analysis through interactive R graphics. Overall, the project provides a data science workflow from databasing to modeling and visualization for gaining useful insights from sports analytics.

#### Table Of Contents
1) [**Journal**](https://github.com/CarterKruse/CS61-Final-Project/wiki/Journal)

2) [**Milestone 1: Data Set Research & Project Site**](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-1)

3) [**Milestone 2: Database Design**](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-2)

4) [**Milestone 3: Database Implementation**](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-3)

5) [**Milestone 4: Database Features/Enhancements**](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-4)

6) [**Reflection**](https://github.com/CarterKruse/CS61-Final-Project/wiki/Reflection)

7) [**Resources**](https://github.com/CarterKruse/CS61-Final-Project/wiki/Resources)

#### Key Features

This project site is demonstrated by the enhancements to the relational database, located [here](https://github.com/CarterKruse/CS61-Final-Project/wiki/Enhancements).

**Terms:** Relational Database, Entity-Relationship Diagram, MySQL Workbench, Schema, Query

**Data:** CSV, JSON

**Languages:** Python, R, PHP, CSS, JavaScript

**Libraries:** `tensorflow`, `pandas`, `numpy`, `matplotlib`, `sklearn`, `tidyverse`, `ggplot`, `gganimate`

#### Installation / Set-Up

Prior to starting the server, change the password in [`db_conn.php`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/db_conn.php). Prior to creating the visualizations, change the password in [`premier_league.R`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/visualization/premier_league.R). Prior to implementing the neural network, change the password in [`connect.py`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/neural_network/connect.py)

To start a local web server, run the following command: `php -S localhost:8000`. Following this, go to [http://localhost:8000](http://localhost:8000) in the browser.
