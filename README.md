# Student Organization Management System

**CSC 315 – Introduction to Database Systems**  
**Louisiana State University Shreveport**  
**Fall 2026 – Final Project (PM4)**

**Developed by:** Bailey French  
**Email:** smithb35@lsus.edu

## Project Overview

The Student Organization Management System is a database application developed for CSC 315 at Louisiana State University Shreveport.

The purpose of this project is to provide a way for student organizations to manage their members, events, attendance, payments, service opportunities, and officer positions in one centralized database.

The application uses MySQL to store and organize information and Python to provide a command-line interface. Users can complete common organization management tasks without writing SQL statements directly.

The project was developed across four milestones, with PM4 focusing on completing the application, improving error handling, and documenting its functionality.

## Technologies Used

| Technology | Version / Purpose |
|---|---|
| MySQL | 8.0.46 – Database Management System |
| Python | 3.15.2 – Application Programming Language |
| mysql-connector-python | 26.10.0 – Database Connection Driver |
| MySQL Workbench | Database Management and SQL Execution |
| Visual Studio Code | Code Development |
| GitHub | Version Control and Project Submission |
| Command-Line Interface | User Interface |

## Database Design

The database is named `student_org_management` and contains eight tables.

| Table | Purpose |
|---|---|
| Member | Stores student organization member information |
| Event | Stores organization events and their assigned managers |
| Attendance | Tracks member attendance at events |
| Payment | Records member payments and dues |
| ServiceOpportunity | Stores available community service opportunities |
| MemberService | Records service hours completed by members |
| OfficerPosition | Stores available organization officer positions |
| MemberOfficerPosition | Tracks members assigned to officer positions |

### Database Views

The database includes three views:

- **MemberSummary:** Displays member information, attendance counts, and service hours.
- **EventAttendanceSummary:** Displays event attendance totals.
- **ServiceHoursSummary:** Calculates total service hours for members.

### Database Integrity

The database includes primary keys, foreign keys, UNIQUE constraints, and CHECK constraints.

These features help prevent duplicate records, maintain relationships between tables, and restrict invalid information.

The Attendance table uses a composite primary key consisting of `member_id` and `event_id`.

The database also uses referential actions such as CASCADE, RESTRICT, and SET NULL.

## Application Features

The application provides 15 numbered menu options.

| Option | Feature | Description |
|---|---|---|
| 1 | Add New Member | Adds a new student organization member |
| 2 | Update Member Information | Updates an existing member's information |
| 3 | View All Members | Displays member records |
| 4 | View Event Attendance | Displays attendance totals for events |
| 5 | View Service Hours | Displays total service hours for a selected member |
| 6 | View Payment Summary | Displays member payment summaries |
| 7 | Create Event | Adds a new organization event |
| 8 | Record Event Attendance | Records a member's attendance at an event |
| 9 | Record Payment | Records member payments and dues |
| 10 | View Semester Payment Status | Displays member payment statuses for a semester |
| 11 | Create Service Opportunity | Adds a new service opportunity |
| 12 | Record Service Hours | Records hours completed by members |
| 13 | Assign Officer Position | Assigns a member to an officer position |
| 14 | View Semester Dues Total | Calculates dues collected during a semester |
| 15 | Delete Attendance Record | Deletes a selected attendance record after confirmation |
| 0 | Exit | Closes the application |

## Project Structure

```text
CSC315-Student-Organization-Database/
│
├── src/
│   ├── main.py
│   └── database.py
│
├── sql/
│   ├── schema.sql
│   ├── data.sql
│   ├── queries.sql
│   └── tests.sql
│
├── docs/
│   └── PM4.pdf
│
├── config.example.ini
├── requirements.txt
├── .gitignore
└── README.md
```

### File Descriptions

**src/main.py**  
Contains the command-line menu, user prompts, input validation, and application navigation.

**src/database.py**  
Contains the database connection functions and SQL operations used by the application.

**sql/schema.sql**  
Creates the database, tables, relationships, constraints, and views.

**sql/data.sql**  
Contains sample data used to populate the database.

**sql/queries.sql**  
Documents SQL queries for the functional requirements and application operations.

**sql/tests.sql**  
Contains SQL statements used to test database integrity and constraints.

**config.example.ini**  
Provides an example of the required database connection configuration.

**requirements.txt**  
Lists the Python packages required to run the application.

**docs/PM4.pdf**  
Contains the final project report, application walkthrough, and testing documentation.

## Installation and Setup

### Step 1: Clone or Download the Repository

Clone the project using Git:

```bash
git clone https://github.com/baileynichole819/CSC315-Student-Organization-Database.git
```

Move into the project folder:

