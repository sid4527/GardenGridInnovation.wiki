The context diagram

This context diagram shows the Garden Inventory C4 design, where the Administrator manages system settings, user permissions, and inventory data, working with Staff on daily operations like stocking and order confirmations. The Order Management Service serves as the central hub, linking the Administrator, Staff, and Inventory System.
![Context_diagram](https://github.com/user-attachments/assets/75f67103-b732-4e68-a0b9-31ebc346a553)




The container diagram


This diagram shows the Garden Inventory system's architecture. The Administrator Web App manages users, inventory, and reports. The Order Web App allows customers to browse products, place orders, and give feedback. The Reporting Service generates reports using the Inventory Database. The Order Management Service processes orders and updates the Order Database, while the User Management Service handles user authentication and permissions. The Customer Web App connects to these services through APIs, with the system integrating with the Email System for notifications and the Payment System for transactions.

![container_diagram](https://github.com/user-attachments/assets/f28695e6-e28a-499c-a411-e53628dfbe81)

