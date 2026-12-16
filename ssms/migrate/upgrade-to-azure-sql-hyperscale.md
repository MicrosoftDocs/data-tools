---
title: Upgrade SQL Server databases to Azure SQL Database Hyperscale by using SSMS
description: Learn how to assess SQL Server databases, configure an Azure SQL Database Hyperscale pool, migrate databases with BACPAC, and validate the result in SSMS.
author: nilabjaball
ms.author: niball
ms.reviewer: mahyon, mbarickman
ms.date: 12/16/2026
ms.service: sql-server-management-studio
ms.topic: how-to
ms.collection:
  - data-tools
  - sql-migration-content
keywords:
  - SQL Server
  - Azure SQL Database Hyperscale
  - SSMS
  - migration assessment
  - BACPAC
  - Hyperscale pool
---

# Upgrade SQL Server databases to Azure SQL Database Hyperscale by using SSMS

Use the **Upgrade to Hyperscale** experience in SQL Server Management Studio (SSMS) to assess databases on a SQL Server instance, review target recommendations, configure an Azure SQL Database Hyperscale pool, and migrate databases by using BACPAC files.

> [!NOTE]
> Before you start, in SSMS go to **Tools** > **Manage Preview Features**, select **Migration to Azure SQL Database Hyperscale**, and restart SSMS if prompted.

For an overview of other SQL Server to Azure SQL migration paths, see [Migrate SQL Server to Azure SQL](migrate-sql-server-azure-sql.md).

## Prerequisites

- SSMS 22 or later, with the **Hybrid and Migration** workload installed. For installation steps, see [Modify SSMS and language packs](../install/modify.md).
- A connection to the source SQL Server instance. The migration workflow requires a source instance authentication with **sysadmin** permissions.
- An Azure account and access to the subscription, target SQL server, and resources that you use to create or select the Hyperscale pool.
- A writable local folder with enough space for the BACPAC files. The wizard replaces existing BACPAC files with the same names in the selected folder.
- A planned source write pause during BACPAC export. Coordinate the pause with application owners and plan when to direct application traffic to the target.

## Upgrade databases to Hyperscale

### 1. Open the Hyperscale migration experience

1. Open SSMS and connect to the SQL Server instance that contains the databases to migrate.
1. In the Migration experience, select **Upgrade to Hyperscale**.

The overview introduces Azure SQL Database Hyperscale and shows the readiness assessment for the connected instance.

### 2. Run the assessment

1. Under **View readiness to upgrade to Hyperscale**, select **Get Started**.
1. Wait for the assessment to complete.
1. Review the number of databases assessed, each database's migration readiness, and any findings.

The overview can also show a recommended target configuration and an estimated monthly cost. Treat these values as planning information, not a quote or a substitute for workload sizing.

### 3. Review the detailed report

Select **View detailed report** to open the assessment report. Review the target comparison, readiness, sizing, and estimated costs. The report can show options such as region, currency, compute commitment, and licensing assumptions. Use **Assessment details** to inspect a target recommendation.



### 4. Select databases

1. Return to the SSMS overview.
1. In **Select databases to upgrade to Hyperscale**, select the check box for each database to migrate.
1. Confirm the selected databases are ready and review any findings before you continue.
1. Select **Start migration**.


### 5. Configure the target pool

In **Provision target**, choose the Azure account, tenant, subscription, and target SQL server. Connect to the target server if SSMS doesn't already show it as connected.

Choose an existing Hyperscale pool, or create a pool. When creating a pool, provide a pool name and configure the options presented by SSMS, which can include:

- Hardware configuration and vCore count
- High-availability replicas
- Zone-redundant availability
- Backup storage redundancy
- Azure resource group

Choose settings based on your workload, availability requirements, and budget. Review the target configuration before continuing; the values shown in the recording are demo settings, not recommended production settings.

### 6. Choose the BACPAC folder and start migration

In **Migrate Data**, confirm the target SQL server and destination pool. Choose a folder for the BACPAC files. SSMS saves a file for each selected database, using the database name in the `.bacpac` filename.

> [!IMPORTANT]
> BACPAC files aren't encrypted, even when the source database uses transparent data encryption (TDE). Protect the folder and BACPAC files with appropriate access controls, and don't treat a BACPAC as a backup. TDE settings and keys aren't carried in the BACPAC: encryption of the imported database depends on the target database and logical server settings. If you use a customer-managed TDE key, configure and verify the target server's key access separately.


When you're ready, start the migration. Keep SSMS open until it completes. The progress view tracks these operations:

1. **Export BACPAC** from the source.
1. **Import to target** in the Hyperscale pool.
1. **Validate migration**.

The wizard notes that canceling keeps completed BACPAC files and created resources, and that Azure operations might continue. Canceling isn't a rollback of resources or operations that already started.

### 7. Confirm completion and validate the target

When the wizard finishes, review the migration status in SSMS. The overview lists the target server for migrated databases and shows their status as **Migrated**.

Before directing production traffic to the target, connect to the migrated databases and validate the data, application connectivity, and required access.
## Related content

- [Migrate SQL Server to Azure SQL](migrate-sql-server-azure-sql.md)
- [Connect and query Azure SQL Database](../quickstarts/ssms-connect-query-azure-sql-database.md)