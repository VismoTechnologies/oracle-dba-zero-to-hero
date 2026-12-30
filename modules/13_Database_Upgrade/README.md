# Module 13: Database Upgrade to 19c

> Upgrade paths, preupgrade checks, manual upgrade, DBUA, AutoUpgrade and post-upgrade tasks

## What you will learn

**Understand**

- Patching versus upgrading
- In-place and out-of-place
- Supported upgrade paths to 19c

**Prepare**

- preupgrade.jar and fixups
- Backup, restore point, statistics
- Space, time zone, invalid objects

**Upgrade**

- Manual: startup upgrade and dbupgrade
- DBUA (GUI)
- AutoUpgrade (analyze, deploy)

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. preupgrd.sql was used before 19c; preupgrade.jar replaces it. dbupgrade shorthand exists from 12.2. AutoUpgrade is the recommended tool in 19c. Direct upgrade sources: 11.2.0.4, 12.1.0.2, 12.2.0.1, 18c.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Patching versus upgrading

| Patching | Upgrading |
|---|---|
| Same release, new quarterly level (19.3 to 19.17) | New release (11g, 12c or 18c to 19c) |
| OPatch plus datapatch | Always out-of-place: new home, database upgraded into it |
| In-place (same home) or out-of-place (copy of home) | preupgrade, dbupgrade or DBUA or AutoUpgrade |
| Module 12 | Dictionary is rebuilt to the new release |

> **Note:** 2 are release steps; patching stays inside one release.

### Supported paths to 19c

| From | Direct to 19c? |
|---|---|
| 11.2.0.4 | Yes |
| 12.1.0.2 | Yes |
| 12.2.0.1 | Yes |
| 18c | Yes |
| 10g, 11.1, 11.2.0.1 to 11.2.0.3, 12.1.0.1 | No: first upgrade to a supported release |

### Lab landscape used in the lab

- **DEV: manual upgrade:** 12.2.0.1 database, upgraded with preupgrade.jar, startup upgrade, dbupgrade
- **TEST: DBUA:** 12.2.0.1 database, upgraded with the GUI
- **UAT: AutoUpgrade:** 12.2.0.1 database, analyze then deploy
- **Target home:** /u01/app/oracle/product/19.0.0.0/dbhome_1 (already installed, then patched to 19.17)

**setup**

- 12.2 home: /u01/app/oracle/product/12.2.0.1/dbhome_1
- Databases DEV, TEST, UAT created with dbca
- 19c software installed beforehand
- GI upgrade: gridSetup.sh upgrade + rootupgrade.sh

### Choosing a method

| Method | Strength | Use when |
|---|---|---|
| Manual (dbupgrade) | Full control, easiest to understand | Learning, special cases, scripted flows |
| DBUA | GUI wizard, pre-checks built in | Single databases with GUI access |
| AutoUpgrade | One config file, analyze and deploy, resumable, many databases | Oracle's recommended method for 19c |
| Data Pump / transportable | Moves data to a new database | Platform change or cross-version cleanup |

> **Note:** 1).

### Checklist before the upgrade

| Step | Action |
|---|---|
| 1 | Back up spfile/pfile (not mandatory but cheap) |
| 2 | Back up the Oracle home: tar -cvzf dbhome_1.tar.gz dbhome_1 |
| 3 | Back up the database (RMAN) |
| 4 | Check invalid objects for SYS and compile them |
| 5 | Create a guaranteed restore point (GRP) |
| 6 | List underscore parameters |
| 7 | Count objects for application users |
| 8 | Gather dictionary and fixed object statistics |
| 9 | Purge the recycle bin |
| 10 | Check DBA_REGISTRY |
| 11 | List database links |
| 12 | Save listener and TNS files |

### Pre-checks in SQL

*Run on the source database*

```sql
SQL> select comp_name, version, status from dba_registry;
SQL> select owner, object_name, object_type from dba_objects where status='INVALID' and owner like '%SYS%';
SQL> select name, description from sys.v$parameter where name like '\_%' escape '\';
SQL> execute dbms_stats.gather_dictionary_stats;
SQL> execute dbms_stats.gather_fixed_objects_stats;
SQL> purge dba_recyclebin;
```

> **Note:** 0), none invalid.

> **Tip:** Underscore parameters are hidden and often forgotten; the preupgrade report flags those that must be removed.

> **Note:** Dictionary statistics should be fresh within 24 hours of the upgrade.

### Guaranteed restore point (observed)

*DEV before the upgrade*

```sql
SQL> create restore point before_upgrade guarantee flashback database;
ORA-38784: Cannot create restore point 'BEFORE_UPGRADE'.
ORA-38785: Media recovery must be enabled for guaranteed restore point.
SQL> shutdown immediate
SQL> startup mount
SQL> alter database archivelog;
SQL> alter database open;
SQL> create restore point before_upgrade guarantee flashback database;
Restore point created.
```

