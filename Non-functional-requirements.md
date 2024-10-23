**Overview**

***
This page contains all non-functional requirements of this project. They describe how the system performs certain actions, focusing on the system’s quality attributes rather than specific behaviors. These often define system constraints or characteristics related to performance, security, usability, etc.

**Usability**

***

| №  | Non-Functional Requirement Description |
| -- | ---------------------------------- |
| 1. | The system should be intuitive and user-friendly, ensuring that employees, managers, and owners can easily navigate their respective interfaces. |
| 2. | A simple user interface (UI) must be provided, especially for employees dealing with transactions and inventory updates. |

**Security**

***

| №  | Non-Functional Requirement Description |
| -- | ---------------------------------- |
| 1. | Role-based access control (RBAC) must be enforced. Employees should have limited access compared to managers and owners. |
| 2. | Sensitive data like sales figures and employee bonuses must be accessible only to managers and owners. |
| 3. | Communication with MongoDB Atlas should be encrypted (using SSL) to protect data integrity and confidentiality. |

**Perfomance**

***

| №  | Non-Functional Requirement Description |
| -- | ---------------------------------- |
| 1. | The system should provide real-time updates for inventory changes and sales transactions. |
| 2. | Queries to MongoDB Atlas must return responses within 2 seconds to maintain efficiency. |
| 3. | Data synchronization between Google Sheets and the system must happen automatically every 10 minutes to reflect real-time updates. |

**Scalability**

***

| №  | Non-Functional Requirement Description |
| -- | ---------------------------------- |
| 1. | The system should handle an increasing number of employees, transactions, and data points without performance degradation. |
| 2. | It must be able to scale across multiple stores or locations as the business grows. |


**Availability**

***

| №  | Non-Functional Requirement Description |
| -- | ---------------------------------- |
| 1. | The system should be available 99.9% of the time, with automatic failover in case of database downtime. |
| 2. | Backup and disaster recovery measures must be in place, with daily backups of the MongoDB Atlas data and weekly snapshots of Google Sheets. |


**Maintainability**

***

| №  | Non-Functional Requirement Description |
| -- | ---------------------------------- |
| 1. | The system should be easy to update and maintain, with well-documented code and minimal downtime during updates. |
| 2. | Continuous Integration/Continuous Deployment (CI/CD) pipelines should be in place to automate testing and deployment processes. |

