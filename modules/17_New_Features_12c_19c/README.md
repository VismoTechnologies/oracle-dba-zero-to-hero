# Module 17: Oracle 12c and 19c New Features

> What changed for the DBA, with commands, licence notes and version limits

## What you will learn

**12c features**

- Online datafile move
- RMAN table-level recovery
- Full caching, In-Memory, temp undo, DDL logging

**19c features**

- AutoUpgrade
- ADG DML redirection
- Flashback standby, restore point propagation

**Judgement**

- Which features need a licence or Exadata
- Which are safe in production
- What the lab notes got wrong

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is 19c. Features are tagged by the release that introduced them. Several 19c features are limited to Exadata and cloud services. Hidden parameters are not supported unless Oracle Support advises.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Where the features are documented

| Release | Source | Use |
|---|---|---|
| 12.1 | Oracle 12.1 New Features Guide, chapter for 12.1.0.2 | Release notes |
| 12.2 | Oracle 12.2 New Features Guide | Release notes |
| 19c | Oracle 19c New Features Guide | Release notes |
| the lab notes | 12c_New_Features.txt, 19c_New-Features.txt, table recovery document | Commands and outputs |

> **Warning:** The outputs in these reference notes come from other test systems (dates 2016 and 2019). They are not labelled 'observed in the lab'; they are 'reference notes'.

### Feature map

| 12c list | 19c list |
|---|---|
| CDB and PDB (module 09) | Automatic Indexing |
| Full Database Caching | Real-Time Statistics |
| In-Memory Column Store | Active Data Guard DML Redirection |
| Rapid Home Provisioning | Automatic Resolution of SQL Plan Regressions |
| Online Data file Movement | Finer granularity Supplemental Logging |
| DDL Logging | Dry-Run Validation of Clusterware Upgrade |
| Temporary UNDO | AutoUpgrade |
| RMAN Table level Recovery | Flashback Standby when Primary is flashed back |
| PGA limit, Switchover verify, Flex Cluster, MGMT database (named only) | Propagate Restore Points from Primary to Standby |

> **Note:** The last four 12c items have no notes; added here from the 12c guide.

### Online datafile move (12.1)

| Question | Answer |
|---|---|
| Move a datafile | ALTER DATABASE MOVE DATAFILE 'old' TO 'new'; |
| Rename only | Move within the same directory with a new name |
| Move and rename | Give a new path and a new name |
| Between ASM groups | '+DATA/...' TO '+DATAC/...' |
| 11g | Offline: OFFLINE, copy, RENAME, RECOVER, ONLINE |
| 12c and later | Online; users keep working |

> **Note:** 'move', 'rename' and 'move and rename' for file systems and ASM.

### Move a datafile online

*Reference notes*

```sql
SQL> ALTER DATABASE MOVE DATAFILE '/u01/app/oracle/oradata/DEVDB/datafile/o1_mf_undotbs1_k6gwd6x4_.dbf' TO '/tmp/undo01.dbf';
SQL> ALTER DATABASE MOVE DATAFILE '+DATA/DEVDB/datafile/o1_mf_undotbs1_k6gwd6x4_.dbf' TO '+DATAC/DEVDB/undo01.dbf';
SQL> ALTER DATABASE MOVE DATAFILE 'old' TO 'new' KEEP;   -- keep the old file
SQL> ALTER DATABASE MOVE DATAFILE 'old' TO 'new' REUSE;   -- overwrite an existing target
```

> **Note:** By default the old file is deleted after a successful copy; KEEP retains it.

> **Warning:** /tmp is used in the example; never place real datafiles in /tmp.

> **Tip:** Check progress in v$session_longops and verify with v$datafile after the move.

### Full Database Caching (12.1.0.2)

| Item | Detail |
|---|---|
| Purpose | Cache the entire database in the buffer cache, skipping some direct-path reads |
| Check | SELECT force_full_db_caching FROM v$database; |
| Enable | STARTUP MOUNT; ALTER DATABASE FORCE FULL DATABASE CACHING; ALTER DATABASE OPEN; |
| Disable | ALTER DATABASE NO FORCE FULL DATABASE CACHING; |
| Requirement | Buffer cache larger than the database; set it only when it fits |

> **Deep dive:** 2 and later also pick this up in default caching mode when the cache is large enough.

### In-Memory Column Store (12.1.0.2)

*Reference notes*

