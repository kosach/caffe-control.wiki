**Automation of Write-Offs Use Case**:
The automation of inventory deductions in Poster involves the following steps:

1. **Report Extraction**: The system listens to a Discord channel daily to extract sales and inventory-related reports.
2. **Cloud API Processing**: The extracted reports are processed by a cloud API, converting them into structured data (array of objects).
3. **Inventory Deduction in Poster**: The structured data is pushed to Poster, where the inventory is automatically deducted based on the transactions.

This use case ensures that all inventory changes are captured automatically and accurately, reducing manual errors and improving operational efficiency.

Below is the sequence diagram for the automation of write-offs process in CafeLAutomation:
<img width="1026" alt="image" src="https://github.com/user-attachments/assets/999ce3a0-84bc-4cb2-bf5e-3caddab8f18c">
