## Architecture Overview

Deployment Model:
<img width="997" alt="image" src="https://github.com/user-attachments/assets/bc9667c4-fbba-4b8c-943b-52de0c9f2b2e">


Below is the architectural diagram that represents the components and actors involved in CafeLAutomation.
- **Actors Diagram**: The system architecture includes Employees, Owners, and Managers, each interacting with different components of CafeLAutomation.
  - **Employees**: Interact with Poster for transaction handling and inventory adjustments.
  - **Managers**: Access MongoDB Atlas and Google Sheets to oversee inventory, monitor sales data, and manage staff bonuses.
  - **Owners**: Utilize Google Sheets and MongoDB Atlas to track overall performance, access sales forecasts, and ensure business health.

- **Atlas Functions API**: CafeLAutomation makes use of MongoDB Atlas Functions to create serverless APIs, allowing efficient interaction with the database without the need for dedicated backend servers. This architecture supports scalability and reduces management overhead.

CafeLAutomation utilizes a modular monolithic architecture, integrating several third-party services and leveraging a combination of cloud technologies and communication protocols to automate daily cafe operations.

- **Poster & MongoDB Atlas**: Poster acts as the point of sale (POS) system, which both sends data to and receives requests from MongoDB Atlas. MongoDB Atlas serves as the main data storage for all transactions, as well as a central component that communicates with Poster for data synchronization and other operations, allowing for efficient and secure access.

- **Google Sheets Integration**: Google Sheets is used solely for receiving data from MongoDB Atlas to calculate employee bonuses, salaries, and generate sales forecasts. MongoDB Atlas stores all necessary data, which is then synced to Google Sheets for easy financial analysis and forecasting.

- **Discord Integration**: The system utilizes Discord as a communication tool for daily report extraction. Each day, reports are automatically fetched from a designated Discord channel, processed through a cloud API, and converted into actionable data for inventory management.

- **Cloud API for Report Processing**: A cloud-based API is used to analyze and process reports fetched from Discord, generating a structured response in the form of an array of objects. This data is subsequently pushed to Poster to record inventory adjustments.

- **Sales Forecasting Module**: The system leverages historical data stored in MongoDB to perform sales forecasting. By analyzing past transaction data, the system helps management predict future sales trends, optimize staffing, and improve inventory planning.

- **Communication and Data Flow**: The architecture relies on HTTPS communication between modules. Webhooks are used for real-time data transfer, while Google Sheets acts as the primary tool for financial calculations. MongoDB serves as the central data source, and the entire system is designed to work asynchronously for efficiency.

## Module Dependencies

- **Poster** for transaction management
- **MongoDB Atlas** for cloud services, including database storage, serverless functions, triggers, and data visualizations
- **Google Sheets** for financial calculations and forecasts
- **Discord** for daily communication and report processing
- **Cloud API** for report analysis and data extraction

## Concurrency Patterns Usage in CafeLAutomation

Below are the concurrency patterns used in the CafeLAutomation project to ensure efficient operation and task management:

### Worker-Queue Pattern
- **Where Used**: During the processing of messages from the Discord channel. Reports are added to a queue, and a worker (thread) takes on the task of processing data via Claude API.
- **Benefits**: Balances the number of tasks and available workers, especially when processing daily reports from Discord.

### Producer-Consumer Pattern
- **Where Used**: In scenarios where data is transferred between different systems, such as Discord, Claude API, Poster, and MongoDB Atlas.
- **Benefits**: Ensures efficient distribution of tasks between producers (such as Discord generating data) and consumers (such as Poster handling inventory deductions).

### Thread Pool Pattern
- **Where Used**: During processing requests to MongoDB Atlas or executing parallel requests to Claude API.
- **Benefits**: Reduces overhead costs of creating new threads and allows reusing existing threads, enhancing system performance.

# Data Model ER Diagram

