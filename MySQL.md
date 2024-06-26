Table of Contents

- [Install MySQL example database on local machine](#install-mysql-example-database-on-local-machine)
- [Install MySQL Client on EC2](#install-mysql-client-on-ec2)
- [MySQL Data Types](#mysql-data-types)
- [Most Used SQL Commands](#most-used-sql-commands)

# Install MySQL example database on local machine

```
#install mysql
brew install mysql

#start mysql service
mysql.server start

#run the mysql security script and create a password
sudo mysql_secure_installation

#connect to the mysql server | -h for host of mysql (in this case localhost) | -u for the user | -p to prompt for the password
sudo mysql -h localhost -u root -p

#exit from database
#create a drectory to clone example database to

#clone the example database
git clone https://github.com/datacharmer/test_db.git

#move to the cloned directory

#import the employees.sql file into the database
mysql -u root -p < employees.sql

#login to mysql
mysql -u root -p
```

# Install MySQL Client on EC2

```
sudo yum update -y                                                                      # Update system packages
sudo wget https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm         # Download MySQL Community Release RPM
sudo yum localinstall mysql57-community-release-el7-11.noarch.rpm                       # Install MySQL Community Release RPM
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022                         # Import MySQL GPG key
sudo yum install mysql-community-server                                                 # Install MySQL Community Server
sudo systemctl start mysqld.service                                                     # Start MySQL service
sudo systemctl status mysqld                                                            # Check MySQL service status
sudo grep 'temporary password' /var/log/mysqld.log                                      # Retrieve temporary password from MySQL log
sudo mysql_secure_installation                                                          # Secure MySQL installation (set root password, etc.)
mysql -h localhost -uroot -p                                                            # Connect to MySQL server locally
git clone https://github.com/datacharmer/test_db.git                                    # Clone a GitHub repository (example)
```


# MySQL Data Types

| Data Type   | Description                                                                                   |
|-------------|-----------------------------------------------------------------------------------------------|
| `INT`       | Integer: Stores whole numbers. Example: `id INT AUTO_INCREMENT PRIMARY KEY`.                  |
| `VARCHAR`   | Variable-length string: Stores strings up to a specified length. Example: `name VARCHAR(100)`.|
| `DATE`      | Date: Stores a date in 'YYYY-MM-DD' format. Example: `birthdate DATE`.                        |
| `TIME`      | Time: Stores a time in 'HH:MM' format. Example: `signup_time TIME`.                           |
| `TIMESTAMP` | Timestamp: Stores a timestamp and auto-updates. Example: `last_login TIMESTAMP DEFAULT CURRENT_TIMESTAMP`.|
| `BOOLEAN`   | Boolean: Stores TRUE or FALSE values. Example: `is_active BOOLEAN`.                           |
| `DECIMAL`   | Decimal: Stores fixed-point numbers with specified precision. Example: `salary DECIMAL(10, 2)`.|
| `BLOB`      | Binary Large Object: Stores binary data such as images. Example: `profile_picture BLOB`.      |
| `TEXT`      | Text: Stores large variable-length strings. Example: `bio TEXT`.                              |
| `JSON`      | JSON: Stores JSON data. Example: `preferences JSON`.                                          |
| `POINT`     | Spatial: Stores a point in 2D space (longitude and latitude). Example: `location POINT`.      |
| `FLOAT`     | Float: Stores single-precision floating point numbers. Example: `rating FLOAT`.               |
| `CHAR`      | Fixed-length string: Stores strings of a fixed length. Example: `remarks CHAR(10)`.           |


# Most Used SQL Commands

| Command                  | Description                                                                                  |
|--------------------------|----------------------------------------------------------------------------------------------|
| `SELECT`                 | Retrieves data from one or more tables.                                                       |
| `INSERT INTO`            | Adds new records into a table.                                                               |
| `UPDATE`                 | Modifies existing records in a table.                                                        |
| `DELETE FROM`            | Removes existing records from a table.                                                       |
| `CREATE TABLE`           | Creates a new table in the database.                                                         |
| `ALTER TABLE`            | Modifies an existing table (e.g., adds a column).                                             |
| `DROP TABLE`             | Deletes a table and its data permanently.                                                     |
| `CREATE INDEX`           | Creates an index on a table column to speed up data retrieval.                                |
| `DROP INDEX`             | Deletes an index from a table.                                                                |
| `GRANT`                  | Provides specific user access rights to database objects.                                     |
| `REVOKE`                 | Withdraws previously granted user access rights.                                               |
| `BEGIN TRANSACTION`      | Starts a new transaction block for data manipulation.                                          |
| `COMMIT`                 | Saves changes made during the current transaction.                                             |
| `ROLLBACK`               | Undoes changes made during the current transaction.                                            |
| `JOIN`                   | Retrieves data from multiple tables based on a related column.                                 |
| `UNION`                  | Combines the result sets of two or more SELECT statements.                                     |
| `GROUP BY`               | Groups rows that have the same values into summary rows.                                       |
| `HAVING`                 | Specifies a search condition for a group or an aggregate function used in SELECT statement.    |
| `ORDER BY`               | Sorts the result set in ascending or descending order.                                         |
| `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` | Aggregate functions used to perform calculations on data.                                    |

