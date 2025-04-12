##**Functional Metrics Table**

***

|№ | Metric | Description | Dimensions | Related Functional Requirement | Use case |
|--|--------|-------------|------------|--------------------------------|----------|
|1.| Total Transactions | Total number of transactions processed by employees.| Employee ID, Timestamp, Transaction Type | Employees process transactions.| Evaluate employee performance and transaction handling efficiency.|
|2.| Inventory Adjustments| Number of inventory changes (additions/removals).| Product ID, Employee ID, Adjustment Type| Employees adjust inventory levels.| Monitor inventory handling accuracy and detect discrepancies.|
|3.| Sales Volume | Total sales generated over a period.| Product Category, Timestamp, Employee ID| Managers monitor sales data.| Assess sales trends and identify best-performing products.|
|4.| Sales Conversion Rate| Percentage of transactions that result in sales.| Employee ID, Timestamp| Managers analyze sales effectiveness.| Measure employee sales effectiveness and identify areas for improvement.|
|5.| Average Transaction Value| Average value of each transaction.| Employee ID, Timestamp, Transaction Type| Employees handle transactions.|Optimize pricing and assess customer purchase behavior.|
|6.| Inventory Turnover Rate| How quickly inventory is sold and replaced.| Product ID, Timestamp| Managers oversee inventory.|Ensure proper stock levels and reduce excess inventory.|
|7.| Active Users | Number of unique users accessing the system (employees, managers, owners).| User Role, Timestamp| All actors use the system.|Track system usage and identify underutilized features.|
|8.| Employee Productivity| Number of transactions or inventory actions completed per employee.| Employee ID, Timestamp| Employees interact with the system.| Compare employee performance and identify training needs.|
|9.| Sales Forecast Accuracy| Deviation between predicted and actual sales.| Product ID, Timestamp| Owners monitor sales forecasts.| Evaluate the accuracy of forecasting models and adjust strategies.|
|10.| Bonus Allocation Accuracy| Percentage of bonuses correctly calculated based on performance metrics.| Employee ID, Timestamp| Managers manage staff bonuses.|Ensure fair and accurate bonus distribution.|
|11.|Data Synchronization Time|Time taken to sync data between Google Sheets and MongoDB Atlas.|Timestamp| Managers and Owners utilize Google Sheets and MongoDB.|Ensure smooth data operations and minimize downtime.|
|12.| Error Rate| Percentage of failed transactions or operations.|Error Type, Timestamp|All actors interact with the system.|Detect system reliability issues and prioritize fixes.|


##**Funnels**

***

**Funnel 1: Sales Process**

Objective: Evaluate the efficiency of the sales process.

Steps and Metrics:

1. Active Users (7) → Track employee engagement with the system.
2. Total Transactions (1) → Measure transaction volume.
3. Sales Conversion Rate (4) → Assess the success rate of converting transactions into sales.
4. Average Transaction Value (5) → Evaluate the monetary impact of successful sales.

Use Case: Identifying bottlenecks in the sales process or areas where employees might need further training.

**Funnel 2: Inventory Management Efficiency**

Objective: Assess how effectively inventory is managed.

Steps and Metrics:

1. Inventory Adjustments (2) → Monitor the number and type of adjustments made.
2. Inventory Turnover Rate (6) → Analyze how quickly inventory is sold and replenished.
3. Error Rate (12) → Identify issues or inaccuracies in inventory management.
4. Data Synchronization Time (11) → Measure the efficiency of syncing inventory data between systems.

Use Case: Ensuring inventory levels are optimized and discrepancies are resolved quickly.