> **Note:** DEV was in NOARCHIVELOG mode; the restore point failed until ARCHIVELOG was enabled.

> **Tip:** A guaranteed restore point lets you flash back the whole database if the upgrade fails.

> **Warning:** It keeps flashback logs until dropped: size the fast recovery area and drop the point after validation.

### Run the preupgrade tool (observed)

*Run with the TARGET home's java and jar*

```bash
$ /u01/app/oracle/product/19.0.0.0/dbhome_1/jdk/bin/java -jar \
  /u01/app/oracle/product/19.0.0.0/dbhome_1/rdbms/admin/preupgrade.jar TERMINAL TEXT
$ ... preupgrade.jar FILE DIR /home/oracle/DEV/preupgrade
writes preupgrade.log, preupgrade_fixups.sql, postupgrade_fixups.sql
```

> **Warning:** Run it with the ORACLE_HOME and SID of the SOURCE database but the Java and jar of the 19c home (the This lab uses the 12c environment variables).

> **Tip:** TERMINAL TEXT prints; FILE DIR writes the report and the fixup scripts.

### Reading the preupgrade report (observed)

| Section | finding on DEV |
|---|---|
| Status of the database | 12.2.0.1.0, ARCHIVELOG, compatible 12.2.0, timezone file 26, EE |
| Component actions | All components 'to be upgraded' and VALID |
| REQUIRED (before) | DB_RECOVERY_FILE_DEST_SIZE at least 8247 MB (it was 8016 MB with 7005 MB free) |
| RECOMMENDED (before, AUTOFIXUP) | Gather dictionary and fixed object statistics |
| INFORMATION ONLY | Tablespace minimums: SYSTEM 912 MB, SYSAUX 500 MB, TEMP 150 MB, UNDOTBS1 439 MB; recovery catalog version; invalid objects none |
| AFTER upgrade | Upgrade time zone file 26 to 32 with DBMS_DST; gather dictionary and fixed stats |

> **Note:** Report on DEV (Build 13 of the preupgrade tool).

### Fixups

1. **Read the log:** preupgrade.log: REQUIRED, RECOMMENDED, INFORMATION ONLY
2. **Run preupgrade fixups:** SQL> @preupgrade_fixups.sql (AUTOFIXUP items only)
3. **Fix manual items:** Resize recovery area, remove parameters, compile invalid objects
4. **Upgrade:** dbupgrade, DBUA or AutoUpgrade
5. **Run postupgrade fixups:** SQL> @postupgrade_fixups.sql

> **Note:** Paths: /u01/app/oracle/cfgtoollogs/DEV/preupgrade/. REQUIRED items are never auto-fixed.

### Space and parameter checks

| Item | Check or action |
|---|---|
| Fast recovery area | db_recovery_file_dest_size above the preupgrade minimum; archive and flashback logs grow |
| Tablespaces | SYSTEM, SYSAUX, TEMP, UNDO with AUTOEXTEND or enough space |
| Archive log destination | Enough space for the archive logs the upgrade creates |
| Invalid objects | utlrp.sql before and after |
| MVs and jobs | Refresh materialized views; suspend jobs |
| Listener | Stop it before the upgrade (docx step 12) |

> **Deep dive:** From the manual upgrade guide and the 19c upgrade guide pre-upgrade tasks.

### Manual upgrade flow

1. **Shut down the database:** From the 12c home: shutdown immediate
2. **Copy files to the 19c home:** spfile and password file to $ORACLE_HOME/dbs; update oratab and environment
3. **Startup upgrade:** From the 19c home: startup upgrade
4. **Run dbupgrade:** catctl.pl catupgrd.sql in parallel; 107 phases
5. **Restart normally:** Shutdown and start up from the 19c home

> **Note:** And the Upgrade Oracle Database Manually from 12c to 19c document. Phases [0-107] in the lab log.

### Startup upgrade

*From the 19c home*

```sql
$ export ORACLE_HOME=/u01/app/oracle/product/19.0.0.0/dbhome_1
$ export ORACLE_SID=DEV
$ export PATH=$ORACLE_HOME/bin:$PATH
$ cp /u01/app/oracle/product/12.2.0.1/dbhome_1/dbs/{orapwDEV,spfileDEV.ora} $ORACLE_HOME/dbs/
$ sqlplus / as sysdba
SQL> startup upgrade;
SQL> select name, open_mode, version, status from v$database, v$instance;
DEV READ WRITE 19.0.0.0.0 OPEN MIGRATE
```

