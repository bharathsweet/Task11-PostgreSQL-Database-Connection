# TASK 11 – Connect PostgreSQL Database Using Python

## Project Overview

This project demonstrates how to connect a PostgreSQL database with Python and perform data analysis using a public dataset.

The Iris Flower Dataset is used to load data into PostgreSQL, execute SQL queries, retrieve results using Pandas, and create visualizations using Matplotlib.

## Objective

- Connect PostgreSQL database with Python.
- Load a public dataset into a PostgreSQL table.
- Execute SQL queries using Python.
- Analyze data using Pandas and NumPy.
- Create charts using Matplotlib.
- Understand database connectivity and data analysis.

## Dataset Information

**Dataset Name:** Iris Flower Dataset

**Dataset Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/53/iris

**Dataset Description:**

The Iris dataset contains flower measurements from three different Iris species.

**Dataset Columns:**
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width
- Species

## Technologies Used

- Python
- Google Colab
- PostgreSQL
- Pandas
- NumPy
- Matplotlib
- SQLAlchemy
- Psycopg

## Project Implementation

### Step 1: Import Libraries

Imported the required Python libraries for data handling, database connectivity, analysis, and visualization.

### Step 2: Load Dataset

Loaded the Iris dataset using Pandas and explored the data using:

- `df.head()`
- `df.shape`
- `df.info()`
- `df.isnull().sum()`

### Step 3: Connect PostgreSQL

Connected the PostgreSQL database with Python using SQLAlchemy and the PostgreSQL driver.

### Step 4: Store Dataset

Uploaded the Iris dataset into a PostgreSQL table using Pandas `to_sql()`.

### Step 5: Execute SQL Queries

Executed SQL queries from Python to retrieve and analyze the stored dataset.

Example queries:

1. Display the total number of records.
2. Find the average flower measurements for each species.
3. Count the number of flowers in each species.

### Step 6: Data Visualization

Created charts using Matplotlib to understand and compare flower measurements.

### Step 7: Findings

The analysis helps understand the differences in flower measurements among the three Iris species.

## What I Found

- Successfully explored the Iris dataset using Pandas.
- Connected Python with PostgreSQL using SQLAlchemy.
- Stored dataset records in a PostgreSQL table.
- Executed SQL queries to retrieve useful information.
- Used data visualization to understand patterns and compare flower species.

## Project Files

- `Task_11_PostgreSQL.ipynb` – Complete Google Colab notebook.
- `README.md` – Project documentation.

## How to Run

1. Open the notebook using Google Colab.
2. Install the required Python libraries.
3. Configure your PostgreSQL database connection using environment variables.
4. Run the notebook cells from top to bottom.
5. View the SQL query results and charts.

**Note:** Never upload your PostgreSQL password or database credentials to GitHub.

## Conclusion

This project helped me understand PostgreSQL database connectivity with Python, SQL query execution, data analysis, and visualization. It improved my practical knowledge of database management and Python integration.

---

**Task:** 11  
**Project:** Connect PostgreSQL Database  
**Learning Platform:** Training Trains Internship
