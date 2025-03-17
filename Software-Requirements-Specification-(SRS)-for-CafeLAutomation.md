# Software Requirements Specification (SRS) for CafeLAutomation

## 1. Introduction

### 1.1 Purpose
CafeLAutomation is designed to automate business processes in a café, including inventory tracking, transaction processing, and sales forecasting. The system integrates **Poster POS, MongoDB Atlas, Kafka, Spark, and Discord** to streamline operations and reduce manual workload.

### 1.2 Document Conventions
This document follows IEEE 830-1998 standards for Software Requirements Specification.

### 1.3 Intended Audience and Reading Suggestions
- **Developers**: To understand the system architecture and functional requirements.
- **Project Managers**: To assess project scope and feasibility.
- **Stakeholders**: To ensure business goals align with system capabilities.
- **Testers**: To validate functional and non-functional requirements.

### 1.4 System Scope
CafeLAutomation enables:
- Automatic **write-offs** of inventory based on Discord reports.
- Integration with **Poster POS** for transaction management.
- **Sales forecasting** using Spark analytics.
- **Monitoring & alerting** via Cloudwatch.

## 2. Functional Requirements

| ID  | Requirement Name | Description |
|-----|----------------|-------------|
| FR1 | Inventory Write-offs | Employees send write-off data via Discord, which is processed and recorded in Poster POS. |
| FR2 | Transaction Processing | Transactions from Poster POS are stored in MongoDB Atlas for record-keeping. |
| FR3 | Sales Forecasting | Spark analyzes sales trends to predict future performance. |
| FR4 | User Role Management | Employees, managers, and owners have different access levels. |
| FR5 | System Monitoring | Cloudwatch monitors MongoDB, Poster POS, and API performance. |
| FR6 | Report Generation | Managers can generate reports based on sales and inventory data. |

## 3. Non-Functional Requirements

| ID  | Requirement Name | Description |
|-----|----------------|-------------|
| NFR1 | Availability | The system must have **99.9% uptime** with failover mechanisms. |
| NFR2 | Scalability | Must handle peak loads of **1000 transactions per minute**. |
| NFR3 | Security | Secure API endpoints with **OAuth2** and encrypt sensitive data. |
| NFR4 | Performance | Response time for key operations should be < **200ms**. |
| NFR5 | Data Retention | Store transaction records for **5 years**, sales forecasts for **1 year**. |

## 4. Use Case Diagrams
Below are some core **Use Case Diagrams** illustrating system interactions:

### **4.1 Inventory Write-offs Use Case**
```plaintext
title Inventory Write-offs Use Case

actor Employee
Employee -> Discord: Send write-off report
Discord -> Cloud API: Process message
Cloud API -> MongoDB Atlas: Store structured data
Cloud API -> Poster POS: Update inventory records
```

### **4.2 Sales Forecasting Use Case**
```plaintext
title Sales Forecasting Use Case

actor Manager
MongoDB Atlas -> Spark: Send historical sales data
Spark -> MongoDB Atlas: Store forecast results
Manager -> MongoDB Atlas: Retrieve forecast reports
```

## 5. System Interfaces
- **API Endpoints**: RESTful API to interact with MongoDB Atlas and Poster POS.
- **User Interface**: Web-based dashboards for managers.
- **External Integrations**:
  - **Poster POS**: Sync transactions & inventory.
  - **Discord Bot**: Receive and process write-off messages.
  - **Spark**: Run data analytics for forecasting.

## 6. Constraints & Assumptions
- Internet connectivity is required for **real-time** updates.
- MongoDB Atlas handles all primary data storage.
- Cloudwatch provides all monitoring capabilities.

Below is a comprehensive list of User Stories that cover various aspects of the CafeLAutomation system, ensuring that different user roles are considered.