Below is the Data Model Entity-Relationship (ER) Diagram and the description of entities used in the CafeLAutomation project, along with the data classification and retention policy.

## 1. ER Diagram Description

The ER diagram for CafeLAutomation represents key entities and their relationships to provide a structured view of the data used in the project.

### Main Entities:
1. **Employee**: Represents the employees who perform tasks such as handling transactions, managing inventory, and interacting with the system.
   - **Attributes**: `employee_id`, `name`, `role`, `contact_info`, `employment_date`

2. **Manager**: Represents managers who have access to data related to inventory, sales, and employee performance.
   - **Attributes**: `manager_id`, `name`, `department`, `contact_info`, `managed_employees`

3. **Owner**: Represents the owner(s) of the cafe who can access sales forecasts and track the overall business.
   - **Attributes**: `owner_id`, `name`, `contact_info`, `business_overview`

4. **Inventory**: Represents the products and items stored in the cafe.
   - **Attributes**: `item_id`, `item_name`, `quantity`, `unit_price`, `last_updated`

5. **Transaction**: Represents the financial transactions processed by employees through Poster POS.
   - **Attributes**: `transaction_id`, `employee_id`, `date`, `amount`, `items_purchased`

6. **SalesForecast**: Represents sales forecast reports generated using historical data.
   - **Attributes**: `forecast_id`, `date_generated`, `forecast_period`, `projected_sales`

7. **Bonus**: Represents bonuses calculated for employees based on their performance and sales.
   - **Attributes**: `bonus_id`, `employee_id`, `amount`, `calculation_date`

8. **DiscordReport**: Represents data extracted from Discord, used to make inventory adjustments.
   - **Attributes**: `report_id`, `date_extracted`, `processed_data`, `status`

### Relationships:
- **Employee** manages **Inventory** and performs **Transactions**.
- **Manager** oversees **Inventory** and calculates **Bonuses**.
- **Owner** reviews **SalesForecast**.
- **Transaction** involves **Inventory** items.
- **DiscordReport** influences **Inventory** updates.

## 2. Data Classification and Data Retention Policy

CafeLAutomation employs different data classification types and retention periods based on the sensitivity and usage of the data. Below is the classification of entities based on the data retention policy:

### Data Classification
- **Personal Data**: Contains personally identifiable information (PII) such as `Employee` and `Manager` attributes (`name`, `contact_info`).
- **Business Data**: Includes business-related information like `Transaction` and `Inventory` details. This data is used for day-to-day operations and forecasting.
- **Analytical Data**: Includes `SalesForecast` and `Bonus` data used for analysis and improving the business.

### Data Retention Policy
1. **Employee Data**: Retained for up to **7 years** after an employee leaves the company, in compliance with legal and tax requirements.
2. **Transaction Data**: Retained for **5 years** for audit purposes and legal requirements.
3. **Inventory Data**: Retained for **2 years** to ensure accurate stock management and to support forecasting.
4. **Sales Forecast Data**: Retained for **1 year** to analyze trends and predict sales more accurately.
5. **Discord Report Data**: Retained for **6 months** since it is used for short-term inventory adjustments.
6. **Bonus Data**: Retained for **1 year** for performance tracking and compliance purposes.

### Data Model ER Diagram Representation
The ER diagram includes entities such as `Employee`, `Manager`, `Owner`, `Transaction`, `Inventory`, `SalesForecast`, `Bonus`, and `DiscordReport`. These entities are connected via relationships that define how they interact with each other, enabling efficient data management and flow.

Below is a sample ER diagram for the project:

