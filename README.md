# OLA Booking Analysis | SQL & Power BI Dashboard

## Project Overview

This project focuses on analyzing OLA ride booking data using SQL and Power BI to understand booking trends, revenue performance, vehicle-wise performance, ride cancellations, and customer and driver satisfaction.

The project involves SQL-based data analysis to extract meaningful information from booking records and an interactive Power BI dashboard to visualize key performance indicators (KPIs) and business insights.

The dashboard provides a comprehensive view of booking performance for July 2024, helping identify booking patterns, revenue distribution, cancellation reasons, and customer experience across different vehicle categories.

## Business Problem Statement

Ride-booking businesses generate large volumes of data through daily customer bookings, completed rides, cancellations, payments, and ratings.

However, analyzing this data manually makes it difficult to identify operational inefficiencies, understand revenue performance, and monitor customer satisfaction.

The objective of this project is to analyze OLA booking data and develop an interactive dashboard that helps answer important business questions:

- How many total bookings were received, and how many were successfully completed?
- What is the distribution of successful and cancelled bookings?
- Which vehicle categories generate higher booking value?
- How does revenue vary across different payment methods?
- What are the major reasons for ride cancellations?
- Which customers contribute the highest booking value?
- How do customers rate different vehicle categories?
- How do driver ratings vary across vehicle categories?
- How can booking performance and customer experience be improved?

## Project Objectives

- Analyze overall booking performance and ride trends.
- Measure successful and cancelled bookings.
- Compare vehicle categories based on booking value and ride distance.
- Understand revenue distribution across payment methods.
- Identify major customer and driver cancellation reasons.
- Analyze customer and driver ratings.
- Identify top customers based on booking value.
- Provide meaningful insights to support business decisions.

## Tools & Technologies Used

| Tool / Technology | Purpose |
|---|---|
| SQL (MySQL) | Data querying, analysis, aggregation and views |
| Power BI Desktop | Interactive dashboard development |
| Power Query | Data preparation and transformation |
| DAX | Calculations and KPI development |
| Microsoft Excel | Dataset handling |
| Git & GitHub | Project version control and portfolio presentation |

## Dashboard Overview

The Power BI dashboard consists of five interactive analysis pages.

### 1. Overall Analysis

Provides a high-level overview of OLA booking performance.

**Key metrics and visuals:**
- Total Bookings
- Total Booking Value
- Booking Status Breakdown
- Ride Volume Over Time
- Date Range Filter

**Purpose:**

To understand overall booking performance, monitor successful and unsuccessful bookings, and identify daily booking trends.

![Overall Analysis](Dashboard_Screenshots/01_Overall_Analysis.png)

### 2. Vehicle Type Analysis

Analyzes booking performance across different vehicle categories.

**Vehicle categories covered:**
- Prime Sedan
- Prime SUV
- Prime Plus
- Mini
- Auto
- Bike
- E-Bike

**Key metrics:**
- Total Booking Value
- Successful Booking Value
- Average Distance Travelled
- Total Distance Travelled

**Purpose:**

To compare vehicle categories based on booking value and distance travelled and understand their contribution to overall business performance.

![Vehicle Type Analysis](Dashboard_Screenshots/02_Vehicle_Type_Analysis.png)

### 3. Revenue Analysis

Focuses on revenue distribution and customer booking contributions.

**Key visuals:**
- Revenue by Payment Method
- Top 5 Customers by Booking Value
- Date-wise Ride Distance Analysis
- Payment Method Comparison

**Purpose:**

To understand which payment methods contribute more to booking value and identify high-value customers.

![Revenue Analysis](Dashboard_Screenshots/03_Revenue_Analysis.png)

### 4. Cancellation Analysis

Analyzes ride cancellations and their major reasons.

**Key metrics:**
- Total Bookings
- Successful Bookings
- Cancelled Bookings

**Key visuals:**
- Customer Cancellation Reasons
- Driver Cancellation Reasons

**Purpose:**

To identify the most common reasons behind cancellations from both customers and drivers and highlight areas where operational improvements may be required.

![Cancellation Analysis](Dashboard_Screenshots/04_Cancellation_Analysis.png)

### 5. Ratings Analysis

Evaluates customer satisfaction and driver performance across vehicle categories.

**Key metrics:**
- Average Driver Rating by Vehicle Type
- Average Customer Rating by Vehicle Type

**Purpose:**

To compare customer and driver ratings across different vehicle categories and understand overall service quality.

![Ratings Analysis](Dashboard_Screenshots/05_Ratings_Analysis.png)

## Key Business Insights

Based on the dashboard analysis for July 2024:

### 1. Overall Booking Performance

- Total bookings recorded: 103,024.
- Successful bookings: 63,967.
- Successful booking rate: approximately 62.09%.
- Driver cancellations: approximately 17.89%.
- Customer cancellations: approximately 10.19%.
- Driver not found: approximately 9.83%.

**Insight:** Successful bookings account for the majority of bookings, but unsuccessful booking categories represent an opportunity to improve operational efficiency.

