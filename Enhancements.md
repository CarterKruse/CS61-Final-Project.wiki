#### Front-End & User Authentication / Authorization

The front-end web application contains a simple "client" that allows users to interact with the database, primarily viewing the results of the _R_ visualizations/animations produced for the proposed queries. This "client" is hosted on `localhost`, which requires the set-up described on the the [home](https://github.com/CarterKruse/CS61-Final-Project/wiki) page. The web application is primarily built using simple PHP, HTML, and CSS, though further implementation would involve using server-side PHP and client-side JavaScript to allow for querying / manipulation of the database.

The following files are relevant:

[`db_conn.php`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/db_conn.php) is responsible for the connection to the MySQL database, which is done with the following code:

```php
try {
    $conn = mysqli_connect($sname, $uname, $password, $db_name);
} catch (mysqli_sql_exception $e) {
    die ("Database Connection Error");
}
```

[`home.php`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/home.php) holds the main HTML content and determines the structure of the website. Access (user authorization) is determined according to whether or not the session ID and username are set, using the following code:

```php
if (isset($_SESSION['id']) && isset($_SESSION['username']))
```

The home page for the front-end web application is displayed as follows:
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/home.png" alt="home page" width="800px"/>
</p>

[`index.php`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/index.php) holds the HTML content for the login page, which is the default. The `POST` method is used to submit the username and password. If there is an error with the input (either username or password), the following code handles it:

```php
<?php if (isset($_GET['error'])) { ?>
    <p class="error"><?php echo $_GET['error']; ?></p>
<?php } ?>
```

[`login.php`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/login.php) is responsible for logging an individual into the front-end web application. The `validate()` function is used to clean up the username and password entries, as follows, while the rest of the code handles checking if the username and password are correct (user authentication).

```php
function validate($data) {
    $data = trim($data);
    $data = stripslashes($data);
    $data = htmlspecialchars($data);
    return $data;
}
```

The login page for the front-end web application is displayed as follows:
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/login.png" alt="login page" width="800px"/>
</p>

The [`login.php`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/login.php) script properly accounts for SQL injections, demonstrated as follows:
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/sql_injection_query.png" alt="sql injection query" width="800px"/>
</p>

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/sql_injection_query_result.png" alt="sql injection query result" width="800px"/>
</p>

[`logout.php`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/logout.php) is responsible for logging an individual out of the front-end web application.

```php
session_start();
session_unset();
session_destroy();
```

#### [Video](https://drive.google.com/file/d/1HRmRgOlkTm3NE-D_npTjfDrhG8LVP9ET/view?usp=sharing)

Please see this! The video demonstrates the use of the front-end web application, including login, data visualizations, and logout.

---

As highlighted, a user authentication/authorization system is implemented to control access to the database, specifically the front-end web page that displays the visualization of the data analytics. While this may be enhanced to involve creating user roles, securing sensitive data, and managing user permissions, there is not much reason to include this.

To create this user authentication/authorization system, the SQL database required modification, namely by creating a new table `users` with the following columns: `id`, `username`, `password`. This is accomplished in a separate SQL script from the previous implementations, specifically [`premier_league_authentication.sql`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/sql/premier_league_authentication.sql).

The creation of the table and insertion of the data into the table is given as follows:

```sql
CREATE TABLE IF NOT EXISTS users
(
	# User ID assigned to each user.
	id INT UNSIGNED UNIQUE NOT NULL AUTO_INCREMENT,
    username VARCHAR(45) NOT NULL, # Username
    password VARCHAR(90) NOT NULL, # Password
    PRIMARY KEY (id)
);

INSERT INTO users (username, password)
	VALUES ('username', 'password');
```

#### Data Analytics / Machine Learning

To provide the database with data analytics, various capabilities in _R_ are easily at hand when implementing an SQL library. However, the focus of this will be on visualization, which will be explained in the following section.

A machine learning model (in the form of a dense _neural network_) is implemented using Python to perform statistical analysis, data mining, and predictive modelling. This neural network (implemented using _Tensorflow_) is responsible for predicting player market values based on the other characteristics/aspects provided in the database.

To learn _Tensorflow_ this [link](https://drive.google.com/drive/folders/1lN8ccEpJn3S5vT7GVpQGTy076s6tms-V?usp=sharing) to a series of Jupyter notebook files is informative. While the scope of this content goes beyond that of this project, it is an important resource to consider for machine learning models.

In predicting Premier League players' market values according to the statistics presented in the database, the following files are relevant:

[`neural_network.py`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/neural_network/neural_network.py) acts as a wrapper class, providing a simple implementation of the various methods in this exploration.

[`connect.py`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/neural_network/connect.py) is responsible for the connection to the MySQL database, along with manipulation of the `pandas` dataframe. To connect, the following code is used:

```python
mydb = mysql.connector.connect (
    host = 'localhost',
    user = 'root',
    password = 'password',
    database = 'premier_league'
)

mycursor = mydb.cursor()
```

A comprehensive query is implemented to gather all of the data from the various tables of the relational database, as follows:

```python
query  = 'SELECT * FROM player_season \
            JOIN player_info \
                USING (player_id) \
            JOIN season \
                USING (season_id) \
            JOIN team_info \
                USING (player_season_id) \
            JOIN general_stats \
                USING (player_season_id) \
            JOIN offensive_stats \
                USING (player_season_id) \
            JOIN defensive_stats \
                USING (player_season_id) \
            JOIN foul_stats \
                USING (player_season_id)'

mycursor.execute(query)
```

Following this, the dataframe is manipulated using the `pandas` library, alongside SciKit's `LabelEncoder` method to convert categorical data to numerical data for the machine learning model.

[`grid_search.py`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/neural_network/grid_search.py) is responsible for the hyperparameter tuning of the model, specifically determining the appropriate number of nodes in each of the three layers, along with the number of epochs.

In practice, the grid search algorithm would take a substantial amount of time to complete, thus parallel processing is necessary to accomplish the feat in a reasonable amount of time. This entails breaking the script down into sub-scripts that run concurrently, thus reducing the time complexity. The results of the algorithm are given in [`results.txt`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/neural_network/results.txt).

_Highlight: Even with sub-scripts that run concurrently, the process still took a significant amount of time, which is not to be taken lightly._

To determine the best hyperparameters to use for the neural network (machine learning model), we consider only those with an average R2 value of greater than 0.5. The consequences of this will be discussed in the next section.

The implemented code is responsible for scaling and reshaping the training / testing data, as follows. (Using a test size of 0.2 indicates that 80% of the data is trained on, the other 20% is tested on, with randomization.)

```python
x_train, x_test, y_train, y_test = train_test_split(features, target, test_size = 0.2)

scaler = StandardScaler()
x_train_scaled = scaler.fit_transform(x_train)
x_test_scaled = scaler.transform(x_test)

y_train = y_train.values.reshape(-1, 1)
y_test = y_test.values.reshape(-1, 1)
```

The model to use in this instance is rather simple, it is a sequential neural network with three dense layers, followed by a single dense layer of a single node (which determiens the output value for the prediction). The `adam` optimizer is used with default settings, while the loss function is set to be the mean squared error. Various testing results highlighted that a batch size of 16 (over 32) is appropriate.

```python
model = Sequential()

model.add(Dense(nodes_layer_1, activation = 'relu', input_shape = (x_train_scaled.shape[1], )))
model.add(Dense(nodes_layer_2, activation = 'relu'))
model.add(Dense(nodes_layer_3, activation = 'relu'))

model.add(Dense(1))

model.compile(optimizer = 'adam', loss = 'mean_squared_error')
model.fit(x_train_scaled, y_train, epochs = epochs, batch_size = 16, verbose = 0)

predictions = model.predict(x_test_scaled)
r2 = r2_score(y_test, predictions)
R2_values.append(r2)
```

[`implement.py`](https://github.com/CarterKruse/CS61-Final-Project/blob/main/neural_network/implement.py) is responsible for developing the appropriate neural network and evaluating the model by plotting the results, specifically the average R2 value across multiple trials (with randomization).

Typically, we follow the same structure as the algorithm implemented in the grid search algorithm, focusing on a specific set of parameters (in this case, the number of nodes at any given layer). As implied, the hyperparameters were chosen based on the grid search, this code simply runs the neural network for more iterations.

Further, a dropout layer is implemented between each dense layer, to ensure independence in the significance of nodes across layers. This seems to have a slight increase in the accuracy of the results.

```python
x_train, x_test, y_train, y_test = train_test_split(features, target, test_size = 0.2)

scaler = StandardScaler()
x_train_scaled = scaler.fit_transform(x_train)
x_test_scaled = scaler.transform(x_test)

y_train = y_train.values.reshape(-1, 1)
y_test = y_test.values.reshape(-1, 1)

model = Sequential()

model.add(Dense(nodes_layers[i][0], activation = 'relu', input_shape=(x_train_scaled.shape[1], )))
model.add(Dropout(dropout_rate))
model.add(Dense(nodes_layers[i][1], activation = 'relu'))
model.add(Dropout(dropout_rate))
model.add(Dense(nodes_layers[i][2], activation = 'relu'))
model.add(Dropout(dropout_rate))
model.add(Dense(1))
```

Once again, the `adam` optimizer is used with default settings, while the loss function is set to be the mean squared error. After we determine the R2 values for the iterations of each set of hyperparameters, we use `matplotlib` to display the results, along with the average R2 value.

```python
model.compile(optimizer = 'adam', loss = 'mean_squared_error')
model.fit(x_train_scaled, y_train, epochs = 400, batch_size = 16, verbose = 0)

predictions = model.predict(x_test_scaled)
r2 = r2_score(y_test, predictions)
R2_values[i].append(r2)
```

```python
plt.plot(R2_values[i], marker = 'o', color = colors[i], label = 'R2')
plt.axhline(np.nanmean(R2_values[i]), color = colors[i])
```

The results of this implementation of a neural network as a machine learning model for predicting player market values based on other characteristics is displayed as follows.

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/neural_network_r2_1.png" alt="sql injection query" width="600px"/>
</p>

<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/neural_network_r2_2.png" alt="sql injection query" width="600px"/>
</p>

Typically, we find that while the accuracy (measured by R2 as goodness of fit) various from trial to trial, on average, with each set of hyperparameters, we find the R2 to be slightly less than 0.50. This indicates that our model accounts for slightly less than half the variation in a player's market value (measured as a deviation from the mean).

Overall, these results are promising (as they improve upon a linear regression), though further steps may be taken to reduce error and enhance results.

#### Visualizations (Reports & Dashboards)

Using a SQL library for R, alongside the front-end web application, a report/dashboard is built using visualization tools to provide meaningful insights into the data. This involves creating animated plots (bar charts) to showcase trends and patterns. The R script for this enhancement is [`premier_league.R`]("https://github.com/CarterKruse/CS61-Final-Project/blob/main/visualization/premier_league.R"), and it's contents are reviewed as follows:

The `tidyverse`, `gganimate`, `magick`, and `RMySQL` libraries are used to create animated plots, with proper formatting. These plots rank various attributes across seasons, with respect to the proposed questions. The database connection is relatively standard, as follows:

```r
database <- dbConnect(MySQL(), user = "root", password = "password", dbname = "premier_league", host = "localhost")
```

Following querying of the database, the data is sorted and ranked according to a specific group (typically the season/year) and characteristic, similar to the following:

```r
ranked_data <- data %>%
    group_by(Season) %>%
    arrange(Season, desc(`Characteristic`)) %>%
    mutate(Rank = as.double(1:n()),
            Season = factor(Season)) %>%
    filter(Rank <= 10)
```

Next, a simple horizontal bar chart is created, utilizing the `geom_col` and `geom_text` attributes to add information.

```r
ranked_data_bar_plot <- ranked_data %>%
    ggplot() +
    geom_col(aes(x = Rank, y = `Characteristic`, fill = factor(`Player ID` %% 4), group = `Player ID`), 
            width = 0.8, alpha = 0.8) +
    geom_text(aes(x = Rank, y = -VALUE, label = Player, group = `Player ID`),
                hjust = 1, size = 4, color = "#000000", family = "serif") +
    geom_text(aes(x = Rank, y = `Characteristic` - VALUE, label = paste0("Aspect: ", Aspect), group = `Player ID`),
                hjust = 1, size = 4, color = "#000000", family = "serif") +
    geom_text(aes(x = Rank, y = `Characteristic` + VALUE, label = paste0("Aspect: ", Aspect), group = `Player ID`),
                hjust = 0, size = 4, color = "#000000", family = "serif") +
    scale_fill_brewer(palette = "Set1") +
    scale_x_reverse() +
    scale_y_continuous(limits = c(-VALUE, VALUE)) +
    coord_flip(clip = "off") +
    labs(title = "Premier League - Top 10 ______", 
        subtitle = "{closest_state}") +
    theme_minimal() +
    theme(legend.position = "none")
```

The theme, including the titles, labels, and legend, is customized to make the plot look professional.

```r
ranked_data_final_bar_plot <- ranked_data_bar_plot +
    theme(panel.background = element_rect(fill = "#FFFFFF", color = "#FFFFFF"),
        plot.background = element_rect(fill = "#FFFFFF", color = "#FFFFFF"),
        panel.grid = element_blank(),
        #
        title = element_text(color = "#000000", size = 10, family = "serif"),
        axis.title = element_blank(),
        axis.text = element_blank(),
        #
        axis.line.x = element_line(color = "#000000", size = 1),
        axis.line.y = element_blank(),
        axis.ticks = element_blank())
```

Finally, a transition is added to create the animation between 'states' (seasons/years).

```r
animation_ <- ranked_data_final_bar_plot +
    transition_states(Season, transition_length = 2, state_length = 1) +
    enter_fly(x_loc = -20, y_loc = VALUE) +
    exit_fly(x_loc = -20, y_loc = VALUE)

animate(animation, duration = 15, fps = 25)
anim_save("animation.gif")
```

Unfortunately, most of the characteristics of the plot require hand-setting, indicating there is a significant amount of trial-and-error associated with creating professional animations from scratch. While the final outputs are certainly visually appealing, using a different method/tool may prove effective in the future.

The animations/visualizations for the queries are provided [here](https://github.com/CarterKruse/CS61-Final-Project/wiki/Milestone-4#visualizations) and on the front-end web application. Thus, they will not be displayed again on this page.

---

_Open Source:_ For this project, the aim is to allow the database to be manipulated by individuals, inspiring further exploration as opposed to privacy. There is no harm of integrity with the database, as the original copy is not subject to modification. This is the idea of open-source software.
