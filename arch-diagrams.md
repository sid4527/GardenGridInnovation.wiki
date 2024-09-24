The context diagram

This context diagram shows the Garden Inventory C4 design, where the Administrator manages system settings, user permissions, and inventory data, working with Staff on daily operations like stocking and order confirmations. The Order Management Service serves as the central hub, linking the Administrator, Staff, and Inventory System.

![garden_context_diagram](https://github.com/user-attachments/assets/9e033ec4-9985-4f77-98e3-1e42cca02ff5)



The container diagram


This diagram shows the Garden Inventory system's architecture. The Administrator Web App manages users, inventory, and reports. The Order Web App allows customers to browse products, place orders, and give feedback. The Reporting Service generates reports using the Inventory Database. The Order Management Service processes orders and updates the Order Database, while the User Management Service handles user authentication and permissions. The Customer Web App connects to these services through APIs, with the system integrating with the Email System for notifications and the Payment System for transactions.

![garden_container_diagram](https://github.com/user-attachments/assets/60e875f5-41a8-4c84-b806-7f70f972b542)