> **Note:** Instance STATUS is OPEN MIGRATE; database is READ WRITE.

> **Warning:** Never open the old database with the new home normally; use STARTUP UPGRADE.

### dbupgrade

*19c home*

```bash
$ cd $ORACLE_HOME/bin
$ nohup ./dbupgrade &
shorthand for the regular command:
$ cd $ORACLE_HOME/rdbms/admin
$ nohup $ORACLE_HOME/perl/bin/perl catctl.pl -l /home/oracle/whileupgrade -n 4 catupgrd.sql &
$ tail -f $ORACLE_HOME/cfgtoollogs/DEV/upgrade<timestamp>/catupgrd0.log
```

> **Note:** DEV took 1 hour 37 minutes 55 seconds in total (Oracle Server 26 min, Spatial 31 min).

> **Tip:** Log files; -n sets the parallel SQL processes.

> **Warning:** Do not interrupt it. pl -R, or the database is flashed back to the restore point.

### Upgrade summary (observed on DEV)

| Component | Status | Elapsed |
|---|---|---|
| Oracle Server | UPGRADED | 00:26:12 |
| JServer JAVA Virtual Machine | UPGRADED | 00:04:24 |
| Oracle Multimedia | UPGRADED | 00:10:37 |
| Spatial | UPGRADED | 00:31:04 |
| Datapatch | done | 00:07:40 |
| Total Upgrade Time |  | 01:35:56 |

> **Note:** Post-upgrade status tool. 17 (datapatch ran inside the upgrade).

### Post-upgrade tasks

- **Check the result:** dba_registry VALID; v$version; invalid objects
- **Run postupgrade fixups:** @postupgrade_fixups.sql
- **Time zone:** DBMS_DST: file 26 to 32 after the upgrade
- **Statistics:** Dictionary and fixed objects (with workload)
- **COMPATIBLE and cleanup:** Set compatible to 19.0.0 after validation; drop the restore point

**From the docx**

- Run catcon utlrp.sql (compile)
- utlusts.sql, catuppst.sql
- Back up the database
- TNS and oratab updates

### Post-upgrade commands

| Task | Command |
|---|---|
| Compile invalid objects | @?/rdbms/admin/utlrp.sql |
| Status report | @?/rdbms/admin/utlusts.sql TEXT |
| Finish upgrade steps | @?/rdbms/admin/catuppst.sql |
| Postupgrade fixups | @/u01/app/oracle/cfgtoollogs/DEV/preupgrade/postupgrade_fixups.sql |
| Statistics | exec dbms_stats.gather_dictionary_stats; exec dbms_stats.gather_fixed_objects_stats; |
| Registry | select comp_name, version, status from dba_registry; |
| Compatible | alter system set compatible='19.0.0' scope=spfile; then restart |
| Drop restore point | drop restore point before_upgrade; |

> **Deep dive:** Compiled from the manual upgrade document steps 19 to 28.

### Time zone upgrade (outline)

*DBMS_DST, after the upgrade*

```sql
SQL> select version from v$timezone_file;
26
SQL> select property_value from database_properties where property_name like 'DST_%';
SQL> -- follow the DBMS_DST prepare, upgrade steps in the Globalization Support Guide
SQL> shutdown immediate; startup upgrade;
SQL> exec dbms_dst.begin_upgrade(32);
SQL> shutdown immediate; startup;
SQL> -- exec dbms_dst.upgrade_database(...); dbms_dst.end_upgrade(...)
```

> **Note:** The report said time zone file 26, target release ships 32; an upgrade with DBMS_DST is needed.

> **Warning:** Outline only: the full DBMS_DST procedure (prepare, upgrade, end) must be followed from the Oracle guide for your data.

> **Tip:** Plan this as a separate step; it can run later if no TIMESTAMP WITH TIME ZONE data is affected.

### Upgrade with DBUA (TEST database)

1. **Start dbua:** From the 19c home as oracle (GUI display needed)
2. **Select the source database:** Lists databases from the old homes
3. **Pre-checks and options:** Recompile, time zone, statistics, recovery option (backup or restore point)
4. **Upgrade:** Progress and results screens
5. **Review:** Check the results and postupgrade fixups

> **Note:** Title lists DBUA GUI mode; no text output was captured. Screens listed here follow the 19c upgrade guide; confirm on your system.

### AutoUpgrade: modes

- **analyze:** Read-only checks and report; nothing changes
- **fixups:** Run the pre-upgrade fixups
- **deploy:** Full upgrade: prechecks, fixups, upgrade, postchecks, post-upgrade
- **upgrade / postfixups / resume:** Run later stages or continue after a failure

**Console commands**

