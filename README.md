# AWS DMS Data Migration Lab

![License](https://img.shields.io/github/license/Prince0206/AWS_DMS_Data_Migration_Lab)
![Last Commit](https://img.shields.io/github/last-commit/Prince0206/AWS_DMS_Data_Migration_Lab)
![AWS](https://img.shields.io/badge/AWS-DMS%20Lab-orange)

## 📘 Project Overview
This lab demonstrates how to migrate data from a source database (MySQL) to a target database (Amazon Aurora) using AWS Database Migration Service (DMS). It includes initial load and optional change data capture (CDC).

## 🏗️ Architecture
![Architecture Diagram](assets/architecture_diagram.png)

## 🛠️ Setup Instructions
1. Launch RDS MySQL and Aurora MySQL-compatible instances.
2. Load Sakila sample data into the source DB.
3. Create a DMS replication instance.
4. Configure source and target endpoints.
5. Create and monitor the migration task.
6. Clean up resources after migration.

## 🧰 Troubleshooting
- Ensure correct credentials and security group rules.
- Check pg_hba.conf entries for PostgreSQL.
- Use CloudWatch logs for debugging.

## 📄 Documentation
See `docs/Data_Migration_Report.pdf` for full lab documentation.

## 🙌 Credits
Created by Prince Larbi Wireko  
GitHub: [Prince0206](https://github.com/Prince0206)
