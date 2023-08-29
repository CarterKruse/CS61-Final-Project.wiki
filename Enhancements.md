WHY IS NOTHING UPLOADING?!?!

#### Front End

A simple "client" allows users to interact with the database, primarily viewing the results of the other enhancements. Further implementation would involve querying of the database, utilizing server-side PHP and client side JavaScript for web applications.

The "client" is hosted on `localhost`, which requires the set-up described on the [Home](https://github.com/CarterKruse/CS61-Final-Project/wiki) page. The client is based on PHP, which incorporates HTML (along with the relevant CSS).

Create a simple HTML, CSS, and JS website to host the general overview of the data, along with the results.

[](https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/video.mov)

Login Page
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/login.png" alt="login page" width="600px"/>
</p>

Home Page
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/home.png" alt="home page" width="600px"/>
</p>

SQL Injection Query
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/sql_injection_query.png" alt="sql injection query" width="600px"/>
</p>

SQL Injection Query Result
<p align="center">
<img src="https://github.com/CarterKruse/CS61-Final-Project/blob/main/images/sql_injection_query_result.png" alt="sql injection query result" width="600px"/>
</p>

#### Data Analytics

Data analytic capabilities are integrated using an SQL library for R, which allows for analysis and visualization. Further, Python is used to perform statistical analysis, data mining, and predictive modeling, specifically by implementing a _neural network_ (machine learning model) that predicts player market values based on other characteristics/aspects in the database.

Tensorflow is used to develop a model that analyzes and determines the market value of a player.

The link to the files used for learning Tensorflow may be found [here](https://drive.google.com/drive/folders/1lN8ccEpJn3S5vT7GVpQGTy076s6tms-V?usp=sharing).

#### Visualizations (Reports & Dashboards)

Using a SQL library for R, alongside the front-end web application, a report/dashboard was built using visualization tools to provide meaningful insights into the data. This involved generating animated plots (bar charts) to showcase trends and patterns.

R script located [here]("https://github.com/CarterKruse/CS61-Final-Project/blob/main/visualization/premier_league.R")

Creating the animated bar plots that rank various attributes across seasons, with respect to the proposed questions. The `tidyverse`, `devtools`, `gganimate`, `magick`, and `RMySQL` packages are used for the proper formatting and animation.

#### User Authentication & Authorization

A user authentication and authorization system is implemented to control access to the database, specifically the front-end web application that allows for visualization of the data analytics. While this may be enhanced to involve creating user roles, securing sensitive data, and managing user permissions, there is not much reason to include this.

The `home.php` page includes the following line of code, which is responsible for the user authorization:

```php
if (isset($_SESSION['id']) && isset($_SESSION['username']))
```

A PHP login page is implemented, which provides access to the data visualization given a username and password.

Preventing SQL Injection

```PHP
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

try {
    $conn = mysqli_connect($sname, $uname, $password, $db_name);
} catch (mysqli_sql_exception $e) {
    die ("Database Connection Error: SQL Injection Detected!");
}
```

---

_Open Source:_ For this project, the aim is to allow the database to be manipulated by individuals, inspiring further exploration as opposed to privacy. There is no harm of integrity with the database, as the original copy is not subject to modification. This is the idea of open-source software.  By implementing a system to control access to the database, we would only limit the abilities of querying/modifying the database. Thus, creating user roles, securing "sensitive" data, and managing user permissions would serve only to create confusion with respect to access control.
