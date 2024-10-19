## Architecture Overview

- **Atlas Functions API**: CafeLAutomation makes use of MongoDB Atlas Functions to create serverless APIs, allowing efficient interaction with the database without the need for dedicated backend servers. This architecture supports scalability and reduces management overhead.

CafeLAutomation utilizes a modular monolithic architecture, integrating several third-party services and leveraging a combination of cloud technologies and communication protocols to automate daily cafe operations.

- **Poster & MongoDB Atlas**: Poster acts as the point of sale (POS) system, which sends transaction hooks to an endpoint hosted on MongoDB Atlas. MongoDB Atlas is a comprehensive cloud service that serves as the main data storage for all transactions and provides additional features such as serverless functions, triggers, and visualizations, allowing for efficient and secure access as well as enhanced automation capabilities.

- **Google Sheets Integration**: Google Sheets is used as a tool for calculating employee bonuses, salaries, and sales forecasts. The MongoDB database stores all necessary data, which is then synced to Google Sheets for easy financial analysis and forecasting.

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

![image](https://github.com/user-attachments/assets/b75e35ce-41b8-4e19-9d48-ddf50440ee46)


## Navigation
Below you will find key sections of this wiki that provide detailed information about different aspects of the project architecture.

- **Getting Started**: Information about setting up your development environment.
- **Conventions**: Guidelines for contributing to the project.
- **Explore**: Detailed insights into the architecture of CafeLAutomation and its modules.

We hope you find this wiki helpful as you get to know CafeLAutomation and contribute to making it better.