```sql
SQL> ALTER SYSTEM SET SGA_TARGET=3G SCOPE=SPFILE;
SQL> ALTER SYSTEM SET INMEMORY_SIZE=2G SCOPE=SPFILE;
SQL> SHUTDOWN IMMEDIATE
SQL> STARTUP
Total System Global Area 3221225472 bytes
In-Memory Area 2147483648 bytes
SQL> ALTER TABLE sales INMEMORY;
SQL> select segment_name, populate_status from v$im_segments;
```

> **Note:** Reference output shows the In-Memory Area of 2 GB inside a 3 GB SGA.

> **Warning:** Database In-Memory is a separately licensed option. Do not enable it on a customer system without a licence.

> **Note:** INMEMORY_SIZE minimum is 100 MB; the area is carved from the SGA.

### Rapid Home Provisioning (12.2)

| Task | Command (reference notes) |
|---|---|
| Grid Infrastructure working copy | rhpctl add workingcopy -workingcopy GI122 -image GI_HOME_12201 -responsefile <rsp> -root |
| Database home | rhpctl add workingcopy -image db12201 -path <path> -client <client> -oraclebase <base> -workingcopy db122 |
| Create a RAC database | rhpctl add database -workingcopy db122 -dbname db -dbtype RAC |
| Upgrade GI | rhpctl upgrade gihome -sourcewc GI11204 -destwc GI122 |

> **Warning:** Renamed Fleet Patching and Provisioning (FPP) from 19c. Needs a central RHP server and a gold image catalog. Notes have commands only.

### DDL logging (12.1)

| Item | Detail |
|---|---|
| Parameter | ENABLE_DDL_LOGGING (default FALSE, dynamic) |
| Enable | ALTER SYSTEM SET ENABLE_DDL_LOGGING=TRUE; |
| Where | Alert log and a DDL log in the ADR trace area (log.xml under the ddl folder) |
| Logged | CREATE, ALTER, DROP of tables, indexes, users, etc. |
| Use | Who dropped the object, and when |

> **Warning:** The notes show ALTER SYSTEM SET ENABLE_DDL_LOGGING=FASLE as 'System altered'. A misspelt boolean is rejected by Oracle, so this was mistyped when the notes were written. Use FALSE.

### Temporary undo (12.1)

| Item | Detail |
|---|---|
| Purpose | Keep undo for global temporary tables in the TEMP tablespace, reducing redo and undo-tablespace load |
| Session | ALTER SESSION SET TEMP_UNDO_ENABLED = TRUE; |
| System | ALTER SYSTEM SET TEMP_UNDO_ENABLED = TRUE; |
| Required | COMPATIBLE 12.0 or higher; a session must set it before its first DML on a temporary table |
| Useful on | Active Data Guard standbys (DML on GTTs) |

### RMAN table recovery (12.1)

| Item | Detail |
|---|---|
| Command | RECOVER TABLE schema.table UNTIL ... AUXILIARY DESTINATION '...' REMAP TABLE ...; |
| Needs | ARCHIVELOG mode, a backup that includes the table's tablespace, archived logs to the target time |
| How | RMAN builds an auxiliary instance, restores needed files, exports the table with Data Pump, imports it |
| Options | REMAP TABLE, REMAP TABLESPACE, DUMP FILE, NOTABLEIMPORT, OF PLUGGABLE DATABASE |
| Time point | UNTIL TIME, UNTIL SCN or UNTIL SEQUENCE |

> **Note:** From the 12C-New_Feature_Tables_Restore_Using_RMAN_Backup document and notes. 'AUXILARY' is a typo in the notes; the keyword is AUXILIARY.

### RMAN table recovery example

*Reference notes, 12.1.0.2*

```bash
RMAN> run {
RMAN>  recover table example.test_restore of pluggable database PDB2
RMAN>  until time "to_date('12-01-2016 17:16:00','mm/dd/yyyy hh24:mi:ss')"
RMAN>  auxiliary destination '/tmp/recover'
RMAN>  remap table example.test_restore:test_restore_new;
RMAN> }
Starting recover at ...
creating automatic instance, with SID='xxxx'
Import completed
```

> **Note:** The reference document drops a table, then recovers it to a new name from a backup plus archived logs.

> **Warning:** You cannot recover a table that was never backed up, even if its changes are still in archived logs.

> **Tip:** Keep enough disk space in the auxiliary destination; the temporary instance restores SYSTEM, SYSAUX and UNDO too.

