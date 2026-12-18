# Employee Management System

A Java-based desktop application designed to manage employee records efficiently using Java Swing, JDBC, and MySQL.

## Features

- **Login System:** Authentication using username and password.
- **Add Employee:** Add new employee details with an automatically generated Employee ID.
- **View Employee:** Display all employee records in a table.
- **Search Employee:** Search for an employee using Employee ID.
- **Update Employee:** Modify existing employee details.
- **Remove Employee:** Delete employee records.
- **Print Records:** Print the employee table.

## Technologies Used

- Java
- Java Swing and AWT
- JDBC (Java Database Connectivity)
- MySQL
- MySQL Connector/J
- IntelliJ IDEA

## Project Structure

```text
Employee-Management-System/
│
├── src/
│   ├── employee/
│   │   └── management/
│   │       └── system/
│   │           ├── AddEmployee.java
│   │           ├── Login.java
│   │           ├── Main_class.java
│   │           ├── RemoveEmployee.java
│   │           ├── Splash.java
│   │           ├── UpdateEmployee.java
│   │           ├── View_Employee.java
│   │           └── conn.java
│   │
│   ├── icons/
│   └── net/
│
└── .gitignore
```

## Database Configuration

The project uses MySQL as its database.

Database name: `employeemanagement`

Tables:
- `login` – Stores login credentials.
- `employee` – Stores employee information.

Configure the following environment variables on your computer:

```text
DB_URL=jdbc:mysql://localhost:3306/employeemanagement
DB_USER=root
DB_PASSWORD=your_mysql_password
```

Replace `your_mysql_password` with your own MySQL password. Never upload actual database credentials to GitHub.

Create the database and required tables before running the application.

## How to Run

1. Install JDK and MySQL Server.
2. Open the project in IntelliJ IDEA.
3. Configure MySQL Connector/J and other required libraries.
4. Create and configure the `employeemanagement` database.
5. Set the database environment variables.
6. Run `Main_class.java`.

## Project Modules

| Module | Description |
|---|---|
| Splash | Welcome screen |
| Login | User authentication |
| Main_class | Main menu |
| AddEmployee | Add employee records |
| View_Employee | View and search records |
| UpdateEmployee | Update employee information |
| RemoveEmployee | Delete employee records |

## Future Improvements

- Improve input validation.
- Use prepared statements for database queries.
- Implement password hashing.
- Add attendance and payroll management.
- Add PDF and Excel report generation.

## Author

**Anubhav Shukla**

GitHub: https://github.com/anubhavshukla-18

---

If you find this project useful, feel free to explore the repository!