```plaintext
title CafeLAutomation Data Model ER Diagram

entity Employee {
  employee_id: PK
  name
  role
  contact_info
  employment_date
}

entity Manager {
  manager_id: PK
  name
  department
  contact_info
  managed_employees
}

entity Owner {
  owner_id: PK
  name
  contact_info
  business_overview
}

entity Inventory {
  item_id: PK
  item_name
  quantity
  unit_price
  last_updated
}

entity Transaction {
  transaction_id: PK
  employee_id: FK
  date
  amount
  items_purchased
}

entity SalesForecast {
  forecast_id: PK
  date_generated
  forecast_period
  projected_sales
}

entity Bonus {
  bonus_id: PK
  employee_id: FK
  amount
  calculation_date
}

entity DiscordReport {
  report_id: PK
  date_extracted
  processed_data
  status
}

Employee -> Transaction: "performs"
Employee -> Inventory: "manages"
Manager -> Inventory: "oversees"
Manager -> Bonus: "calculates"
Owner -> SalesForecast: "reviews"
Transaction -> Inventory: "involves"
DiscordReport -> Inventory: "influences"
```

You can use this diagram to illustrate the entities, their attributes, and the relationships between them in the CafeLAutomation project. The data classification and retention policy help in managing data privacy and ensuring compliance with legal requirements.

# Resiliency Model for CafeLAutomation

The resiliency model of CafeLAutomation ensures that the system can continue to function effectively in the presence of disruptions, such as hardware failures, software bugs, or unexpected load spikes. It includes:

- **Redundancy**: Critical components like MongoDB Atlas and Poster POS have redundant backups and failover mechanisms to ensure high availability.
- **Automatic Failover**: In case of component failure (e.g., a database instance going down), failover mechanisms are activated automatically.
- **Monitoring and Alerting**: All critical components are continuously monitored for performance issues, and alerts are triggered if thresholds are crossed.
- **Data Replication**: MongoDB Atlas is configured with replication to ensure data is available even in case of failure.

# Critical Infrastructure Dependencies (CID) Diagram

<img width="736" alt="image" src="https://github.com/user-attachments/assets/6f100401-9f42-48bf-9295-270a9acbdc2f">


The CID diagram represents the key dependencies between critical components of the CafeLAutomation project. It includes the following elements:

- **MongoDB Atlas**: The primary database for storing transactions and other system data.
- **Poster POS**: The point-of-sale system that stores all financial transactions in MongoDB Atlas.
- **Claude API**: A cloud function that processes messages received from **Discord** and sends them to MongoDB for further use.
- **Discord Channel**: A channel used by employees to send write-off information, which is then processed by Claude API.
- **Kafka (Message Queue)**: Used for queuing messages to be processed by Claude API, ensuring flexible and reliable data processing.
- **Spark (Data Analytics)**: Analyzes data from MongoDB to generate sales forecasts and other analytical reports.
- **Users (Employee/Manager/Owner)**: Interact with the system through Poster POS, performing essential operations.

This diagram shows how data moves between different systems and which components are critical for CafeLAutomation to function effectively.

# Reliability, Maintainability, Availability (RMA) Diagram

<img width="656" alt="image" src="https://github.com/user-attachments/assets/fbec6bc1-7812-456c-a104-c1cb18c3056a">

The RMA diagram demonstrates how reliability, maintainability, and availability are ensured for the components of the CafeLAutomation system:

- **MongoDB Atlas**: Used to store essential data with regular backups to ensure high reliability.
- **Poster POS**: Operates through a **Load Balancer** to provide high availability, helping to minimize downtime in case of increased load or network issues.
- **Cloudwatch (Monitoring and Alerts)**: Constantly monitors the state of MongoDB and Poster, sending alerts in case of issues to allow quick resolution.
- **Automated Backups**: Ensures regular data backups from MongoDB for reliable recovery in case of failure.
- **Kafka (Message Queue)**: Messages are duplicated for backup storage, reducing the risk of data loss.
- **Spark (Data Analytics)**: Data is analyzed and written back to MongoDB to keep analytical data up to date.

This diagram highlights the components and mechanisms that help maintain reliable operation, quickly resolve issues, and ensure data availability for the business.

# Resiliency: RMA Workbook for CafeLAutomation