- lsj: list jobs
- status -job <n>
- restore -jobs <n>
- resume -job <n>
- help

### AutoUpgrade: create config and analyze

*UAT database*

```bash
$ cp /u01/patches/upgrade/autoupgrade.jar $ORACLE_HOME/rdbms/admin/
$ $ORACLE_HOME/jdk/bin/java -jar $ORACLE_HOME/rdbms/admin/autoupgrade.jar -create_sample_file config
$ vi UAT_config.cfg
$ $ORACLE_HOME/jdk/bin/java -jar $ORACLE_HOME/rdbms/admin/autoupgrade.jar -config UAT_config.cfg -mode ANALYZE
upg> lsj
```

> **Note:** 1). 3.

> **Tip:** * block per database: source_home, target_home, sid, target_version and more.

> **Warning:** Java must be 8 or later; use the jdk of the 19c home.

### AutoUpgrade config file (shape)

*UAT_config.cfg (illustrative values)*

```bash
global.autoupg_log_dir=/u01/patches/upgrade/19c-autoupg
upg1.log_dir=/u01/patches/upgrade/19c-autoupg/UAT
upg1.sid=UAT
upg1.source_home=/u01/app/oracle/product/12.2.0.1/dbhome_1
upg1.target_home=/u01/app/oracle/product/19.0.0.0/dbhome_1
upg1.start_time=NOW
upg1.upgrade_node=localhost
upg1.run_utlrp=yes
upg1.timezone_upg=yes
upg1.target_version=19
```

> **Note:** 'upg1' is a label you choose; add upg2, upg3 for more databases.

> **Deep dive:** Illustrative: parameter names from the AutoUpgrade documentation; paths are the lab paths.

> **Tip:** Keep the config file with the change record.

### AutoUpgrade failed the prechecks (observed)

*status.log after the first analyze on UAT*

```bash
[DB Name]        UAT
[Version Before Upgrade] 12.2.0.1.0
[Version After Upgrade] 19.17.0.0.0
[Stage Name]  PRECHECKS
[Status]    FAILURE
Check failed for UAT, manual intervention needed for the below checks
[ARCHIVE_MODE_ON]
```

> **Note:** UAT was in NOARCHIVELOG mode; the same cause as the DEV restore point error.

> **Note:** Fix in the lab: shutdown, startup mount, alter database archivelog, open; then analyze again and it passed.

> **Tip:** Log in the job's prechecks directory.

### AutoUpgrade deploy

*After a clean analyze*

```bash
$ java -jar autoupgrade.jar -config UAT_config.cfg -mode DEPLOY
upg> lsj
upg> status -job 100
stages: SETUP, PREUPGRADE, PRECHECKS, PREFIXUPS, DRAIN, DBUPGRADE, POSTCHECKS, POSTFIXUPS, POSTUPGRADE
```

> **Note:** Deploy runs the whole flow, including the restore point and the fixups.

> **Tip:** Console commands run while it works; the console can be left running under screen or nohup.

> **Warning:** Listed lsj only; the stage names above come from the AutoUpgrade documentation.

### Comparison of the three methods in the lab

|   | DEV manual | TEST DBUA | UAT AutoUpgrade |
|---|---|---|---|
| Preupgrade | You run preupgrade.jar and fixups | Done by the GUI | Done in ANALYZE |
| Restore point | You create it | Option in wizard | Created in DEPLOY |
| Upgrade | startup upgrade; dbupgrade | Wizard | autoupgrade -mode deploy |
| Postupgrade | You run fixups, utlrp, DST | Wizard options | Automatic plus manual DST items |
| Time on DEV | 1 h 38 min (observed) | Not recorded | Not recorded |

> **Note:** Only the DEV timing was captured.

### Upgrade the Grid Infrastructure (overview)

| Step | Action |
|---|---|
| 1 | Download and unzip the 19c GI software into the new Grid home /u01/app/19.0.0.0/grid |
| 2 | Run ./gridSetup.sh and select Upgrade |
| 3 | Run /u01/app/19.0.0.0/grid/rootupgrade.sh as root when asked |
| 4 | Check crsctl check has; ASM and databases register with the new Grid home |

> **Note:** GI upgrade is an out-of-place upgrade, installed after the 19c Grid software is unzipped. Not demonstrated live.

### Convert a 12c non-CDB to a PDB (pointer)

| Step | Where it is taught |
|---|---|
| Plug non-CDB as a PDB | Module 09 (Multitenant): DBMS_PDB.DESCRIBE, noncdb_to_pdb.sql |
| Upgrade a PDB to 19c | Plug into a 19c CDB then run upgrade for that PDB; AutoUpgrade supports it |
| Upgrade guide | Lists 'Converting 12c non-CDB to 12c pluggable database' |