### PGA limit and switchover verify (12.1)

| Feature | Detail |
|---|---|
| PGA_AGGREGATE_LIMIT | A hard limit on total PGA; Oracle aborts the largest sessions on breach (ORA-04036) |
| Default | Greater of 2 GB, 200% of PGA_AGGREGATE_TARGET, or 3 MB per process |
| Switchover verify | ALTER DATABASE SWITCHOVER TO standby_name VERIFY; checks readiness without switching |
| Broker alternative | VALIDATE DATABASE and VALIDATE STATIC CONNECT IDENTIFIER (module 14) |

### Flex Cluster and Management Database (named only)

| Item | Detail |
|---|---|
| Flex Cluster (12.1) | Hub nodes and leaf nodes in one cluster; leaf nodes need no shared storage |
| Flex ASM (12.1) | Fewer ASM instances than database nodes; remote ASM access |
| Management Database (GIMR, 12.1.0.2) | Stores cluster health and diagnostics data; mandatory from 12.2 |
| 19c | Flex Cluster desupported for new installs; Standard cluster is the default |

### Automatic Indexing (19c)

| Item | Detail |
|---|---|
| What | Creates, validates and drops indexes automatically from the workload |
| Configure | EXEC DBMS_AUTO_INDEX.CONFIGURE('AUTO_INDEX_MODE','IMPLEMENT'); |
| Modes | IMPLEMENT, REPORT ONLY, OFF |
| Report | DBMS_AUTO_INDEX.REPORT_ACTIVITY and REPORT_LAST_ACTIVITY |
| Where available | OCI, Cloud at Customer Exadata, Autonomous. The 19c docs list it for Oracle Exadata and cloud services only |

> **Warning:** On a standard on-premises 19c EE server on a VM this feature may not be available. Check the licensing guide first.

### Real-Time Statistics (19c)

| Item | Detail |
|---|---|
| Normal behaviour | Statistics are gathered in bulk loads (12c) or by the nightly job |
| 19c | Statistics are updated during conventional INSERT, UPDATE and DELETE |
| Checks | dba_tab_col_statistics, NOTES column shows STATS_ON_CONVENTIONAL_DML |
| Availability | Exadata only in 19c; confirm for your platform |

> **Note:** Is one sentence.

### Active Data Guard DML redirection (19c)

*Reference notes*

```sql
SQL> select name, open_mode, controlfile_type from v$database;  -- on standby
DBADB READ ONLY WITH APPLY STANDBY
SQL> show parameter redirect
adg_redirect_dml boolean TRUE
SQL> ALTER SESSION ENABLE ADG_REDIRECT_DML;
SQL> begin for a in 1..500 loop insert into test values (a,'test'||a); end loop; commit; end; /
Elapsed: 00:08:18.72
SQL> select count(*) from test;  -- 601500 (was 601000)
```

> **Note:** Reference output: 500 inserts on the standby took 8 minutes 18 seconds; the rows appear on the primary.

> **Warning:** Every statement is redirected to the primary, so row-by-row loops are very slow.

> **Note:** Requires Active Data Guard (separately licensed).

### Automatic SQL plan regression resolution (19c)

| Item | Detail |
|---|---|
| What | SQL plan management finds high-load statements in AWR, searches for better plans, and adds them to the baseline |
| Task | SYS_AUTO_SPM_EVOLVE_TASK |
| Configure | DBMS_SPM.CONFIGURE('AUTO_SPM_EVOLVE_TASK','AUTO'); |
| Report | DBMS_SPM.REPORT_AUTO_EVOLVE_TASK |
| Licence | Check; SQL tuning features may need the Tuning Pack |

> **Deep dive:** Gave only the description.

### Finer supplemental logging (19c, GoldenGate)

*Reference notes*

```sql
SQL> alter system set enable_goldengate_replication=true;
SQL> ALTER DATABASE ADD SUPPLEMENTAL LOG DATA SUBSET DATABASE REPLICATION;
SQL> SELECT supplemental_log_data_min, supplemental_log_data_sr from v$database;
IMPLICIT  YES
SQL> ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
SQL> ALTER DATABASE DROP SUPPLEMENTAL LOG DATA SUBSET DATABASE REPLICATION;
YES    NO
```

> **Note:** Subset database replication adds the logging GoldenGate needs without full minimal supplemental logging.

> **Warning:** GoldenGate is separately licensed; ENABLE_GOLDENGATE_REPLICATION is for that use.

