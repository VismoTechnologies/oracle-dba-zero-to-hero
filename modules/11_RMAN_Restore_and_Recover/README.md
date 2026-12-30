# Module 11: RMAN Restore and Recover

> Failures, restore, complete and point-in-time recovery, incarnations, table recovery and duplicate

## What you will learn

**Diagnose**

- Classify a failure
- Know what instance recovery does by itself
- Choose restore, recover or flashback

**Repair**

- Datafile, tablespace, control file, spfile, redo log loss
- Complete and point-in-time recovery
- Block, table and tablespace recovery

**Rebuild**

- Restore to a new host
- RMAN duplicate
- Read incarnations and RESETLOGS

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. Data Recovery Advisor commands are deprecated in 19c (available in 11g and 12c). RECOVER TABLE needs 12c or later. DUPLICATE ... BACKUP LOCATION needs 12.2 or later; verify on 11g. Restore from service needs 12c or later.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Part of your job

**Protect**

- Keep the database from failing where possible
- Raise mean time between failures (MTBF)
- Add redundancy to critical components

**Recover**

- Lower mean time to recover (MTTR)
- Minimise data loss
- Practice the procedure before you need it

> **Note:** The DBA protects the database, raises MTBF, adds redundancy and lowers MTTR.

### Categories of failure

| Failure | Typical cause | Who fixes it |
|---|---|---|
| Statement | Bad SQL, space or privilege error | User or DBA; statement rolls back |
| User process | Client crashes or disconnects | PMON cleans up automatically |
| Network | Listener or network down | Restore the network; sessions reconnect |
| User error | Wrong DELETE, DROP TABLE | DBA: flashback or recover table |
| Instance | Power loss, SHUTDOWN ABORT, OS crash | Automatic instance recovery at startup |
| Media | Datafile, disk or control file lost | DBA: restore and recover from backup |