> **Deep dive:** The 19c AutoUpgrade documentation describes non-CDB to PDB upgrades.

### Scenario: the upgrade stops at phase 53

- **Report:** dbupgrade has been at phase 53 for 20 minutes.
- **DBA:** Is it making progress? Tail catupgrd0.log and check the alert log.
- **Report:** There are new lines but slowly. Spatial and Multimedia are running.
- **DBA:** Expected. Those phases are long. Only act if there is an error, not just time.
- **Report:** What if it fails?
- **DBA:** Fix the cause, then resume with catctl.pl -R. If it cannot continue, flash back to the guaranteed restore point.

### Common upgrade problems

| Problem | Cause | Action |
|---|---|---|
| ORA-38784 / 38785 | Restore point without ARCHIVELOG | Enable ARCHIVELOG, retry |
| AutoUpgrade ARCHIVE_MODE_ON failure | NOARCHIVELOG | Enable ARCHIVELOG |
| Recovery area full | Archive and flashback logs | Raise db_recovery_file_dest_size; back up archivelogs |
| Invalid objects after upgrade | Not compiled | utlrp.sql; read the post-upgrade status |
| Time zone warning | File 26 older than 32 | DBMS_DST upgrade |
| Component INVALID | Failed component upgrade | Check catupgrd logs; run component script |
| Wrong home used | ORACLE_HOME or oratab not changed | Fix environment; use the 19c sqlplus |

### Best practices

**Before**

- Run preupgrade early and often
- Practice on a clone
- Full backup plus restore point

**During**

- Use AutoUpgrade for repeatability
- Run long steps under nohup
- Watch logs and the alert log

**After**

- Postupgrade fixups, utlrp, statistics
- Time zone upgrade planned
- Raise COMPATIBLE only when sure; drop the restore point

### Migration methods compared

| Method | Notes |
|---|---|
| GoldenGate or similar replication | Near-zero downtime; separate licence and design |
| Transportable tablespaces (TTS) | Simple method; same endianness or RMAN convert |
| Cross-platform TTS with incremental backups (XTTS) | Most widely used for large cross-platform moves; the final incremental shortens downtime |
| RMAN backup and restore | Level 0 backup then restore, or incremental forward on an image copy and switch |
| Export and import (Data Pump) | Traditional method; logical, cross-version |
| Data Guard (heterogeneous) | Only between supported platform combinations |

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### UPG-01: Pre-checks and statistics

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Complete the upgrade checklist.

**You need:** 12.2 practice database

**Step 1: Registry and invalid objects** (as `oracle`, SQL*Plus)

```sql
select comp_name, version, status from dba_registry;
select owner, object_name from dba_objects where status='INVALID' and owner like '%SYS%';
@?/rdbms/admin/utlrp.sql
```

**Step 2: Housekeeping** (as `oracle`, SQL*Plus)

```sql
exec dbms_stats.gather_dictionary_stats;
exec dbms_stats.gather_fixed_objects_stats;
purge dba_recyclebin;
select owner, db_link, host from dba_db_links;
```

> **Warning:** This step changes the system.
**Observe:** How many registry components did the lab database list?

<details><summary>Answer</summary>

15, all VALID (RAC OPTION OFF).

</details>

### UPG-02: Backup and guaranteed restore point

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Protect the database, and meet ORA-38785.

**You need:** 12.2 practice database; Recovery area

**Step 1: Try the restore point** (as `oracle`, SQL*Plus)

```sql
create restore point before_upgrade guarantee flashback database;
```

Sample output (your names and numbers will differ):

```text
ORA-38784
ORA-38785: Media recovery must be enabled for guaranteed restore point.
```

> **Warning:** This step changes the system.
**Step 2: Enable archiving and retry** (as `oracle`, SQL*Plus)

```sql
shutdown immediate
startup mount
alter database archivelog;
alter database open;
create restore point before_upgrade guarantee flashback database;
select name, time from v$restore_point;
```

Sample output (your names and numbers will differ):

```text
Restore point created.
BEFORE_UPGRADE
```

> **Warning:** This step changes the system.
**Predict:** Why does a guaranteed restore point need ARCHIVELOG?

<details><summary>Answer</summary>

Flashback needs the redo and the flashback logs kept; the guarantee depends on archived logs and a recovery area.

</details>

**Challenge:** Write the RMAN backup you would run as well.

<details><summary>Answer</summary>

backup database plus archivelog; (module 10).

</details>

### UPG-03: Run the preupgrade tool

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Generate and read the report and fixup scripts.

**You need:** 19c home; 12.2 database; preupgrade.jar

**Step 1: Run it with the target java** (as `oracle`, OS)