| ID  | User Story |
|-----|-----------|
| US1  | **As an employee,** I want to submit inventory write-offs via Discord, so that I don't have to manually update the system. |
| US2  | **As an employee,** I want the system to validate my write-off entries, so that I can avoid mistakes. |
| US3  | **As a manager,** I want to receive daily reports on inventory changes, so that I can track stock levels. |
| US4  | **As a manager,** I want to adjust write-off records if incorrect data was submitted, so that inventory remains accurate. |
| US5  | **As an owner,** I want to view sales performance trends, so that I can make better business decisions. |
| US6  | **As an employee,** I want to process transactions through Poster POS, so that orders are logged automatically. |
| US7  | **As a system,** I want to automatically update inventory records after transactions, so that stock remains accurate. |
| US8  | **As a data analyst,** I want Spark to process sales data, so that I can generate revenue forecasts. |
| US9  | **As a manager,** I want to access real-time analytics via a dashboard, so that I can monitor business performance. |
| US11 | **As an employee,** I want to receive confirmation when a write-off is successfully recorded, so that I know my action was completed. |
| US12 | **As a manager,** I want to set thresholds for inventory alerts, so that I can reorder items before they run out. |
| US13 | **As an owner,** I want to view a monthly revenue report, so that I can assess financial performance. |
| US14 | **As an employee,** I want to edit my write-off submission before it is finalized, so that I can fix mistakes. |
| US15 | **As a system,** I want to notify managers when an item is out of stock, so that they can restock on time. |
| US16 | **As a developer,** I want to monitor system logs in real-time, so that I can quickly detect and resolve issues. |
| US17 | **As a manager,** I want to download reports in CSV format, so that I can analyze data offline. |
| US18 | **As a security admin,** I want all API requests to be logged, so that I can audit system access. |
| US19 | **As an employee,** I want to search past write-off records, so that I can verify previous submissions. |
| US20 | **As a system,** I want to automatically sync sales data with MongoDB, so that reports remain accurate. |
| US21 | **As an owner,** I want to compare this month’s sales to last month’s, so that I can measure growth. |
| US22 | **As a manager,** I want to receive email notifications for critical system alerts, so that I can act immediately. |
| US23 | **As an employee,** I want to cancel a transaction within 2 minutes, so that I can fix incorrect entries. |
| US24 | **As a developer,** I want system health checks to run periodically, so that potential failures are detected early. |
| US25 | **As a data analyst,** I want to visualize sales data using charts, so that trends are easily identified. |
| US26 | **As a manager,** I want to filter reports by date range, so that I can view specific periods. |
| US27 | **As an employee,** I want a tutorial on how to submit a write-off, so that I avoid errors. |
| US28 | **As a system,** I want to log all write-off modifications, so that audit trails are maintained. |
| US29 | **As an owner,** I want to track employee performance, so that I can recognize top-performing staff. |
| US30 | **As a security admin,** I want multi-factor authentication for system access, so that I enhance security. |
| US31 | **As a manager,** I want to see low-stock warnings on my dashboard, so that I can take action quickly. |
| US32 | **As an employee,** I want to access the system via mobile, so that I can submit data remotely. |
| US33 | **As a system,** I want to validate transactions against available stock, so that over-selling is prevented. |
| US34 | **As an owner,** I want to set business hours in the system, so that transactions are only recorded during open hours. |
| US35 | **As a developer,** I want automatic database backups, so that data loss is prevented. |
| US36 | **As a security admin,** I want all failed login attempts to be recorded, so that I can detect unauthorized access. |
| US37 | **As a system,** I want to enforce password complexity rules, so that security is improved. |
| US38 | **As an owner,** I want to be able to export all sales data at the end of the year, so that I can do tax reporting. |
| US39 | **As a manager,** I want the system to generate suggested purchase orders, so that I optimize stock levels. |
| US40 | **As a system,** I want to integrate with a payment processor, so that transactions are seamless. |
| US41 | **As an employee,** I want the system to store my preferred settings, so that I have a personalized experience. |
| US42 | **As a developer,** I want API versioning, so that updates do not break existing integrations. |
| US43 | **As an owner,** I want to analyze customer purchasing habits, so that I can tailor promotions. |
| US44 | **As a manager,** I want automatic logout after inactivity, so that security is enforced. |
| US45 | **As an employee,** I want to print receipts directly from the system, so that I save time. |
| US46 | **As a security admin,** I want role-based access control, so that permissions are enforced properly. |
| US47 | **As a system,** I want to sync with Google Sheets for backup reporting, so that data is not lost. |
| US48 | **As an owner,** I want seasonal sales insights, so that I can prepare inventory accordingly. |
| US49 | **As a manager,** I want employee shift tracking, so that I monitor work hours. |
| US50 | **As an employee,** I want a notification when an order is canceled, so that I know what changed. |

---

This **Software Requirements Specification (SRS)** outlines the functional and non-functional aspects of CafeLAutomation, ensuring that all stakeholders have a clear understanding of the system requirements.