> **Note:** Only user error, application error and media failure normally need DBA repair (Oracle 19c Backup and Recovery User's Guide).

### Data failure examples

| Kind | Example |
|---|---|
| Inaccessible components | Datafile missing at OS level, wrong permissions, tablespace offline |
| Physical corruption | Block checksum failure, invalid block header |
| Logical corruption | Inconsistent dictionary, corrupt row piece or index entry |
| Inconsistency | Control file older or newer than datafiles and redo logs |
| I/O failure | Open file limit exceeded, channel or network error |

### Instance failure: what Oracle does alone

1. **Startup:** Files are out of sync after the crash
2. **Roll forward:** Redo applied to datafiles from the checkpoint position
3. **Open:** Database opens for users
4. **Roll back:** Uncommitted changes undone using undo

> **Note:** No DBA command is needed; startup performs instance (crash) recovery from the online redo logs.

### Why crash recovery works

**CKPT**

- Updates datafile headers and control file with checkpoint information
- Signals DBWn at full checkpoints

**Redo and LGWR**

- Redo records every change
- LGWR writes at commit, when one-third full, every three seconds, before DBWn writes, before a clean shutdown

**Your part**

- Multiplex redo log groups
- Keep at least two members per group
- Never delete redo files at OS level

### Tune instance recovery time

*SQL*Plus as sysdba*

```sql
SQL> show parameter fast_start_mttr_target
SQL> alter system set fast_start_mttr_target = 60 scope=both;
SQL> select target_mttr, estimated_mttr, recovery_estimated_ios from v$instance_recovery;
SQL> select * from v$mttr_target_advice;
```

> **Note:** Value is seconds. Default 0 (disabled); maximum 3600 (one hour).

> **Tip:** A lower target means more frequent checkpoints and more DBWn writes.

### Configure for recoverability

- **Schedule regular backups:** Level 0 weekly, level 1 daily, archive logs often
- **Multiplex control files:** At least two copies on separate disks
- **Multiplex redo log groups:** Two or more members per group, on different disks
- **Retain archived redo logs:** ARCHIVELOG mode plus a fast recovery area

**Fast recovery area**

- FRA: DB_RECOVERY_FILE_DEST and _SIZE
- Multiplexing costs a little I/O

### Check your protection quickly

*SQL*Plus as sysdba*

```sql
SQL> select log_mode from v$database;
SQL> select name from v$controlfile;
SQL> select group#, member from v$logfile order by 1;
SQL> select dbid, name, current_scn from v$database;
SQL> select * from v$recovery_file_dest;
```

> **Warning:** Only one control file or one redo member per group is a single point of failure.

> **Tip:** Record DBID now; you need it if the control file is ever lost.

### Restore versus recover versus duplicate

| Restore and recover | Duplicate (clone) |
|---|---|
| Same database, same name and DBID | New database, new name and new DBID |
| Restore brings files back from backup | Built from backups or from the live source |
| Recover applies redo to roll them forward | Used for DEV, TEST, UAT, standby |

> **Note:** Restore = copy files back. Recover = apply changes. A restore without recovery leaves files inconsistent.

### What RMAN can restore

| Object | Command |
|---|---|
| Whole database | restore database; |
| Tablespace | restore tablespace users; |
| Datafile | restore datafile 4; |
| Control file | restore controlfile from autobackup; |
| Archived logs | restore archivelog from sequence 100 until sequence 120; |
| Server parameter file | restore spfile from autobackup; |

### How RMAN chooses a backup

**Selection**

- Most recent backup, or the most recent before an UNTIL clause
- Image copy preferred to a backupset if both are from the same time

**Failover**

- Corrupt or missing piece: RMAN tries another copy automatically
- Message: failover to piece handle=...

**Optimisation**

- A datafile already in place with a matching header is skipped
- Header check only; use RESTORE ... FORCE to override

### Restore to a new location

*RMAN; SET NEWNAME then SWITCH*

```bash
RMAN> run {
 set newname for datafile 4 to '/u02/oradata/DEVDB/users01.dbf';
 restore datafile 4;
 switch datafile 4;
 recover datafile 4;
}
```

> **Note:** SWITCH updates the control file so the restored file becomes the current datafile.

> **Tip:** Use this when the old disk is gone.

### Types of media recovery

| Type | What it does | Needs |
|---|---|---|
| Complete | Roll forward to the present, no data lost | Backup plus all archived and online redo |
| Database point in time (DBPITR) | Roll forward to a chosen time, SCN or sequence | OPEN RESETLOGS afterwards |
| Tablespace point in time (TSPITR) | Rewind selected tablespaces only | Auxiliary instance |
| Block media recovery | Repair individual blocks | Full or level 0 backup, ARCHIVELOG |
| Flashback Database | Rewind the whole database without restore | Flashback logs enabled in advance |

### Database incarnations

- **Incarnation 1:** Starts at SCN 1 when the database is created
- **OPEN RESETLOGS:** Creates incarnation 2 and resets log sequence to 1
- **Incarnation 3:** Another RESETLOGS after another point-in-time recovery

**Why it matters**

- Same SCN can exist in two incarnations
- Archive logs only apply to the matching incarnation
- Backups on the wrong path are 'orphaned'

### What OPEN RESETLOGS does

**Redo logs**

- Archives current online logs if they are accessible
- Erases them and resets sequence to 1
- Creates missing redo log files

**Control and files**

- Starts a new redo thread record in the control file
- Stamps datafiles, redo and later archives with a new RESETLOGS SCN

**After it**

- A new backup is optional in 19c
- Old backups can still be used with all archive logs after them

> **Note:** Oracle 19c: you can recover through RESETLOGS if you have all archived logs since the backup and one control file.

### Look at incarnations

*RMAN and SQL*Plus*

```sql
RMAN> list incarnation of database;
SQL> select incarnation#, resetlogs_change#, resetlogs_time, status from v$database_incarnation;
RMAN> reset database to incarnation 2;
SQL> select incarnation#, status from v$database_incarnation;
```

> **Note:** Required when you restore or recover to an SCN in a non-current incarnation.

> **Warning:** Check the incarnation before you restore after an earlier point-in-time recovery.

### To open a database

**Control files**

- All present
- All synchronised

**Datafiles**

- All online files present
- All online files synchronised

**Redo logs**

- At least one member of each group present

> **Note:** NOMOUNT needs the parameter file, MOUNT needs control files, OPEN needs datafiles and redo.

### What file is needed at which stage

| Stage | Needs |
|---|---|
| Shutdown | Nothing |
| NOMOUNT | Parameter file (spfile or pfile) |
| MOUNT | Control file(s) |
| OPEN | Datafiles and online redo log files |

### Failure and first action

| What is lost | Database state | Action |
|---|---|---|
| One redo member | Open | Drop and re-add the member |
| Noncritical datafile, ARCHIVELOG | Open | Offline it, restore, recover, online |
| SYSTEM, SYSAUX or UNDO datafile | May abort | Shutdown abort, mount, restore, recover, open |
| Datafile, NOARCHIVELOG | Open or down | Restore whole database from the last consistent backup |
| One control file | Aborts | Copy a surviving copy over it |
| All control files | Aborts | NOMOUNT, restore from autobackup, mount, recover, resetlogs |
| spfile | Running or down | Restore spfile from autobackup, then start |

### Decision flow for a datafile problem

1. **Which file?:** SYSTEM, SYSAUX, UNDO or other
2. **Database mode:** ARCHIVELOG or NOARCHIVELOG
3. **Database state:** Open, mounted or down
4. **Pick the path:** Offline repair, mount repair or full restore

> **Tip:** Non-system datafile in ARCHIVELOG mode is the easy case: repair while the database stays open.

### Datafile lost while the database is open

*RMAN; ARCHIVELOG mode, non-system datafile*

```sql
RMAN> report schema;
SQL> alter database datafile 4 offline;
RMAN> restore datafile 4;
RMAN> recover datafile 4;
SQL> alter database datafile 4 online;
SQL> select file#, status from v$datafile where file#=4;
```

> **Note:** Dbf deleted at OS level; datafile 4 repaired this way.

> **Tip:** Users of other tablespaces keep working.

### Datafile lost, database not open

*RMAN; instance mounted*

```sql
SQL> startup mount;
RMAN> restore datafile 4;
RMAN> recover datafile 4;
SQL> alter database open;
RMAN> list failure;  -- deprecated in 19c, see later slides
```

> **Note:** Scenario: restore datafile 4; recover datafile 4; then open.

> **Warning:** The last line is for 11g and 12c only. Oracle removed Data Recovery Advisor commands in 19c.

### Use an image copy: switch to copy

*RMAN; fastest repair when an image copy exists*

```sql
RMAN> backup as copy datafile 4 format '/u01/backup/users01_%U.dbf';
datafile 4 is now lost
SQL> alter database datafile 4 offline;
RMAN> switch datafile 4 to copy;
RMAN> recover datafile 4;
SQL> alter database datafile 4 online;
```

> **Note:** Scenario: switch datafile 4 to copy while the database is open.

> **Note:** No restore copy time: the copy simply becomes the datafile. Move it back later in a quiet window.

### All datafiles of a tablespace lost

*RMAN*

```sql
RMAN> report schema;
SQL> alter tablespace users offline immediate;
RMAN> restore tablespace users;
RMAN> recover tablespace users;
SQL> alter tablespace users online;
```

> **Note:** Scenario: restore tablespace users; recover tablespace users.

> **Note:** Works with the database open for any tablespace except SYSTEM and UNDO.

### SYSTEM or UNDO datafile lost

*RMAN; database cannot stay open*

```sql
SQL> shutdown abort
SQL> startup mount
RMAN> restore datafile 1;
RMAN> recover datafile 1;
SQL> alter database open;
```

> **Note:** The instance may or may not shut down; if it does not, use SHUTDOWN ABORT.

> **Warning:** The online datafile for SYSTEM cannot be taken offline.

### NOARCHIVELOG mode: datafile lost

1. **Shut down:** Stop the instance if it is not already down
2. **Restore the whole database:** Datafiles and control files from the last consistent backup
3. **Open:** alter database open resetlogs;
4. **Re-enter changes:** Everything since the last backup is lost

> **Warning:** This is why production databases run in ARCHIVELOG mode.

### NOARCHIVELOG with incremental backups

*RMAN; from the Oracle 19c guide, consistent backups only*

```sql
RMAN> startup force mount;
RMAN> restore database from tag 'consistent_whole_backup';
RMAN> recover database noredo;
RMAN> alter database open resetlogs;
```

> **Note:** NOREDO tells RMAN there are no archived logs to apply; it applies incrementals only.

> **Warning:** Backups must be taken with the database closed (mounted).

### Full restore and recover after a total loss

1. **Nomount:** startup nomount pfile=...;
2. **Restore control file:** restore controlfile from autobackup;
3. **Mount:** alter database mount;
4. **Restore + recover:** restore database; recover database;
5. **Open:** alter database open resetlogs;

### Restore and recover the database

*RMAN; control file intact*

```sql
$ rman target /
RMAN> sql 'alter database mount';
RMAN> list backup of database summary;
RMAN> restore database;
RMAN> recover database;
RMAN> restore archivelog all;
RMAN> sql 'alter database open';
```

> **Note:** Version restored from /u01/backup/RMAN/LEVEL0 and recovered from LEVEL1 using 'from' clauses.

> **Tip:** RMAN fetches archived logs it needs automatically; restore archivelog all is optional.

### Control file lost: restore from the backup piece

*RMAN; control file lost, instance down*

```sql
SQL> startup nomount;
RMAN> restore controlfile from '/u01/backup/RMAN/LEVEL0/c-1077441943-20240719-00';
RMAN> sql 'alter database mount';
RMAN> restore database;
RMAN> recover database;
RMAN> sql 'alter database open resetlogs';
```

> **Note:** Scenario restored the control file from a known backup piece path.

> **Note:** RESETLOGS is always required after recovery with a backup control file.

### Control file lost: restore from autobackup

*RMAN; no catalog, set the DBID first*

```sql
SQL> startup nomount;
RMAN> set dbid 1077441943;
RMAN> restore controlfile from autobackup;
RMAN> alter database mount;
RMAN> restore database;
RMAN> recover database;
RMAN> alter database open resetlogs;
```

> **Note:** Autobackup uses a well-known file name, so RMAN finds it without a repository.

> **Warning:** Without a catalog, record DBID somewhere safe before you need it.

### Control file loss: three cases

| Case | Action |
|---|---|
| One copy lost, others good | Shut down, copy a good control file over the lost one, start |
| All lost, autobackup exists | NOMOUNT, set dbid, restore from autobackup, mount, recover, open resetlogs |
| All lost, no backup | Recreate with CREATE CONTROLFILE from a trace file (backup controlfile to trace) |

> **Tip:** Txt'.

### Control file in ASM

*RMAN; copy existing control file in NOMOUNT*

```sql
SQL> startup nomount;
RMAN> restore controlfile from '+DATA/orcl/controlfile/current.260.695209463';
RMAN> alter database mount;
RMAN> alter database open;
```

> **Tip:** Use the control_files parameter to see where copies live.

### Redo log member lost

*SQL*Plus; group still has another member*

```sql
SQL> select group#, status, member from v$logfile order by 1;
SQL> alter database drop logfile member '/u01/app/oracle/oradata/DEVDB/redo02b.log';
SQL> alter database add logfile member '/u01/app/oracle/oradata/DEVDB/redo02b.log' to group 2;
if the group is archived and not current
SQL> alter database clear logfile group 2;
```

> **Note:** Operation is not affected; the alert log reports the missing member.

> **Warning:** Clearing an unarchived group makes earlier backups unusable beyond that point; take a new backup.

### If all members of a log group are lost

**Inactive, archived**

- clear logfile group n;
- No data lost

**Inactive, not archived**

- clear unarchived logfile group n;
- Take a new full backup immediately

**Current or active group**

- Incomplete recovery up to the lost log
- Open resetlogs; later changes are lost

### Recovery targets: UNTIL options

| Clause | Example | Stops |
|---|---|---|
| until time | set until time "to_date('2024-07-19 09:19:59','yyyy-mm-dd hh24:mi:ss')"; | At that time |
| until scn | set until scn 1250004; | Before that SCN |
| until sequence | set until sequence 45 thread 1; | Before log 45 |
| restore point | set until restore point before_upgrade; | At the point |
| until cancel | recover database until cancel; (SQL*Plus) | When you type CANCEL |

> **Warning:** Oracle: to apply log n and stop, use UNTIL SEQUENCE n+1.

### Point-in-time recovery

*RMAN; database mounted*

```sql
SQL> shutdown immediate
SQL> startup mount
RMAN> run {
 set until time "to_date('2024-07-19 09:19:59','yyyy-mm-dd hh24:mi:ss')";
 restore database;
 recover database;
}
RMAN> alter database open resetlogs;
```

> **Warning:** Everything after the chosen time is discarded. Check the target time twice.

> **Note:** Target time example: 09:19:59.

### Check before opening with RESETLOGS

*RMAN and SQL*Plus; documented technique*

```sql
RMAN> alter database open read only;
SQL> select count(*) from hr.employees;
not what you wanted? recover to a different time
RMAN> shutdown immediate;
RMAN> startup mount;
RMAN> run { set until time '...'; restore database; recover database; }
RMAN> alter database open resetlogs;
```

> **Note:** Oracle 19c: after DBPITR you may open read-only to verify the data before RESETLOGS.

> **Tip:** Saves a wasted RESETLOGS if the target time was wrong.

### Cold backup recovery

1. **Simulate the failure:** Delete spfile, control files and datafiles at OS level
2. **Shutdown abort:** Or kill the instance processes
3. **Restore files:** Copy spfile, control files, datafiles, redo from the cold backup
4. **Start and verify:** startup nomount, mount, open; check the dummy tables

> **Note:** The cold backup is consistent, so no redo is applied.

### Hot backup: all datafiles lost

1. **Delete datafiles:** At OS level, then shutdown abort
2. **Restore from the hot backup:** Copy datafiles back from the begin/end backup copy
3. **Mount and recover:** startup mount; recover database;
4. **Open:** alter database open;

> **Note:** Archived logs since the backup must be available.

### Hot backup: datafiles and control files lost

*SQL*Plus; user-managed recovery with a backup control file*

```sql
SQL> startup mount
SQL> recover database using backup controlfile until cancel;
type AUTO to apply archive logs
SQL> recover database using backup controlfile until cancel;
type CANCEL
SQL> alter database open resetlogs;
SQL> archive log list
```

> **Note:** RESETLOGS starts a new incarnation and log sequence 1.

> **Warning:** Without RMAN, the DBA must find and supply every log. Prefer RMAN.

### Restore the spfile

*RMAN; spfile lost*

```sql
RMAN> startup force nomount;  -- RMAN starts a dummy instance
RMAN> set dbid 1077441943;
RMAN> restore spfile from autobackup;
RMAN> restore spfile to '/tmp/spfileDEVDB.ora' from autobackup;
RMAN> startup force;
SQL> create pfile='/tmp/initDEVDB.ora' from spfile;
```

> **Note:** Scenarios restored spfile with and without a recovery catalog; with a catalog, set dbid is not needed.

> **Note:** With no catalog and no spfile, RMAN starts a dummy instance to read the autobackup.

### Corrupt blocks

*RMAN; ARCHIVELOG, full or level 0 backup*

```sql
RMAN> backup validate database archivelog all;
SQL> select * from v$database_block_corruption;
RMAN> recover datafile 4 block 147;
RMAN> recover corruption list;
$ dbv file=/u01/app/oracle/oradata/DEVDB/users01.dbf blocksize=8192
```

> **Note:** Scenario: recover datafile 4 block 147 after a corruption was found.

> **Note:** Oracle 19c: block recovery cannot use a level 1 or proxy backup.

### Restore on a new host

**Prepare**

- Install the same Oracle home and patch level
- Create directories and password file
- Copy backups or make them visible

**Restore**

- Start nomount with an edited pfile
- set dbid, restore spfile and control file
- Use SET NEWNAME for new paths, then SWITCH

**Recover**

- recover database until sequence n+1
- alter database open resetlogs

> **Deep dive:** Oracle 19c, Restoring a Database on a New Host. Not run in the lab; test the procedure on a spare host.

### Restore files over the network

*RMAN; 12c and later; from the Oracle 19c guide*

```bash
$ rman target 'sbu@main as sysbackup'
RMAN> set encryption algorithm 'AES128';
RMAN> restore datafile '/oradata/datafiles/sales.dbf' from service standby_tns section size 120m;
RMAN> recover datafile '/oradata/datafiles/sales.dbf' from service standby_tns;
```

> **Note:** FROM SERVICE copies a datafile from a primary or standby without a backup.

> **Warning:** Ora needs the service entry.

### Recover a table (12c and later)

*RMAN; database open, ARCHIVELOG, backups and archive logs available*

```sql
RMAN> recover table hr.mallik
 until time "to_date('2024-07-19 09:58:00','yyyy-mm-dd hh24:mi:ss')"
 auxiliary destination '/u01/aux'
 remap table hr.mallik:mallik_restored;
SQL> select count(*) from hr.mallik_restored;
```

> **Note:** MALLIK dropped at 09:59; recover to before the drop.

> **Note:** RMAN builds an auxiliary instance, exports the table with Data Pump and imports it.

### Recover table: rules and options

| Item | Detail |
|---|---|
| Requires | ARCHIVELOG mode, read-write database, control file autobackup ON, backups since before the loss |
| Cannot recover | Tables owned by SYS or in SYSTEM or SYSAUX |
| Output choices | Import into the database, or NOTABLEIMPORT with DUMP FILE and DATAPUMP DESTINATION |
| Rename | REMAP TABLE schema.old:new or REMAP TABLESPACE |
| Space | Auxiliary destination needs room for SYSTEM, SYSAUX, UNDO and the table's tablespace |

### Other rewind options

**Flashback Table and Query**

- Uses undo
- No restore, no downtime
- Limited by undo retention

**Flashback Database**

- Needs flashback logging in advance and a FRA
- flashback database to timestamp ...; open resetlogs

**TSPITR**

- Rewind one tablespace
- Uses an auxiliary instance

> **Deep dive:** Flashback features do not need RMAN restore; they are listed in the Oracle guide as data repair techniques.

### RMAN duplicate: workflow

1. **Prepare the auxiliary instance:** pfile, directories, password file for TESTDB
2. **Start it in NOMOUNT:** startup nomount pfile='.../initTESTDB.ora';
3. **Connect:** rman target / auxiliary sys@TESTDB, or auxiliary / only
4. **Run duplicate:** backup-based or active; set file name conversion
5. **Verify:** select name, open_mode, dbid from v$database;

### Duplicate from backup

*RMAN; connected to the auxiliary instance*

```sql
$ rman auxiliary /
RMAN> duplicate target database to TESTDB backup location '/u01/backup' nofilenamecheck;
SQL> select name, open_mode from v$database;
```

> **Note:** Auxiliary connect and backup location '/u01/backup'.

> **Warning:** Nofilenamecheck only when the paths differ or the host differs. On the same host use db_file_name_convert and log_file_name_convert.

### Duplicate from the active database

*RMAN; documented option, not run in the lab*

```bash
$ rman target sys@DEVDB auxiliary sys@TESTDB
RMAN> duplicate target database to TESTDB from active database
 spfile set db_unique_name='TESTDB'
 set db_file_name_convert='/DEVDB/','/TESTDB/'
 nofilenamecheck;
```

> **Note:** Active duplicate copies datafiles over the network; no backup is needed.

> **Warning:** Needs the same password file for SYS on both sides and tnsnames entries.

### Restore and recover versus clone

- Restore keeps the DBID (981794806 in the example); connect with rman target /.
- Clone creates a new DBID (4155481397) using rman auxiliary / .
- Do not restore a copy next to the original under the same DBID if both register in one catalog.

### Duplicate options to confirm

| Option | Purpose | Status |
|---|---|---|
| backup location | Duplicate from files without connecting to the target | 12.2 and later; verify on your release |
| from active database | Network copy from the live database | 11g and later |
| for standby | Create a physical standby (module 14) | Confirmed in module 14: duplicate target database for standby from active database spfile ... set ... |
| dorecover / until | Roll forward to a point after copy | Use with backup-based duplicate |

### Data Recovery Advisor is deprecated in 19c

| Command or view | Status in 19c |
|---|---|
| LIST FAILURE, ADVISE FAILURE, REPAIR FAILURE, CHANGE FAILURE | Deprecated; no replacement feature |
| V$IR_FAILURE, V$IR_MANUAL_CHECKLIST, V$IR_REPAIR, V$IR_FAILURE_SET | Part of the deprecated feature |
| Instead | Use the alert log, RMAN VALIDATE, V$DATABASE_BLOCK_CORRUPTION and the procedures in this module |

### Common recovery errors

| Error | Meaning | Action |
|---|---|---|
| ORA-01113 / ORA-01110 | File needs media recovery | recover datafile or recover database |
| ORA-01157 / ORA-01110 | Cannot identify datafile | Restore the file |
| ORA-00205 / ORA-00202 | Cannot identify control file | Restore or copy the control file |
| RMAN-06023 | No backup found for the file | Check list backup, incarnation and tags |
| RMAN-06054 | Media recovery wants an unknown archive log | Use UNTIL SEQUENCE or restore the log |
| ORA-01152 | File not restored from a sufficiently old backup | Restore an older backup |
| ORA-01194 / ORA-01190 | Needs more recovery or from before RESETLOGS | Check incarnation and recover further |
| ORA-01547 | Recover succeeded but RESETLOGS would fail | Recover with a later target or check logs |

> **Note:** Read the last error in the stack first.

### Scenario: a table was dropped at 09:59

- **Report:** I dropped HR.MALLIK by mistake at 09:59.
- **DBA:** Do not restore the whole database. Is the table in the recycle bin?
- **Report:** I used PURGE.
- **DBA:** Then we recover the table until 09:58 into a new name.

### Scenario: every control file is gone

- **Report:** Startup stops: ORA-00205 cannot identify control file.
- **DBA:** Do you know the DBID and is autobackup on?
- **Report:** DBID is 1077441943. Autobackup is on.
- **DBA:** Nomount, set dbid, restore controlfile from autobackup, mount, recover, open resetlogs.

### Scenario: a datafile is lost on Monday morning

- **Report:** users01.dbf is missing; the database is up.
- **DBA:** Which tablespace and which mode?
- **Report:** USERS, ARCHIVELOG.
- **DBA:** Offline the datafile, restore, recover, online. No restart needed.

### Best practices

**Prepare**

- ARCHIVELOG with a FRA
- Autobackup ON and DBID written down
- Multiplexed control files and redo

**Practice**

- Restore to a spare host every quarter
- Time the restore and compare to RTO
- Keep a printed runbook

**Act safely**

- Back up the damaged files first if you can
- Read the alert log
- Take a fresh backup after RESETLOGS

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### RMANREC-01: Restore a lost datafile with the database open

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Repair a non-system datafile without a restart.

**You need:** ARCHIVELOG database with a recent backup (module 10); Practice system only

> **Warning:** You delete a datafile. Use a practice database.
**Step 1: Take a backup and a marker row** (as `oracle`, RMAN and SQL*Plus)

```sql
create table scott.t_rec (id number);
insert into scott.t_rec values (1); commit;
rman target /
backup tablespace users;
insert into scott.t_rec values (2); commit;
alter system switch logfile;
```

> **Warning:** This step changes the system.
**Step 2: Break it** (as `oracle`, OS shell)

```bash
rm /u01/app/oracle/oradata/DEVDB/users01.dbf
```

> **Warning:** This step changes the system.
**Step 3: Repair** (as `oracle`, SQL*Plus and RMAN)

```sql
alter database datafile 4 offline;
restore datafile 4;
recover datafile 4;
alter database datafile 4 online;
```

> **Warning:** This step changes the system.
**Step 4: Verify** (as `oracle`, SQL*Plus)

```sql
select * from scott.t_rec;
```

Illustrative output (your names and numbers will differ):

```text
ID
1
2
```

**Predict:** Will row 2 be present after recovery? Why?

<details><summary>Answer</summary>

Yes. The archived and online redo since the backup is applied, so committed row 2 returns.

</details>

**Knowledge check:** Tick the true statements.

<details><summary>Answer</summary>

True: 1 and 3.

</details>

### RMANREC-02: Datafile lost while the database is mounted

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Restore and recover a datafile from the mount state.

**You need:** RMANREC-01 done or a fresh backup

**Step 1: Break and restart** (as `oracle`, OS and SQL*Plus)

```sql
shutdown abort
rm /u01/app/oracle/oradata/DEVDB/users01.dbf
startup mount
```

Illustrative output (your names and numbers will differ):

```text
ORA-01157: cannot identify/lock data file 4
ORA-01110: data file 4: '/u01/app/oracle/oradata/DEVDB/users01.dbf'
```

> **Warning:** This step changes the system.
**Step 2: Repair** (as `oracle`, RMAN)

```sql
restore datafile 4;
recover datafile 4;
alter database open;
```

> **Warning:** This step changes the system.
**Observe:** At which startup stage did the error appear and why?

<details><summary>Answer</summary>

At OPEN. The control file (mount) was fine; datafiles are checked at open.

</details>

### RMANREC-03: Switch to an image copy

*30 minutes, Advanced. Run as `oracle`.*

**Goal:** Use an image copy as the new datafile.

**You need:** Space for an image copy

**Step 1: Create the copy** (as `oracle`, RMAN)

```bash
backup as copy datafile 4 format '/u01/backup/users01_copy.dbf';
```

> **Warning:** This step changes the system.
**Step 2: Lose the file and switch** (as `oracle`, OS and RMAN)

```bash
rm /u01/app/oracle/oradata/DEVDB/users01.dbf
sql 'alter database datafile 4 offline';
switch datafile 4 to copy;
recover datafile 4;
sql 'alter database datafile 4 online';
```

> **Warning:** This step changes the system.
**Step 3: Check** (as `oracle`, SQL*Plus)

```sql
select name from v$datafile where file#=4;
```

Illustrative output (your names and numbers will differ):

```text
/u01/backup/users01_copy.dbf
```

**Challenge:** Where does the datafile live now and how would you move it back?

<details><summary>Answer</summary>

In the backup directory. Back up as copy to the original path, switch to that copy and recover, in a quiet window.

</details>

### RMANREC-04: Restore a tablespace and a system datafile

*35 minutes, Advanced. Run as `oracle`.*

**Goal:** Handle a full tablespace loss and a SYSTEM datafile loss.

**You need:** Backups of the whole database

> **Warning:** SYSTEM recovery needs the instance down. Practice system only.
**Step 1: Tablespace USERS** (as `oracle`, RMAN)

```bash
sql 'alter tablespace users offline immediate';
restore tablespace users;
recover tablespace users;
sql 'alter tablespace users online';
```

> **Warning:** This step changes the system.
**Step 2: SYSTEM datafile** (as `oracle`, SQL*Plus and RMAN)

```sql
shutdown abort
startup mount
restore datafile 1;
recover datafile 1;
alter database open;
```

> **Warning:** This step changes the system.
**Predict:** Why can't SYSTEM be taken offline while the database is open?

<details><summary>Answer</summary>

The database needs the data dictionary to run; the instance cannot open without SYSTEM.

</details>

### RMANREC-05: Lose all control files

*35 minutes, Advanced. Run as `oracle`.*

**Goal:** Restore the control file from autobackup and open with RESETLOGS.

**You need:** CONTROLFILE AUTOBACKUP ON and a recent autobackup; DBID noted

> **Warning:** You remove every control file copy. Practice system only.
**Step 1: Note the DBID** (as `oracle`, RMAN)

```sql
rman target /
select dbid from v$database;
```

Illustrative output (your names and numbers will differ):

```text
DBID=1077441943
```

**Step 2: Break it** (as `oracle`, OS and SQL*Plus)

```sql
shutdown abort
rm /u01/app/oracle/oradata/DEVDB/control0*.ctl
startup mount
```

Illustrative output (your names and numbers will differ):

```text
ORA-00205: error in identifying control file
```

> **Warning:** This step changes the system.
**Step 3: Restore** (as `oracle`, RMAN)

```sql
startup nomount;
set dbid 1077441943;
restore controlfile from autobackup;
alter database mount;
recover database;
alter database open resetlogs;
```

> **Warning:** This step changes the system.
**Step 4: Check the incarnation** (as `oracle`, RMAN)

```bash
list incarnation of database;
```

**Observe:** What changed in the incarnation list?

<details><summary>Answer</summary>

A new current incarnation exists because of RESETLOGS.

</details>

**Troubleshooting:** restore controlfile from autobackup says no autobackup found. Next step?

<details><summary>Answer</summary>

Check the format (set controlfile autobackup format), use restore controlfile from '<piece>' or search with MAXDAYS and MAXSEQ.

</details>

### RMANREC-06: Redo log member loss

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Replace a lost redo member without downtime.

**You need:** Redo groups with two members

**Step 1: Identify and drop** (as `oracle`, SQL*Plus)

```sql
select group#, status, member from v$logfile order by 1;
alter database drop logfile member '/u01/app/oracle/oradata/DEVDB/redo02b.log';
```

> **Warning:** This step changes the system.
**Step 2: Add it back** (as `oracle`, SQL*Plus)

```sql
alter database add logfile member '/u01/app/oracle/oradata/DEVDB/redo02b.log' to group 2;
```

> **Warning:** This step changes the system.
**Observe:** Why can you not drop a member of the CURRENT group?

<details><summary>Answer</summary>

The instance is writing to it. Switch the log first, then drop when the group is no longer current.

</details>

### RMANREC-07: Point-in-time recovery

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Recover the database to a time before a bad change.

**You need:** ARCHIVELOG database and backups; Practice system only

> **Warning:** Incomplete recovery discards later changes.
**Step 1: Create data and note the time** (as `oracle`, SQL*Plus)

```sql
create table scott.t_pit as select * from dual;
select to_char(sysdate,'yyyy-mm-dd hh24:mi:ss') from dual;
drop table scott.t_pit purge;
```

> **Warning:** This step changes the system.
**Step 2: Recover until the time** (as `oracle`, RMAN)

```sql
shutdown immediate
startup mount
run { set until time "to_date('<time noted>','yyyy-mm-dd hh24:mi:ss')"; restore database; recover database; }
alter database open resetlogs;
```

> **Warning:** This step changes the system.
**Step 3: Verify** (as `oracle`, SQL*Plus)

```sql
select * from scott.t_pit;
select incarnation#, status from v$database_incarnation;
```

**Predict:** After this, can the old backup still be used?

<details><summary>Answer</summary>

Yes, with the archive logs; Oracle 19c can recover through RESETLOGS. A new backup is still recommended.

</details>

**Challenge:** Make the target an SCN instead of a time. Which command do you use?

<details><summary>Answer</summary>

set until scn <n>; or until sequence n+1.

</details>

### RMANREC-08: Incarnations

*20 minutes, Advanced. Run as `oracle`.*

**Goal:** Read incarnation history after RESETLOGS.

**You need:** RMANREC-07 done

**Step 1: List** (as `oracle`, RMAN and SQL*Plus)

```sql
list incarnation of database;
select incarnation#, resetlogs_change#, status from v$database_incarnation;
```

**Observe:** Which incarnation is the parent of the current one?

<details><summary>Answer</summary>

The incarnation that was current before the last OPEN RESETLOGS.

</details>

**Troubleshooting:** A restore to an old SCN returns RMAN-06023 after a RESETLOGS. Why?

<details><summary>Answer</summary>

The SCN may belong to an earlier incarnation. Use reset database to incarnation n, then restore.

</details>

### RMANREC-09: Recover a dropped table

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Bring a table back with RECOVER TABLE.

**You need:** ARCHIVELOG, backups, autobackup ON; Space under /u01/aux

**Step 1: Create and drop** (as `oracle`, SQL*Plus)

```sql
create table hr.mallik as select * from hr.employees;
select to_char(sysdate,'yyyy-mm-dd hh24:mi:ss') from dual;
alter system switch logfile;
drop table hr.mallik purge;
```

> **Warning:** This step changes the system.
**Step 2: Recover** (as `oracle`, RMAN)

```bash
mkdir -p /u01/aux
recover table hr.mallik until time "to_date('<time noted>','yyyy-mm-dd hh24:mi:ss')" auxiliary destination '/u01/aux' remap table hr.mallik:mallik_restored;
```

> **Warning:** This step changes the system.
**Step 3: Verify** (as `oracle`, SQL*Plus)

```sql
select count(*) from hr.mallik_restored;
```

Illustrative output (your names and numbers will differ):

```text
107
```

**Predict:** Why does the recovery need an auxiliary destination?

<details><summary>Answer</summary>

RMAN builds a temporary instance, restores SYSTEM, SYSAUX, UNDO and the table's tablespace there, then exports and imports the table.

</details>

### RMANREC-10: Restore the spfile

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Recover a lost server parameter file from autobackup.

**You need:** Autobackup ON; DBID noted

**Step 1: Lose and restore** (as `oracle`, OS and RMAN)

```sql
shutdown immediate
mv $ORACLE_HOME/dbs/spfileDEVDB.ora /tmp/spfileDEVDB.ora.bak
rman target /
startup force nomount;
set dbid 1077441943;
restore spfile from autobackup;
startup force;
```

> **Warning:** This step changes the system.
**Troubleshooting:** RMAN cannot find the spfile autobackup. List two ways to continue.

<details><summary>Answer</summary>

Use restore spfile from '<piece>' if the piece is known, or build a pfile by hand from the alert log parameters.

</details>

### RMANREC-11: Duplicate from backup

*50 minutes, Advanced. Run as `oracle`.*

**Goal:** Create TESTDB from DEVDB backups.

**You need:** Backups in /u01/backup; Same or second host with Oracle home; Password file and pfile for TESTDB

**Step 1: Prepare the auxiliary** (as `oracle`, OS and SQL*Plus)

```sql
export ORACLE_SID=TESTDB
orapwd file=$ORACLE_HOME/dbs/orapwTESTDB password=<password> entries=5
startup nomount pfile='$ORACLE_HOME/dbs/initTESTDB.ora';
```

> **Warning:** This step changes the system.
**Step 2: Duplicate** (as `oracle`, RMAN)

```bash
rman auxiliary /
duplicate target database to TESTDB backup location '/u01/backup' nofilenamecheck;
```

> **Warning:** This step changes the system.
**Step 3: Verify** (as `oracle`, SQL*Plus)

```sql
select name, dbid, open_mode from v$database;
```

Illustrative output (your names and numbers will differ):

```text
TESTDB  <new dbid>  READ WRITE
```

**Observe:** How does the DBID of TESTDB compare with DEVDB and why?

<details><summary>Answer</summary>

It is different. DUPLICATE creates a new database identity; restore keeps the original DBID.

</details>

**Troubleshooting:** Duplicate fails with RMAN-06023 for a datafile. What do you check?

<details><summary>Answer</summary>

That the backup location contains all pieces, the incarnation, and that the until clause (if any) has a matching backup.

</details>

### RMANREC-12: Cold backup recovery

*35 minutes, Beginner. Run as `oracle`.*

**Goal:** Restore a database from a cold backup after losing all files.

**You need:** Cold backup from module 10; Practice database

> **Warning:** You delete every database file. Practice database only.
**Step 1: Fail** (as `oracle`, OS)

```sql
shutdown abort
rm <spfile> <control files> <datafiles> <redo logs>
```

> **Warning:** This step changes the system.
**Step 2: Restore from the cold copy** (as `oracle`, OS and SQL*Plus)

```sql
cp /u01/backup/COLD/spfileDEVDB.ora $ORACLE_HOME/dbs/
startup nomount
show parameter control_files
cp /u01/backup/COLD/control0*.ctl <control file path>
alter database mount;
cp /u01/backup/COLD/*.dbf <datafile path>
alter database open;
```

> **Warning:** This step changes the system.
**Observe:** Why was no recovery step needed?

<details><summary>Answer</summary>

A cold backup is consistent, so the files need no redo to open.

</details>

### RMANREC-13: Block recovery

*30 minutes, Advanced. Run as `oracle`.*

**Goal:** Find and repair a corrupt block.

**You need:** Full or level 0 backup; Test tablespace

**Step 1: Validate** (as `oracle`, RMAN and SQL*Plus)

```sql
backup validate database archivelog all;
select * from v$database_block_corruption;
```

**Step 2: Repair** (as `oracle`, RMAN)

```bash
recover datafile 4 block 147;
recover corruption list;
```

> **Warning:** This step changes the system.
**Challenge:** Your only backup is a level 1. Can block recovery use it?

<details><summary>Answer</summary>

No. Block recovery needs a full or level 0 backup; take one first.

</details>

### RMANREC-14: Recovery troubleshooting clinic

*25 minutes, Advanced. Run as `oracle`.*

**Goal:** Pick the first action for common recovery errors.

**You need:** The error table from the slides

**Troubleshooting:** Case 1: ORA-01113 file 4 needs media recovery at open. First action?

<details><summary>Answer</summary>

Recover the datafile (or database) and open; the file was restored but not rolled forward.

</details>

**Troubleshooting:** Case 2: RMAN-06054 asking for an unknown archived log. First action?

<details><summary>Answer</summary>

Use UNTIL SEQUENCE n+1 to stop before the missing log, or restore that log.

</details>

**Troubleshooting:** Case 3: After restoring a datafile you see ORA-01152. First action?

<details><summary>Answer</summary>

The backup is too new for this control file. Restore an older datafile backup.

</details>

**Knowledge check:** Tick the best first step with any failure.

<details><summary>Answer</summary>

Read the alert log.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Restore database | `restore database;` |
| Recover database | `recover database;` |
| Datafile (open) | `sql 'alter database datafile n offline'; restore datafile n; recover datafile n; sql 'alter database datafile n online';` |
| Tablespace | `restore tablespace x; recover tablespace x;` |
| Switch to copy | `switch datafile n to copy;` |
| Control file | `set dbid <n>; restore controlfile from autobackup;` |
| Spfile | `restore spfile from autobackup;` |
| Point in time | `set until time "to_date(...)"; restore database; recover database;` |
| Open after PITR | `alter database open resetlogs;` |
| Incarnations | `list incarnation; reset database to incarnation n;` |
| Table | `recover table s.t until time ... auxiliary destination 'dir';` |
| Block | `recover datafile n block m; recover corruption list;` |
| Duplicate | `duplicate target database to NEW backup location 'dir' nofilenamecheck;` |
| Restore on new path | `set newname for datafile n to 'p'; restore datafile n; switch datafile n;` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-01113/01110 | File needs media recovery: recover it |
| ORA-01157 | Cannot find a datafile: restore it |
| ORA-00205 | Control file lost: restore control file |
| RMAN-06023 | No backup found: check incarnation and list backup |
| RMAN-06054 | Unknown archive log needed: use UNTIL SEQUENCE or restore the log |
| ORA-01152 | Backup too new: restore an older backup |
| ORA-01190 | File from before last RESETLOGS: check incarnation |

## Check your understanding

**Knowledge check: failures and restore**

1. Which failure is fixed automatically at startup?
   <details><summary>Answer</summary>

   Instance failure

   </details>
2. Which command copies files back from backup?
   <details><summary>Answer</summary>

   restore

   </details>
3. Which command applies redo?
   <details><summary>Answer</summary>

   recover

   </details>
4. Which file is needed to mount?
   <details><summary>Answer</summary>

   Control file

   </details>
5. What must you set to restore a control file without a catalog?
   <details><summary>Answer</summary>

   The DBID

   </details>

**Knowledge check: point in time**

1. Which open option follows incomplete recovery?
   <details><summary>Answer</summary>

   resetlogs

   </details>
2. What does resetlogs create?
   <details><summary>Answer</summary>

   A new incarnation

   </details>
3. Which view lists incarnations?
   <details><summary>Answer</summary>

   V$DATABASE_INCARNATION

   </details>
4. To apply log n and stop, use UNTIL SEQUENCE what?
   <details><summary>Answer</summary>

   n+1

   </details>
5. Is Data Recovery Advisor available in 19c?
   <details><summary>Answer</summary>

   No, deprecated

   </details>

### Key takeaways

- Classify the failure first
- Restore, then recover
- Know DBID and autobackup
- RESETLOGS means a new incarnation
- Table recovery and duplicate are tools
- Practice the restore

## References

**Oracle documentation**

- Backup and Recovery User's Guide 19c: data repair concepts, advanced scenarios, block media recovery
- Backup and Recovery Reference: RESTORE, RECOVER, DUPLICATE
- Database Administrator's Guide: redo logs

**material**

- RMAN folder: datafile, control file, spfile, block, incarnation scenarios
- RMAN Scenarios.docx

**Related modules**

- 10 RMAN Backup
- 14 Data Guard (duplicate for standby)