```bash
. oraenv  # source SID
/u01/app/oracle/product/19.0.0.0/dbhome_1/jdk/bin/java -jar /u01/app/oracle/product/19.0.0.0/dbhome_1/rdbms/admin/preupgrade.jar TERMINAL TEXT
```

**Step 2: File mode** (as `oracle`, OS)

```bash
mkdir -p /home/oracle/DEV/preupgrade
/u01/app/oracle/product/19.0.0.0/dbhome_1/jdk/bin/java -jar /u01/app/oracle/product/19.0.0.0/dbhome_1/rdbms/admin/preupgrade.jar FILE DIR /home/oracle/DEV/preupgrade
ls -l /home/oracle/DEV/preupgrade
```

Sample output (your names and numbers will differ):

```text
preupgrade.log
preupgrade_fixups.sql
postupgrade_fixups.sql
```

> **Warning:** This step changes the system.
**Observe:** Which item was REQUIRED on DEV and what was the value?

<details><summary>Answer</summary>

Raise DB_RECOVERY_FILE_DEST_SIZE to at least 8247 MB (it was 8016 MB).

</details>

**Knowledge check:** Tick the AUTOFIXUP items.

<details><summary>Answer</summary>

The two statistics items; the recovery area size is manual and the time zone is a post-upgrade manual task.

</details>

### UPG-04: Apply the fixups

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Run preupgrade_fixups.sql and handle manual items.

**You need:** UPG-03 completed

**Step 1: Fix the recovery area** (as `oracle`, SQL*Plus)

```sql
alter system set db_recovery_file_dest_size=12G scope=both;
show parameter db_recovery_file_dest_size
```

> **Warning:** This step changes the system.
**Step 2: Fixups** (as `oracle`, SQL*Plus)

```bash
@/u01/app/oracle/cfgtoollogs/DEV/preupgrade/preupgrade_fixups.sql
```

> **Warning:** This step changes the system.
**Predict:** Will rerunning the preupgrade tool still show the recovery area item?

<details><summary>Answer</summary>

No, once the size meets the minimum.

</details>

### UPG-05: Manual upgrade: startup upgrade

*45 minutes, Advanced. Run as `oracle`.*

**Goal:** Move the database files to the 19c home and open in upgrade mode.

**You need:** Fixups done; Backup and restore point; Listener stopped

> **Warning:** Practice database only. Keep the backup and the restore point.
**Step 1: Shutdown from 12c** (as `oracle`, SQL*Plus)

```sql
lsnrctl stop
sqlplus / as sysdba
shutdown immediate
```

> **Warning:** This step changes the system.
**Step 2: Copy and switch home** (as `oracle`, OS)

```bash
cp $OLD_HOME/dbs/orapwDEV $OLD_HOME/dbs/spfileDEV.ora /u01/app/oracle/product/19.0.0.0/dbhome_1/dbs/
export ORACLE_HOME=/u01/app/oracle/product/19.0.0.0/dbhome_1
export PATH=$ORACLE_HOME/bin:$PATH
which sqlplus
```

> **Warning:** This step changes the system.
**Step 3: Open in upgrade mode** (as `oracle`, SQL*Plus)

```sql
sqlplus / as sysdba
startup upgrade;
select name, open_mode, version, status from v$database, v$instance;
```

Sample output (your names and numbers will differ):

```text
READ WRITE 19.0.0.0.0 OPEN MIGRATE
```

> **Warning:** This step changes the system.
**Observe:** What status does v$instance show in upgrade mode?

<details><summary>Answer</summary>

OPEN MIGRATE.

</details>

### UPG-06: Manual upgrade: dbupgrade

*120 minutes, Advanced. Run as `oracle`.*

**Goal:** Run the upgrade and read the summary.

**You need:** UPG-05 completed; About two hours

**Step 1: Run dbupgrade** (as `oracle`, OS)

```bash
cd $ORACLE_HOME/bin
nohup ./dbupgrade &
ps -ef | grep catctl.pl
```

> **Warning:** This step changes the system.
**Step 2: Watch** (as `oracle`, OS)

```bash
cd $ORACLE_HOME/cfgtoollogs/DEV/upgrade<timestamp>
tail -f catupgrd0.log
```

Sample output (your names and numbers will differ):

```text
Serial  Phase #:0  [DEV] Files:1  Time: 62s
Phases [0-107]
```

**Step 3: Read the summary** (as `oracle`, OS)

```bash
# Oracle Database Release 19 Post-Upgrade Status Tool
# Grand Total Upgrade Time
```

Sample output (your names and numbers will differ):

```text
Total Upgrade Time: 01:35:56
Grand Total Upgrade Time: [0d:1h:37m:55s]
```

**Observe:** Which components took the longest?

