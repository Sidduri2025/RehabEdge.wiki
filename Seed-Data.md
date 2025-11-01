# Seed Data

## Wiki Integration: Functional Requirements List  
[Functional Requirements List (Iteration 2)](https://github.com/Sidduri2025/RehabEdge/wiki/Functional-Requirements-List(Iteration2))

**Project Title:** *RehabEdge – Remote Physical Therapy with Edge AI (Group – 04)*  

---

## Overview

The **RehabEdge** system supports doctors and patients through remote therapy, exercise monitoring, and AI-based posture analysis. To safely test these features, a complete set of seed data has been created. 

This data simulates real-world scenarios such as user accounts, exercise plans, session logs, and AI reports without using any production information.

---

## Database Schema

From the Functional Requirements List, the key entities identified are:

| **Entity**             | **Purpose** |
|--------------------------|-------------|
| **UserCredentials**     | Stores encrypted login credentials for all users |
| **Doctor**              | Stores doctor profiles, specialization, and availability |
| **Patient**             | Stores patient profiles, contact details, and assigned doctor |
| **Exercise**            | Stores exercise catalog and AI model references |
| **Session**             | Records session details and metadata |
| **Notification**        | Stores reminders and alerts for patients |
| **Report**              | Stores generated progress reports |
| **DataStorage**         | Stores system backup metadata |


---

## Seed Data File

- **File name:** `seed_data_RehabEdge.sql`  
- **Location in Repository:** [seed_data_RehabEdge.sql on GitHub](https://github.com/Sidduri2025/RehabEdge/blob/main/database/seed_data_RehabEdge.sql)  

The SQL file creates all tables and inserts dummy data for testing.  
It is committed in the main GitHub repository and verified locally using MySQL.

---

## 1. UserCredentials:


| Field Name | Data Type | Description | Constraints |
|-------------|------------|--------------|--------------|
| UserID | Integer(10) | Unique identifier for each user | Primary Key |
| Email | Varchar(255) | User’s email address | Not Null, Unique |
| Password | Varchar(255) | Encrypted password | Not Null |
| Role | Varchar(20) | Defines role (Doctor/Patient/Admin) | Not Null |

### Seed Data Insertion:

```sql
INSERT INTO UserCredentials VALUES
(1,'priya.sharma@rehabedge.com','hash$priyaa1','salt$1','Doctor',TRUE),
(2,'arjun.rao@rehabedge.com','hash$arjuna2','salt$2','Doctor',TRUE),
(3,'aarav.patel@rehabedge.com','hash$aaravp3','salt$3','Patient',FALSE),
(4,'diya.mehta@rehabedge.com','hash$diyam4','salt$4','Patient',FALSE),
(5,'admin.ops@rehabedge.com','hash$admin5','salt$5','Admin',TRUE);
```

## Loading Instructions (MySQL Only)

> **Note:** Ensure MySQL is installed on your computer before proceeding.

### Step 1: Open Command Prompt as Administrator

### Step 2: Log in to MySQL

```
mysql -u root -p
```

* -u root specifies that you are logging in as the root user.

* -p tells MySQL to prompt for your password.

* Enter your MySQL root password and press Enter.

### Step 3: Create the Database

```
CREATE DATABASE rehabedge;
USE rehabedge;
```

* This creates a new database named rehabedge and switches into it.

### Step 4: Load the seed data

• Download the file seed_data_RehabEdge.sql from the GitHub repository

* and load it using the command:

```

mysql -u root -p rehabedge < "C:\Users\S578137\Downloads\seed_data_RehabEdge.sql"
```

•	Enter your root password again when prompted.

•	This command will execute all table creation and insert statements from the file automatically.

### Step 5: Verify

* Example:

```

SHOW TABLES;
SELECT COUNT(*) FROM Doctor;
SELECT COUNT(*) FROM Patient;
```

### Step 6: Exit MySQL

```

EXIT; 
```

* Type EXIT; to leave MySQL.

### RESULT:

* The database rehabedge is now created and loaded with the seed data successfully.



