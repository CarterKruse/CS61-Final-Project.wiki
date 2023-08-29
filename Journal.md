_The aim is to show that the documentation is not only correct and complete, but thorough and well-organized, highlighting a further level of detail._

**August 22nd, 2023 (Planning)**
- Consider the different options for database enhancement, performing preliminary research.
- Justify why certain enhancements may be better than others.

**August 23rd, 2023 (Front-End Development)**
- Set up the development environment for the front-end using HTML, CSS, JavaScript, and PHP.
- Create a simple user interface for the client to interact with the database. This interface should allow users to view the results of different enhancements (namely visualizations).
- Implement basic navigation and layout for the client application.

**August 24th, 2023 (Data Analytics Integration)**
- Research and choose an SQL library for R that is suitable for integrating with your database.
- Write SQL queries in R to extract data from the database and perform basic analysis. Test these queries with sample data.
- Integrate the SQL library for R with your front-end application. Display the results of data analysis on the client interface.

**August 25th, 2023 (Python Neural Network)**
- Install necessary Python libraries for data analysis, such as _pandas_, _numpy_, and _scikit-learn_.
- Prepare and preprocess the data for statistical analysis and machine learning.
- Develop a neural network model using a suitable framework (TensorFlow or PyTorch) to predict player market values based on the available characteristics.
- Train the neural network using the prepared data and fine-tune the model for optimal performance.

**August 26th, 2023 (Visualization & Reporting)**
- Utilize the SQL library for R to create animated bar charts and other visualizations that showcase trends and patterns in the data.
- Integrate these visualizations into the front-end application, allowing users to access and interact with the generated reports and dashboards.
- Test the visualizations and ensure they provide meaningful insights to users.

**August 27th, 2023 (User Authentication & Authorization)**
- Implement a basic user authentication system using PHP and MySQL. Allow users to log in to the front-end application.
- Implement basic authorization checks to control user access to various parts of the application.
- Further development would involve setting up user roles (regular user and admin) with different levels of access.
- Test the user authentication and authorization system to ensure that users can access the appropriate parts of the application.

**August 28th, 2023 (Finalize & Further Enhancements)**
- Complete the project and ensure the project site is updated accordingly.
- Further enhance the user authentication and authorization system to include more advanced features such as managing user permissions and securing sensitive data.
- Continuously improve the data analytics capabilities by adding more complex analysis techniques and visualizations based on user feedback and needs.
- Fine-tune the neural network model and explore other machine learning algorithms to improve the accuracy of market value predictions.

---

**Troubleshooting**
- The neural network model requires a significant amount of time to train/test, thus tuning the hyperparameters for optimal performance is costly.
- The output from the neural network tends to be noisy and requires multiple iterations to determine the average R2 value.
- The R script requires a significant amount of time to generate the plot animations, which must be hand-adjusted.

**Next Steps**
- Implement AWS to allow the server to run from an EC2 (Apache) instance, using MariaDB as the RDS for the database.

---

**ChatGPT/Claude - What are the potential issues someone may encounter in implementing this project from scratch?**

**Data Collection & Cleaning**
- If data imports are failing, check for inconsistencies in source format, encoding, delimiters, etc.
- Look for missing, incorrect, or duplicated data and decide how to handle these cases.
- Standardize team, player, and other IDs that are used to join tables.
- Check for outliers or invalid values that need addressing.

**Database Creation**
- If database schema SQL scripts fail, check syntax, naming conventions, data types.
- Confirm primary keys, foreign keys, and relationships are defined correctly in ERD.
- Test inserts and selects on a subset before full import.

**Querying**
- Start with simple queries and build up to more complex multi-table joins.
- Use aliases, subqueries, CTEs to simplify complex query logic.
- If results seem incorrect, check join conditions, aggregations, filter criteria.
- Optimize slow queries by adding indexes, analyzing execution plans.

**Model Development**
- Check target variable distribution and balance dataset if needed.
- Try different model types and parameters to improve validation accuracy.
- Tune hyperparameters with cross-validation to avoid overfitting.
- Evaluate models on an unseen holdout test set.

**Visualizations**
- Choose appropriate chart types for each analysis question.
- Check axes, labels, legends, color usage for misleading portrayals.
- Use faceting, smoothing, zooming to clarify dense plots.
- Set interactive options like hovering, panning, zooming.

**Front-End**
- If authentication fails, check credentials match backend.
- Test frontend and backend interact smoothly end-to-end.
- Improve load times by optimizing queries, caching data.
- Check styling across browsers and devices.