### Grid Infrastructure dry-run upgrade (19c)

| Item | Detail |
|---|---|
| What | gridSetup.sh -dryRunForUpgrade checks upgrade readiness without changing the cluster |
| Runs | Prerequisite checks and reports fixups |
| Use | Before a planned GI upgrade (RAC or Oracle Restart) |
| Next | Real upgrade with gridSetup.sh, then rootupgrade.sh |

> **Note:** Is one sentence. See module 06 (ASM) for GI background.

### AutoUpgrade (19c)

*Reference notes*

```bash
global.autoupg_log_dir=/home/oracle/UPG/logs
DB1.dbname=DB1
DB1.start_time=NOW
DB1.source_home=/u02/app/oracle/product/12c/dbhome_1
DB1.target_home=/opt/oracle/product/19c/dbhome_1
DB1.sid=DB1
DB1.log_dir=/home/oracle/UPG/logs/DB1
DB1.target_version=19.3
DB1.run_utlrp=yes
DB1.timezone_upg=yes
$ $ORACLE_HOME/jdk/bin/java -jar autoupgrade.jar -config DB1.cfg -mode analyze
$ $ORACLE_HOME/jdk/bin/java -jar autoupgrade.jar -config DB1.cfg -mode deploy
```

> **Note:** Analyze runs the pre-checks only; deploy runs analyze, fixups, upgrade and post-upgrade steps.

> **Tip:** Jar.

### Flashback standby with the primary (19c)

*Reference notes*

```sql
SQL> create restore point R1 guarantee flashback database;
SQL> select name, flashback_on, database_role from v$database;
SQL> shutdown immediate
SQL> startup mount
SQL> flashback database to restore point R1;
Flashback complete.
SQL> alter database open resetlogs;
```

> **Deep dive:** 19c: the standby is flashed back automatically after the primary is flashed back and opened with RESETLOGS; earlier releases needed a manual flashback of every standby.

> **Warning:** The notes attribute this to a hidden parameter, _standby_auto_flashback. Never set underscore parameters without Oracle Support.

> **Tip:** Clear old flashback logs and watch FRA size.

### Propagate restore points to the standby (19c)

*Reference notes*

```sql
-- On the primary
SQL> create restore point DEMO_REST guarantee flashback database;
SQL> select name, guarantee_flashback_database, replicated from v$restore_point;
DEMO_REST  YES  NO
-- On the standby
SQL> select name, guarantee_flashback_database, replicated from v$restore_point;
DEMO_REST_PRIMARY  NO  YES
```

> **Note:** Reference output: the standby copy gets the suffix _PRIMARY, is not guaranteed and has REPLICATED = YES.

> **Note:** After a failover the copy survives, so you can flash back the new primary.

> **Warning:** 0 on both sites and the standby in mounted or read-only apply mode.

### Licensing and platform checklist

| Feature | Licence or platform |
|---|---|
| Online datafile move, DDL logging, temp undo, RMAN table recovery | Included in Enterprise Edition (check the SE2 matrix) |
| In-Memory Column Store | Database In-Memory option |
| ADG DML redirection | Active Data Guard option |
| Automatic Indexing, Real-Time Statistics | Exadata and cloud in 19c; verify |
| Automatic SQL plan evolve | Tuning Pack for some parts; verify |
| GoldenGate settings | GoldenGate licence |
| AutoUpgrade, flashback features | Included |

> **Warning:** Always check the Oracle Database Licensing Information User Manual for your release before enabling an option.

### Features by release

| Feature | Introduced |
|---|---|
| Multitenant, online datafile move, DDL logging, temp undo, RMAN table recovery, PGA limit | 12.1.0.1 to 12.1.0.2 |
| In-Memory, full database caching, switchover verify | 12.1.0.2 |
| Rapid Home Provisioning, 252 PDBs, hot clone | 12.2 |
| Automatic indexing, real-time statistics, ADG DML redirection, AutoUpgrade GA | 19c |
| Non-CDB desupported | 21c |

### Scenario: someone dropped a table

- **Report:** A developer dropped ORDERS two hours ago.
- **DBA:** Is it in the recycle bin?
- **Report:** No, they used PURGE.
- **DBA:** Then table recovery with RMAN: restore only that table to a new name, from last night's backup plus the archived logs.
- **Report:** Do I have to restore the whole database?
- **DBA:** No. RMAN builds an auxiliary instance, exports the table and imports it.

