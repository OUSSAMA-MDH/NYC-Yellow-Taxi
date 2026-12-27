
# NYC Taxi Trip Time – Data Engineering Project

## 1. Project Overview

This project analyzes three months of NYC Yellow Taxi trip records (January, February, and March 2024) using **Databricks, Apache Spark, and PySpark**.

The main objective is to answer the following question:

> How does traffic change across the city and during the day?

The project uses distributed data processing and analytical techniques to understand taxi trip duration, traffic patterns, busy zones, and hourly activity across New York City.

## 2. Dataset

**Source:** NYC Taxi and Limousine Commission (TLC).

Official dataset: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

### Data files

| File | Description |
|---|---|
| yellow_tripdata_2024-01.parquet | January 2024 taxi trips |
| yellow_tripdata_2024-02.parquet | February 2024 taxi trips |
| yellow_tripdata_2024-03.parquet | March 2024 taxi trips |
| taxi_zone_lookup.csv | NYC taxi zone information |

The trip records contain information about pickup and dropoff times, locations, trip distance, passengers, fares, tips, and payment types.

## 3. Technologies Used

- Databricks
- Apache Spark
- PySpark DataFrame API
- Spark SQL
- Python
- Pandas
- Matplotlib
- Git and GitHub
- Parquet and CSV

## 4. Project Tasks

### Phase A – PySpark Queries

**Task 1 – Load and Clean Data**
- Load three months of Yellow Taxi Parquet files.
- Inspect the schema and row count.
- Calculate trip duration in minutes.
- Extract pickup hour and day of week.
- Filter invalid trips and dates.

**Task 2 – Select, Filter and Sort**
- Identify the 10 longest trips by distance.
- Count trips with more than four passengers.
- Count cash payments.
- Identify trips with tips greater than $20.

**Task 3 – Aggregations**
- Analyze trips by payment type.
- Calculate average fare and average tip.
- Analyze daily trip counts and average duration.

**Task 4 – Joins**
- Join trip records with the taxi zone lookup table.
- Analyze trips by pickup borough.
- Analyze pickup and dropoff borough combinations.
- Identify zones without pickup trips using Left Anti Join.

**Task 5 – Busiest Routes (Spark SQL)**
- Identify the 10 busiest pickup-dropoff zone pairs.
- Filter routes with at least 1,000 trips.
- Calculate average trip duration.

**Task 6 – Traffic Analysis by Hour**
- Calculate trips per pickup hour.
- Calculate average trip duration per hour.
- Visualize results using Matplotlib.

**Task 7 – Window Functions**
- Identify the three busiest pickup zones in each borough.
- Rank zones using `row_number()`.
- Calculate daily trip counts.
- Calculate a rolling 7-day average.
- Identify unusually low-activity days.

### Phase B – Performance Analysis

**Task 8 – Performance Comparison**
- Measure the execution time of Task 3.
- Compare Parquet and CSV formats.
- Analyze the performance differences.

**Task 9 – Busy Hours of Each Zone**
- Identify the 20 busiest pickup zones.
- Calculate trips per hour using Pivot.
- Create a heatmap using Matplotlib.
- Analyze morning and nighttime activity.

## 5. Key Data Engineering Concepts

- Data Ingestion
- Data Cleaning
- Data Transformation
- Distributed Processing
- DataFrame Operations
- GroupBy and Aggregations
- Inner Join and Left Anti Join
- Spark SQL
- Window Functions
- Moving Averages
- Pivot Operations
- Data Visualization
- Performance Optimization

## 6. Project Structure

```text
NYC-Yellow-Taxi/
│
├── README.md
│
├── NYC_Taxi_GroupX.ipynb
│
├── data/
│   ├── yellow_tripdata_2024-01.parquet
│   ├── yellow_tripdata_2024-02.parquet
│   ├── yellow_tripdata_2024-03.parquet
│   └── taxi_zone_lookup.csv
│
└── .gitignore
```

*The structure above represents the intended organization. Large dataset files can remain in external storage rather than being uploaded to GitHub.*

## 7. Learning Objectives

Through this project, I developed practical experience in:

- Processing large datasets using PySpark.
- Working with Databricks.
- Performing SQL-based analytical queries.
- Applying Window Functions.
- Analyzing time-based data.
- Comparing data storage formats.
- Visualizing traffic patterns.
- Managing code using Git and GitHub.

## 8. Project Information

| Attribute | Details |
|---|---|
| Subject | Subject 2 – NYC Taxi Trip Time |
| Dataset | NYC Yellow Taxi TLC |
| Period | January – March 2024 |
| Platform | Databricks |
| Main Language | Python |
| Processing Engine | Apache Spark |
| Main Framework | PySpark |
| Repository | GitHub |

---

## 👥 Team Work Distribution

| Task | Responsible |
|------|-------------|
| Task 1,2,3,4,5 | Oussama Meddah |
| Task 6,7,8,9 | Mohamed Djerouiti |

**Project developed as part of a Big Data.**
