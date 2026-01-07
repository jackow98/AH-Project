# MariaDB Local Development (macOS – Homebrew)

This README explains how to:

- connect to MariaDB manually
- delete existing tables
- create a new `Swimmers` table
- run SQL both manually and via Python using `mysql.connector`

The setup assumes MariaDB is already running locally (via `init-db.sh`).

---

## Database connection details

These credentials are used throughout:

- Host: 127.0.0.1
- Port: 3306
- User: student
- Password: studentpw
- Database: project1

If `project1` does not exist yet, create it first (see below).

---

## Connecting manually from Terminal

Connect directly to MariaDB:

```bash
mariadb --no-defaults --protocol=TCP -h 127.0.0.1 -P 3306 -ustudent -pstudentpw project1
```

If the database does not exist yet:

```bash
mariadb --no-defaults --protocol=TCP -h 127.0.0.1 -P 3306 -ustudent -pstudentpw
```

Then run:

```sql
CREATE DATABASE project1;
USE project1;
```
---

## Inspecting the database

```sql
SHOW DATABASES;
USE project1;
SHOW TABLES;
DESCRIBE Swimmers;
SELECT * FROM Swimmers;
```

---

## Deleting existing tables

Delete a single table:

```sql
DROP TABLE IF EXISTS Swimmers;
```

Delete multiple tables:

```sql
DROP TABLE IF EXISTS Swimmers;
DROP TABLE IF EXISTS Races;
DROP TABLE IF EXISTS Coaches;
```

Delete all tables in the database:

```sql
SET FOREIGN_KEY_CHECKS = 0;

SELECT CONCAT('DROP TABLE IF EXISTS `', table_name, '`;')
FROM information_schema.tables
WHERE table_schema = 'project1';

SET FOREIGN_KEY_CHECKS = 1;
```

Copy and execute the generated DROP statements.

---

## Creating the Swimmers table

```sql
USE project1;

DROP TABLE IF EXISTS Swimmers;

CREATE TABLE Swimmers (
  swimmer_id INT AUTO_INCREMENT PRIMARY KEY,
  first_name VARCHAR(50) NOT NULL,
  last_name VARCHAR(50) NOT NULL,
  dob DATE NULL,
  squad VARCHAR(50) NULL,
  stroke_pref ENUM(
    'Freestyle',
    'Backstroke',
    'Breaststroke',
    'Butterfly',
    'IM'
  ),
  personal_best_50_free_seconds DECIMAL(5,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
````
---

## Inserting data

```sql
INSERT INTO Swimmers
(first_name, last_name, dob, squad, stroke_pref, personal_best_50_free_seconds)
VALUES
('Erin', 'Smith', '2010-05-14', 'Lane 1', 'Freestyle', 33.20),
('Chloe', 'Jones', '2011-02-03', 'Lane 5', 'Breaststroke', 41.75);
```

---

## Querying data

```sql
SELECT swimmer_id,
       first_name,
       last_name,
       squad,
       personal_best_50_free_seconds
FROM Swimmers
ORDER BY personal_best_50_free_seconds ASC;
```

---

## Updating data

```sql
UPDATE Swimmers
SET personal_best_50_free_seconds = 32.95
WHERE swimmer_id = 1;
```

---

## Deleting rows

```sql
DELETE FROM Swimmers
WHERE swimmer_id = 2;
```

---

## Running SQL via Python (mysql.connector)

This project includes a Python script that reads and executes SQL from a file called `main.sql`.

### Requirements

```bash
pip install mysql-connector-python
```

### Python script behaviour

The script:

- connects to MariaDB using the student account
- reads `main.sql` from the same directory
- splits the file into individual SQL statements
- executes each statement in order
- prints results for SELECT queries
- commits changes for INSERT, UPDATE, DELETE, CREATE, DROP

### Expected file layout

Example DB/
├── run_sql.py
└── main.sql

### Example main.sql

```sql
DROP TABLE IF EXISTS Swimmers;

CREATE TABLE Swimmers (
  swimmer_id INT AUTO_INCREMENT PRIMARY KEY,
  first_name VARCHAR(50),
  last_name VARCHAR(50)
);

INSERT INTO Swimmers (first_name, last_name)
VALUES ('Erin', 'Smith');

SELECT * FROM Swimmers;
```

### Running the script

```bash
python main.py
```

---

## Notes on SQL files

- Each SQL statement must end with a semicolon
- Statements are executed in order
- SELECT results are printed to the terminal
- Errors will stop execution unless handled in Python

---

## Exiting MariaDB

EXIT;