### 2. Vehicle Type Performance

- Prime Sedan recorded approximately 8.30M in total booking value.
- Prime SUV recorded approximately 7.93M.
- Prime Plus recorded approximately 8.05M.
- E-Bike recorded approximately 8.18M.
- Auto recorded the lowest average distance travelled at approximately 10.04.

**Insight:** Booking value is distributed across several vehicle categories, while average travel distance varies considerably between vehicle types.

### 3. Revenue Analysis

- Cash is the highest-contributing payment method in the displayed revenue comparison.
- UPI is the second-highest contributor.
- Credit Card and Debit Card contribute comparatively less.
- The dashboard identifies the top five customers based on booking value.

**Insight:** Cash and UPI are important payment channels, and identifying high-value customers can help develop customer retention strategies.

### 4. Cancellation Analysis

- Customer cancellations are distributed across multiple reasons, including driver-related delays, changes in plans, vehicle issues, and wrong addresses.
- Driver cancellations include personal or car-related issues and other operational reasons.

**Insight:** Improving driver availability, vehicle reliability, and communication can help reduce avoidable cancellations.

### 5. Ratings Analysis

- Driver ratings across vehicle categories range approximately from 3.98 to 4.01.
- Customer ratings across vehicle categories range approximately from 3.99 to 4.01.

**Insight:** Ratings are relatively consistent across vehicle categories, indicating similar customer and driver rating patterns.

## SQL Analysis

SQL was used to perform booking-level analysis and create reusable views.

The project includes the following SQL queries:

| No. | SQL Analysis | Business Purpose |
|---|---|---|
| 1 | Successful Bookings | Retrieve all successfully completed bookings |
| 2 | Average Ride Distance | Calculate average ride distance by vehicle type |
| 3 | Customer Cancellations | Count rides cancelled by customers |
| 4 | Top 5 Customers | Identify customers with the highest number of rides |
| 5 | Driver Cancellations | Analyze cancellations due to personal and car-related issues |
| 6 | Maximum & Minimum Driver Ratings | Evaluate driver ratings for Prime Sedan |
| 7 | UPI Payments | Retrieve bookings paid through UPI |
| 8 | Average Customer Ratings | Calculate average customer rating by vehicle type |
| 9 | Successful Booking Value | Calculate total booking value from successful rides |
| 10 | Incomplete Rides | Retrieve incomplete rides with their reasons |

All SQL queries are available in the `SQL/ola_booking_analysis.sql` file.

## Business Recommendations

Based on the analysis, the following actions can help improve business performance:

1. **Improve Booking Success Rate:** Investigate unsuccessful bookings and improve the booking confirmation process.
2. **Reduce Ride Cancellations:** Address common cancellation reasons through better communication and operational monitoring.
3. **Improve Driver Availability:** Monitor driver availability and reduce situations where drivers cannot be assigned.
4. **Optimize Vehicle Operations:** Evaluate vehicle-wise booking value and distance to support better fleet allocation.
5. **Strengthen Customer Retention:** Use high-value customer analysis to develop targeted loyalty and retention strategies.
6. **Monitor Service Quality:** Regularly track customer and driver ratings to identify service improvement opportunities.
7. **Improve Payment Experience:** Monitor payment method preferences and ensure a smooth payment process.

## Project Structure

```text
OLA-Booking-Analysis/
│
├── README.md
│
├── SQL/
│   └── ola_booking_analysis.sql
│
├── PowerBI/
│   └── OLA_Booking_Analysis.pbix
│
├── Dashboard_Screenshots/
│   ├── 01_Overall_Analysis.png
│   ├── 02_Vehicle_Type_Analysis.png
│   ├── 03_Revenue_Analysis.png
│   ├── 04_Cancellation_Analysis.png
│   └── 05_Ratings_Analysis.png
│
└── Dataset/
    └── README.md
```

## How to Use This Project

1. Clone or download this GitHub repository.
2. Open the SQL file using MySQL Workbench.
3. Execute the SQL queries to perform booking analysis and create the required views.
4. Open the Power BI file using Power BI Desktop.
5. Explore the five dashboard pages.
6. Use the date filters and interactive visuals to analyze booking performance.

**Note:** The original dataset must be available separately to reproduce the complete analysis. The SQL queries assume that the required `bookings` table and its columns are available in the database.

## Skills Demonstrated

- SQL Query Writing
- Data Analysis
- Data Aggregation
- SQL Views
- Business Intelligence
- Power BI Dashboard Development
- KPI Analysis
- Data Visualization
- Business Problem Solving
- Analytical Thinking

## Conclusion

This project demonstrates how SQL and Power BI can be used together to transform ride-booking data into meaningful business insights.

By analyzing booking performance, vehicle categories, revenue, cancellations, and ratings, the dashboard provides a structured approach to understanding business performance and identifying potential areas for improvement.

---

**Project Category:** Data Analytics | Business Intelligence

**Tools:** SQL (MySQL), Power BI, Excel

**Dashboard Period:** July 2024