<details><summary>Answer</summary>

Spatial (31 min) and Oracle Server (26 min); Multimedia took 10 min.

</details>

### UPG-07: Post-upgrade tasks

*45 minutes, Advanced. Run as `oracle`.*

**Goal:** Finish the upgrade correctly.

**You need:** UPG-06 completed

**Step 1: Restart and compile** (as `oracle`, SQL*Plus)

```sql
shutdown immediate
startup
@?/rdbms/admin/utlrp.sql
@/u01/app/oracle/cfgtoollogs/DEV/preupgrade/postupgrade_fixups.sql
```

> **Warning:** This step changes the system.
**Step 2: Validate** (as `oracle`, SQL*Plus)

```sql
select comp_name, version, status from dba_registry;
select * from v$version;
select version from v$timezone_file;
select owner, object_name from dba_objects where status='INVALID' and owner like '%SYS%';
```

**Step 3: Statistics and cleanup** (as `oracle`, SQL*Plus)

```bash
exec dbms_stats.gather_dictionary_stats;
exec dbms_stats.gather_fixed_objects_stats;
drop restore point before_upgrade;
```

> **Warning:** This step changes the system.
**Predict:** What does v$timezone_file show right after the upgrade?

<details><summary>Answer</summary>

Still 26 until DBMS_DST is run.

</details>

**Challenge:** When do you raise COMPATIBLE and why last?

<details><summary>Answer</summary>

After validation and the end of the rollback window; once raised, downgrade is not possible.

</details>

### UPG-08: Upgrade with DBUA

*90 minutes, Advanced. Run as `oracle`.*

**Goal:** Upgrade the TEST database with the GUI.

**You need:** 12.2 TEST database; X display or VNC; 19c home

**Step 1: Start the wizard** (as `oracle`, 19c home)

```bash
export ORACLE_HOME=/u01/app/oracle/product/19.0.0.0/dbhome_1
$ORACLE_HOME/bin/dbua
```

**Step 2: Walk the screens** (as `oracle`, DBUA)

```bash
# select database, review pre-checks, options, recovery, summary, upgrade
```

**Step 3: Verify** (as `oracle`, SQL*Plus)

```sql
select name, open_mode from v$database;
select comp_name, version, status from dba_registry;
```

**Knowledge check:** Tick what DBUA does for you.

<details><summary>Answer</summary>

The first three. The software must already be installed.

</details>

### UPG-09: AutoUpgrade analyze

*45 minutes, Intermediate. Run as `oracle`.*

**Goal:** Produce and read the analyze report.

**You need:** autoupgrade.jar; 12.2 UAT database

**Step 1: Config and analyze** (as `oracle`, OS)

```bash
java -jar autoupgrade.jar -create_sample_file config
vi UAT_config.cfg
java -jar autoupgrade.jar -config UAT_config.cfg -mode ANALYZE
upg> lsj
```

> **Warning:** This step changes the system.
**Step 2: Read the status log** (as `oracle`, OS)

```bash
more /u01/patches/upgrade/19c-autoupg/cfgtoollogs/upgrade/auto/status/status.log
```

Sample output (your names and numbers will differ):

```text
[Stage Name] PRECHECKS
[Status] FAILURE
[ARCHIVE_MODE_ON]
```

**Troubleshooting:** Analyze fails with ARCHIVE_MODE_ON. What do you do?

<details><summary>Answer</summary>

Enable ARCHIVELOG (startup mount; alter database archivelog; open) and run analyze again.

</details>

### UPG-10: AutoUpgrade deploy

*120 minutes, Advanced. Run as `oracle`.*

**Goal:** Deploy the upgrade for UAT.

**You need:** Clean analyze from UPG-09

**Step 1: Deploy** (as `oracle`, OS)

```bash
java -jar autoupgrade.jar -config UAT_config.cfg -mode DEPLOY
upg> lsj
upg> status -job 100
```

> **Warning:** This step changes the system.
**Step 2: Validate** (as `oracle`, SQL*Plus)

```sql
select name, open_mode from v$database;
select comp_name, version, status from dba_registry;
```

**Observe:** Which stages appear in lsj?

<details><summary>Answer</summary>

Your own output: expect PRECHECKS, PREFIXUPS, DBUPGRADE, POSTCHECKS, POSTFIXUPS, POSTUPGRADE (names from the AutoUpgrade docs).

</details>

### UPG-11: Back out: flashback to the restore point

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Practice the rollback plan.

**You need:** A database with a guaranteed restore point; Old home still present

> **Warning:** Practice database only.
**Step 1: Flash back from the OLD home** (as `oracle`, SQL*Plus)

