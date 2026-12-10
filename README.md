# Task 7 - MySQL Database Integration and Data Analysis Using Python

## Project Overview
This project demonstrates how to connect Python with a MySQL database, retrieve data using SQL queries, perform data analysis using Pandas, and visualize the results using Matplotlib.

The Iris Flower Dataset is used for database integration and data analysis.

## Dataset Details
- Dataset Name: Iris Flower Dataset
- Dataset Source: UCI Machine Learning Repository
- Dataset Link: https://archive.ics.uci.edu/dataset/53/iris
- Total Records: 150
- Total Dataset Columns: 5

## Dataset Columns
1. Sepal Length
2. Sepal Width
3. Petal Length
4. Petal Width
5. Species

## Technologies Used
- Python
- Google Colab
- MySQL
- MySQL Connector
- Pandas
- Matplotlib

## Tasks Performed
1. Selected the Iris Flower Dataset from UCI.
2. Loaded the dataset using Pandas.
3. Displayed the first five rows using `df.head()`.
4. Checked dataset dimensions using `df.shape`.
5. Installed and started the MySQL server.
6. Created a MySQL database named `iris_db`.
7. Created an `iris` table in MySQL.
8. Inserted 150 records into the MySQL table.
9. Connected Python to MySQL using MySQL Connector.
10. Retrieved records using SQL SELECT queries.
11. Calculated average petal length.
12. Created charts using Matplotlib.

## SQL Operations
- CREATE DATABASE
- CREATE TABLE
- INSERT INTO
- SELECT
- GROUP BY
- AVG()
- COUNT()

## Data Visualization
1. Average Petal Length by Species - Bar Chart.
2. Petal Length Distribution - Histogram.

## Key Findings
- The Iris dataset contains 150 flower records.
- Setosa flowers generally have smaller petal lengths.
- Versicolor flowers have medium petal lengths.
- Virginica flowers generally have larger petal lengths.
- SQL queries help retrieve and analyze data from MySQL.
- Matplotlib charts help visualize differences among flower species.

## Project Files
- `Task_7_MySQL_Data_Analysis.ipynb` - Complete Python notebook.
- `iris_dataset.csv` - Iris dataset in CSV format.
- `README.md` - Project documentation.

## Conclusion
This project demonstrates the integration of Python with a MySQL database. Data is stored and retrieved using SQL queries, analyzed using Pandas, and visualized using Matplotlib. It provides practical experience in database connectivity and data analysis.

## Author
Created as part of Task 7 - MySQL Database Integration and Data Analysis Using Python.
