Welcome to the CafeAutomation Wiki!

This project is an online implementation designed to streamline and automate various operations of our cafe, enhancing efficiency and accuracy for both employees and management.

Why is this project beneficial? It simplifies the processes involving transactions, inventory management, bonus calculations, and sales predictions. Our employees can effortlessly track orders, manage inventory, and process transactions, while the system calculates bonuses, predicts sales, and integrates seamlessly with external tools like Google Sheets and Discord.

Key Features:

- **Poster Integration**: Poster sends transaction hooks to our endpoint hosted on MongoDB Atlas. This stores all transaction data securely and allows for easy retrieval when needed.
- **Google Sheets Synchronization**: Data from the MongoDB database is used to calculate employee bonuses, salaries, and generate sales forecasts using Google Sheets.
- **Sales Forecasting**: The system uses historical transaction data to generate sales predictions, helping management make informed decisions about inventory and staffing.
- **Discord Integration**: The system listens to a Discord channel daily to extract reports. These reports are then processed via a cloud API, returning an array of objects that are pushed to Poster and logged as inventory adjustments.

Module Dependencies:

- **Poster** for transaction management
- **MongoDB Atlas** for database storage
- **Google Sheets** for financial calculations and forecasts
- **Discord** for daily communication and report processing
- **Cloud API** for report analysis and data extraction

Navigation:
Below you will find key sections of this wiki that provide detailed information about different aspects of the project architecture.

- **Getting Started*