```sql
shutdown immediate
# switch ORACLE_HOME and environment to the 12.2 home
startup mount;
flashback database to restore point before_upgrade;
alter database open resetlogs;
```

> **Warning:** This step changes the system.
**Step 2: Check** (as `oracle`, SQL*Plus)

```sql
select name, open_mode from v$database;
select * from v$version;
```

**Predict:** Which home must you start from to flash back?

<details><summary>Answer</summary>

The old (12.2) home; the database is again a 12.2 database after flashback.

</details>

### UPG-12: Upgrade troubleshooting drill

*35 minutes, Advanced. Run as `oracle`.*

**Goal:** Handle five upgrade faults from the symptom.

**You need:** Lab

**Step 1: Partner injects faults** (as `oracle`, Lab)

```bash
# examples: NOARCHIVELOG, small recovery area, invalid objects, wrong ORACLE_HOME, stale statistics
```

> **Warning:** This step changes the system.
**Step 2: Diagnose** (as `oracle`, OS and SQL*Plus)

```sql
cat preupgrade.log
show parameter db_recovery_file_dest_size
select log_mode from v$database;
echo $ORACLE_HOME
```

**Troubleshooting:** The database opens with ORA-00704 in upgrade mode from the wrong home. First action?

<details><summary>Answer</summary>

Check ORACLE_HOME, PATH and oratab; use the 19c home for startup upgrade.

</details>

**Troubleshooting:** Upgrade stops: ORA-19809 limit exceeded for recovery files. First action?

<details><summary>Answer</summary>

Increase db_recovery_file_dest_size or back up and delete archived logs, then resume.

</details>

**Knowledge check:** Tick the best first step.

<details><summary>Answer</summary>

Read the logs.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Check | `java -jar preupgrade.jar TERMINAL TEXT \| FILE DIR <dir> (19c home java and jar)` |
| Fixups | `@preupgrade_fixups.sql ... @postupgrade_fixups.sql` |
| Restore point | `create restore point r guarantee flashback database;` |
| Upgrade mode | `startup upgrade;` |
| Run | `dbupgrade (catctl.pl -n 4 catupgrd.sql)` |
| After | `@?/rdbms/admin/utlrp.sql; utlusts.sql; catuppst.sql` |
| AutoUpgrade | `java -jar autoupgrade.jar -config f.cfg -mode analyze\|deploy` |
| Back out | `flashback database to restore point r; (from the old home)` |
| Finish | `compatible='19.0.0'; drop restore point r;` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-38784 / 38785 | Guaranteed restore point needs ARCHIVELOG |
| ARCHIVE_MODE_ON (AutoUpgrade) | Enable ARCHIVELOG |
| ORA-19809 / ORA-19804 | Recovery area full: enlarge or clean |
| ORA-01092 / ORA-00704 | Opened a database from the wrong home or without upgrade mode |
| Components INVALID | Check upgrade logs; rerun utlrp.sql |
| Time zone warning | DBMS_DST upgrade after the upgrade |

## Check your understanding

**upgrade**

1. Is an upgrade done in place?
   <details><summary>Answer</summary>

   No, always into a new home (out-of-place)

   </details>
2. Which tool produces the fixup scripts?
   <details><summary>Answer</summary>

   preupgrade.jar (or AutoUpgrade analyze)

   </details>
3. Startup mode for manual upgrade?
   <details><summary>Answer</summary>

   startup upgrade

   </details>
4. Which script drives the upgrade?
   <details><summary>Answer</summary>

   catctl.pl catupgrd.sql, via dbupgrade

   </details>
5. Why did the restore point fail on DEV?
   <details><summary>Answer</summary>

   NOARCHIVELOG

   </details>
6. What does COMPATIBLE do after the upgrade?
   <details><summary>Answer</summary>

   Raising it blocks downgrade; set it last

   </details>
7. Which releases upgrade directly to 19c?
   <details><summary>Answer</summary>

   11.2.0.4, 12.1.0.2, 12.2.0.1, 18c

   </details>

### Key takeaways

- Upgrade is out-of-place
- preupgrade, backup and restore point first
- startup upgrade and dbupgrade for manual
- AutoUpgrade analyze then deploy
- Postupgrade: fixups, utlrp, time zone, statistics
- COMPATIBLE last

## References

**Oracle documentation**

- Database Upgrade Guide 19c
- AutoUpgrade documentation and MOS 2485457.1
- Preupgrade information tool (MOS 884522.1)
- Globalization Support Guide: DBMS_DST

**material**

- 
- Upgrade Oracle Database Manually from 12c to 19c (Word document)

**Related modules**

- 09 Multitenant (non-CDB to PDB)
- 10 and 11 RMAN (backup, flashback restore)
- 12 Patching
