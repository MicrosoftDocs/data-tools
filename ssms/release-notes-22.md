---
title: Release Notes for SQL Server Management Studio (SSMS)
description: Updates, improvements, and bug fixes for the current version of SQL Server Management Studio (SSMS).
author: mbarickman
ms.author: mbarickman
ms.reviewer: mahyon
ms.date: 12/16/2026
ms.service: sql-server-management-studio
ms.topic: whats-new
ms.collection:
  - data-tools
---

# Release notes for SQL Server Management Studio (SSMS)

[!INCLUDE [sql-asdb-asdbmi-asa](includes/applies-to-version/sql-asdb-asdbmi-asa.md)]

This article provides details about updates, improvements, and bug fixes for the current version of [!INCLUDE [ssms-22-md](includes/ssms-22-md.md)].

## Current SQL Server Management Studio release

**[Download SQL Server Management Studio (SSMS) 22](https://aka.ms/ssms/22/release/vs_SSMS.exe)**

[!INCLUDE [ssms-22-md](includes/ssms-22-md.md)] is the latest general availability (GA) release of SSMS.

For previous versions of SSMS, see:

- [Release notes for SQL Server Management Studio (SSMS) 21](release-notes-21.md)
- [Release notes for SQL Server Management Studio (SSMS) 20](release-notes-20.md)
- [Release notes for SQL Server Management Studio (SSMS) 19 and earlier versions](release-notes-19.md)

<a id="22.13.2"></a>

### 22.13.2

**[Download SQL Server Management Studio (SSMS) 22](https://aka.ms/ssms/22/release/vs_SSMS.exe)**

- Release number: 22.13.2
- Release date: December 16, 2026

#### What's new in 22.13.2

| Feature | Details |
| --- | --- |
| Migration Assistant | Added a BACPAC migration wizard to export and import up to 25 databases into a new or existing Azure SQL Database Hyperscale elastic pool, with row-count verification. |
| Migration Assistant | Added an experience to register SQL Server instances that aren't enabled by Azure Arc with Azure from Migration Assistant. |
| Migration Assistant | Added database sizes and guidance when selecting databases for Hyperscale migration. For databases larger than 200 GB, Azure Database Migration Service (DMS) is recommended. |
| Visual Studio | Updated to Visual Studio 18.13.2 [12514.329]. |

#### Bug fixes in 22.13.2

| Feature | Description |
| --- | --- |
| Data-tier application | Fixed an issue where the database import command opened the database creation experience without an option to select a `.bacpac` file. See [BACPAC import in SSMS](https://developercommunity.visualstudio.com/t/SQL-Management-Studio-opens-New-Database/11183988). |
| Migration Assistant | Fixed an issue where the **Upgrade to Hyperscale** wizard displayed unnecessary database columns and sorted database sizes incorrectly. |
| Migration Assistant | Fixed an issue where running Migration Assistant on native ARM64 installations could crash SSMS. The **Migrate SQL Server** command is now unavailable on ARM64, with guidance to use x64 SSMS. |
| Migration Assistant | Fixed an issue where Hyperscale readiness, database-selection guidance and zone-redundancy descriptions were unclear. |
| Migration Assistant | Fixed an issue where the **Register SQL Server with Azure** dialog was oversized and didn't fit correctly on small displays or at high display scaling. |

<a id="22.13.0"></a>

### 22.13.0

- Release number: 22.13.0
- Release date: December 8, 2026

#### What's new in 22.13.0

| Feature | Details |
| --- | --- |
| Data-tier application | Added support for saving and loading deployment profiles in the Apply wizard. |
| Data-tier application | Added an **Open in Schema Compare** option when reviewing a `.dacpac` deployment in the Apply wizard. The selected `.dacpac` file is the source, and the connected database is the target. |
| GitHub Copilot in SSMS | Added an option to export a chat thread to a Markdown file from the chat header or session history. |
| Libraries | Updated Microsoft.Data.SqlClient to 6.1.8 and SQL Server Management Objects (SMO) to 181.48.0. |
| Object Explorer | Reorganized the database context-menu entries for data-tier application wizards, creating a project from a database, and Schema Compare. |
| Query Editor | Extended Hot Exit (preview) to restore connection context for reopened query windows. Restored windows reconnect or prompt for a connection when first activated, according to authentication and reconnect settings. Passwords and access tokens aren't saved. |
| Registered Servers | Added an **Open in Management Portal** command for eligible Azure SQL server registrations. |
| Visual Studio | Updated to Visual Studio 18.13.0 [12501.278]. |

#### Bug fixes in 22.13.0

| Feature | Description |
| --- | --- |
| Activity Monitor | Fixed overly narrow initial column widths in the **Processes** pane. See [Activity Monitor column widths](https://developercommunity.visualstudio.com/t/Activity-Monitor-Processes-pane:-initia/10933710). |
| Azure SQL Database | Fixed truncated and duplicate-looking maximum-size values when available database sizes are measured in terabytes. |
| Azure Synapse Analytics | Fixed a syntax error when changing a dedicated SQL pool's maximum size or performance level in **Properties**. |
| Connection dialog | Fixed Azure browsing showing an empty list without prompting for sign-in when no account is signed in. |
| Data-tier application | Updated the help link in the Apply wizard. |
| Data-tier application | Fixed **F1** not opening help in the new Create and Apply wizards for data-tier applications. |
| Database Mail | Fixed an issue that prevented sending a test email when the Database Mail profile name contained special characters. |
| Execution plans | Fixed an issue where execution plans didn't honor custom foreground and background colors configured in **Fonts and Colors**. |
| Extended Events | Fixed an error when reopening an `.xel` file after restarting SSMS with Hot Exit enabled. |
| Fabric Warehouse | Fixed slow table listing in Object Explorer when **Group by schema** is enabled. See [Fabric Warehouse table listing](https://developercommunity.visualstudio.com/t/SSMS-Object-Explorer-SMO-query-delays-Fa/11159445). |
| GitHub Copilot in SSMS | Fixed an issue that hid user-configured MCP servers from the Agent mode tools picker. |
| GitHub Copilot in SSMS | Corrected overstated AI-credit usage in the chat response footer. This affected the displayed usage, not actual billing. |
| GitHub Copilot in SSMS | Fixed an issue where saved chats weren't listed after restarting while signed out of GitHub with a usable bring your own model (BYOM) provider. |
| GitHub Copilot in SSMS | Fixed a missing authentication-broker dependency that could prevent chat initialization with Microsoft Entra MFA connections to Azure SQL Managed Instance. |
| GitHub Copilot in SSMS | Improved initialization errors so component-loading failures no longer incorrectly report an unsupported connection context. |
| Localization | Fixed bracket escaping in Japanese data-tier application wizard text. |
| Migration Assistant | Corrected Azure SQL Database Hyperscale elastic-pool pricing estimates to include the applicable per-vCore hourly surcharge. |
| Object Explorer | Reduced loading time when opening database and table context menus and when expanding database nodes. |
| Query Editor | Removed unintended outer quotation marks from settings error messages. |
| Query Editor | Corrected the description of the **Include the query in the result set** setting. |
| Restore Database | Fixed an issue where point-in-time restore planning could select backups from the wrong recovery fork when backup history contained overlapping log sequence number ranges. |
| Schema Compare | Fixed screen-reader access to group-header selection checkboxes. |
| SQL Server Profiler | Fixed an error when launching SQL Server Profiler from the **Tools** menu while connected to Azure SQL Managed Instance. |
| Table Designer | Fixed an issue that prevented opening tables on Azure SQL managed instances using the SQL Server 2022 update policy. See [Table Designer on SQL Managed Instance](https://developercommunity.visualstudio.com/t/SSMS-Table-Designer-fails-on-SQL-Managed/11184385). |

<a id="22.12.1"></a>

### 22.12.1

- Release number: 22.12.1
- Release date: November 17, 2026

#### What's new in 22.12.1

| Feature | Details |
| --- | --- |
| Azure SQL Database Container deployment (preview) | Create and manage local Azure SQL Database containers using Docker Desktop through SSMS. |
| Azure SQL Database / Azure Synapse Analytics | Updated **Properties** for Azure SQL databases and dedicated SQL pools to use the redesigned database configuration experience. |
| Azure SQL Managed Instance | Enabled multi-node availability group support in the [Managed Instance link](/azure/azure-sql/managed-instance/managed-instance-link-extend-availability-group) wizard, with automatic configuration of individual Always On server nodes (preview). |
| Connection dialog | Added keyboard accessibility for recent and favorite connections. See [Keyboard navigation for favorite connections](https://developercommunity.visualstudio.com/t/Preview-Connect-Dialog-not-keyboard-frie/10898047). |
| Connection dialog | Updated the default layout of the Modern Connection dialog to horizontal. |
| Data Classification | Improved dark-theme and high-contrast support, keyboard navigation, and screen-reader descriptions and reading order in classification reports. |
| Data-tier application | Added an option to generate a deployment script for a `.dacpac` file from the Apply wizard before applying changes. |
| Data-tier application | Added a unified wizard for exporting a database to a `.bacpac` file or extracting a database schema to a `.dacpac` file. |
| Data-tier application | Added a command to create a database from a `.bacpac` or `.dacpac` file. |
| Execution plans | Added version-store read counters to **Actual I/O Statistics** when provided by the database engine. |
| Fabric SQL database | Added dialogs for creating and deleting SQL databases in Microsoft Fabric. |
| Fabric Database Hub | Added an **Open in Fabric Database Hub** action to the database context menu for Azure SQL databases. |
| Fabric Database Hub | Added an **Open in Fabric Database Hub** action to the context menu for Registered Servers groups. |
| Generate Scripts (preview) | Added a redesigned **Generate Scripts (Preview)** wizard with search for database objects when selecting objects to script. The wizard is available in Object Explorer under **Tasks** on the database context menu. See [Object search in Generate Scripts](https://developercommunity.visualstudio.com/t/Search-for-database-objects-tables-use/10887552). |
| GitHub Copilot in SSMS | Introduced a new Copilot SDK-based chat experience, available as an opt-in preview through the **New Copilot Chat experience** setting. This integration also adds bring your own model (BYOM) support (preview). |
| GitHub Copilot Agent Mode | Added support for opening SSMS utilities from chat, including Activity Monitor, XEvent Profiler, Schema Compare, and Generate Scripts. |
| Migration Assistant | Improved assessment performance for SQL Server instances with many databases. |
| Query Editor | Improved Azure SQL Database switching performance when selecting a database from the current database drop-down menu. |
| Query Editor | Added Hot Exit (preview), which automatically saves open query editor files, including unsaved ones, and reopens them the next time you start SSMS. To turn it on, go to **Tools** > **Options** > **Projects and Solutions** > **General** and select **Reopen unsaved documents on solution load or empty environment**. See [Add ability for SSMS to automatically save (auto-save) and automatically open (re-open) editor files whether they are saved or not](https://developercommunity.visualstudio.com/t/Add-ability-for-SSMS-to-automatically-sa/10897572). |
| Results Grid | Added support for customizing the thousands separator used to display numbers in the results grid. |
| SQL Formatter | Added settings for `JOIN`/`APPLY` indentation and starting the `SELECT` list on a new line. |
| Visual Studio | Updated to Visual Studio 18.12.1 [12405.243]. |

#### Bug fixes in 22.12.1

| Feature | Description |
| --- | --- |
| Activity Monitor | Fixed an issue where the session details window opened on the first monitor and didn't support the dark theme. See [Activity Monitor session details window](https://developercommunity.visualstudio.com/t/View-Details-in-Activity-Monitor-opens-o/11022695). |
| Connection dialog | Fixed an issue that cleared recent connections after an Active Directory password change. See [Recent connections after a domain password change](https://developercommunity.visualstudio.com/t/SSMS-clears-Recent-Connections-by-deleti/11125408). |
| Connection dialog | Fixed an issue that prevented saving connection history when using Windows authentication across domains. |
| Connection dialog | Fixed misaligned and clipped text in connection properties fields. See [Text alignment in the connection dialog](https://developercommunity.visualstudio.com/t/SSMS-connection-dialog-text-misaligned-a/11134215). |
| Connection dialog | Fixed an issue where the **Connect** and **Cancel** buttons were inaccessible at 150% display scaling. See [Connection dialog buttons at 150% scaling](https://developercommunity.visualstudio.com/t/New-connection-dialog-hides-ConnectCanc/11135734). |
| Connection dialog | Fixed an error when creating an Azure SQL firewall rule and an overlapping dialog that obscured action buttons. See [Azure firewall rule creation in SSMS](https://developercommunity.visualstudio.com/t/SSMS-22-Error-creating-Azure-Firewall-/11013271). |
| Data-tier application | Updated the Apply wizard to display a message when there are no changes to apply or no potential data loss, instead of showing an empty grid. |
| Fabric | Fixed an issue where Fabric operations could reuse authentication from a different connection. |
| Fabric Warehouse | Fixed an issue where Object Explorer actions used the previous warehouse name after renaming a warehouse. |
| GitHub Copilot in SSMS | Fixed an issue where an `@SSMS` request could finish without a response when the model request timed out. |
| Log Viewer | Fixed an issue that prevented opening Windows NT logs on Windows Server 2025 with the error `The stub received bad data`. See [Windows NT logs on Windows Server 2025](https://developercommunity.visualstudio.com/t/SSMS-Windows-NT-Logs-fail-to-open-on-Win/11135440). |
| Log Viewer | Fixed missing Integration Services log events. |
| Log Viewer | Fixed an issue where the viewer remained at **Cancel pending...** after loading completed. |
| Multi-server queries | Fixed an issue where query properties showed only the last unreachable server in the **Connection failures** list. |
| Object Explorer | Fixed an issue where renaming a stored procedure whose name contained an underscore and an exclamation mark temporarily hid its schema name until Object Explorer was refreshed. See [Schema display after renaming a stored procedure](https://developercommunity.visualstudio.com/t/Object-Explorer-rename-temporarily-drops/11086494). |
| Query Editor | Fixed an issue where the database drop-down list displayed error 916 for databases the connected user didn't have permission to access. See [Database selection with restricted permissions](https://developercommunity.visualstudio.com/t/SSMS-Query-Editor-database-dropdown-thro/11154361). |
| Query Editor | Fixed an issue where the database drop-down list caused SSMS to become unresponsive after deleting a database. See [Database selection after deleting databases](https://developercommunity.visualstudio.com/t/SSMS-v22-database-dropdown-hangs-the-UI-/11024226). |
| Query Editor | Fixed an issue where selecting **Query Options** > **Reset** applied changes before **OK** was selected. **Cancel** now preserves the query window's existing execution settings. |
| Query Editor | Fixed an issue where the database drop-down list showed another query window's database when switching to a window with an executing query. |
| Results Grid | Fixed an issue where **Save Results As** defaulted to the Documents folder instead of remembering the last folder used. See [Save location for query results](https://developercommunity.visualstudio.com/t/When-saving-query-results-form-grid-rem/11054661). |
| Results Grid | Fixed an issue where exporting query results to an `.xlsx` file failed when text converted from `VARBINARY` contained a null character (`0x00`). See [Excel export with null characters](https://developercommunity.visualstudio.com/t/XLSX-export-fails-on-VARBINARY-text-cont/11158953). |
| Results Grid | Fixed an issue where custom font and color settings weren't applied correctly to grid results. See [Grid Results font and color settings](https://developercommunity.visualstudio.com/t/Environment--Fonts-and-Color-Settings/11166132). |
| Results Grid | Updated the help link for **Results to Grid** settings to point to current documentation. See [Results to Grid contextual help](https://developercommunity.visualstudio.com/t/SSMS-Results-to-Grid-help-opens-outdated/11170223). |
| Schema Compare | Fixed screen-reader accessibility and keyboard-focus issues with **Include** controls in comparison results. |
| SQL Formatter | Fixed an issue that moved the `AND` keyword ahead of a commented-out condition. See [Formatting commented-out conditions](https://developercommunity.visualstudio.com/t/SQL-formatter-moves-AND-before-commented/11164797). |
| SQL Formatter | Fixed an issue where the **Format SQL** command was unavailable in the T-SQL editor for ARM64 devices. See [SQL Formatter command availability](https://developercommunity.visualstudio.com/t/SSMS-SQL-Formatter-command-is-unavailabl/11165075). |
| SQL Formatter | Fixed unwanted line breaks after `FROM` and incorrect indentation of `JOIN` clauses. See [Formatting FROM and JOIN clauses](https://developercommunity.visualstudio.com/t/SQL-formatter-forces-line-break-after-FR/11170632). |
| Table Designer | Fixed `json` and `vector` type recognition on Fabric SQL Database and Azure SQL Managed Instance. See [Editing tables with a JSON column](https://developercommunity.visualstudio.com/t/Error-when-editing-a-table-with-a-JSON-d/11062121). |
| Template Explorer | Fixed invalid parameters and syntax in **Create Graph Edge Table** templates for SQL Server and Azure SQL Database. |

<a id="22.12.0"></a>

### 22.12.0

- Release number: 22.12.0
- Release date: November 10, 2026

#### What's new in 22.12.0

| Feature | Details |
| --- | --- |
| Libraries | Updated Microsoft ODBC Driver for SQL Server to version 18.7.1.1. |
| Libraries | Updated SQL Server Management Objects (SMO) to version 181.38.1. |

#### Bug fixes in 22.12.0

| Feature | Description |
| --- | --- |
| Query Store | Fixed an issue that caused grid headers and tooltips in Query Store reports to display inconsistent or missing units for query metrics. See [Query Store Top Resource Queries shows inconsistent Logical Reads units](https://developercommunity.visualstudio.com/t/Query-Store-Top-Resource-Queries-shows-i/11088983). |
| Query Window | Fixed an issue that caused unsaved query windows in different SSMS sessions to reuse the same temporary filename, resulting in incorrect file-change prompts. See [SQL Server reuses query filenames across sessions and reports false changes](https://developercommunity.visualstudio.com/t/SQL-Server-reuses-query-filenames-across/11151350). |
| Results to Grid | Fixed an issue that made `NULL` values in XML columns difficult to read in selected cells when the results grid lost focus while using a dark theme. See [Results grid obscures XML NULL in unfocused selected cells when using dark theme](https://developercommunity.visualstudio.com/t/11143581). |
| SQL Server Agent | Fixed an issue that prevented pager email subject prefixes and suffixes from being saved in SQL Server Agent Properties when the existing subject template was empty. See [SQL Server Agent fails to save pager email subject prefix](https://developercommunity.visualstudio.com/t/SQL-Server-Agent-fails-to-save-pager-ema/11168946). |

<a id="22.11.3"></a>

### 22.11.3

- Release number: 22.11.3
- Release date: October 29, 2026

#### What's new in 22.11.3

| Feature | Details |
| --- | --- |
| Visual Studio | Updated to Visual Studio 18.11.3 [12328.437] |

#### Bug fixes in 22.11.3

| Feature | Description |
| --- | --- |
| Security | For a list of security vulnerabilities addressed, see the [Visual Studio Release Notes](/visualstudio/releases/2026/release-notes#18.11.3). |


<a id="22.11.2"></a>

### 22.11.2

- Release number: 22.11.2
- Release date: October 25, 2026

#### What's new in 22.11.2

| Feature | Details |
| --- | --- |
| Visual Studio | Updated to Visual Studio 18.11.2 [12324.70] |

#### Bug fixes in 22.11.2

| Feature | Description |
| --- | --- |
| GitHub Copilot in SSMS | Fixed an issue that generated the error `Requested model not available for session` when sending a prompt on GitHub Copilot while using Auto model mode. See [Visual Studio Copilot chat fails with 400 BadRequestFailure exception](https://developercommunity.visualstudio.com/t/Visual-Studio-Copilot-chat-fails-with-40/11163303). |
| Security | For a list of security vulnerabilities addressed, see the [Visual Studio Release Notes](/visualstudio/releases/2026/release-notes#18.11.2). |

<a id="22.11.1"></a>

### 22.11.1

- Release number: 22.11.1
- Release date: October 20, 2026

#### What's new in 22.11.1

| Feature | Details |
| --- | --- |
| Libraries | Updated MSOLEDBSQL MSI to version 19.4.3 |
| Visual Studio | Updated to Visual Studio 18.11.1 [12315.225] |

#### Bug fixes in 22.11.1

| Feature | Description |
| --- | --- |
| Extended Events | Fixed an issue that generated invalid names for Extended Events XML files, preventing the ability to view captured event data. See [SSMS Extended Events uses colon in XML filename and fails to open data](https://developercommunity.visualstudio.com/t/SSMS-Extended-Events-uses-colon-in-XML-f/11159778). |

<a id="22.11.0"></a>

### 22.11.0

- Release number: 22.11.0
- Release date: October 13, 2026

#### What's new in 22.11.0

| Feature | Details |
| --- | --- |
| Connection Dialog | Improved startup performance of the Modern Connection Dialog. |
| Entra Integrated authentication | Added support for Microsoft Entra Integrated authentication when connecting to Azure SQL Database and Managed Instance when Web Account Manager setting is disabled. See [SSMS fails to use PRT for Microsoft.Data.SqlClient Integrated Authentication](https://developercommunity.visualstudio.com/t/SSMS-fails-to-use-PRT-for-MicrosoftData/11154133). |
| Libraries | Updated Microsoft.Data.SqlClient to 6.1.6. |
| Visual Studio | Updated to Visual Studio 18.11.0 [12306.390] |

#### Bug fixes in 22.11.0

| Feature | Description |
| --- | --- |
| Connection Dialog | Fixed an issue that caused the subscription dropdown list to show an incomplete list. See [SSMS firewall rule dialog shows empty server subscription list](https://developercommunity.visualstudio.com/t/SSMS-firewall-rule-dialog-shows-empty-se/11132184). |
| Localization | Fixed an issue that generated a Portuguese translation error in the **Tools** > **Options** > **Editor and Appearance** menu, under the **Light Extra Contrast** option. See [The SSMS PT-BR localization incorrectly labels the "Extra Light Contrast" appearance option](https://developercommunity.visualstudio.com/t/The-SSMS-PT-BR-localization-incorrectly-/11091989). |
| New Database Dialog | Fixed an issue that prevented the details of an error message from being copied to the clipboard. |
| Object Explorer Details | Fixed an issue that caused Object Explorer Details to duplicate databases after changing database settings. See [SSMS Object Explorer Details duplicates databases after setting changes](https://developercommunity.visualstudio.com/t/SSMS-Object-Explorer-Details-duplicates-/11127879). |
| Query Window | Fixed an issue that generated a `Value cannot be null` exception when opening a new query window. See [SSMS New Query window fails with null value in SetGridResultsFont](https://developercommunity.visualstudio.com/t/SSMS-New-Query-window-fails-with-null-va/11162240). |
| Shortcuts | Fixed an issue that prevented the **Toggle Line Comment** shortcut from working correctly when commenting out a single line. See [SSMS Toggle Line Comment command unavailable for single SQL lines](https://developercommunity.visualstudio.com/t/SSMS-Toggle-Line-Comment-command-unavail/11133445). |
| SQL Formatter | Fixed an issue that incorrectly reordered inline comments and added spaces after commas. See [SQL Formatter reorders inline comments and adds spaces after commas](https://developercommunity.visualstudio.com/t/SQL-Formatter-reorders-inline-comments-a/11147232). |
| SQL Formatter | Fixed an issue that incorrectly inserted the `AS` keyword when the **Preserve** option for column aliases was enabled. See [SQL Formatter Preserve alias style incorrectly inserts AS keyword](https://developercommunity.visualstudio.com/t/SQL-Formatter-Preserve-alias-style-incor/11147774). |

<a id="22.10.2"></a>

### 22.10.2

- Release number: 22.10.2
- Release date: September 28, 2026

#### What's new in 22.10.2

| Feature | Details |
| --- | --- |
| Database DevOps | The **Database DevOps** workload is now generally available. See [Projects in SQL Server Management Studio](build-database-projects-by-using-sql-server-management-studio.md). |
| Fabric SQL Database | Added **Open in Fabric Portal** option when right-clicking a Fabric SQL Database connected in Object Explorer. |
| GitHub Copilot Agent Mode | Agent Mode for GitHub Copilot in SSMS is now generally available. |
| GitHub Copilot Agent Mode | Updated the bundled SQL Tools MCP server to version 3.0.17, adding the latest skills and access-mode improvements. Query execution permissions are now determined by the connected SQL account's permissions. |
| Maintenance Plans | Added an informational message that displays when attempting to launch Maintenance Plans on an installation of SSMS that is missing the SQL Server Integration Services (SSIS) component. |
| Query Diagnostics | Added new settings in **Tools** > **Options** > **Query Execution** > **SQL Server** > **General** to control the default behavior for actual execution plans, client statistics, and live query statistics. See [Add option to keep actual execution plans enabled for all tab](https://developercommunity.visualstudio.com/t/Add-option-to-keep-actual-execution-plan/10952667). |
| Results to Grid | Added a checkbox to the **Save Grid Results** dialog to include column headers in the export. See [The export to excel, include headers option should be on the Save As dialogue box](https://developercommunity.visualstudio.com/t/The-export-to-excel-include-headers-opt/11063139). |
| Schema Compare | Schema compare is now generally available. |
| SQL Formatter | SQL Formatter is now generally available. |
| SQL Formatter | Added a setting to preserve, add, or remove square brackets around identifiers. |
| SQL Formatter | Added a setting to set whether the values in an `IN (values)` predicate are written as a multi-line list or on a single line. |
| SQL Formatter | Added a setting to set clause body alignment. |
| SQL Formatter | Added a setting to set the casing for identifiers. Options include preserve, `UPPERCASE`, `lowercase`, or `PascaleCase`. |
| SQL Formatter | Added settings that control new line behavior after a `JOIN` clause or before an `ON` clause. |
| SQL Formatter | Added a progress dialog that displays when SQL Formatter is running on large documents. |
| SQL Formatter | Added a setting that controls the casing of built-in function names. |
| SQL Formatter | Added a setting that controls whether block statements end with a semicolon. |
| SQL Formatter | Added a setting that controls the number of spaces inserted after a leading comma. |
| SQL Formatter | Added settings that format `GROUP BY`, `HAVING`, `ORDER BY`, and `PARTITION BY` elements on separate lines. |
| SQL Formatter | Added a setting that formats option in `WITH` and `OPTION` clauses on separate lines. |
| SQL Formatter | Added a setting that formats parameters in nested function calls on separate lines. |
| SQL Formatter | Added a setting that allows you to control the number of new lines after each top-level statement in a batch. |
| SQL Formatter | Added a setting that allow you to control the number of new lines after a `GO` batch separator. |
| Visual Studio | Updated to Visual Studio 18.10.2 [12217.157]. |

#### Bug fixes in 22.10.2

| Feature | Description |
| --- | --- |
| Availability Group wizard | Fixed an issue that caused manual failover in the Availability Group wizard to fail when the SSMS UI was set to Japanese. See [Availability Groups: Japanese UI breaks manual failover with format error](https://developercommunity.visualstudio.com/t/Availability-Groups:-Japanese-UI-breaks-/11087784). |
| Available Databases | Fixed an issue that prevented databases from being selected from the Available Databases dropdown list when connected to Azure SQL Database. See [Cannot select the database from the Available databases drop-down](https://developercommunity.visualstudio.com/t/Cannot-select-the-database-from-the-Avai/10926033). |
| Database DevOps | Fixed an issue that caused `<Folder Include="dbo\Tables\" />` to be removed from the project file when a table was added. |
| Database DevOps | Fixed an issue that caused the database references node to appear in the wrong location instead of remaining pinned as the first project item. |
| Database DevOps | Fixed an issue that caused the `.sql` files icon to change its appearance. |
| Database DevOps | Fixed an issue that caused scripts generated from Solution Explorer to open in the incorrect mode. |
| Fabric SQL Analytics Endpoint | Fixed an issue that prevented the schema list for a Fabric SQL Database analytics endpoint from appearing in alphabetical order. |
| GitHub Copilot Agent Mode | Fixed an issue in Agent Mode where `sql-editor-list` didn't include open non-SQL documents. |
| Managed Instance Link wizard | Fixed an issue in the Managed Instance Link wizard that allowed unsupported characters to be submitted in link names. |
| Object Explorer | Fixed an issue that caused SSMS to freeze when connected to an Azure SQL database and right-clicking on a database node and selecting **Reports**. See [Reports tab on databases makes SSMS get stuck](https://developercommunity.visualstudio.com/t/Reports-tab-on-databases-makes-SSMS-get-/11032590). |
| Object Explorer Details | Fixed an issue that caused the Object Explorer Details pane to go blank. See [Object Explorer Details pane eventually goes blank](https://developercommunity.visualstudio.com/t/Object-Explorer-Details-pane-eventually-/10937488). |
| Restore Database dialog | Fixed an issue that generated an `Unhandled exception` error when restoring a database. See [SSMS Restore Backup dialog throws unhandled exception after database drop](https://developercommunity.visualstudio.com/t/SSMS-Restore-Backup-dialog-throws-unhand/11131502). |
| Registered Servers | Fixed an issue that generated an invalid link in the Registered Servers error message. See [SSMS error dialog help link redirects to SQL Server marketing](https://developercommunity.visualstudio.com/t/SSMS-error-dialog-help-link-LinkId20476/11091922). |
| Results to Grid | Fixed an issue that caused `.xslx` files generated by SSMS to behave erratically. See [Unable to Edit XLSX File Exported from SSMS 22 - Multiple Selection Error in Excel](https://developercommunity.visualstudio.com/t/Unable-to-Edit-XLSX-File-Exported-from-S/11075106) and [SSMS .xslx export omits workbookView, causing Excel multiple selection error](https://developercommunity.visualstudio.com/t/SSMS-xlsx-export-omits-workbookView-ca/11129361). |
| Schema Compare | Fixed an issue that caused labels in the Schema Compare interface to be covered when **Presenter mode** was enabled. |
| Schema Compare | Fixed an issue that caused node state to be reset when the SSMS theme was changed. |
| SQL Formatter | Fixed an issue that caused the setting for **Number of new lines after statement** to be ignored. |
| SQL Formatter | Fixed an issue that removed semicolons prior to `WITH CTE` and `THROW` statements, causing invalid T-SQL. See [SSMS formatting preview removes required semicolons before WITH CTE and THROW](https://developercommunity.visualstudio.com/t/SSMS-formatting-preview-removes-required/11106588). |
| SQL Formatter | Fixed an issue that failed to insert a new line before unqualified `JOIN` statements. See [Format Preview doesn't insert newlines before CROSS APPLY and OUTER APPLY](https://developercommunity.visualstudio.com/t/Format-Preview-doesnt-insert-newlines-b/11126282). |

<a id="22.10.1"></a>

### 22.10.1

- Release number: 22.10.1
- Release date: September 15, 2026

#### What's new in 22.10.1

| Feature | Details |
| --- | --- |
| Visual Studio | Updated to Visual Studio 18.10.1 [12210.168]. |

#### Bug fixes in 22.10.1

| Feature | Description |
| --- | --- |
| Performance Tools | Fixed an issue that caused Database Engine Tuning Advisor (DTA), SQL Monitor, and SQL Server Profiler to fail when connecting. |

<a id="22.10.0"></a>

### 22.10.0

- Release number: 22.10.0
- Release date: September 8, 2026

#### What's new in 22.10.0

| Feature | Details |
| --- | --- |
| Visual Studio | Updated to Visual Studio 18.10.0 [12201.205]. |

<a id="22.9.2"></a>

### 22.9.2

- Release number: 22.9.2
- Release date: August 25, 2026

#### What's new in 22.9.2

| Feature | Details |
| --- | --- |
| Visual Studio | Updated to Visual Studio 18.9.2 [12120.119]. |

<a id="22.9.1"></a>

### 22.9.1

- Release number: 22.9.1
- Release date: August 18, 2026

#### What's new in 22.9.1

| Feature | Details |
| --- | --- |
| Visual Studio | Updated to Visual Studio 18.9.1 [12112.369]. |

#### Bug fixes in 22.9.1

| Feature | Description |
| --- | --- |
| Index Properties Dialog | Fixed an issue that generated a `System.Windows.Media.Effects.DropShadowEffect` error when trying to modify included columns on indexes. See [SSMS Object Explorer index Included Columns dialog throws DropShadowEffect cross-thread exception](https://developercommunity.visualstudio.com/t/SSMS-Object-Explorer-index-Included-Colu/11121442). |
| Restore Database Wizard | Fixed an issue that generated a `System.Windows.Media.Effects.DropShadowEffect` error when hovering over the timeline interval. See [Restore Database wizard Timeline Interval hover throws Freezable exception](https://developercommunity.visualstudio.com/t/Restore-Database-wizard-Timeline-Interva/11135646). |

<a id="22.9.0"></a>

### 22.9.0

- Release number: 22.9.0
- Release date: August 11, 2026

#### What's new in 22.9.0

| Feature | Details |
| --- | --- |
| Azure SQL Database | Updated the **Create Database** dialog for Azure SQL Databases with separate fields for compute and storage selection, removed options that don't apply to Azure SQL Databases, and changed the default tier to Hyperscale Gen5 2 vCore. |
| Connection Dialog | Added the **hostname in certificate** field to the default connection properties view. |
| Connection Dialog | Added support for subscription search and filtering when browsing Azure resources and workspaces, and when browsing Fabric resources. |
| Connection Dialog | Added horizontal layout support. |
| Connection Dialog | Changed the server name field to an editable dropdown list for improved keyboard accessibility. |
| Connection Dialog | Increased the maximum number of recent and favorite connections to 60. |
| Connection Dialog | Added support for browsing Managed Instances for Azure. |
| Connection Dialog | Added search and filtering support to the **Browse** tab. |
| Connection Dialog | Added support for connection import and export. |
| Connection Dialog | Added enhanced support for available SSMS themes. |
| Database DevOps (preview) | Improved support for theming in dialogs, including **Publish**, **Generate Script**, and **Add Database Reference** dialogs. |
| Database DevOps (preview) | Added more reference types to the **Add Database Reference** dialog. The dialog now supports four reference types: DACPAC, database project, NuGet package, plus the existing system database. |
| Database DevOps (preview) | Updated the SqlProj document tab names to remove the "- not connected" suffix. See [Document tab names in SSMS sqlproj are not good](https://developercommunity.visualstudio.com/t/Document-ab-names-in-SSMS-sqlproj-are-no/11075237). |
| Database DevOps (preview) | Added support for schema compare (`.scmp`) and publish profile (`.publish.xml`) files in Solution Explorer, including launching **Schema Compare** and **Publish** from the associated file type. |
| Database Properties | Added the `TIME_ZONE` configuration option. |
| GitHub Copilot Agent Mode (preview) | Added tools that let GitHub Copilot interact with connected objects in Object Explorer. |
| GitHub Copilot Ask Mode | Updated the behavior of Ask mode and removed the ability to execute arbitrary queries. |
| Settings | Updated the startup settings to remove conflicting options and increase clarity. See [Startup configured to open Empty environment still showing Connect windows on starting](https://developercommunity.visualstudio.com/t/Startup-configured-to-open-Empty-enviro/10990498). |
| SQL Formatter (preview) | Added the ability to indent with tabs instead of spaces. See [SQL Formatter lacks option to indent with tabs instead of spaces](https://developercommunity.visualstudio.com/t/SQL-Formatter-lacks-option-to-indent-wit/11105064). |
| SQL Formatter (preview) | Added a setting that configures comma style (trailing or leading). See [SQL Formatter lacks configurable option for trailing comma style](https://developercommunity.visualstudio.com/t/SQL-Formatter-lacks-configurable-option-/11105147). |
| SQL Formatter (preview) | Added a setting that configures column aliases to use the `AS` keyword, an equals sign, or the original style. See [SQL Formatter: add option to preserve column alias style "AS" or "="](https://developercommunity.visualstudio.com/t/SQL-Formatter:-add-option-to-preserve-co/11105065). |
| SQL Formatter (preview) | Added settings that control the new line after the `JOIN` keyword and before the `ON` keyword. See [SQL Formatter forces newline after JOIN and lacks "new line before ON" option](https://developercommunity.visualstudio.com/t/SQL-Formatter-forces-newline-after-JOIN-/11108118). |
| SQL Formatter (preview) | Added a before-and-after preview to the SQL Formatter settings dialog, which displays example T-SQL with the selected settings. See [SQL Formatter settings should preview before/after T-SQL changes](https://developercommunity.visualstudio.com/t/SQL-Formatter-settings-should-preview-be/11108572). |
| SQL Formatter (preview) | Removed the **Include Semicolons** setting. |
| Visual Studio | Updated to Visual Studio 18.9.0 [12105.275]. |

#### Bug fixes in 22.9.0

| Feature | Description |
| --- | --- |
| Connection dialog | Fixed an issue that prevented saving multiple connection strings with different application intent values. See [Unable to save 2 connection strings with different application intents using the new connect screen](https://developercommunity.visualstudio.com/t/SMSS-22-Unable-to-save-2-connection-st/11004674). |
| Database Tuning Advisor | Fixed an issue that generated an initialization error when running Database Tuning Advisor on the Japanese version of SSMS. |
| Error messages | Fixed help links in several error dialogs that generated 404 errors. See [SQL Server error 4815 documentation link returns 404 (error message body during CSV import)](https://developercommunity.visualstudio.com/t/SQL-Server-error-4815-documentation-link/11109449). |
| General | Fixed a stack overflow crash that occurred when mousing over a nested query. |
| Object Explorer | Fixed an issue that prevented some users from viewing Agent details despite having the proper permissions. |
| Query Data Store | Fixed an issue that displayed an incorrect value for **Stale Threshold** when **Custom capture mode** was initially enabled. |
| Results Grid | Fixed an issue that truncated the toolstrip labels in some languages. See [Visibility counts completed rows](https://developercommunity.visualstudio.com/t/Visibility-counts-completed-rows/11076037). |
| Schema Compare (preview) | Fixed an issue that did not show comment-only differences immediately before a `CREATE VIEW` in the diff viewer. See [Schema Compare Preview fails to display comment-only differences in front of create views](https://developercommunity.visualstudio.com/t/Schema-Compare-Preview-fails-to-display-/11105811). |
| Schema Compare (preview) | Fixed an issue that caused Schema Compare to show no differences between different database schemas. See [Schema compare shows no differences between different database schemas](https://developercommunity.visualstudio.com/t/SSMS-Schema-Compare-shows-no-differences/11109078). |
| Schema Compare (preview) | Fixed a bug that ignored comments regardless of the **Ignore Comments** setting. See [Compare Schemas ignores comment differences regardless of Ignore Comments setting](https://developercommunity.visualstudio.com/t/Compare-Schemas-ignores-comment-differen/11104855). |
| Schema Compare (preview) | Fixed an issue that made SQL stored procedure bodies that differ semantically appear in the diff view as though they were reformatted, even though applying the change preserved the original formatting in the target database. See [When comparing stored procedures in Schema Compare, they are reformatted](https://developercommunity.visualstudio.com/t/When-comparing-stored-procedures-in-Sche/11117458). |
| Schema Compare (preview) | Fixed an issue that incorrectly highlighted whitespace differences in the Schema Compare diff viewer. See [Schema Compare incorrectly flags differences in whitespace in table comparison which is due to how SSMS formats the CREATE TABLE script](https://developercommunity.visualstudio.com/t/Schema-Compare-incorrectly-flags-differe/11117487). |
| Security | Fixed a potential security issue when replaying traces that invoke stored procedures with table-valued parameters via RPC. |
| Security | Addressed vulnerabilities [CVE-2025-70873](https://nvd.nist.gov/vuln/detail/CVE-2025-70873), [CVE-2026-11822](https://nvd.nist.gov/vuln/detail/CVE-2026-11822), and [CVE-2026-11824](https://nvd.nist.gov/vuln/detail/CVE-2026-11824). See [SSMS SQLite library needs updating](https://developercommunity.microsoft.com/t/SSMS-SQLITE-library-needs-updating/11016836). |
| SQL Agent | Fixed an issue that required users to have `EXECUTE` permission on `xp_instance_regread` to view or run SQL Server Agent jobs. See [SQL Agent blocks AD groups from viewing jobs without xp_instance_regread access](https://developercommunity.visualstudio.com/t/SQL-Agent-blocks-AD-groups-from-viewing-/11111711). |
| SQL Formatter (preview) | Fixed an issue that merged `CONSTRAINT` lines into the preceding commented line. See [SQL Formatter merges CONSTRAINT line into preceding -- comment](https://developercommunity.visualstudio.com/t/SQL-Formatter-merges-CONSTRAINT-line-int/11104795). |
| Theme | Fixed an issue that caused the SSMS theme to revert to Cool Breeze after restarting. See [SSMS theme setting reverts from Dark to Cool Breeze after restart](https://developercommunity.visualstudio.com/t/SSMS-theme-setting-reverts-from-Dark-to-/11121602). |
| Toolbar | Fixed an issue that caused several toolbar icons to disappear. See [SSMS toolbar icons missing for query controls and execution plan buttons](https://developercommunity.visualstudio.com/t/SSMS-toolbar-icons-missing-for-query-con/11104974). |

<a id="22.8.2"></a>

### 22.8.2

- Release number: 22.8.2
- Release date: July 28, 2026

#### What's new in 22.8.2

| Feature | Details |
| --- | --- |
| Visual Studio | Updated to Visual Studio 18.8.2 [12023.21]. |

#### Bug fixes

| Feature | Description |
| --- | --- |
| GitHub Copilot in SSMS | Fixed an issue that caused inline chat to fail with the error `There was a problem completing your request. Please try again.` |

<a id="22.8.1"></a>

### 22.8.1

- Release number: 22.8.1
- Release date: July 22, 2026

#### What's new in 22.8.1

| Feature | Details |
| --- | --- |
| Visual Studio | Updated to Visual Studio 18.8.1 [12016.197]. |

<a id="22.8.0"></a>

### 22.8.0

- Release number: 22.8.0
- Release date: July 14, 2026

#### What's new in 22.8.0

| Feature | Details |
| --- | --- |
| Database DevOps (preview) | Added SQL projects system database package references (`master`, `msdb`) to Solution Explorer. |
| Database Properties | Added the **Auto Index Compaction** option to the Database Properties and New Database dialogs. |
| GitHub Copilot in SSMS Agent Mode (preview) | Added several skills, including: statistics assessments, geo DR, wait category analysis, slow query investigation, IO pressure, active connections, resource usage, and memory issues. |
| Libraries | Updated MSOLEDBSQL MSI to 19.4.2. |
| Results Grid | Updated the Save Results Grid behavior to default to the last file type used. |
| Schema Compare | Added a label to the schema compare results **Group By** button, displaying "Action", "Schema", or "Type". |
| Visual Studio | Updated to Visual Studio 18.8.0 [12009.203]. |

#### Bug fixes in 22.8.0

| Feature | Description |
| --- | --- |
| Execution Plans | Fixed an issue that caused parts of a branched query to be omitted when you select **Edit Query Text**. See [SSMS's Edit Query Text doesn't show contents of all IF branches in a query](https://developercommunity.visualstudio.com/t/SSMSs-Edit-Query-Text-doesnt-show-cont/11038140). |
| GitHub Copilot in SSMS Agent Mode (preview) | Fixed several bugs that generated various error messages, including `ISharedTelemetryNull`, `ProxyTimeoutOnly`, `TokenManagerProxy`, and `ICopilotInteractionServiceNull`. |
| Import/Export Wizard | Fixed an issue with the SQL Server Import/Export Wizard that generated an error when the data source was Microsoft OLE DB Driver 19 for SQL Server. |
| Localization | Fixed the Czech translation for Select Top and Edit Top N Rows. See [Czech translation is horrible AI translation in SSMS 22](https://developercommunity.visualstudio.com/t/czech-translation-is-horrible-AI-transla/11058700). |
| Migration Assistant | Fixed an issue that caused the Migration Assessment wizard to crash. See [Migration assessment fails with same error across multiple machines]( https://developercommunity.microsoft.com/t/Migration-assessment-fails-with-same-err/11113935?q=migration+assessment). |
| Object Explorer Details | Fixed a bug that caused various rendering issues when scrolling the Object Explorer details window after a refresh. See [Object Explorer Details pane eventually goes blank]( https://developercommunity.visualstudio.com/t/Object-Explorer-Details-pane-eventually-/10937488). |
| Schema Compare | Restored syntax coloring in the diff viewer. |
| SQL Formatter | Fixed a bug that caused invalid syntax in scripts that had leading commas. See [SQL Formatter reformats leading commas to invalid SQL]( https://developercommunity.visualstudio.com/t/SQL-Formatter-reformats-leading-commas-t/11106704). |
| SQL Formatter | Fixed an error that combined block comments with adjacent single line comments. See [SQL Formatter merges block comment into - comment, causing Msg 102]( https://developercommunity.visualstudio.com/t/SQL-Formatter-merges-block-comment-into-/11106450). |
| SQL Formatter | Fixed an issue where the entire editor was eligible for formatting when in SQLCMD mode. Scripts containing SQLCMD syntax can be formatted with non-SQLCMD syntax highlighted. See [SSMS SQL formatter fails to parse scripts with SQLCMD Mode commands]( https://developercommunity.visualstudio.com/t/SSMS-SQL-formatter-fails-to-parse-script/11108095). |
| Query Shortcuts | Fixed an issue that caused the query shortcuts menu in **Tools > Options > Keyboard > Query Shortcuts** to be disabled. See [Query Shortcuts menu is disabled and cannot add new shortcuts]( https://developercommunity.visualstudio.com/t/Query-Shortcuts-menu-is-disabled-and-can/11101475). |
| Query Tabs | Fixed a regression that caused renamed query tabs to revert to their default tab name after executing a query. See [SSMS query tab execution resets renamed tab title to original name]( https://developercommunity.visualstudio.com/t/SSMS-query-tab-execution-resets-renamed-/11094081). |
| Registered Servers | Fixed an `unhandled exception` error that was thrown when opening the **Database Engine** group. |

<a id="22.7.2"></a>

### 22.7.2

- Release number: 22.7.2
- Release date: June 23, 2026

#### Bug fixes in 22.7.2

| Feature | Description |
| --- | --- |
| GitHub Copilot | Fixed an HTTP 401 request error that occurred when the access token became stale. |
| GitHub Copilot in SSMS | Fixed an issue where GitHub Copilot fails to open with a RemoteInvocationException error. See [Copilot window fails to open in SSMS with StreamJsonRpc.RemoteInvocationException](https://developercommunity.visualstudio.com/t/Copilot-window-fails-to-open-in-SSMS-wit/11103423). |
| GitHub Copilot in SSMS Agent Mode (preview) | Fixed an issue where the Syntax Validation Tool could incorrectly execute a query. |
| Visual Studio | Updated to Visual Studio 18.7.2 [11919.86] |

<a id="22.7.1"></a>

### 22.7.1

- Release number: 22.7.1
- Release date: June 16, 2026

#### Bug fixes in 22.7.1

| Feature | Description |
| --- | --- |
| Query editor | Fixed an issue where large scripts caused the query editor to consume excessive memory, leading to hangs and other performance problems. |
| Visual Studio | Updated to Visual Studio 18.7.1 [11911.148] |

<a id="22.7.0"></a>

### 22.7.0

- Release number: 22.7.0
- Release date: June 9, 2026

#### What's new in 22.7.0

| Feature | Details |
| --- | --- |
| Authentication | Added support for creating a Windows account on Azure SQL Managed Instance. |
| Database DevOps (preview) | Added a target database (platform) selection to the new SQL project dialog. |
| Database DevOps (preview) | Added a **Create project from database** action to the **Solution** node context menu in Solution Explorer. |
| Database DevOps (preview) | Added SQLCMD variable support to the **Publish** dialog. |
| Database DevOps (preview) | Updated the SQL project Properties editor UI to align with the Visual Studio Property Page editor. |
| GitHub Copilot in SSMS Agent Mode (preview) | Agent Mode for GitHub Copilot in SSMS is now available in preview. |
| GitHub Copilot in SSMS | Introduced separate execution context for GitHub Copilot using the database `CONSTITUTION.md`. For more information, see [Execution context for GitHub Copilot in SQL Server Management Studio](github-copilot/execution-context.md). |
| Libraries | Updated Microsoft.Data.SqlClient to 6.1.5. |
| Query editor | Added SQL formatting (preview). |
| Schema compare | Added schema comparison (preview) for databases, `.dacpac` files, and SQL projects. |
| Visual Studio | Updated to Visual Studio 18.7.0 [11903.348] |

#### Bug fixes in 22.7.0

| Feature | Description |
| --- | --- |
| Command Line | Fixed an issue where the Connect to Server dialog appeared even when both `-S` and `-d` command-line parameters were provided alongside a filename. See [Unable to skip the Connect dialog, even with -S and -d parameters, if you pass as filename]( https://developercommunity.visualstudio.com/t/Unable-to-skip-the-Connect-dialog-even-/11032294). |
| Connection | Fixed an issue where selecting **Activity Monitor** (**Ctrl**+**Alt**+**A**) from the toolbar opened the legacy connection dialog when no Object Explorer connection was active. See [If there is no open connection on object explorer and I click Activity Monitor (Ctrl+alt+A) from toolbar, it opens the old connect to server dialog](https://developercommunity.visualstudio.com/t/If-there-is-no-open-connection-on-object/11074108). |
| General | Updated the post installation assembly optimization task to clarify it's optimizing SSMS assemblies. |
| GitHub Copilot in SSMS | Restored use of GPT-5* models. See [SSMS GitHub Copilot removed GPT-4 and GPT-5 model options in GitHub Copilot chat in version 22.5+](https://developercommunity.visualstudio.com/t/SSMS-GitHub-Copilot-removed-GPT-4-and-GP/11101989). |
| Object Explorer | Fixed an issue where Object Explorer warned about unsaved name changes after pressing **F2** on a schema-qualified database object even when the name wasn't changed. See [Object Explorer rename on Schema Database objects - warns on out of focus after F2 with no name change](https://developercommunity.visualstudio.com/t/Object-Explorer-rename---warns-on-out-of/11083137). |
| Query Hint Recommendation Tool | Fixed a theme issue where the **Do not consider combinations of hints** label was not theme-compliant. |
| Results Grid | Fixed an issue where the **Save Results As** dialog filtered **All files** as `*.txt`. See [Results Grid "Save Results As" dialog filters "All files" as *.txt](https://developercommunity.visualstudio.com/t/Results-Grid-Save-Results-As-dialog-fi/11090238). |
| Settings | Fixed an issue where debug-only settings errors were displayed in the Output window. See [SQL Server Management Studio 22 versions later than 22.2.1](https://developercommunity.visualstudio.com/t/SQL-Server-Management-Studio-22-versions/11053753). |

<a id="22.6.0"></a>

### 22.6.0

- Release number: 22.6.0
- Release date: May 12, 2026

#### What's new in 22.6.0

| Feature | Details |
| --- | --- |
| Database DevOps (preview) | Added **Create Project from Database...** under the **Tasks** context menu in Object Explorer. |
| Libraries | Updated MSODBCSQL to 18.6.2.1. |
| Options | Migrated Transact-SQL IntelliSense and Keyboard Query shortcuts settings from the **Tools** > **Options** dialog to the new Unified Settings tab experience. |
| Query Designer | Added the right-click menu option **Change Column Width** in the **Show Criteria** pane for adjusting an individual column's width. |
| Registered Servers | Added a **Cancel** button that allows you to cancel a multi-server connection attempt. |
| Results Grid | Added the column data type to the tooltip when hovering over a column in the results grid. See [Column type on grid result](https://developercommunity.visualstudio.com/t/Column-type-on-grid-result/10911322). |
| Storage Account access flows | Updated Storage Browser, DACPAC import/export, and Merge Audit File dialogs to support Entra-based authentication instead of shared key access. |
| Visual Studio | Updated to Visual Studio 18.6.0 [11806.211]. |

#### Bug fixes in 22.6.0

| Feature | Description |
| --- | --- |
| Availability Group wizard | Fixed a bug in the New Availability Group wizard that caused the **Specify cluster connection options** menu item to display in the incorrect order when using [!INCLUDE [sssql25-md](includes/sssql25-md.md)]. |
| Connection dialog | Fixed an issue where the password field was shown in plain text when viewing a connection string. See [When connecting to a SQL Lakehouse, using Entra Password, password is stored as plain text](https://developercommunity.visualstudio.com/t/When-connecting-to-a-SQL-Lakehouse-usin/11062246). |
| Database DevOps (preview) | Fixed an issue where the connection dialog appeared when opening a `.sql` file, despite no need for database connection when offline project editing. |
| GitHub Copilot in SSMS | Fixed a crash that occurred when using GitHub Copilot Edit. See [SSMS crashed while waiting for Copilot edits thread to respond](https://developercommunity.visualstudio.com/t/SSMS-crashed-while-waiting-for-Copilot-e/11068084). |
| GitHub Copilot in SSMS | Removed GPT-5* models for Ask Mode. |
| Localization | Fixed the Portuguese translation for the **Save changes** dialog. See [Bad translations for pt-PT](https://developercommunity.visualstudio.com/t/Bad-translations-for-pt-PT/11055987). |
| Migration Landing Page | Added dark theme support to the [Migration Landing Page](migrate/migrate-sql-server-azure-sql.md). |
| Object Explorer | Fixed the exception `Object reference not set to an instance of an object` when deleting multiple items in Object Explorer. See [Delete multiple objects create null object reference](https://developercommunity.visualstudio.com/t/Delete-multiple-objects-create-null-obje/11036502). |
| Object Explorer | Fixed an issue that would sometimes cause newly created objects to not show up in Object Explorer until the connection was disconnected and reconnected. |
| Preview Features | Fixed the error `Insufficient memory to continue the execution of the program` when the **Physical file view in Solution Explorer** preview feature is enabled. See [Insufficient memory to continue the execution of the program GetExternalFilesProject](https://developercommunity.visualstudio.com/t/Insufficient-memory-to-continue-the-exec/11064791). |
| Query Editor | Fixed an issue where editor tooltips became unreadable when the theme is dark and the editor appearance is light. See [Tool tip when Theme is Dark and Editor Appearance is light](https://developercommunity.visualstudio.com/t/Tool-tip-when-Theme-is-Dark-and-Editor-A/11036917). |
| Query Hint Recommendation Tool | Fixed an issue where the scroll bar blocked the ability to select items in the grid that displays the explored query hints. |
| SQL Agent | Fixed an issue that generated the error `Only owner of a job schedule or members of sysadmin role can modify or delete the job schedule` when trying to toggle the **Enabled** checkbox on an existing job schedule. |

<a id="22.5.2"></a>

### 22.5.2

- Release number: 22.5.2
- Release date: April 28, 2026

#### What's new in 22.5.2

| Feature | Details |
| --- | --- |
| GitHub Copilot in SSMS | Disabled code completions by default. To enable code completions, go to **Tools** > **Options** > **Text Editor** > **Inline Suggestions** > **General** and select **Copilot completions (single and multi-line completions from Copilot)**, or **Select all** to enable both code completions options. If you previously modified a code completion option, code completions aren't disabled when updating to 22.5.2. |
| Visual Studio | Updated to Visual Studio 18.5.2 [11723.231]. |

#### Bug fixes in 22.5.2

| Feature | Description |
| --- | --- |
| Database DevOps (preview) | Fixed an issue where Solution Explorer excluded non-build items instead of displaying them as miscellaneous files in the project. |
| Database DevOps (preview) | Fixed an issue where the SQL projects **Generate Script** button in the Publish dialog incorrectly triggered a publish action in the background. |
| GitHub Copilot in SSMS | Fixed an issue where GitHub Copilot slash commands were no longer available in the chat window. See [Did the GitHub Copilot / slash commands change in SSMS 22.5.0 from 22.4.1?](https://developercommunity.visualstudio.com/t/Did-the-GitHub-Copilot--slash-commands-/11076422). |

<a id="22.5.0"></a>

### 22.5.0

- Release number: 22.5.0
- Release date: April 14, 2026

#### What's new in 22.5.0

| Feature | Details |
| --- | --- |
| Connection Dialog | Updated the connection dialog to clear the custom name when either the server name, authentication type, username, or database name fields change. |
| Database DevOps (preview) | Added 74 new item templates for SQL projects, covering programmability, security, storage, tables, and views. |
| Database DevOps (preview) | Added importing objects from an existing database into a SQL project. |
| Database DevOps (preview) | Added the **Advanced Publish Settings** dialog (publish properties) to the **Publish Database** dialog. |
| Database DevOps (preview) | Updated the SQL database project icon to use a fluent design. |
| GitHub Copilot in SSMS | Improved context handling to only send contents of the active editor for code completions. |
| GitHub Copilot in SSMS | Introduced support for interacting with the results pane from the chat window, including execution plan, messages, client statistics, and the results grid. |
| GitHub Copilot in SSMS | Underlying enhancements now support customizing keyboard shortcuts for accepting inline suggestions. |
| Migration Component | Introduced the [Migrate SQL Server to Azure SQL](migrate/migrate-sql-server-azure-sql.md) capability that enables offline migration readiness assessment and supports migration of SQL Server workloads to Azure using existing SSMS wizards or the Azure Database Migration Service. For Azure Arc-managed SQL Server instances, users can view migration readiness assessments and perform migrations through the Azure portal. |
| Security | For security issues addressed in this release, see the [Visual Studio release notes](/visualstudio/releases/2026/release-notes#18.4.4). |
| Settings | Added support for custom endpoint entry in **Tools** > **Options** > **Environment** > **Account** > **Registered Azure Clouds**. |
| Visual Studio | Updated to Visual Studio 18.5.0 [11707.296]. |

#### Bug fixes in 22.5.0

| Feature | Description |
| --- | --- |
| Analysis Services | Fixed an issue where the **Execution time-out (seconds)** setting, in **Tools** > **Options** > **Query Execution** > **Analysis Server**, wasn't respected in the query editor. |
| Database DevOps (preview) | Fixed improperly truncated error messages during publish failures. |
| Database DevOps (preview) | Fixed the Generate Script dialog appearing frozen during the process. |
| Database DevOps (preview) | Solution Explorer now opens automatically when a database project is created. |
| Database Tuning Advisor | Fixed an issue where DTA didn't start with error `Failed to open a new connection`. |
| Extended Events | Fixed an issue where <kbd>Ctrl</kbd>+<kbd>R</kbd> didn't open the Filter dialog in the Extended Events viewer. See [SSMS22: Ctrl+R does not work for Extended Events](https://developercommunity.visualstudio.com/t/SSMS22:-CtrlR-does-not-work-for-Extende/11052846). |
| Extended Events | Fixed the exception `Object reference not set to an instance of an object` that occurred when opening the Extended Events filter. See [Exception occurs on the Extended Events filter](https://developercommunity.visualstudio.com/t/Exception-occurs-on-the-Extended-Events-/11054849). |
| General | Fixed a stack overflow crash in `Microsoft.SqlServer.Management.SqlParser.dll`. |
| General | Fixed an application hang that occurred during a rename operation. |
| GitHub Copilot in SSMS | Fixed an issue where chat messages weren't showing even though the chat title was displayed. See [GitHub Copilot Chat messages not showing in SSMS 22 even though chat title shows](https://developercommunity.visualstudio.com/t/GitHub-Copilot-Chat-messages-not-showing/11040615). |
| GitHub Copilot in SSMS | Fixed an issue where the monthly limit for the chat had the incorrect date. See [SSMS 22.1 GitHub Copilot Chat monthly limit message contradiction (GHCP)](https://developercommunity.visualstudio.com/t/SSMS-221-GitHub-Copilot-Chat-monthly-li/11014467). |
| GitHub Copilot in SSMS | Model selection now persists after clearing chat or starting a new thread. See [GitHub Copilot Chat always selects Claude instead of last used Model (GHCP)](https://developercommunity.visualstudio.com/t/GitHub-Copilot-Chat-always-selects-Claud/11033548). |
| Localization | Fixed a typo within the Portuguese (Brazil) connection dialog. See [Typo in Portuguese (Brazil) localization: "Ravoritas" instead of "Favoritas"](https://developercommunity.visualstudio.com/t/Typo-in-Portuguese-Brazil-localization/11049121). |
| Localization | Fixed an issue where Object Explorer menus weren't localized. See [22.4.1 The language of the Object Explorer does not match the language of the regional settings](https://developercommunity.visualstudio.com/t/2241-The-language-of-the-Object-Explor/11062750). |
| Solution Explorer | Fixed an issue where Solution Explorer became blank after opening a file. See [Solution Explorer is blank when opening solution from git repo](https://developercommunity.visualstudio.com/t/Solution-Explorer-get-stuck/11043177). |
| SQL Agent | Fixed a localization issue where the job schedule frequency dialog was obscured. |

<a id="22.4.1"></a>

### 22.4.1

- Release number: 22.4.1
- Release date: March 18, 2026

#### What's new in 22.4.1

| Feature | Details |
| --- | --- |
| Connection Dialog | Added a new setting, **Automatically select the most recent connection**, in **Tools** > **Options** > **Connection Dialog** that controls the default behavior of the modern Connection Dialog when opened. |
| Database DevOps (preview) | Added the **Database DevOps** workload (preview), that enables you to implement, manage, and collaborate on database changes using SQL database projects and source control. See [Projects in SQL Server Management Studio](build-database-projects-by-using-sql-server-management-studio.md) and [Add support for SQL database projects](https://developercommunity.visualstudio.com/t/Add-support-for-SQL-database-projects/10864596). |
| GitHub Copilot in SSMS | GitHub Copilot in SSMS is now generally available. |
| GitHub Copilot in SSMS | Added support for user-level [custom instructions](github-copilot/custom-instructions.md). See [Copilot should support an Instructions file](https://developercommunity.visualstudio.com/t/Copilot-should-support-an-Instructions-f/10948846). |
| Object Explorer | Added the ability to group database objects by schema to the Object Explorer. To toggle the setting on and off, select the icon for Group by schema (between the Refresh and Show Policy Health icons). Set the default behavior under **Tools** > **Options** > **SQL Server Object Explorer** > **General**. See [Group objects by schema in Object Explorer](https://developercommunity.visualstudio.com/t/Group-objects-by-schema-in-Object-Explor/10874158). |
| Output Window | Introduced a new channel for SQL Management Objects (SMO) events in **View** > **Output**. |
| Query Hint Recommendation Tool | The Query Hint Recommendation Tool is now generally available. |
| Results Grid | Added Excel, JSON, Markdown, and XML as supported file formats when saving results from the Results Grid. See [Quick Export Options in SSMS Query Results](https://developercommunity.visualstudio.com/t/Quick-Export-Options-in-SSMS-Query-Resul/10853468). |
| Vector Index | Added support for creating a vector index in the New Index dialog. |
| Visual Studio | Updated to Visual Studio 18.4.1 [11612.150]. |

#### Bug fixes in 22.4.1

| Feature | Description |
| --- | --- |
| Always Encrypted | Fixed an error where Always Encrypted Key Vault authentication failed for federated identity providers because Always Encrypted used a deprecated embedded browser. See [When creating a Column Encryption Key, SSMS uses the built-in browser to authenticate the Azure Account](https://developercommunity.visualstudio.com/t/When-creating-a-Column-Encryption-Key-S/10988419). |
| Connection | Fixed the error `Unable to cast object of type 'System.DBNull' to type 'System.String' (Microsoft.SqlServer.ConnectionInfo)` when trying to connect to Dataverse. See [Error when trying to connect to Dataverse using SSMS 22.3](https://developercommunity.visualstudio.com/t/when-trying-to-connect-to-Dataverse-usin/11043701). |
| Export Data-tier Application | Fixed the error `Could not load file or assembly 'System.IO.Hashing' [...] or one of its dependencies. The system cannot find the file specified. (Azure.Storage.Blobs)` when uploading to Azure storage. See [SSMS 21/22 Error Upload BACPAC file to Azure Storage](https://techcommunity.microsoft.com/discussions/sql_server/ssms-2122-error-upload-bacpac-file-to-azure-storage/4458685). |
| Extended Events | Updated the icon in the Extended Event Session Properties dialog. See [Extend Events Session Properties dialog shows PRE icon](https://developercommunity.visualstudio.com/t/Extended-Events-Session-Properties-dialo/11052186). |
| GitHub Copilot in SSMS | Fixed an issue where use of GitHub Copilot required setting the `DOTNET_ENVIRONMENT` configured as Development in order to use GitHub Copilot in SSMS. See [GitHub Copilot chats fail with JSON-RPC error](https://developercommunity.visualstudio.com/t/GitHub-Copilot-chats-fail-with-JSON-RPC/10988926), and [SSMS 22 GitHub Copilot Chat not producing any results](https://developercommunity.visualstudio.com/t/SSMS-22-GitHub-Copilot-Chat-not-producin/11029042). |
| GitHub Copilot in SSMS | Fixed an issue where code completions tried to connect to a database that didn't exist with a `USE` statement. See [GitHub Copilot Completions may be interpreting "Use" in "User" as the USE command - accessing invalid databases](https://developercommunity.visualstudio.com/t/Github-Copilot-Completions-may-be-interp/11045214). |
| GitHub Copilot in SSMS | Fixed a bug that displayed the incorrect date when using Copilot Free. See [SSMS 22.1 GitHub Copilot Chat monthly limit message contradiction](https://developercommunity.visualstudio.com/t/SSMS-221-GitHub-Copilot-Chat-monthly-li/11014467). |
| GitHub Copilot in SSMS | Fixed the error `Incorrect syntax near 'WITHOUT_ARRAY_WRAPPER'` when using GitHub Copilot with [!INCLUDE [sssql14-md](includes/sssql14-md.md)] and earlier versions. See [SQL Management Studio 22 - Copilot error - not working at all]( https://developercommunity.visualstudio.com/t/SQL-Management-Studio-22---Copilot-error/11003748), [SSMS Copilot chat stuck at gathering references forever](https://developercommunity.visualstudio.com/t/SSMS-Copilot-chat-stuck-at-gathering-ref/11050599), and [Copilot in SSMS 22 unusable](https://developercommunity.visualstudio.com/t/Copilot-in-SSMS-22-unusable/11032195). |
| GitHub Copilot in SSMS | Improved handling of failed query executions and executions that returned no results. |
| GitHub Copilot in SSMS | Fixed the incorrect date listed when the monthly limit was reached. See [SSMS 22.1 GitHub Copilot Chat monthly limit message contradiction (GHCP)](https://developercommunity.visualstudio.com/t/SSMS-221-GitHub-Copilot-Chat-monthly-li/11014467). |
| Query Editor | Fixed an issue where the database dropdown list for the query editor didn't display all available databases. See [SSMS 22 Preview 3.0 does not show all databases](https://developercommunity.visualstudio.com/t/SSMS-22-preview-30-dows-not-show-all-da/10985325). |
| Profiler | Fixed an error in the Profiler Execution Plans that caused the execution plan to render incorrectly. See [SSMS 22 Profiler - Execution Plan](https://developercommunity.visualstudio.com/t/SSMS-22-Profiler---Execution-Plan/11000054). |
| Results Grid | Added a setting in **Tools** > **Options** > **Query Results** > **Results to Grid** that sets how JSON is displayed in text columns. See [ver 22.3: Unable to recognize JSON format of type nvarchar; shortcut links cannot be opened](https://developercommunity.microsoft.com/t/ver-223-:-Unable-to-recognize-JSON-format/11042059). |
| Results Grid | Improved handling of JSON data to preserve HTML-sensitive characters. See [JSON Viewer When Clicking Item In Grid Shows Character Replacements for Angle Brackets](https://developercommunity.visualstudio.com/t/JSON-Viewer-When-Clicking-Item-In-Grid-S/11015766). |
| Results Grid | Fixed an issue when scrolling multiple result sets where cursor focus was incorrectly applied. See [SSMS 22 Results Grid View Scrolling](https://developercommunity.visualstudio.com/t/SSMS-22---Results-Grid-View-Scrolling/11015688). |
| Run As | Fixed a bug that occurred when trying to run SSMS as a different user with multifactor authentication. See [Running SSMS as different user doesn't work with MFA](https://developercommunity.microsoft.com/t/Running-SSMS-as-different-user-doesnt-w/10933802). |
| Run As | Fixed the error `Unable to acquire authorization token` when trying to connect to Azure SQL running SSMS as a different user. See [Running SSMS21 as a different user than the one logged into Windows](https://developercommunity.visualstudio.com/t/Running-SSMS21-as-a-different-user-than-/10925952), and [SSMS 22 - Cant connect to PaaS databases after starting SSMS 22 "as a different user"](https://developercommunity.visualstudio.com/t/SSMS-22---Cant-connect-to-PaaS-databases/11012146). |
| Startup time | Improved startup time of SSMS. |
| Table Designer | Fixed an issue that caused unexpected behavior when discarding field ordering changes in Table Designer. See [Table designer caches discarded field ordering changes (Unexpected behaviour)](https://developercommunity.visualstudio.com/t/Table-designer-caches-discarded-field-or/10946105). |
| User Accounts | Fixed an issue where an invalid script was generated when updating a user account with no default schema. See [Updating a user account with no default schema generates invalid script code](https://developercommunity.visualstudio.com/t/Updating-a-user-account-with-no-default-/11032258). |

<a id="22.3.3"></a>

### 22.3.3

- Release number: 22.3.3
- Release date: March 10, 2026

#### What's new in 22.3.3

| Feature | Details |
| --- | --- |
| Visual Studio | Updated to Visual Studio 18.3.3 [11527.330]. |

<a id="22.3.2"></a>

### 22.3.2

- Release number: 22.3.2
- Release date: February 24, 2026

#### What's new in 22.3.2

| Feature | Details |
| --- | --- |
| GitHub Copilot in SSMS (Preview) | Added connection information at the beginning of a response to clearly display the server and database for which the response is generated. |
| Visual Studio | Updated to Visual Studio 18.3.2 [11520.95]. |

#### Bug fixes in 22.3.2

| Feature | Description |
| --- | --- |
| GitHub Copilot in SSMS (Preview) | Fixed an issue where a database constitution created as an extended property for the database with the name `CONSTITUTION.md` wasn't recognized automatically. See [Database constitution not honored automatically in SSMS v22.3](https://developercommunity.visualstudio.com/t/Database-constitution-not-honored-automa/11043008). |
| GitHub Copilot in SSMS (Preview) | Fixed an issue that left open connections from GitHub Copilot. See [GitHub Copilot leaves open connections on SQL Server](https://developercommunity.visualstudio.com/t/GitHub-Copilot-leaves-open-connections-o/11033490). |
| GitHub Copilot in SSMS (Preview) | Improved response handling to mitigate extensive retries. See [Copilot in SSMS 22 ate up 50% of usage credits on business account](https://developercommunity.visualstudio.com/t/Copilot-in-SSMS-22-ate-up-50-of-usage-c/11022120). |

<a id="22.3.0"></a>

### 22.3.0

- Release number: 22.3.0
- Release date: February 10, 2026

#### What's new in 22.3.0

| Feature | Details |
| --- | --- |
| Connection dialog | Improved startup performance of the modern connection dialog. |
| External Models | Added template support for external models. |
| GitHub Copilot in SSMS (Preview) | Introduced support for database instructions. See [Use database instructions with GitHub Copilot in SQL Server Management Studio](github-copilot/database-instructions.md). |
| GitHub Copilot in SSMS (Preview) | Underlying enhancements now enable chat-generated markdown content preview in SSMS. |
| GitHub Copilot in SSMS (Preview) | Underlying enhancements now enable accepting a code completion, either partially or entirely, with a single click. |
| Libraries | Updated Microsoft.Data.SqlClient to 6.1.3. |
| Libraries | Updated MSODBCSQL to 18.6.1.1. |
| Query Editor | Underlying enhancements now enable faster scrolling when holding down the <kbd>Alt</kbd> key. Use the **Fast scroll multiplier** setting in **Tools** > **Options** > **Text Editor** > **Advanced** > **Touchpad and mouse wheel scrolling sensitivity** to adjust the scroll speed. |
| Query Editor | Underlying enhancements now enable syntactic line compression to allow lines without letters or numbers to compress by 25%. Enable this feature in **Tools** > **Options** > **Text Editor** > **Advanced** by checking both **Compress blank lines** and **Compress lines that do not have any alphanumeric characters**. |
| Visual Studio | Updated to Visual Studio 18.3 [11506.43]. |

#### Bug fixes in 22.3.0

| Feature | Description |
| --- | --- |
| Analysis Services | Fixed the error `Could not load file or assembly 'Microsoft.VisualStudio.Data.Framework, Version=18.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a' or one of its dependencies. The system cannot find the file specified.` when trying to change the connection string for an Analysis Services database. See [Can't change "Connection String" for Analysis Services Database](https://developercommunity.visualstudio.com/t/Cant-change-Connection-String-for-Ana/11000063). |
| Analysis Services | Fixed the error `Object reference not set to an instance of an object` when trying to browse a multi-dimensional cube. |
| Arm64 | Added support for Profiler and Database Tuning Advisor (DTA) on Arm64 devices. See [SQL Server Profiler 22 does not open on ARM](https://developercommunity.visualstudio.com/t/SQL-Server-Profiler-22-does-not-open-on-/11006644). Both Profiler and DTA run as 32-bit applications. |
| Azure Authentication | Fixed an issue where errors could occur when signing in to an account or selecting placeholder values in dialogs using Azure authentication. |
| Connection dialog | Updated the modern connection dialog to ensure advanced properties are carried to subsequent connections, for example, when opening a query editor from an existing connection in Object Explorer. |
| Dataverse | Fixed an issue where expanding the list of columns for a table was blank for a Dynamics Dataverse database. See [When connected to Dynamics dataverse in SSMS 22, expanding the list of columns in a table shows nothing](https://developercommunity.visualstudio.com/t/When-connected-to-Dynamics-dataverse-in-/11012102). |
| GitHub Copilot | Reduced frequency of schema cache updates to optimize performance for code completions. |
| Maintenance Plans | Added the ability to create maintenance plans in [!INCLUDE [sssql25-md](includes/sssql25-md.md)] with Strict Encryption enforced for the instance. |
| Query Editor | Fixed an issue where the editor showed an error notification when no error existed. See [1 Error, Click to navigate to the error list](https://developercommunity.visualstudio.com/t/1-Error-Click-to-navigate-to-the-error-/10855667). |
| Query Editor | Updated the behavior of the Query Editor to not prompt to save a file when closing if the contents were changed and then reverted. See ["Query Execution -> SQL Server -> General -> Prompt to save unsaved T-SQL query windows on close" Edge Case](https://developercommunity.visualstudio.com/t/Query-Execution---SQL-Server---Genera/10958824). |
| Query Store Reports | Fixed an issue where Query Store data appeared under the incorrect time range. See [Query Store viewer in SSMS 21 is reporting data with incorrect time offset when using local time](https://developercommunity.visualstudio.com/t/Query-Store-viewer-in-SSMS-21-is-reporti/10941754). |
| Query Store Reports | Fixed an issue where query text was truncated in the execution plan for a query. See [In the SSMS 22 query store, the query display is cut off](https://developercommunity.visualstudio.com/t/In-the-SSMS-22-query-store-the-query-di/11002498). |
| Replication | Clarified the **Interval** option for the Publication Properties dialog. See [SSMS 21.3.7 - Replication Publication Properties - incorrect and misleading labels](https://developercommunity.visualstudio.com/t/SSMS-2137---Replication-Publication-Pr/10928637). |
| Results Grid | Fixed an issue where large JSON text was split across multiple rows in the results grid. See [SSMS 22 Preview - Large JSON Output Split Across Multiple Rows](https://developercommunity.visualstudio.com/t/SSMS-22-Preview-%E2%80%93-Large-JSON-Output-Spli/10991392) and [The viewer's results table using "JSON PATH" sometimes does not show a row with valid JSON; instead, it shows several rows with truncated data](https://developercommunity.visualstudio.com/t/The-viewers-results-table-using-JSON-P/11000557). |
| Results Pane | Restored the ability to use <kbd>Ctrl</kbd>+<kbd>R</kbd> to hide or restore the results pane when viewing an execution plan. See [SSMS 22: CTRL+R Shortcut Doesn't Work From Execution Plan Tab](https://developercommunity.visualstudio.com/t/SSMS-22:-CTRLR-Shortcut-Doesnt-Work-Fr/11007268). |
| Spatial results | Fixed the error `One of the identified items was an invalid format` when viewing spatial results. See [Spatial results tab returns invalid format error when viewing features that pass .isValidDetailed() test](https://developercommunity.visualstudio.com/t/Spatial-results-tab-returns-invalid-form/10848203). |

<a id="22.2.1"></a>

### 22.2.1

- Release number: 22.2.1
- Release date: January 21, 2026

#### What's new in 22.2.1

| Feature | Details |
| --- | --- |
| GitHub Copilot in SSMS (Preview) | Added support for code completions and next edit suggestions (NES) in the query editor. |
| Libraries | Updated Server Management Objects (SMO) to version 17.100.91. |
| Visual Studio | Updated to Visual Studio 18.2 [11415.280]. |

#### Bug fixes in 22.2.1

| Feature | Description |
| --- | --- |
| Activity Monitor | Fixed an issue where query text wasn't available in Activity Monitor. See [Session details missing query information in Activity monitor, SSMS 22.0.0 Preview 3.0](https://developercommunity.visualstudio.com/t/Session-details-missing-query-informatio/10992835). |
| Database Diagrams | Fixed a crash in the database designer that occurred when a relationship was selected. |
| Database Diagrams | Fixed an inability to edit database diagrams that were created in an earlier version of SSMS. See [Database Diagram cannot be modified](https://developercommunity.visualstudio.com/t/Database-Diagram-cannot-be-modified/10894990). |
| Migration Assistant | Fixed an issue where selecting **Previous** from the Summary window navigated to the incorrect page when both **Compatibility issues** and **SQL Server feature parity** were selected. See [SQL Server 2022 UI Issue while doing sql assessment from 2008 to 2025](https://developercommunity.visualstudio.com/t/SQL-Server-2022-UI-Issue--while-doing-sq/11014004). |
| Object Explorer | Fixed an error generated when scripting a `CREATE OR ALTER` for a view in SQL On Demand provided via Synapse Analytics. See [Generate Scripttext for CREATE OR ALTER view produces error](https://developercommunity.visualstudio.com/t/Generate-Scripttext-for-CREATE-OR-ALTER-/11004800). |
| Object Explorer Details | Fixed the error "Arithmetic operation resulted in an overflow" when navigating within Object Explorer Details with a specific three monitor configuration. See [Error editing table in object explorer details](https://developercommunity.visualstudio.com/t/Error-editing-table-in-object-explorer-d/10939472). |
| Toolbar | Fixed an issue where customizing the width of the Available Database dropdown list wasn't respected. See [SSMS.22.Preview : Toolbar->SQLEditor->AvailableDatabase customization](https://developercommunity.visualstudio.com/t/SSMS22Preview-:-Toolbar-SQLEditor-Av/10987121). |

<a id="22.1.0"></a>

### 22.1.0

- Release number: 22.1.0
- Release date: December 9, 2025

#### What's new in 22.1.0

| Feature | Details |
| --- | --- |
| GitHub Copilot in SSMS (Preview) | Introduced the GitHub Copilot Walkthrough, available from the Copilot badge. |
| GitHub Copilot in SSMS (Preview) | Added right-click menu support for Document, Explain, Fix, and Optimize code assistance. |
| GitHub Copilot in SSMS (Preview) | Improved response time after submitting the first prompt for a thread. |
| GitHub Copilot in SSMS (Preview) | Introduced Bring your own model (BYOM). |
| GitHub Copilot in SSMS (Preview) | Updated the default model to be Claude 4.5 for paid subscriptions. |
| Visual Studio | Updated to Visual Studio 18.1 [11304.174]. |

#### Bug fixes in 22.1.0

| Feature | Description |
| --- | --- |
| Accessibility | Fixed an issue in Profiler that restored keyboard focus to the proper element when the Profiler window was reactivated. |
| Always Encrypted | Fixed a bug on the **New Column Master Key** page of the Always Encrypted Wizard that displayed the wrong name in the key vault dropdown list. See [New Column Master Key Dialog doesn't show AKV names](https://developercommunity.visualstudio.com/t/New-Column-Master-Key-Dialog-doesnt-sho/10990450). |
| Edit data | Fixed a crash that occurred when editing data for a table with a hierarchyid data type. See [Crash when data-editing Table with a hierarchyid column containing brackets ( ) in the name](https://developercommunity.visualstudio.com/t/Crash-when-data-editing-Table-with-a-hie/10978934). |
| GitHub Copilot in SSMS (Preview) | Reintroduced the `/optimize` code assistance command. |
| GitHub Copilot in SSMS (Preview) | Fixed the issue where Copilot displayed `Run ValidateGeneratedTQL` repeatedly and didn't answer, or answered incorrectly. See [SSMS v22 Copilot taking minutes to respond, generating inaccurate results](https://developercommunity.visualstudio.com/t/SSMS-v22-Copilot-taking-minutes-to-respo/11006503). |
| GitHub Copilot in SSMS (Preview) | Fixed the error `An exception was encountered while constructing the content of this frame`. See [Copilot Chat not working. Exception thrown](https://developercommunity.visualstudio.com/t/Copilot-Chat-not-working-Exception-thro/11007777). |
| GitHub Copilot in SSMS (Preview) | Updated the query to identify blocking to account for sleeping sessions. |
| Profiler | Removed CTP from the [!INCLUDE [sssql25-md](includes/sssql25-md.md)] entry in the **Trace provider type**. |
| Query Hint Recommendation Tool (Preview) | Fixed an issue that inserted a query hint after an existing semicolon instead of before it. |

<a id="22.0.0"></a>

### 22.0.0

- Release number: 22.0.0
- Release date: November 11, 2025

#### What's new in 22.0.0

| Feature | Details |
| --- | --- |
| Always Encrypted | Added support for sovereign cloud solutions Bleu and Delos. |
| Arm64 Support | Added initial Windows Arm64 support for core SSMS 22 scenarios, including connecting and querying. See **Known Issues** for a list of scenarios that are still unsupported. |
| Connection dialog | Added Fabric browsing to the Browse tab. |
| Connection Dialog | The modern dialog is the default connection dialog. |
| Connection Dialog | Added a **Reset** button to clear the fields in the **Connection Properties** section. |
| Database Tuning Advisor (DTA) | Improved DTA functionality including better tuning coverage to queries with temp tables, table variables, triggers, improved index tuning quality, and general scalability and concurrency. |
| Edit Data | Added support for **vector** data type to Edit Data. |
| Execution Plans | Added the ability to open an execution plan in a new tab. When viewing an Execution Plan, right-click to bring up the menu and select **Show Execution Plan in New Tab.** See [SSMS Right Click To Open Execution Plans In A New Tab](https://feedback.azure.com/d365community/idea/8c1f1930-35cc-ee11-92bc-6045bd83e1af). |
| GitHub Copilot in SSMS (Preview) | Added [GitHub Copilot in SQL Server Management Studio](github-copilot/get-started.md), available from the **AI Assistance** workload in the Visual Studio Installer. |
| GitHub Copilot in SSMS (Preview) | Added support for model selection within chat. |
| GitHub Copilot in SSMS (Preview) | Improved responses for [!INCLUDE [sssql25-md](includes/sssql25-md.md)] features. |
| GitHub Copilot in SSMS (Preview) | Introduced support for the SSMS responder when using **Ask Copilot** within **Feature Search**. |
| Indexes | Added options to create vector and JSON indexes. Right-click **Indexes** > **New Index** > **JSON Index...** or **Vector Index...** |
| IntelliSense | Added support for `CURRENT_TIMEZONE_ID` syntax. See [SSMS 21 does not recognize CURRENT_TIMEZONE_ID function](https://developercommunity.microsoft.com/t/SSMS-21-does-not-recognize-CURRENT_TIMEZ/10879862). |
| IntelliSense | Added support for ANSI concatenation using the `||=` operator. |
| IntelliSense | Added support for `AI_GENERATE_EMBEDDINGS` syntax. |
| IntelliSense | Added support for regular expression functions `REGEXP_MATCHES` and `REGEXP_SPLIT_TO_TABLE`. |
| IntelliSense | Added IntelliSense support for `VECTOR_SEARCH`, `CREATE VECTOR INDEX`, `AUTOSEEDING_SYSTEM_DATABASES`, `REUSE_SYSTEM_DATABASES`, and `CREATE JSON INDEX`. |
| JSON Viewer | Added the ability to view JSON data from the results grid. See [JSON column view like in Azure Data Studio](https://developercommunity.microsoft.com/t/JSON-column-view-like-in-azure-data-stud/10881763). |
| Libraries | Updated Server Management Objects (SMO) to version 17.100.73. |
| Libraries | Updated DacFx to version 170.0.97. |
| Linked Server Wizard | Introduced a streamlined creation wizard for linked servers, including new encryption model options. |
| Managed Instance Link | Updated the authentication control to align with the one used elsewhere in SSMS. |
| Object Explorer | Introduced display information for dimension and base type parameters for **vector** data types in Object Explorer. |
| Query Editor | Added information section to the Rename Tabs dialog to provide information about said functionality. |
| Query Hint Recommendation Tool (Preview) | Added the [Query Hint Recommendation tool](query-hint-tool/hint-tool-overview.md) component under **Individual Components** > **Code Tools** in the Visual Studio Installer. |
| Query Plans | Added support for JSON and vector index operations. |
| Query Store | Improved Find Query and Run Query buttons in the Tracked Queries report. |
| Results Grid | Introduced Zoom support for grid results. See [Zoom the results area independently](https://developercommunity.visualstudio.com/t/Zoom-the-results-area-independently/10860281). |
| Scripting | Added scripting support for tables with **vector** columns. |
| Snippets | Added numerous new snippet files, including snippets for creating various index types, creating and altering external models for AI embeddings, and managing security and schema objects. |
| SQL Server Integration Services (SSIS) | Reinstated SQL Server Integration Services (SSIS) capabilities, including SSISDB catalog management, automated execution of SSIS packages, and the Import Export Wizard. |
| Startup commands | Removed `-G` and `-E` options (replaced by `-A`). |
| Table Designer | Added support for **vector** data type to Table Designer. |
| Themes | Introduced new themes and removed the Blue (SSMS) theme. |
| Theming | Expanded dark theme support to include the Connect to Azure Storage dialog, and the Registered Servers Export, Import, and Move Registered Server dialogs. |
| Visual Studio | Updated to Visual Studio 18.0 [11205.157]. |

#### Bug fixes in 22.0.0

| Feature | Description |
| --- | --- |
| Activity Monitor | Fixed various context menu issues for **Recent Expensive Queries** and **Active Expensive Queries**. See [Activity Monitor Failed to retrieve Execution Plan data](https://developercommunity.visualstudio.com/t/Activity-Monitor-Failed-to-retrieve-Exec/10983180). |
| Analysis Services | Fixed the error `Object reference not set to an instance of an object. (Microsoft.VisualStudio.Design)` when browsing OLAP cubes. See [SSMS 21 Error browsing OLAP cubes](https://developercommunity.visualstudio.com/t/SSMS-21-Error-browsing-OLAP-cubes/10915226). |
| Analysis Services | Fixed the error `Could not load file or assembly 'Microsoft.Data.ConnectionUI.Dialog, Version=17.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a' or one of its dependencies. The system cannot find the file specified.` See [Browse MDM models generates an error](https://developercommunity.visualstudio.com/t/Browse-MDM-models-generates-an-error/10920140). |
| Authentication | Introduced a new menu option in **Help** > **Clear Entra ID Token Cache** to fix an issue that prevented users recently added to a Microsoft Entra ID group from being able to sign in. See [Unable to login when recently been added to an EntraID group](https://developercommunity.microsoft.com/t/Unable-to-login-when-recently-been-added/10946664). |
| Available Databases | Fixed an issue that generated the error `Parse error at line: 1, column: 5: Incorrect syntax near 'NOEXEC'.` when switching between a SQL database and a Data Warehouse on the same server. See [Issue switching between DW and SQL database in SSMS21](https://developercommunity.visualstudio.com/t/-Issue-switching-between-DW-and-SQL-data/10972386). |
| Connection Dialog | Fixed an issue where the **Application Name** field in **Advanced Properties** wasn't being inherited. See [New Query from Object Explorer Does Not Inherit App Name from Highlighted Database](https://developercommunity.visualstudio.com/t/New-Query-from-Object-Explorer-Does-Not-/10977858). |
| Database Properties | Fixed an issue that blocked the ability to change compatibility level for users with `ALTER` permissions. See [Database compatibility level drop down disabled but query works](https://developercommunity.visualstudio.com/t/Database-compatibility-level--drop-down-/10927466). |
| Database Properties | Fixed validation for `MAXDOP` and `LEDGER_DIGEST_STORAGE_ENDPOINT` in the Database Scoped Configurations tab. |
| Find/Replace | Restored the ability to use <kbd>Ctrl</kbd>+<kbd>C</kbd> in the Find/Replace dialog after opening a saved `.sql` file. See [Copy (Ctrl+C) does not work in Find/Replace dialog](https://developercommunity.visualstudio.com/t/Copy-CtrlC-does-not-work-in-FindRepl/10909707). |
| General UI | Fixed an issue where selected dialogs appeared behind the main windows when opened. |
| General UI | Fixed an error that occurred when using <kbd>Ctrl</kbd>+<kbd>C</kbd> in the Quick Find dialog (<kbd>Ctrl</kbd>+<kbd>F</kbd>). The error message is `Unsaved documents cannot be cut or copied to the clipboard from the Miscellaneous Files project. You must save the unsaved documents before cutting or copying them.` |
| Generate Scripts Wizard | Fixed an `Object reference not set to an instance of an object` error thrown when trying to select options on the **Set Scripting Option** menu. See [Advance option on generate script button click throwing error in SSMS 2022 Preview 3](https://developercommunity.visualstudio.com/t/Advance-option-on-generate-script-button/10984224). |
| GitHub Copilot in SSMS (Preview) | Updated Copilot Badge **Learn More** menus to reference SSMS documentation. |
| GitHub Copilot in SSMS (Preview) | Fixed an unexpected hang in the chat window or SSMS. See [SSMS 22 Preview hangs at Modern Connection Dialog after installing GitHub Copilot](https://developercommunity.visualstudio.com/t/SSMS-22-Preview-hangs-at-Modern-Connecti/10984949). |
| GitHub Copilot in SSMS (Preview) | Fixed a bug where Copilot generated broken queries where whitespace was incorrectly ignored. |
| GitHub Copilot in SSMS (Preview) | Updated the unsaved query editor name to match what displayed on the editor tab. |
| GitHub Copilot in SSMS (Preview) | Fixed an invalid file name error when selecting **Add to new file** for a query in the chat window. |
| GitHub Copilot in SSMS (Preview) | Fixed an issue with an empty chat window that hung. See [SSMS 22 Preview hangs at Modern Connection Dialog after installing GitHub Copilot](https://developercommunity.visualstudio.com/t/SSMS-22-Preview-hangs-at-Modern-Connecti/10984949). |
| GitHub Copilot in SSMS (Preview) | Improved task execution reliability. |
| Object Explorer | Fixed an error that occurred when dragging table objects from the Object Explorer to the Query Editor. |
| Object Explorer | Fixed an issue that prevented direct scroll bar navigation from working properly. See [Direct scroll bar navigation via Shift-click does not work for Object Explorer and Results Grid](https://developercommunity.visualstudio.com/t/DirectscrollbarnavigationviaShift-clickdoesnotworkforObjectExplorerandResultsgrid/10936054). |
| PowerShell | Fixed a bug that generated an error when attempting to start PowerShell from the Object Explorer context menu. |
| Query Editor | Fixed an issue where the "Include column headers" option wasn't properly applied in new query windows. See [Copying query results does not include headers, even when the "Include column headers" option is enabled](https://developercommunity.visualstudio.com/t/Copying-query-results-does-not-include-h/10969136). |
| Query Editor | Fixed an issue that prevented scrolling of the query editor pane when the results pane was in focus. See [Query window pane does not mouse wheel scroll up if results window pane is selected](https://developercommunity.visualstudio.com/t/Query-window-pane-does-not-mouse-wheel-s/10851382). |
| Query Store | Fixed the incorrect sizing of the Configure Regressed Queries dialog. See ["Configure regressed queries" dialog goes off the screen vertically on 1920x1080 monitor](https://developercommunity.visualstudio.com/t/Confgure-regressed-queries-dialog-goes/10929863). |
| Reports | Fixed a bug that caused an arithmetic overflow error in the Object Execution Statistics and Batch Execution Statistics reports when execution_count exceeded the **int** data type limit. |
| Results Grid | Fixed an issue that prevented direct scroll bar navigation from working properly. See [Direct scroll bar navigation via Shift-click does not work for Object Explorer and Results Grid](https://developercommunity.visualstudio.com/t/DirectscrollbarnavigationviaShift-clickdoesnotworkforObjectExplorerandResultsgrid/10936054). |
| Solution Explorer | Fixed an error that occurred when opening a folder that you previously closed but had files that were open. See [SSMS 21 Preview - error while opening a folder in Windows 11](https://developercommunity.visualstudio.com/t/SSMS-21-Preview---error-while-opening-a-/10855845). |
| Status Bar | Fixed an issue that caused color contrast issues when selecting certain colors. See [Query Summary Row, Text Illegible, Accessibility Issue](https://developercommunity.visualstudio.com/t/Query-Summary-Row-Text-Illegible-Acces/10958981). |
| Status Bar | Reinstated line and column numbers in the status bar. See [In SSMS21 I can't find column number after clicking cell in grid results](https://developercommunity.visualstudio.com/t/In-SSMS21-I-cant-find-column-number-aft/10928369). |
| T-SQL Language Settings | Fixed a bug that caused some T-SQL language settings to persist between SSMS sessions. |

## Known issues

For more information, see [Known issues in SQL Server Management Studio](known-issues.md).

[!INCLUDE [support](includes/support.md)]

## Related content

- [Install SQL Server Management Studio](install/install.md)
- [SQL Server Management Studio 21 FAQ](faq.yml)
- [Visual Studio 2022 release notes](/visualstudio/releases/2022/release-notes)