### Best practices

**Adopt carefully**

- Test a feature before production
- Read the licensing guide
- Keep a rollback plan

**Use daily**

- Online datafile moves during low load
- AutoUpgrade for upgrades
- RMAN table recovery before a full restore

**Avoid**

- Hidden parameters
- Enabling options by accident
- Reading old notes as current docs

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### NF-01: Move a datafile online

*30 minutes, Beginner. Run as `oracle`.*

**Goal:** Move and rename a datafile with no downtime.

**You need:** 12c or later; A scratch tablespace

**Step 1: Create a scratch tablespace** (as `oracle`, SQL*Plus)

```sql
create tablespace nf_ts datafile '/u01/app/oracle/oradata/NF/nf_ts01.dbf' size 50m;
select file_name from dba_data_files where tablespace_name='NF_TS';
```

> **Warning:** This step changes the system.
**Step 2: Move and rename** (as `oracle`, SQL*Plus)

```sql
alter database move datafile '/u01/app/oracle/oradata/NF/nf_ts01.dbf' to '/u02/oradata/NF/nf_ts02.dbf';
select file_name from dba_data_files where tablespace_name='NF_TS';
```

Illustrative output (your names and numbers will differ):

```text
Database altered.
```

> **Warning:** This step changes the system.
**Step 3: Check the old file** (as `oracle`, OS)

```bash
ls -l /u01/app/oracle/oradata/NF/nf_ts01.dbf
```

**Predict:** Is the old file still on disk?

<details><summary>Answer</summary>

No, unless KEEP was used.

</details>

**Challenge:** Write the command that keeps the old file.

<details><summary>Answer</summary>

ALTER DATABASE MOVE DATAFILE 'old' TO 'new' KEEP;

</details>

### NF-02: Move a datafile between ASM groups

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Practise the ASM form.

**You need:** ASM lab (module 06)

**Step 1: Move** (as `oracle`, SQL*Plus)

```sql
alter database move datafile '+DATA/DEVDB/datafile/users.259.1' to '+DATAC';
select name from v$datafile;
```

> **Warning:** This step changes the system.
**Troubleshooting:** The move fails with ORA-15xxx for the target group. First action?

<details><summary>Answer</summary>

Check the disk group exists, is mounted and has free space (v$asm_diskgroup).

</details>

### NF-03: Full database caching

*25 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Read and set the flag.

**You need:** Lab database

**Step 1: Check** (as `sysdba`, SQL*Plus)

```sql
select force_full_db_caching from v$database;
show parameter sga_target
```

**Step 2: Enable and revert** (as `sysdba`, SQL*Plus)

```sql
shutdown immediate
startup mount
alter database force full database caching;
alter database open;
alter database close; -- then revert as needed
```

> **Warning:** This step changes the system.
**Knowledge check:** Tick the conditions to enable it.

<details><summary>Answer</summary>

First two.

</details>

### NF-04: DDL logging

*20 minutes, Beginner. Run as `sysdba`.*

**Goal:** See DDL statements in the logs.

**You need:** 12c or later

**Step 1: Enable and run DDL** (as `sysdba`, SQL*Plus)

```sql
alter system set enable_ddl_logging=true;
create table ddl_demo (id number);
drop table ddl_demo purge;
alter system set enable_ddl_logging=false;
```

> **Warning:** This step changes the system.
**Step 2: Find the log** (as `oracle`, OS)

```bash
grep -i ddl_demo $ORACLE_BASE/diag/rdbms/*/*/alert/log.xml | head
```

**Observe:** What did the log record?

<details><summary>Answer</summary>

The CREATE and DROP statements with a time stamp and the user.

</details>

**Troubleshooting:** Setting the parameter to FASLE: what happens?

<details><summary>Answer</summary>

Oracle rejects an invalid boolean value; use FALSE.

</details>

### NF-05: Temporary undo

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Compare redo for a global temporary table.

**You need:** 12c or later

**Step 1: Baseline** (as `oracle`, SQL*Plus)

```sql
create global temporary table gtt_demo (id number) on commit preserve rows;
alter session set temp_undo_enabled=false;
insert into gtt_demo select level from dual connect by level<=100000;
select value from v$mystat m join v$statname n on m.statistic#=n.statistic# where n.name='redo size';
```

> **Warning:** This step changes the system.
**Step 2: With temp undo** (as `oracle`, SQL*Plus)

