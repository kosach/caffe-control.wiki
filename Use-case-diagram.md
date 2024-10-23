# Use Case Diagrams for CafeLAutomation

Below are the Use Case Diagrams for the main features of CafeLAutomation:
**Automation of Write-Offs Use Case**:
The automation of inventory deductions in Poster involves the following steps:

1. **Report Extraction**: The system listens to a Discord channel daily to extract sales and inventory-related reports.
2. **Cloud API Processing**: The extracted reports are processed by a cloud API, converting them into structured data (array of objects).
3. **Inventory Deduction in Poster**: The structured data is pushed to Poster, where the inventory is automatically deducted based on the transactions.

This use case ensures that all inventory changes are captured automatically and accurately, reducing manual errors and improving operational efficiency.

Below is the sequence diagram for the automation of write-offs process in CafeLAutomation:
<img width="1026" alt="image" src="https://github.com/user-attachments/assets/999ce3a0-84bc-4cb2-bf5e-3caddab8f18c">

## 2. Handle Transactions Use Case

Employees handle transactions using the Poster POS system, and the transaction data is stored in MongoDB Atlas for further processing.

1. **Transaction Initiation**: The employee initiates a transaction in Poster.
2. **Data Storage**: Poster sends the transaction details to MongoDB Atlas for secure storage and analysis.
3. **Sales Data Analysis**: The stored transaction data is used for generating sales reports and making business decisions.

### Sequence Diagram for Handle Transactions
```plaintext
title Handle Transactions Process

actor Employee
Employee->Poster: Initiate transaction
Poster->Atlas: Store transaction data
Atlas->Google Sheets: Send data for sales analysis
```

## 3. Manage Inventory Use Case

Employees and managers manage inventory through Poster POS, and inventory updates are reflected in MongoDB Atlas for accuracy.

1. **Inventory Update**: The employee or manager updates inventory in Poster.
2. **Data Synchronization**: Poster sends inventory updates to MongoDB Atlas.
3. **Inventory Tracking**: The inventory data is tracked and monitored for discrepancies or trends.

### Sequence Diagram for Manage Inventory
```plaintext
title Manage Inventory Process

actor Employee
actor Manager
Employee->Poster: Update inventory
Manager->Poster: Update inventory
Poster->Atlas: Sync inventory data
```

## 4. View Sales Forecast Use Case

Owners view sales forecasts based on the historical transaction data stored in MongoDB Atlas.

1. **Data Retrieval**: The system retrieves historical sales data from MongoDB Atlas.
2. **Sales Forecasting**: The data is processed to generate a sales forecast.
3. **Report Viewing**: The owner views the sales forecast report.

### Sequence Diagram for View Sales Forecast
```plaintext
title View Sales Forecast Process

actor Owner
Owner->Atlas: Request sales forecast
Atlas->Google Sheets: Retrieve and process sales data
Google Sheets->Owner: Display sales forecast
```

## 5. Manage Staff Bonuses Use Case

Managers manage staff bonuses based on sales data analyzed in Google Sheets.

1. **Data Analysis**: MongoDB Atlas sends sales data to Google Sheets.
2. **Bonus Calculation**: The manager calculates bonuses based on sales performance.
3. **Bonus Distribution**: The calculated bonuses are distributed accordingly.

### Sequence Diagram for Manage Staff Bonuses
```plaintext
title Manage Staff Bonuses Process

actor Manager
Atlas->Google Sheets: Send sales data
Google Sheets->Manager: Calculate bonuses
Manager->Manager: Distribute bonuses
```

These diagrams provide a visual representation of the core use cases for CafeLAutomation, highlighting the roles of employees, managers, and owners in the system.

