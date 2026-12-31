# OLA Booking Analysis | SQL & Power BI Dashboard

An end-to-end Data Analytics project using SQL and Power BI to analyze OLA ride bookings, revenue, vehicle performance, cancellations, and customer satisfaction.

---

## 1. Project Overview

The **OLA Booking Analysis** project focuses on analyzing ride-booking data for July 2024 to understand business performance, identify operational challenges, and generate meaningful business insights.

This project uses SQL (MySQL) for data querying and analysis and Microsoft Power BI for developing an interactive dashboard.

The dashboard provides insights into booking performance, vehicle-wise analysis, revenue distribution, cancellation patterns, and customer and driver ratings.

The main objective is to transform raw booking data into meaningful information that can help businesses improve operational efficiency, customer experience, and revenue performance.

## 2. Business Problem Statement

Ride-booking businesses generate large amounts of data through customer bookings, completed rides, cancellations, payments, and ratings.

Analyzing this information manually makes it difficult to understand business performance, identify cancellation patterns, monitor revenue, and evaluate customer satisfaction.

The objective of this project is to analyze OLA booking data and build an interactive Power BI dashboard that answers important business questions:

- What is the total number of bookings, and how many bookings are successfully completed?
- What percentage of bookings are successful, cancelled, or unsuccessful due to driver unavailability?
- Which vehicle categories generate higher booking value?
- How does booking value vary across different payment methods?
- What are the major reasons for customer and driver cancellations?
- Which customers contribute the highest booking value?
- How do customer and driver ratings vary across vehicle categories?
- What operational improvements can help increase successful bookings and customer satisfaction?

## 3. Project Objectives

- Analyze overall booking performance and ride trends.
- Identify successful and unsuccessful bookings.
- Evaluate vehicle-wise booking value and distance travelled.
- Analyze revenue distribution across payment methods.
- Identify major customer and driver cancellation reasons.
- Evaluate customer and driver ratings.
- Identify top customers based on booking value.
- Generate actionable business insights and recommendations.

## 4. Tools & Technologies

| Tools / Technologies | Purpose |
|---|---|
| SQL (MySQL) | Data querying, filtering, aggregation, and analysis |
| Microsoft Power BI | Interactive dashboard development and visualization |
| Microsoft Excel / CSV | Dataset handling |
| GitHub | Project documentation and portfolio management |

## 5. Dataset Description

The project uses OLA ride-booking data containing information related to bookings, vehicles, payments, cancellations, distances, and ratings.

**Analysis Period:** 01 July 2024 – 31 July 2024

The dataset supports analysis of:

- Booking information and booking status
- Vehicle categories
- Booking value and ride distance
- Payment methods
- Customer and driver cancellation reasons
- Customer and driver ratings
- Incomplete rides and their reasons

The dataset is included in the `Dataset` folder.

## 6. Dashboard Overview

The Power BI dashboard consists of five interactive pages, each focusing on a different aspect of OLA business performance.

### Page 1: Overall Analysis

Provides an overview of overall booking performance.

**Key KPIs:**
- Total Bookings
- Total Booking Value

**Visualizations:**
- Booking Status Breakdown
- Ride Volume Over Time
- Date Range Filter

**Key Insight:**

A total of 103,024 bookings were recorded, with 63,967 successful bookings. Successful bookings account for approximately 62.09% of total bookings.

This page helps understand overall booking performance and daily booking trends.

![Overall Analysis](Dashboard_Screenshots/02_Overall_Analysis.png)

### Page 2: Vehicle Type Analysis

Analyzes the performance of different vehicle categories.

**Vehicle Categories:**
- Prime Sedan
- Prime SUV
- Prime Plus
- Mini
- Auto
- Bike
- E-Bike

**Key Metrics:**
- Total Booking Value
- Successful Booking Value
- Average Distance Travelled
- Total Distance Travelled

**Key Insights:**

