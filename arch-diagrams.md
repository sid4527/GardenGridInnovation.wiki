

The context diagram

This context diagram shows the Garden Inventory C4 design, where the Administrator manages system settings, user permissions, and inventory data, working with Staff on daily operations like stocking and order confirmations. 

![Context_diagram](https://github.com/user-attachments/assets/75f67103-b732-4e68-a0b9-31ebc346a553)




The container diagram


The Garden Inventory System consists of three core web applications: Customer Web Application, which allows customers to browse products and place orders; Staff Web Application, responsible for managing inventory and processing orders; and Administrator Web Application, used for configuring system settings and managing user access. These applications communicate with the Inventory System through the API Gateway, which handles requests such as inventory updates and order processing. The Inventory System interacts with the Database for storing and retrieving data and integrates with external services like Payment Service for transaction handling and Notification Service for sending alerts and confirmations.

![container_diagram](https://github.com/user-attachments/assets/f28695e6-e28a-499c-a411-e53628dfbe81)

The component diagram
[Garden_component_diagram (1).pdf](https://github.com/user-attachments/files/17579167/Garden_component_diagram.1.pdf)
