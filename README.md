
# AWS RDS Database Migration – EC2 MariaDB to Amazon RDS

## Introduction

This project demonstrates the migration of a traditional MariaDB database hosted on an AWS EC2 instance (IaaS) to Amazon RDS MariaDB (PaaS).

The project uses `mysqldump` to export the source database into a backup file and imports that backup into Amazon RDS using its database endpoint.

## Objectives

- Launch an EC2 instance to host a traditional MariaDB database.
- Create an Amazon RDS MariaDB database.
- Create a database and insert sample records on the source server.
- Export the database using `mysqldump`.
- Connect to Amazon RDS using its endpoint.
- Import the database backup into RDS.
- Verify successful database migration.

## Architecture

**Migration Flow:**

Traditional MariaDB Database (EC2 – IaaS) → Database Backup (`insta_bkp.sql`) → Amazon RDS MariaDB (PaaS) → Verify Migrated Data
<img width="1908" height="815" alt="image" src="https://github.com/user-attachments/assets/b1d0a830-5a9d-4bfc-922a-7c271470347a" />


## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosting the traditional database |
| Amazon Linux | Operating system |
| Amazon RDS | Managed relational database service |
| MariaDB | Relational database management system |
| MySQL Client | Connecting to and managing databases |
| mysqldump | Exporting database backup |
| SQL | Database and table operations |
| AWS Security Groups | Controlling database connectivity |

## Deployment and Migration Steps

### 1. Launch an EC2 Instance

- Launched an EC2 instance using an existing key pair.
- Configured the required security group.
- Connected to the instance using SSH.

### 2. Install MariaDB on EC2

Updated the system and installed MariaDB:

```bash
sudo yum update
sudo yum install mariadb105-server -y
```

Started the MariaDB service:

```bash
sudo systemctl start mariadb
```

Connected to MariaDB:

```bash
sudo mysql
```

### 3. Create the Source Database

Created the database named `insta`:

```sql
CREATE DATABASE insta;
SHOW DATABASES;
USE insta;
```

Created the required table, inserted sample records, and checked the table structure.

```sql
SHOW TABLES;
DESC user;
```

### 4. Create an Amazon RDS Database

- Opened Amazon RDS in the AWS Management Console.
- Selected MariaDB as the database engine.
- Configured the database instance.
- Selected the required database settings.
- Created the RDS instance.
- Saved the database endpoint and credentials securely.

### 5. Configure Security Groups

Configured security group rules to allow the required connectivity between the EC2 source database and Amazon RDS.

**MySQL/MariaDB default port:** `3306`

For better security, the RDS inbound rule should allow port 3306 from the source EC2 security group rather than from all IP addresses.

### 6. Connect to the Source Database

Connected to the traditional MariaDB database hosted on EC2 and prepared the database for backup.

### 7. Export the Database Using mysqldump

Created a database backup file:

```bash
mysqldump -u root -p insta > insta_bkp.sql
```

The command exports the `insta` database into the `insta_bkp.sql` file.

### 8. Connect to Amazon RDS

Connected to the RDS MariaDB instance using its endpoint:

```bash
mysql -h <RDS-ENDPOINT> -P 3306 -u <RDS-USERNAME> -p
```

Entered the RDS database password when prompted.

### 9. Create the Target Database

Created the target database in Amazon RDS:

```sql
CREATE DATABASE insta;
SHOW DATABASES;
```

### 10. Import the Database Backup into RDS

Imported the exported backup file into the RDS database:

```bash
mysql -h <RDS-ENDPOINT> -P 3306 -u <RDS-USERNAME> -p insta < insta_bkp.sql
```

This imports the database structure and records from the backup file into Amazon RDS.

### 11. Verify the Migration

Connected to the RDS database and verified the migrated data:

```sql
SHOW DATABASES;
USE insta;
SHOW TABLES;
SELECT * FROM user;
```

Verified that the database, table structure, and sample records were available in Amazon RDS.

## Screenshots

Screenshots of the deployment and migration process are available in the `screenshots/` folder.
<img width="1896" height="1030" alt="Screenshot 2026-12-08 103737" src="https://github.com/user-attachments/assets/ae537ba0-396d-4191-a723-dae6c73af3fa" />
Main screenshot


## Key Learnings

- Launching and configuring AWS EC2 instances.
- Working with MariaDB on Linux.
- Creating databases and tables using SQL.
- Exporting databases using mysqldump.
- Connecting to Amazon RDS using an endpoint.
- Migrating database backups from EC2 to RDS.
- Configuring security groups for database connectivity.
- Verifying migrated database records.

## Conclusion

Successfully performed a database migration from a traditional MariaDB database hosted on an EC2 instance to Amazon RDS MariaDB.

Used `mysqldump` to export the source database and imported the backup into Amazon RDS, demonstrating the migration of a self-managed database environment (IaaS) to a managed database service (PaaS).