- Prime Sedan recorded approximately 8.30M in total booking value.
- E-Bike recorded approximately 8.18M.
- Prime Plus recorded approximately 8.05M.
- Auto recorded the lowest average distance travelled at approximately 10.04.

This page helps compare vehicle categories based on booking value and distance travelled.

![Vehicle Type Analysis](Dashboard_Screenshots/03_Vehicle_Type_Analysis.png)

### Page 3: Revenue Analysis

Focuses on revenue distribution and customer booking contributions.

**Visualizations:**
- Revenue by Payment Method
- Top 5 Customers by Booking Value
- Date-wise Ride Distance Analysis
- Date Range Filter

**Key Insights:**

- Cash is the highest-contributing payment method in the displayed comparison.
- UPI is the second-highest contributor.
- Credit Card and Debit Card contribute comparatively less.
- The dashboard identifies the five highest-value customers based on booking value.

This page helps understand payment preferences and identify valuable customers.

![Revenue Analysis](Dashboard_Screenshots/04_Revenue_Analysis.png)

### Page 4: Cancellation Analysis

Analyzes booking cancellations and their major reasons.

**Key KPIs:**
- Total Bookings
- Successful Bookings
- Cancelled Bookings

**Visualizations:**
- Customer Cancellation Reasons
- Driver Cancellation Reasons
- Date Range Filter

**Key Insights:**

- Customer cancellations occur due to multiple reasons, including driver-related delays, changes in plans, vehicle issues, and wrong addresses.
- Driver cancellations include personal and car-related issues, along with other operational reasons.
- Understanding cancellation patterns can help identify areas that require operational improvements.

This page helps identify potential reasons for unsuccessful bookings and opportunities to improve service reliability.

![Cancellation Analysis](Dashboard_Screenshots/05_Cancellation_Analysis.png)

### Page 5: Ratings Analysis

Evaluates customer satisfaction and driver performance across vehicle categories.

**Key Metrics:**
- Average Driver Rating by Vehicle Type
- Average Customer Rating by Vehicle Type

**Key Insights:**

- Driver ratings range approximately from 3.98 to 4.01.
- Customer ratings range approximately from 3.99 to 4.01.
- Ratings remain relatively consistent across the different vehicle categories.

This page helps monitor service quality and understand customer and driver satisfaction.

![Ratings Analysis](Dashboard_Screenshots/06_Ratings_Analysis.png)

## 7. Key Business Insights

Based on the dashboard analysis:

| Area | Key Finding |
|---|---|
| Total Bookings | 103,024 |
| Successful Bookings | 63,967 |
| Successful Booking Rate | 62.09% |
| Driver Cancellations | 17.89% of total bookings |
| Customer Cancellations | 10.19% of total bookings |
| Driver Not Found | 9.83% of total bookings |
| Highest Vehicle Booking Value | Prime Sedan – 8.30M |
| Highest Payment Contribution | Cash |
| Driver Rating Range | 3.98–4.01 |
| Customer Rating Range | 3.99–4.01 |

### Overall Business Findings

1. Successful bookings represent the majority of total bookings.
2. Unsuccessful bookings indicate opportunities to improve booking completion.
3. Vehicle categories contribute differently to total booking value.
4. Cash and UPI are the major payment methods in the displayed revenue analysis.
5. Cancellation analysis highlights operational issues that may affect customer experience.
6. Customer and driver ratings are relatively consistent across vehicle categories.

## 8. SQL Analysis

SQL was used to perform business analysis and create reusable views for extracting meaningful information from booking records.

The project includes the following 10 SQL analyses:

