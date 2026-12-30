# Oracle DBA Zero to Hero (Oracle 19c)

A free, hands-on Oracle Database Administration course in 21 modules. Each module is a written lesson with concepts, tables, commands, sample output, hands-on labs, a cheat sheet, common errors and a short quiz.

Oracle 19c is the primary version. Differences in 11g and 12c are flagged where they matter.

## Who is this for?

- Beginners who want to become Oracle DBAs.
- System, support and cloud engineers who need to work with Oracle databases.
- DBAs preparing for interviews or the Oracle certification path.

## Prerequisites

- Basic Linux command line.
- A laptop with 16 GB RAM or more to run two VirtualBox VMs (module 02 shows how).
- Oracle software downloads from Oracle's website with a free Oracle account.

## Course modules

| # | Module | What you learn | Labs |
|---|---|---|---|
| 01 | [Database Architecture](modules/01_Database_Architecture/README.md) | Instance, database, processes, files, connectivity and deployment types | 13 |
| 02 | [Lab Setup and Installation](modules/02_Lab_Setup_and_Installation/README.md) | Linux, virtual lab, Oracle home, grid home, database creation and silent installs | 14 |
| 03 | [Instance, Memory and Files](modules/03_Instance_Memory_and_Files/README.md) | SGA, PGA, background processes and the files that make a database | 13 |
| 04 | [Tablespaces and Storage](modules/04_Tablespaces_and_Storage/README.md) | Blocks, extents, segments, tablespaces, datafiles, bigfile, OMF and space problems | 13 |
| 05 | [Startup, Shutdown and Parameters](modules/05_Startup_Shutdown_and_Parameters/README.md) | Startup stages, shutdown modes, srvctl, dynamic views and parameter management | 13 |
| 06 | [Oracle ASM](modules/06_ASM_Automatic_Storage_Management/README.md) | ASM architecture, disk groups, redundancy, ACFS and troubleshooting | 16 |
| 07 | [Oracle Net Services](modules/07_Oracle_Net_Services/README.md) | Listener, tnsnames.ora, sqlnet.ora, service registration and connection troubleshooting | 12 |
| 08 | [Users and Security](modules/08_Users_and_Security/README.md) | Users, schemas, privileges, roles, profiles, quotas and administrative accounts | 12 |
| 09 | [Multitenant Architecture](modules/09_Multitenant/README.md) | CDB and PDB architecture, connections, creation, cloning, plug and unplug, users and services | 14 |
| 10 | [RMAN Backup](modules/10_RMAN_Backup/README.md) | Strategy, cold and hot backups, RMAN architecture and configuration, incrementals, catalog and housekeeping | 10 |
| 11 | [RMAN Restore and Recover](modules/11_RMAN_Restore_and_Recover/README.md) | Failures, restore, complete and point-in-time recovery, incarnations, table recovery and duplicate | 14 |
| 12 | [Oracle Patching](modules/12_Patching/README.md) | Release Updates, OPatch, opatchauto, datapatch, rollback and the patching process | 12 |
| 13 | [Database Upgrade to 19c](modules/13_Database_Upgrade/README.md) | Upgrade paths, preupgrade checks, manual upgrade, DBUA, AutoUpgrade and post-upgrade tasks | 12 |
| 14 | [Data Guard and Standby Databases](modules/14_Data_Guard/README.md) | Architecture, redo transport and apply, building a physical standby, switchover, failover and day-2 operations | 14 |
| 15 | [Shell Scripting and Monitoring Automation](modules/15_Shell_Scripting_and_Monitoring/README.md) | Bash basics, cron, database, listener and space monitoring, alert log checks and backup scheduling | 12 |
| 16 | [Data Pump, SQL*Loader and External Tables](modules/16_Data_Pump_and_Loaders/README.md) | Logical export and import, loading flat files and querying files from SQL | 13 |
| 17 | [Oracle 12c and 19c New Features](modules/17_New_Features_12c_19c/README.md) | What changed for the DBA, with commands, licence notes and version limits | 12 |
| 18 | [Performance Basics, Locks and OS Analysis](modules/18_Performance_Basics_and_Locks/README.md) | Find out whether the problem is a lock, the server, or the SQL, then fix it | 12 |
| 19 | [AWR, ASH and ADDM Analysis](modules/19_AWR_and_ASH_Analysis/README.md) | Capture, generate and read the reports that explain what the database spent its time on | 12 |
| 20 | [SQL Tuning: Statistics, Plans, Advisor, Profiles and Trace](modules/20_SQL_Tuning/README.md) | From a slow statement to a measured fix | 12 |
| 21 | [Career, Resume, Certification and Interview Preparation](modules/21_Career_and_Interview_Prep/README.md) | Present your skills honestly, choose a certification path and answer DBA interview questions correctly | 12 |

## Learning path

1. **Foundations (01 to 05):** architecture, lab setup and installation, memory and files, storage, startup and parameters.
2. **Storage and networking (06 to 08):** ASM, Oracle Net, users and security.
3. **Multitenant and protection (09 to 11):** CDB and PDB, RMAN backup, RMAN restore and recovery.
4. **Lifecycle (12 to 14):** patching, upgrade, Data Guard.
5. **Operations and tuning (15 to 20):** shell scripting and monitoring, Data Pump, new features, performance, AWR and ASH, SQL tuning.
6. **Career (21):** resume, interview questions and certification path.

## How to use this course

1. Build the two lab servers in module 02.
2. Read each module's concepts, then run its labs and compare with the sample output.
3. Try the Predict, Observe and Try-it questions before you open the answers.
4. Finish with the quiz and the cheat sheet.

Sample output is labelled either "Sample output" (taken from a lab run) or "Illustrative output" (not captured from a live run). Your names and numbers will differ. Placeholders such as `<password>` replace credentials. Use your own values and never reuse example passwords.

## Contributing

Corrections and improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Author

Created by Mallikarjun. Add your links here.

## License

[Creative Commons Attribution-NonCommercial-ShareAlike 4.0](LICENSE.md).

## Disclaimer

Independent training material, not affiliated with or endorsed by Oracle. Oracle, Oracle Database, ASM and Data Guard are trademarks of Oracle and its affiliates. Verify commands against the documentation for your release and test on a non-production system.
