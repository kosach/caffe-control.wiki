## Architecture Overview

Here is the architectural diagram that represents the components and actors involved in CafeLAutomation:
![image](https://github.com/user-attachments/assets/43d121c7-2642-4b50-b506-9ce268974443)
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


## Navigation
Below you will find key sections of this wiki that provide detailed information about different aspects of the project architecture.

- **Getting Started**: Information about setting up your development environment.
- **Conventions**: Guidelines for contributing to the project.
- **Explore**: Detailed insights into the architecture of CafeLAutomation and its modules.

We hope you find this wiki helpful as you get to know CafeLAutomation and contribute to making it better.