| No. | SQL Query | Business Purpose |
|---|---|---|
| 1 | Successful Bookings | Retrieve all successfully completed bookings |
| 2 | Average Ride Distance | Calculate average ride distance for each vehicle type |
| 3 | Customer Cancellations | Count rides cancelled by customers |
| 4 | Top 5 Customers | Identify customers with the highest number of rides |
| 5 | Driver Cancellations | Count driver cancellations due to personal and car-related issues |
| 6 | Maximum & Minimum Driver Ratings | Find maximum and minimum driver ratings for Prime Sedan |
| 7 | UPI Payments | Retrieve bookings made using UPI |
| 8 | Average Customer Ratings | Calculate average customer ratings by vehicle type |
| 9 | Successful Booking Value | Calculate total booking value of successfully completed rides |
| 10 | Incomplete Rides | Retrieve incomplete rides along with their reasons |

**SQL Concepts Used:**
- SELECT statements
- WHERE conditions
- GROUP BY
- ORDER BY
- Aggregate functions (COUNT, SUM, AVG, MAX, MIN)
- SQL Views
- LIMIT

All SQL queries are available in the `SQL` folder.

## 9. Business Recommendations

Based on the analysis, the following recommendations can help improve business performance:

**1. Improve Booking Success Rate**

Investigate unsuccessful bookings and identify opportunities to improve the booking confirmation process.

**2. Reduce Ride Cancellations**

Address common cancellation reasons through better communication, improved service reliability, and operational monitoring.

**3. Improve Driver Availability**

Monitor driver availability and reduce instances where customers cannot be assigned a driver.

**4. Optimize Vehicle Operations**

Evaluate vehicle-wise booking value and distance travelled to improve fleet allocation and operational planning.

**5. Strengthen Customer Retention**

Identify high-value customers and develop suitable customer retention and loyalty strategies.

**6. Improve Customer Experience**

Monitor customer and driver ratings regularly to identify service quality improvement opportunities.

**7. Optimize Payment Experience**

Monitor payment preferences and ensure a smooth payment experience across different payment methods.

## 10. Project Folder Structure

```text
OLA-Booking-Analysis/
│
├── README.md
│
├── Dashboard_Screenshots/
│   ├── 02_Overall_Analysis.png
│   ├── 03_Vehicle_Type_Analysis.png
│   ├── 04_Revenue_Analysis.png
│   ├── 05_Cancellation_Analysis.png
│   └── 06_Ratings_Analysis.png
│
├── Dataset/
│   └── ola_booking.csv
│
├── PowerBI/
│   └── ola_booking_dashboard.pbix
│
└── SQL/
    └── ola_booking_analysis.sql
```

## 11. How to Use This Project

1. Clone or download this repository.
2. Access the dataset from the `Dataset` folder.
3. Open MySQL Workbench and create the required database.
4. Import the booking dataset into the database as the `bookings` table.
5. Execute the SQL queries available in the `SQL` folder.
6. Open the Power BI dashboard file from the `PowerBI` folder.
7. Explore the five dashboard pages.
8. Use the date filters and interactive visuals to analyze booking performance.

**Note:** The SQL queries assume that the `bookings` table and the required columns are available in your MySQL database. Power BI data connections may need to be configured again after downloading the project.

## 12. Skills Demonstrated

- SQL Query Writing
- Data Analysis
- Data Aggregation
- Business Intelligence
- Power BI Dashboard Development
- KPI Analysis
- Data Visualization
- Business Problem Solving
- Analytical Thinking
- Data Interpretation
- Business Recommendations

## 13. Conclusion

The OLA Booking Analysis project demonstrates how SQL and Power BI can be used together to transform raw booking data into meaningful business insights.

Through analysis of booking performance, vehicle categories, revenue, cancellations, and customer and driver ratings, this project provides a comprehensive understanding of ride-booking operations.

The interactive dashboard helps identify business trends, evaluate performance, and highlight potential areas for operational improvement and better customer satisfaction.

---

**Project Name:** OLA Booking Analysis

**Project Category:** Data Analytics | Business Intelligence

**Tools Used:** SQL (MySQL), Microsoft Power BI, Excel/CSV, GitHub
