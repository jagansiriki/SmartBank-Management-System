# SmartBank Management System

SmartBank Management System is a web-based banking application developed using **Spring MVC**.  
It provides core banking features such as **user management**, **admin operations**, **account handling**, and **secure transactions**.
---
##  Features

###  User Module
- User registration and login
- View account details
- Deposit and withdraw money
- Fund transfer between accounts
- Transaction history

###  Admin Module
- Admin login
- View all users
- Manage user accounts
- Monitor transactions
---
##  Project Architecture
The application follows **MVC Architecture**:

- **Controller Layer** – Handles HTTP requests
- **Service Layer** – Business logic
- **Repository Layer** – Database operations
- **Entity Layer** – Database models
- **Config Layer** – Spring & Mail configuration
---
##  Technologies Used
- Java  
- Spring MVC  
- Spring JDBC / Hibernate  
- Maven  
- JSP  
- MySQL  
- Apache Tomcat  
- Git & GitHub  
---
##  Project Structure
smart-bank-main
│
├── src
│   └── main
│       ├── java
│       │   └── com
│       │       └── bank
│       │           ├── config
│       │           ├── controller
│       │           ├── entity
│       │           ├── repository
│       │           ├── service
│       │           └── util
│       ├── resources
│       └── webapp
│
├── test
├── target
└── pom.xml