## Interactions

| Interaction ID | From              | To               | Description                                                                                             |
|----------------|-------------------|------------------|---------------------------------------------------------------------------------------------------------|
| 1              | Employee          | Discord Channel  | Employee sends write-off data via Discord channel.                                                      |
| 2              | Discord Channel   | Cloud API        | The Cloud API processes messages received from Discord.                                                 |
| 3              | Cloud API         | MongoDB Atlas    | Cloud API stores processed write-off data in MongoDB Atlas.                                             |
| 4              | Employee          | Poster POS       | Employee performs transactions through Poster POS.                                                      |
| 5              | Poster POS        | MongoDB Atlas    | Poster POS saves transaction data to MongoDB Atlas.                                                     |
| 6              | MongoDB Atlas     | Spark            | MongoDB Atlas sends data to Spark for analytics and forecasting.                                        |
| 7              | Kafka             | Cloud API        | Kafka queues messages, which are then processed by Cloud API for inventory adjustments.                 |
| 8              | Cloudwatch        | MongoDB Atlas    | Cloudwatch monitors the status of MongoDB Atlas for potential issues.                                   |
| 9              | Cloudwatch        | Poster POS       | Cloudwatch monitors the availability and performance of Poster POS.                                     |
| 10             | Load Balancer     | Poster POS       | Load Balancer distributes incoming requests evenly across Poster POS instances to ensure high uptime.  |

## Possible Failures and Responses

| Interaction ID | Possible Failure                      | Description                                                                 | Response/Triggered Action                                                       |
|----------------|---------------------------------------|-----------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| 1              | Invalid write-off data                | Employee sends incorrect or incomplete write-off data to Discord.          | Log invalid data; notify employee to resend correct data.                       |
| 2              | Network connectivity issue            | Discord messages fail to reach Cloud API due to connectivity issues.       | Retry after delay; log network failure.                                         |
| 3              | API processing failure                | Cloud API fails to process incoming data from Discord.                     | Log error; notify development team; return error response to Discord.           |
| 4              | Database write failure                | Unable to save processed data to MongoDB Atlas.                            | Retry write operation with exponential backoff; log error.                      |
| 5              | Transaction data inconsistency        | Incorrect transaction data is sent from Poster POS to MongoDB Atlas.       | Log data inconsistency; notify relevant staff for manual correction.            |
| 6              | Spark analytics job failure           | Spark fails to analyze data due to incorrect input format or system error. | Log error details; retry job; notify data analyst if retry fails.               |
| 7              | Kafka message loss                    | Messages are lost in Kafka queue due to broker failure.                    | Enable message replication; retry message processing; log broker failure.       |
| 8              | Monitoring alert not triggered        | Cloudwatch fails to detect a critical MongoDB Atlas issue.                 | Review monitoring setup; run diagnostics to identify missed alerts.             |
| 9              | Load Balancer failure                 | Load Balancer fails to distribute requests to Poster POS instances.        | Failover to backup Load Balancer; log failure; notify IT staff.                 |
| 10             | High load on Poster POS               | Poster POS becomes overloaded due to high traffic.                         | Trigger auto-scaling event; notify manager of increased load.                   |

This **Resiliency: RMA Workbook** provides detailed information on system interactions, possible points of failure, and corresponding actions for maintaining the reliability, maintainability, and availability of the CafeLAutomation system.



This resiliency model is key to maintaining the robustness and availability of CafeLAutomation, ensuring smooth operation even in the face of potential disruptions.

## Navigation
Below you will find key sections of this wiki that provide detailed information about different aspects of the project architecture.

- **Getting Started**: Information about setting up your development environment.
- **Conventions**: Guidelines for contributing to the project.
- **Explore**: Detailed insights into the architecture of CafeLAutomation and its modules.

We hope you find this wiki helpful as you get to know CafeLAutomation and contribute to making it better.