```sql
commit;
alter session set temp_undo_enabled=true;
insert into gtt_demo select level from dual connect by level<=100000;
select value from v$mystat m join v$statname n on m.statistic#=n.statistic# where n.name='redo size';
```

> **Warning:** This step changes the system.
**Predict:** Will redo size grow more in the first or second run?

<details><summary>Answer</summary>

The first run (undo for the GTT is also protected by redo).

</details>

### NF-06: RMAN table recovery

*60 minutes, Advanced. Run as `oracle`.*

**Goal:** Recover a dropped table to a new name.

**You need:** ARCHIVELOG mode; A recent RMAN backup; Space for auxiliary files

**Step 1: Create and back up** (as `oracle`, SQL*Plus and RMAN)

```sql
create table scott.test_restore (col1 number);
insert into scott.test_restore values (1); commit;
rman target / <<< "backup database plus archivelog;"
```

> **Warning:** This step changes the system.
**Step 2: Drop and note the time** (as `oracle`, SQL*Plus)

```sql
alter system switch logfile;
select to_char(sysdate,'mm/dd/yyyy hh24:mi:ss') from dual;
drop table scott.test_restore purge;
```

> **Warning:** This step changes the system.
**Step 3: Recover** (as `oracle`, RMAN)

```bash
recover table scott.test_restore until time "to_date('<time before the drop>','mm/dd/yyyy hh24:mi:ss')" auxiliary destination '/tmp/recover' remap table scott.test_restore:test_restore_new;
```

Illustrative output (your names and numbers will differ):

```text
Import completed
Removing automatic instance
```

> **Warning:** This step changes the system.
**Step 4: Verify** (as `oracle`, SQL*Plus)

```sql
select * from scott.test_restore_new;
```

**Troubleshooting:** RMAN says no backup found for the table. Cause?

<details><summary>Answer</summary>

The table's tablespace was not in a backup taken before the time point.

</details>

### NF-07: PGA limit

*20 minutes, Beginner. Run as `sysdba`.*

**Goal:** Read the PGA settings.

**You need:** 12c or later

**Step 1: Check** (as `sysdba`, SQL*Plus)

```sql
show parameter pga_aggregate
select name, value from v$pgastat where name in ('total PGA allocated','maximum PGA allocated');
```

**Knowledge check:** Which formula sets the default limit?

<details><summary>Answer</summary>

The first.

</details>

### NF-08: Switchover verify

*30 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Run the check before a role change.

**You need:** Data Guard lab (module 14)

**Step 1: Verify** (as `sysdba`, Primary SQL*Plus)

```sql
alter database switchover to <standby_db_unique_name> verify;
```

Illustrative output (your names and numbers will differ):

```text
ORA-16475: succeeded
```

**Observe:** What does a failed verify print?

<details><summary>Answer</summary>

An ORA-162xx or ORA-16475 style message that names the problem, such as missing standby redo logs.

</details>

### NF-09: Automatic Indexing (where licensed)

*30 minutes, Advanced. Run as `sysdba`.*

**Goal:** Configure report-only mode.

**You need:** Supported platform (Exadata or cloud)

**Step 1: Configure** (as `sysdba`, SQL*Plus)

```sql
exec dbms_auto_index.configure('AUTO_INDEX_MODE','REPORT ONLY');
select dbms_auto_index.report_activity() from dual;
```

> **Warning:** This step changes the system.
**Troubleshooting:** The package is missing or the call fails on VM-based on-premises. Why?

<details><summary>Answer</summary>

The feature is limited to supported platforms in 19c; check the licensing guide.

</details>

### NF-10: ADG DML redirection (where licensed)

*40 minutes, Advanced. Run as `sysdba`.*

**Goal:** Insert on the standby.

**You need:** Active Data Guard

**Step 1: Enable and test** (as `oracle`, Standby SQL*Plus)

```sql
alter session enable adg_redirect_dml;
insert into mallik.test values (1,'x');
commit;
```

> **Warning:** This step changes the system.
**Step 2: Compare on the primary** (as `oracle`, Primary SQL*Plus)

```sql
select count(*) from mallik.test;
```

**Your turn:** Time one insert against 500 in a loop. What do you notice?

<details><summary>Answer</summary>

Each statement goes to the primary, so loops are slow.

</details>

### NF-11: AutoUpgrade analyze

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Run analyze mode on a test database.

