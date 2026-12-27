# 05 - Databases in Practice

**Platform:** AWS Cloud Quest – Cloud Practitioner

**Status:** Completed

## 1. Customer Scenario

The customer wants to migrate to Amazon RDS to automate routine database administration tasks, implement Multi-AZ deployment and read replicas, and improve database availability and performance.

## 2. Architecture Overview

The solution uses Amazon RDS with Multi-AZ deployment and read replicas.

### Architecture Components

- Customer application
- Amazon RDS database instance
- Multi-AZ deployment
- Standby database instance
- Read replica

### Architecture Flow

- The customer application sends database requests to Amazon RDS.
- The primary database handles database operations.
- Multi-AZ deployment maintains a standby database for availability and failover.
- Read replicas help handle read requests and improve read performance.

## 3. AWS Services Used

- Amazon RDS
- Amazon Aurora
- Amazon EC2 (for exploring the AWS database environment)
- AWS Database Migration Service (AWS DMS)

## 4. Hands-on Implementation

### Step 1: Explore AWS Database Offerings

1. Open the AWS Console.
2. Navigate to the database services.
3. Explore the available database offerings.
4. Review Amazon RDS and Amazon Aurora.

### Step 2: Explore Database Engine Options

1. Open the Amazon RDS service.
2. Choose Create database.
3. Review the available database engines.
4. Explore the supported database engine options.

### Step 3: Configure the RDS Database

1. Select the MariaDB database engine.
2. Choose the Dev/Test template.
3. Select the required MariaDB engine version.
4. Enter the DB instance identifier: `my-database`.

### Step 4: Configure Credentials

- Review the master username and credential settings.
- Configure the database credentials according to the lab instructions.

**Security note:** Do not publish database passwords or credentials in this repository.

### Step 5: Configure Instance Specifications

Review the following settings:

| Setting | Configuration |
|---|---|
| DB instance class | `db.t3.large` |
| Storage type | General Purpose SSD (gp3) |
| Allocated storage | 20 GiB |
| Storage autoscaling | Enabled |
| Maximum storage threshold | 1000 GiB |

### Step 6: Configure Availability and Connectivity

1. Expand Additional Storage Configuration.
2. Enable storage autoscaling.
3. Configure Multi-AZ deployment to create a standby instance.
4. Select the default VPC.
5. Review the DB subnet group.
6. Set Public Access to No.
7. Select the existing VPC security group.
8. Review the monitoring configuration.

### Step 7: Configure Monitoring and Additional Settings

1. Review database monitoring settings.
2. Review Enhanced Monitoring options.
3. Expand Additional Configuration.
4. Configure the database name as `my-database`.
5. Review the DB parameter group and option group.
6. Review the backup configuration.
7. Review encryption settings.
8. Review maintenance settings and automatic minor version upgrade options.

### Step 8: Create the Database

1. Review all configuration details.
2. Create the Amazon RDS database.
3. Wait for the database instance to become available.

### Step 9: Explore Database Management Actions

1. Select the created database instance.
2. Open the Actions menu.
3. Explore the available database management operations.

### Step 10: Explore AWS Database Migration Service

1. Search for AWS Database Migration Service.
2. Open the service.
3. Select Getting Started.
4. Review the available migration options and their descriptions.

## 5. DIY Goal – Create a Read Replica

The additional assignment goal is to create a read replica of the primary database using a `db.t3.xlarge` instance.

A read replica can handle read-heavy database workloads and reduce the read workload on the primary database.

<img width="1379" height="697" alt="WhatsApp Image 2026-12-27 at 9 41 29 PM" src="https://github.com/user-attachments/assets/11c76998-8b64-4baf-8ade-7aa557675d04" />

## 6. Key Concepts Learned

- Amazon RDS.
- Amazon Aurora.
- Relational database engines.
- MariaDB.
- DB instance classes.
- General Purpose SSD (gp3) storage.
- Storage autoscaling.
- Multi-AZ deployment.
- Standby database instances.
- Read replicas.
- Automated backups.
- Database encryption.
- Database monitoring.
- AWS Database Migration Service.

## 7. Learning Outcome

Learned how to explore AWS database offerings, configure an Amazon RDS database, review storage and monitoring settings, understand Multi-AZ deployment, and explore read replicas and database migration options.
