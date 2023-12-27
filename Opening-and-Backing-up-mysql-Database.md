# Transferring a MySQL Database Between Computers

## Introduction

This wiki provides step-by-step instructions on how to transfer a MySQL database from one computer to another. This process involves creating a backup of the database, transferring it to the new computer, and restoring it.

### Prerequisites

Before proceeding, ensure you have the following:

- Access to the source computer where the database is located.
- Access to the destination computer where you want to transfer the database.
- MySQL installed on both computers.
- Appropriate permissions to perform database operations.

## Steps

### 1. Backup the Database

On the source computer, use the `mysqldump` command to create a backup of the database:

```bash
mysqldump -u username -p database_name > database_name.sql
```

Replace `username` with your MySQL username, and `database_name` with the name of your database. You'll be prompted to enter your MySQL password.

### 2. Transfer the Backup

The generated `database_name.sql` backup file should be in the git repo and pushed.


### 3. Import the Database

On the destination computer, navigate to the directory containing the `database_name.sql` file. Use the following command to import the database:

```bash
mysql -u username -p database_name < database_name.sql
```

Replace `username` with your MySQL username, and `database_name` with the name of the database. Enter your MySQL password when prompted.

### 5. Verify the Database

Confirm that the database has been successfully loaded on the new computer by accessing it through a MySQL client or application.

### 6. Grant "PROCESS" Privilege (If Needed)

If you encounter an error related to the "PROCESS" privilege during the import process, you can grant the privilege to the user. Log in to MySQL as the root user:

```bash
mysql -u root -p
```

Enter your MySQL root password when prompted. Then, grant the "PROCESS" privilege to the user:
e.g.
```sql
GRANT PROCESS ON *.* TO 'harsh_bhatia'@'localhost';
```

Replace `'harsh_bhatia'@'localhost'` with the appropriate username and host if needed.

## Conclusion