**You need:** Source and target homes; autoupgrade.jar

**Step 1: Write the config** (as `oracle`, OS)

```bash
vi DB1.cfg  # use the keys on the slides with your homes
java -jar autoupgrade.jar -config DB1.cfg -mode analyze
```

> **Warning:** This step changes the system.
**Step 2: Read the report** (as `oracle`, OS)

```bash
ls <autoupg_log_dir>/DB1/*/prechecks/*.html
```

**Observe:** Which findings must be fixed before deploy?

<details><summary>Answer</summary>

Those marked ERROR in the precheck report; WARNING items need review.

</details>

### NF-12: Restore point propagation

*40 minutes, Advanced. Run as `sysdba`.*

**Goal:** See the replicated restore point.

**You need:** 19c Data Guard with Flashback on

**Step 1: Create on the primary** (as `sysdba`, Primary)

```sql
create restore point demo_rest guarantee flashback database;
select name, guarantee_flashback_database, replicated from v$restore_point;
```

> **Warning:** This step changes the system.
**Step 2: Read on the standby** (as `sysdba`, Standby)

```sql
select name, guarantee_flashback_database, replicated from v$restore_point;
```

Illustrative output (your names and numbers will differ):

```text
DEMO_REST_PRIMARY  NO  YES
```

**Step 3: Clean up** (as `sysdba`, Primary)

```bash
drop restore point demo_rest;
```

> **Warning:** This step changes the system.
**Challenge:** Why must you drop the guaranteed restore point afterwards?

<details><summary>Answer</summary>

It keeps flashback logs and can fill the FRA.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Move datafile | `alter database move datafile 'old' to 'new' [keep] [reuse];` |
| Full caching | `mount; alter database force full database caching;` |
| In-Memory | `inmemory_size, alter table t inmemory (licensed)` |
| DDL log | `alter system set enable_ddl_logging=true;` |
| Temp undo | `alter session set temp_undo_enabled=true;` |
| Table recovery | `recover table s.t until time ... auxiliary destination 'd' remap table s.t:t2;` |
| Switchover verify | `alter database switchover to db verify;` |
| ADG redirect | `alter session enable adg_redirect_dml;` |
| AutoUpgrade | `java -jar autoupgrade.jar -config f.cfg -mode analyze\|deploy` |
| Restore point replicated | `v$restore_point.replicated` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-01516 or ORA-01157 on move | Wrong path or file not found; check v$datafile |
| ORA-04036 | PGA limit exceeded; raise PGA_AGGREGATE_LIMIT or fix the query |
| RMAN-05xxx on RECOVER TABLE | No backup or logs for the time; check RMAN list |
| ORA-65xxx on features in a PDB | Run in the correct container (module 09) |
| Feature not available | Platform or licence limit in 19c |

## Check your understanding

**new features**

1. Which command moves a datafile online?
   <details><summary>Answer</summary>

   ALTER DATABASE MOVE DATAFILE

   </details>
2. What does RMAN need for RECOVER TABLE?
   <details><summary>Answer</summary>

   Backup, archived logs, AUXILIARY DESTINATION

   </details>
3. Which parameter enables DDL logging?
   <details><summary>Answer</summary>

   ENABLE_DDL_LOGGING

   </details>
4. Which option does In-Memory need?
   <details><summary>Answer</summary>

   Database In-Memory licence

   </details>
5. What replaced Rapid Home Provisioning in 19c?
   <details><summary>Answer</summary>

   Fleet Patching and Provisioning

   </details>
6. Which modes does AutoUpgrade have?
   <details><summary>Answer</summary>

   analyze, fix, deploy, upgrade, postfix

   </details>
7. What suffix does a replicated restore point get on the standby?
   <details><summary>Answer</summary>

   _PRIMARY

   </details>

### Key takeaways

- 12c made file operations online
- RMAN can recover a single table
- In-Memory and caching need memory and a licence
- 19c adds AutoUpgrade and Data Guard features
- Check licence and platform for each feature
- Prefer the docs over old notes

## References

**Oracle documentation**

- Database New Features Guide 12.1, 12.2 and 19c
- Backup and Recovery User's Guide: RECOVER TABLE
- Licensing Information User Manual 19c

**material**

- 
- 12c_New_Features.txt, 19c_New-Features.txt

**Related modules**

- 06 ASM
- 09 Multitenant
- 13 Upgrade
- 14 Data Guard