```bash
cd CSC315-Student-Organization-Database
```

Alternatively, download the repository as a ZIP file from GitHub and extract it.

### Step 2: Install Requirements

Install Python and MySQL if they are not already installed.

Install the MySQL Connector package:

```bash
python -m pip install mysql-connector-python
```

If `requirements.txt` is available, dependencies can also be installed using:

```bash
python -m pip install -r requirements.txt
```

### Step 3: Create the Database

Open MySQL Workbench and connect to your MySQL server.

Open and execute:

```text
sql/schema.sql
```

This creates the `student_org_management` database, its tables, constraints, and views.

**Warning:** The schema script contains DROP statements and will remove existing project tables and their data when rerun. Use a fresh or disposable project database when resetting the application.

Next, open and execute:

```text
sql/data.sql
```

This inserts the sample records used by the application.

### Step 4: Configure the Database Connection

Copy `config.example.ini` and rename the copy to:

```text
config.ini
```

Update the configuration using your own MySQL credentials.

Example:

```ini
[mysql]
host = localhost
user = root
password = YOUR_PASSWORD
database = student_org_management
port = 3306
```

Replace `YOUR_PASSWORD` with the password for your local MySQL account.

The `config.ini` file should remain on your local computer and should not be uploaded to GitHub because it contains private login information.

### Step 5: Run the Application

Open PowerShell or another terminal in the project folder.

Run:

```bash
python src/main.py
```

The application will display the main menu.

Enter the number corresponding to the operation you want to perform.

Follow the prompts and enter the required information.

Enter `0` to exit the application.

## How the Application Works

The application follows a simple structure.

1. The user selects an option from the main menu.
2. The program asks for the information required for that operation.
3. The application validates the input.
4. A function in `database.py` executes the corresponding SQL query.
5. MySQL processes the request.
6. The program displays the result or an error message.

The application uses parameterized SQL statements with `%s` placeholders to separate user input from SQL commands.

Data-changing operations use database transactions so successful changes can be committed and failed changes can be rolled back.

## Input Validation and Error Handling

The application includes validation and error handling for common problems, including:

- Invalid numeric IDs
- Incorrect date formats
- Missing required information
- Duplicate records
- Foreign key violations
- Invalid payment amounts or service hours
- Database connection failures
- Canceled DELETE operations

For example, the Delete Attendance Record option asks the user to confirm the deletion before executing the SQL statement.

If the user declines, the operation is canceled.

## Testing

The project includes database integrity tests and application-level robustness testing.

### Database Testing

The `sql/tests.sql` file is used to test database constraints and relationships.

The database design includes:

- Primary key constraints
- Foreign key constraints
- UNIQUE constraints
- CHECK constraints
- Referential actions

### Application Robustness Tests

The PM4 testing plan includes six tests:

| Test | Purpose |
|---|---|
| SQL Injection | Verify that SQL-like input is treated as data |
| Constraint Violation | Verify that duplicate or invalid records are rejected |
| Invalid Input | Verify that incorrect input is handled before SQL execution |
| Empty Result | Verify that searches with no matching records are handled |
| Declined DELETE Confirmation | Verify that canceled deletions do not change data |
| Failed Database Connection | Verify that connection failures produce readable errors |

The final report in `docs/PM4.pdf` contains the walkthrough and recorded testing evidence.

## Project Development

### PM1: Initial Database Design

The first milestone focused on identifying the application's requirements and designing the initial database.

### PM2: Database Implementation

The second milestone focused on creating SQL tables, relationships, constraints, queries, and sample data.

### PM3: Application Prototype

The third milestone focused on connecting Python to MySQL and developing the initial command-line application.

The prototype included operations for adding and updating members and viewing organization information.

### PM4: Final Application

The final milestone focused on expanding the application to include the remaining functional requirements.

Additional operations were added for event management, attendance, payments, service opportunities, service hours, officer assignments, and attendance deletion.

The project also included improvements to validation, error handling, and documentation.

## Limitations and Future Improvements

The application currently uses a command-line interface and requires users to enter certain record IDs manually.

Future improvements could include:

- A graphical user interface
- User accounts and role-based permissions
- Better member and event search features
- Additional reporting options
- Automated testing
- Exporting reports to PDF or Excel

These improvements would make the system more accessible and practical for student organization officers.

## Final Project Report

The final PM4 report is available in:

`docs/PM4.pdf`

The report includes the final database design, operation map, application walkthrough, robustness testing, and project reflection.

## Author

**Bailey French**  
Louisiana State University Shreveport  
CSC 315 – Introduction to Database Systems  
Fall 2026

**GitHub Repository:**  
https://github.com/baileynichole819/CSC315-Student-Organization-Database
