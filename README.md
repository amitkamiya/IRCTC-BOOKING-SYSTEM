\# 🚆 IRCTC Booking System



A console-based \*\*IRCTC Train Booking System\*\* developed using \*\*Core Java\*\* and \*\*MySQL\*\*. The application allows users to search trains, book tickets, cancel reservations, and manage bookings through an interactive command-line interface.



\---



\## 📌 Features



\- 🚆 View available trains

\- 🔍 Search trains by source and destination

\- 🎟 Book train tickets

\- ❌ Cancel booked tickets

\- 📋 View all bookings

\- 💾 Store data permanently using MySQL

\- 🔗 JDBC-based database connectivity

\- 🖥 Menu-driven console application



\---



\## 🛠 Tech Stack



| Technology | Description |

|------------|-------------|

| Java | Core Java |

| MySQL | Database |

| JDBC | Database Connectivity |

| IntelliJ IDEA | Development IDE |



\---



\## 📂 Project Structure



```

IRCTC-Booking-System

│

├── src

│   ├── dao

│   ├── database

│   ├── db

│   ├── model

│   ├── service

│   └── Main.java

│

├── out

├── README.md

├── LICENSE

└── IRCTC.iml

```



\---



\## 🗄 Database



Create a MySQL database and execute:



\- `schema.sql`

\- `data.sql`



These SQL files create the required tables and insert sample data.



\---



\## ⚙ Prerequisites



\- Java JDK 17 or above

\- MySQL Server 8+

\- IntelliJ IDEA (Recommended)

\- MySQL JDBC Driver



\---



\## 🚀 How to Run



\### 1. Clone the Repository



```bash

git clone https://github.com/your-username/IRCTC-Booking-System.git

```



\### 2. Open the Project



Open the project using \*\*IntelliJ IDEA\*\*.



\### 3. Create Database



Open MySQL Workbench and create a database.



Run:



```

schema.sql

```



Then execute:



```

data.sql

```



\### 4. Configure Database



Update the database credentials inside the project.



Example:



```java

String url = "jdbc:mysql://localhost:3306/irctc";

String username = "root";

String password = "your\_password";

```



\### 5. Add MySQL JDBC Driver



Download MySQL Connector/J and add it to your project libraries.



\### 6. Run



Execute



```

Main.java

```



\---



\## 📸 Application Modules



\- View Trains

\- Search Train

\- Book Ticket

\- Cancel Ticket

\- View Booking History

\- Exit



\---



\## 📚 Concepts Used



\- Object-Oriented Programming

\- JDBC

\- MySQL

\- DAO Pattern

\- CRUD Operations

\- Exception Handling

\- Collections

\- Menu-Driven Programming



\---



\## 🎯 Learning Outcomes



This project demonstrates:



\- Java and MySQL Integration

\- JDBC Connectivity

\- SQL CRUD Operations

\- Console Application Development

\- Layered Project Structure



\---



\## 🔮 Future Enhancements



\- User Authentication

\- Admin Dashboard

\- Seat Availability

\- Fare Calculation

\- PNR Generation

\- Payment Integration

\- Spring Boot Migration

\- REST API Support

\- JWT Authentication

\- React Frontend



\---



\## 👨‍💻 Author



\*\*Amit Kumar\*\*



\- GitHub: https://github.com/amitkamiya

\- LinkedIn: https://www.linkedin.com/in/amit-kamiya-150b5928a/



\---



\## ⭐ Support



If you found this project helpful, consider giving it a ⭐ on GitHub.

