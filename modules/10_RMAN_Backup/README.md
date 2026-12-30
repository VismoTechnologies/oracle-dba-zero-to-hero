# Module 10: RMAN Backup

> Strategy, cold and hot backups, RMAN architecture and configuration, incrementals, catalog and housekeeping

## What you will learn

**Plan**

- Business need: RPO and RTO
- What to back up and how often
- Logical versus physical backup

**Run**

- Cold and hot backups
- RMAN configuration, backupsets and image copies
- Level 0 and level 1, tags, compression

**Manage**

- Validate backups
- Crosscheck, report and delete
- Recovery catalog and monitoring

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. Lab demonstrations used 11.2.0.4 and 19c databases; commands are the same unless noted. LOW, MEDIUM and HIGH compression and wallet encryption need extra licences.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Why take backups

**Protect production**

- Restore and recover after data loss
- Recover from corruption or a user error
- Meet audit and retention rules

**Build copies**

- Replica or lower environments: DEV, TEST, UAT
- Clone with RMAN duplicate
- Seed a standby database

**Migrate**

- Move a database to new storage
- Move between hosts
- Upgrade fallback

### RPO and RTO drive the design

| RPO: how much data can we lose? | RTO: how long can we be down? |
|---|---|
| Minutes: ARCHIVELOG plus frequent log backups, or Data Guard | Minutes: standby or image copies with switch |
| Hours: nightly incremental plus logs | Hours: restore from disk backups |
| Days: weekly full only | Days: restore from tape |

> **Note:** Backup strategy is a business decision first, a technical one second. Write RPO and RTO down before choosing a method.

### What must be protected

| Object | Why | How |
|---|---|---|
| spfile / pfile | Startup parameters | backup spfile; copy at OS level |
| Control file | Map of the database, backup records | backup current controlfile; autobackup |
| Datafiles | The data | backup database / tablespace / datafile |
| Archived redo logs | Roll forward after a restore | backup archivelog all |
| Password file, wallet, network files | Not in RMAN backups | Copy at OS level |
| Oracle home | Software | Tar or clone; reinstall plus patch is possible |

> **Warning:** Ora. Include them in OS backups.

### Logical versus physical backup

| Logical (Data Pump) | Physical (RMAN or OS copy) |
|---|---|
| Tables, schemas, full database as dump files | Datafiles, control files, archive logs |
| Portable across versions and platforms | Restore and roll forward to a point in time |
| Not a recovery tool for the whole database | Same platform needed (with exceptions) |

> **Note:** Logical backup covers tables and schemas; physical backup covers the database files.

### Ways to perform a physical backup

| Method | How | Remark |
|---|---|---|
| Cold (consistent) | Shut down, copy files at OS level, start | Downtime |
| Hot (user-managed) | alter database begin backup; copy; end backup | ARCHIVELOG mode required |
| RMAN | backup database ... | Block-level, validated, incremental, compressed, catalogued |

### Backup states and recovery types

**Backup state**

- Consistent: all files at the same SCN, database closed cleanly
- Inconsistent: taken while open; needs redo to be consistent

**Recovery type**

- Complete: apply all redo, no data loss
- Incomplete (point in time): stop at a time, SCN or sequence; open resetlogs

> **Note:** Ground rule: hot backups and complete recovery need ARCHIVELOG mode; in NOARCHIVELOG mode only consistent cold backups are usable.

### Cold backup procedure

1. **List what to copy:** show parameter spfile; v$controlfile; v$datafile; v$logfile
2. **Shut down cleanly:** shutdown immediate (not abort)
3. **Copy the files:** spfile, init, control files, datafiles, redo logs to /u01/backup/COLD
4. **Start the database:** startup

> **Note:** Dbf and three redo logs were copied with cp.

### Cold backup commands

*As oracle on an 11.2.0.4 lab database (DEVDB)*

```sql
SQL> show parameter spfile
SQL> select name from v$controlfile;
SQL> select name from v$datafile;
SQL> shutdown immediate
$ cp $ORACLE_HOME/dbs/spfileDEVDB.ora /u01/backup/COLD/
$ cp /u01/app/oracle/oradata/DEVDB/*.dbf /u01/backup/COLD/
SQL> startup
```

> **Warning:** Check v$logfile too, then copy every control file; a cold backup missing a file is useless.

> **Tip:** Verify free space on /u01/backup first (df -h).

### Hot backup (user-managed) outline

*ARCHIVELOG mode required; shown for understanding, RMAN is preferred*

```sql
SQL> alter database begin backup;
$ cp /u01/app/oracle/oradata/DEVDB/*.dbf /u01/backup/HOT/
SQL> alter database end backup;
SQL> alter system archive log current;
SQL> alter database backup controlfile to '/u01/backup/HOT/control.bkp';
```

> **Warning:** Always run end backup. A forgotten backup mode causes recovery trouble at the next startup.

> **Note:** Backup mode makes Oracle log whole blocks for changed datafile blocks, so redo volume rises.

### RMAN architecture

- **RMAN client:** The rman executable and its command language
- **Target database:** The database to back up; server sessions do the work
- **Channels:** Server processes that read and write: disk or tape (SBT) via a media manager
- **Repository:** Control file always; optional recovery catalog database

**Why RMAN**

- Reads used blocks only
- Block-level corruption checking
- Incremental and compressed backups
- Knows what exists, so restore is automated

### RMAN versus user-managed backup

| Feature | RMAN | OS copy |
|---|---|---|
| Skips unused blocks | Yes (backupset) | No |
| Detects block corruption | Yes | No |
| Incremental backups | Yes | No |
| Compression and encryption | Yes | Manual |
| Backup records and restore planning | Yes | Manual |
| Needs OS-level scripting | Little | Heavy |

> **Note:** RMAN is faster because it works at block level.

### Connecting to RMAN

*As oracle; passwords are prompted or kept in a wallet, not typed on the command line*

```bash
$ rman target /
$ rman target sys@DEVDB
$ rman target / catalog rman_cat@CATDB
$ rman target sys@PROD auxiliary sys@AUX
RMAN> show all;
connected to target database: DEVDB (DBID=1077441943)
```

> **Note:** 'using target database control file instead of recovery catalog' when no catalog is used.

> **Tip:** Target = database to protect; catalog = repository; auxiliary = database being built by duplicate.

### Key RMAN settings (show all)

| Setting | Meaning | Default |
|---|---|---|
| RETENTION POLICY | What is obsolete: REDUNDANCY n or RECOVERY WINDOW OF n DAYS | REDUNDANCY 1 |
| CONTROLFILE AUTOBACKUP | Back up the control file and spfile after each backup | OFF (check yours) |
| DEFAULT DEVICE TYPE | DISK or SBT (tape) | DISK |
| BACKUP OPTIMIZATION | Skip files already backed up identically | OFF |
| DEVICE TYPE PARALLELISM | Number of channels | 1 |
| ARCHIVELOG DELETION POLICY | When archive logs may be deleted | NONE |

> **Deep dive:** The Oracle default is REDUNDANCY 1.

### CONFIGURE commands

*RMAN*

```bash
RMAN> configure retention policy to recovery window of 7 days;
RMAN> configure controlfile autobackup on;
RMAN> configure controlfile autobackup format for device type disk to '/u01/backup/cf_%F';
RMAN> configure device type disk parallelism 2 backup type to backupset;
RMAN> configure backup optimization on;
RMAN> configure archivelog deletion policy to applied on all standby;
RMAN> configure retention policy clear;  -- back to default
```

> **Note:** CONFIGURE settings persist in the control file (and catalog) until cleared.

> **Warning:** Do not use ARCHIVELOG DELETION POLICY ... APPLIED ON STANDBY without a standby.

### Retention: redundancy versus recovery window

| REDUNDANCY n | RECOVERY WINDOW OF n DAYS |
|---|---|
| Keep n full or level 0 backups of each file | Keep what is needed to recover to any point in the last n days |
| Older ones become obsolete | Time based; matches business RPO |
| Count based; ignores time | Archive logs needed for the window are kept |

> **Tip:** Use REPORT OBSOLETE to preview and DELETE OBSOLETE to apply the policy.

### Fast recovery area (FRA)

*Set size first, then the destination; the example used ASM +FRA*

```sql
SQL> show parameter db_recovery_file_dest
SQL> alter system set db_recovery_file_dest_size = 8G scope=both sid='*';
SQL> alter system set db_recovery_file_dest = '+FRA' scope=both sid='*';
SQL> select * from v$recovery_file_dest;
SQL> select * from v$recovery_area_usage;
```

> **Note:** Db_recovery_file_dest_size 8256M with /u01/app/oracle/fast_recovery_area on a file system, and an ASM +FRA example.

> **Warning:** Set db_recovery_file_dest_size before db_recovery_file_dest or the command fails.

### Enable ARCHIVELOG mode

*SQL*Plus as sysdba; needs a short outage*

```sql
SQL> archive log list
SQL> shutdown immediate
SQL> startup mount
SQL> alter database archivelog;
SQL> alter database open;
SQL> alter system switch logfile;
SQL> archive log list
```

> **Note:** With a FRA configured and no log_archive_dest_n, archive logs go to USE_DB_RECOVERY_FILE_DEST.

> **Tip:** Take a full backup right after enabling ARCHIVELOG mode.

### Backupset versus image copy

| Backupset (default) | Image copy |
|---|---|
| Proprietary format, multiple pieces | Exact copy of the datafile |
| Unused blocks skipped | Usable directly: switch to copy |
| Supports incremental, compression, encryption | Only to disk; no compression |

> **Note:** Commands: backup as backupset ... and backup as copy ...

### Backup vocabulary

| Term | Meaning |
|---|---|
| Backup piece | One physical file written by a channel |
| Backup set | One or more pieces, the logical unit RMAN lists and restores |
| Channel | A server process connection to a device; parallelism = number of channels |
| Tag | A user label for a backup, for example LEVEL_0 |
| Autobackup | Control file (and spfile) backup after backups and structure changes |
| DBID | Unique database identifier needed to restore a lost control file |

> **Tip:** Record the DBID of every database.

### Backup file name formats

| Code | Meaning |
|---|---|
| %d | Database name |
| %T | Date YYYYMMDD |
| %U | Unique name (set number, piece, copy) |
| %s / %p / %t | Backup set number, piece number, timestamp |
| %c | Copy number |
| %F | Autobackup format with DBID, date and sequence |

> **Note:** Rman.

### Backups of the small things first

*RMAN*

```bash
RMAN> backup spfile;
RMAN> backup as backupset spfile;
RMAN> backup as copy spfile;
RMAN> backup spfile format='/u01/backup/spfile_%d_%T_%U';
RMAN> backup current controlfile format='/u01/backup/controlfile_%d_%T_%U';
RMAN> backup current controlfile tag 'pre_patch_ctl';
```

> **Note:** Default backups landed in the FRA; formatted ones landed in /u01/backup.

> **Tip:** Backup spfile with autobackup on creates a second control file piece; that is normal.

### Archive log backups

*RMAN*

```bash
RMAN> backup archivelog all;
RMAN> backup archivelog all format='/u01/backup/RMAN/database/backup_%d_%T_%U';
RMAN> backup archivelog all format='+FRA';
RMAN> backup as compressed backupset archivelog all not backed up 1 times delete input tag 'archbkp_full_arc' format '/export/dump/archivebkp/%d_%s_%p_%c_%t.arc.rman';
```

> **Warning:** Delete input removes the logs from disk after backup. With Data Guard make sure the standby has applied them first.

> **Note:** Not backed up 1 times avoids repeated copies of the same log.

### Full database backup

*RMAN; connect to a database in ARCHIVELOG mode*

```bash
RMAN> configure controlfile autobackup on;
RMAN> backup database;
RMAN> backup database format='/u01/backup/full_database_%d_%T_%U';
RMAN> backup database plus archivelog format='/u01/backup/RMAN/database/backup_%d_%T_%U';
RMAN> backup database tag 'FULL_WEEKLY';
```

> **Note:** Backup database plus archivelog archives the current log, backs up logs, then the database, then logs again.

> **Tip:** With parallelism 1, one channel does all work; add channels to use more disks.

### Parallel channels

*RMAN run block or persistent configuration*

```bash
RMAN> run {
 allocate channel ch1 device type disk;
 allocate channel ch2 device type disk;
 backup database format='/u01/backup/full_%d_%T_%U';
}
RMAN> configure device type disk parallelism 4;
```

> **Note:** Demonstrated 1 channel by default versus 10 channels in a run block.

> **Warning:** More channels use more CPU and I/O; match them to disks and RAC nodes.

### Tablespace and datafile backups

*RMAN*

```bash
RMAN> backup tablespace users;
RMAN> backup datafile 4;
RMAN> backup datafile '/u01/app/oracle/oradata/DEVDB/users01.dbf';
RMAN> backup as copy datafile 4 format '/u01/app/oracle/oradata/DEVDB/users01.dbf_copy';
RMAN> report schema;
```

> **Note:** Report schema lists datafile numbers, sizes and tablespaces.

> **Tip:** Back up a tablespace before a risky change such as a large data load.

### Compression and encryption

| Option | Command | Licence |
|---|---|---|
| Compressed backupset (BASIC) | backup as compressed backupset database; | Included |
| Higher algorithms LOW, MEDIUM, HIGH | configure compression algorithm 'MEDIUM'; | Advanced Compression |
| Password encryption | set encryption on identified by 'pwd' only; | Included |
| Transparent (wallet) encryption | configure encryption for database on; | Advanced Security |

> **Warning:** Confirm licensing before using compression levels above BASIC or transparent encryption.

### Incremental backup concepts

| Type | Contains | Needs |
|---|---|---|
| Level 0 | All used blocks; base for incrementals | Not a different file format from a full backup, but can be the base |
| Level 1 differential (default) | Blocks changed since the last level 0 or level 1 | Level 0 plus all level 1 backups since |
| Level 1 cumulative | Blocks changed since the last level 0 | Level 0 plus the latest cumulative |
| Full backup | All used blocks; cannot be a base for incrementals | Self contained |

> **Important:** A FULL backup is not the same as a level 0: a level 0 can be the parent of incrementals, a full cannot.

### Size and time comparison (example)

| Strategy | Weekly volume for a 10 TB database | Remark |
|---|---|---|
| Daily full backup | 70 TB (7 x 10 TB) | Huge, slow, expensive |
| Weekly level 0 + daily level 1 | 10 TB plus about 10 GB per day | Small, fast nightly job |
| Level 1 needs | Archivelog mode and a level 0 parent | Restore takes longer: level 0 first |

### Weekly backup timeline: full versus incremental

- Top: a daily full backup stores 10 TB x 7 = 70 TB per week.
- Below: level 0 on Sunday, then small level 1 backups (10 GB a day) give about 10 TB + 60 GB.
- Red text: differential level 1 is the default; cumulative level 1 grows during the week (10 TB + 210 GB in the example). Figures are illustrative.

### Level 0 and level 1 commands

*RMAN*

```bash
RMAN> backup incremental level 0 database format='/u01/backup/Level_0_database_%d_%T_%U';
RMAN> backup incremental level 1 database format='/u01/backup/Level_1_database_%d_%T_%U';
RMAN> backup incremental level 1 cumulative database tag 'LEVEL_1C';
RMAN> backup incremental level 0 database plus archivelog tag 'LEVEL_0' format='/u01/backup/RMAN/LEVEL0/backup_%d_%T_%U';
RMAN> backup incremental level 1 database plus archivelog tag 'LEVEL_1' format='/u01/backup/RMAN/LEVEL1/backup_%d_%T_%U';
```

> **Note:** Wrote the level 1 into the LEVEL0 directory by mistake; keep directories and tags separate.

### A typical weekly schedule

1. **Sunday 22:00:** Level 0 plus archive logs, with tag LEVEL_0
2. **Monday to Saturday 22:00:** Level 1 differential plus archive logs
3. **Every 4 hours:** Archive log backup (delete input if safe)
4. **Weekly:** crosscheck, delete expired, report obsolete
5. **Monthly:** Test a restore on a spare host

> **Note:** Cron examples: 0 22 * * SUN level 0 script and 0 22 * * MON-SAT level 1 script.

### Block change tracking (faster level 1)

*SQL*Plus as sysdba*

```sql
SQL> select status, filename from v$block_change_tracking;
SQL> alter database enable block change tracking using file '/u01/app/oracle/bct/devdb_bct.chg';
SQL> alter database disable block change tracking;
```

> **Note:** With BCT, incrementals read only changed blocks instead of scanning every datafile.

> **Tip:** With OMF set, the USING FILE clause can be omitted (12c and later).

### Incrementally updated backup (image copy roll-forward)

*RMAN; documented strategy, not shown in the lab*

```sql
RMAN> run {
 recover copy of database with tag 'incr_upd';
 backup incremental level 1 for recover of copy with tag 'incr_upd' database;
}
First runs create the image copy and level 1; later runs roll the copy forward
```

> **Note:** The image copy stays one day behind the database; a restore is a switch plus a few logs.

> **Tip:** Best when RTO is short and disk is available.

### Validate before you need it

*RMAN*

```sql
RMAN> backup validate database archivelog all;
RMAN> validate database;
RMAN> backup validate check logical database;
RMAN> restore database validate;
RMAN> restore controlfile validate;
SQL> select * from v$database_block_corruption;
```

> **Note:** VALIDATE reads blocks and reports corruption without writing a backup; physical checks are on by default, CHECK LOGICAL adds logical checks.

> **Tip:** Restore ... validate proves the backups are readable and complete.

### List, report, crosscheck

*RMAN*

```bash
RMAN> list backup summary;
RMAN> list backup of database;
RMAN> list archivelog all;
RMAN> list copy of datafile 4;
RMAN> report need backup;
RMAN> report obsolete;
RMAN> crosscheck backup;
RMAN> crosscheck archivelog all;
```

> **Note:** List backup output: BP Key, Status AVAILABLE, Compressed NO, Tag TAG20240719T091728, Piece Name in the FRA backupset directory.

> **Note:** Crosscheck compares the repository with the real files.

### Expired versus obsolete

| State | Meaning | Action |
|---|---|---|
| AVAILABLE | File exists and is in the repository | Normal |
| EXPIRED | Repository says it exists; crosscheck cannot find the file | delete expired backup; |
| OBSOLETE | File exists but is no longer needed under the retention policy | delete obsolete; |
| UNAVAILABLE | Marked manually, for example tape offline | change backup ... available; |

> **Warning:** Delete noprompt ... removes files without asking. Run the matching list or report first.

### Housekeeping commands

*RMAN*

```bash
RMAN> crosscheck backup;
RMAN> delete noprompt expired backup;
RMAN> crosscheck archivelog all;
RMAN> delete noprompt expired archivelog all;
RMAN> report obsolete;
RMAN> delete noprompt obsolete;
RMAN> delete archivelog all completed before 'sysdate-2' backed up 1 times to device type disk;
```

> **Warning:** Delete archivelog all (example) removes all logs; add a backed-up condition or a deletion policy to protect them.

> **Note:** FRA space pressure also triggers automatic deletion of reclaimable files.

### Recovery catalog (optional repository)

- **Catalog database:** A small separate database that holds RMAN metadata for many targets
- **Catalog owner:** A user with RECOVERY_CATALOG_OWNER and quota on a tablespace
- **create catalog; register database;:** One-time set up and one registration per target
- **resync catalog;:** Keeps it in step with the control file

**Why use it**

- History longer than control_file_record_keep_time
- Stored scripts
- Backup history of many databases in one place

### Create and use the catalog

*On the catalog database CATDB, then from the target host*

```sql
SQL> create user rman_cat identified by <password> quota unlimited on catalog_tbs;
SQL> grant recovery_catalog_owner to rman_cat;
$ rman catalog rman_cat@CATDB
RMAN> create catalog tablespace catalog_tbs;
$ rman target / catalog rman_cat@CATDB
RMAN> register database;
RMAN> resync catalog;
RMAN-06428: recovery catalog is not installed  (seen before CREATE CATALOG)
```

> **Note:** Register database failed with RMAN-06428 until create catalog was run; then 'database registered in recovery catalog' and 'full resync complete'.

> **Warning:** The lab demo also granted DBA and SYSDBA to the catalog owner and showed a password. Neither is needed: recovery_catalog_owner is enough.

### Stored scripts and automation

*RMAN catalog scripts or shell scripts under cron*

```sql
RMAN> create script level0 { backup incremental level 0 database plus archivelog tag 'LEVEL_0'; }
RMAN> run { execute script level0; }
$ rman target / cmdfile=/u01/patches/scripts/level0.rman log=/u01/backup/logs/level0_$(date +%F).log
crontab
0 22 * * SUN /u01/patches/scripts/RMAN_level_0.sh
```

> **Tip:** Always write a log file and check it, and alert on errors (RMAN-, ORA-).

> **Note:** Local stored scripts need only the control file; global scripts need a catalog.

### RMAN in a multitenant database

| Goal | Command (connected to the root) |
|---|---|
| Whole CDB with all PDBs | backup database; |
| Root only | backup database root; |
| One PDB | backup pluggable database pdb1; |
| A PDB tablespace | backup tablespace pdb1:users; |
| List PDB backups | list backup of pluggable database pdb1; |

> **Deep dive:** Not demonstrated in the lab.

### Monitoring backups

| View | Use |
|---|---|
| v$rman_status | Messages and status of RMAN operations |
| v$rman_backup_job_details | One row per backup job with start, end, status, size |
| v$backup_set / v$backup_piece | Sets and pieces recorded in the control file |
| v$rman_output | RMAN output of running jobs |
| v$session_longops | Progress of a long backup |
| v$recovery_area_usage | FRA use by file type |

> **Tip:** Alert on backup status other than COMPLETED in v$rman_backup_job_details.

### Common errors

| Error | Meaning | First action |
|---|---|---|
| RMAN-06059 / RMAN-03002 | Archive log missing | crosscheck archivelog all; restore the log or accept a gap |
| ORA-19809 / ORA-19804 | FRA limit reached | report obsolete; delete obsolete; raise db_recovery_file_dest_size |
| RMAN-06428 | Catalog not installed | create catalog |
| ORA-00257 | Archiver stuck (FRA full) | Free FRA space, then the instance continues |
| RMAN-03009 | Backup failed on a channel | Read the error stack below it |

> **Note:** Read RMAN error stacks from the bottom: the last message is usually the cause.

### Best practices

**Always**

- ARCHIVELOG mode for production
- Controlfile autobackup ON
- Multiplex control files and redo logs
- Test restores regularly

**Store**

- Keep backups on a different disk or site than the database
- Copy to tape or cloud
- Protect the password file and wallet separately

**Document**

- Record DBIDs
- Write the restore runbook
- Review RPO and RTO each year

### Scenario: design the backup for a 10 TB database

- **Report:** We have 10 TB and a four-hour nightly window. What do we run?
- **DBA:** A weekly level 0 and a nightly level 1, with block change tracking on.
- **Report:** And the archive logs?
- **DBA:** Every four hours, kept until backed up twice and applied on the standby.

### Scenario: the FRA is full at 2 AM

- **Report:** Users see hangs; the alert log shows ORA-19809.
- **DBA:** The FRA limit is reached; the archiver cannot write.
- **Report:** Do we delete files at OS level?
- **DBA:** No. Use RMAN: report obsolete, delete obsolete, then raise the size if needed.

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### RMANBKP-01: Enable ARCHIVELOG mode and set the FRA

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Turn on archive logging and check the fast recovery area.

**You need:** Practice database; Disk space for the FRA

> **Warning:** This restarts the database. Practice server only.
**Step 1: Check the current state** (as `oracle`, SQL*Plus)

```sql
archive log list
show parameter db_recovery_file_dest
```

Illustrative output (your names and numbers will differ):

```text
Database log mode       No Archive Mode
```

**Step 2: Set the FRA** (as `oracle`, SQL*Plus)

```sql
alter system set db_recovery_file_dest_size = 8G scope=both;
alter system set db_recovery_file_dest = '/u01/app/oracle/fast_recovery_area' scope=both;
```

> **Warning:** This step changes the system.
**Step 3: Enable ARCHIVELOG** (as `oracle`, SQL*Plus)

```sql
shutdown immediate
startup mount
alter database archivelog;
alter database open;
archive log list
```

Sample output (your names and numbers will differ):

```text
Database log mode       Archive Mode
Automatic archival       Enabled
```

> **Warning:** This step changes the system.
**Predict:** If you set db_recovery_file_dest before the size, what happens?

<details><summary>Answer</summary>

The command fails because the size must be set first (ORA-19802).

</details>

**Knowledge check:** Tick the true statements.

<details><summary>Answer</summary>

True: 1, 2 and 4. The FRA size must fit the disk.

</details>

### RMANBKP-02: Cold backup of a practice database

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Take a consistent cold backup with OS copies.

**You need:** Practice database; Space under /u01/backup/COLD

> **Warning:** The database is shut down during this lab.
**Step 1: Record what to copy** (as `oracle`, SQL*Plus)

```sql
show parameter spfile
select name from v$controlfile;
select name from v$datafile;
select member from v$logfile;
```

**Step 2: Shut down and copy** (as `oracle`, SQL*Plus and OS shell)

```sql
shutdown immediate
mkdir -p /u01/backup/COLD
cp $ORACLE_HOME/dbs/spfile$ORACLE_SID.ora /u01/backup/COLD/
cp <control file paths> /u01/backup/COLD/
cp <datafile paths> /u01/backup/COLD/
cp <redo log paths> /u01/backup/COLD/
ls -l /u01/backup/COLD
```

> **Warning:** This step changes the system.
**Step 3: Start and verify** (as `oracle`, SQL*Plus)

```sql
startup
select instance_name, status from v$instance;
```

Sample output (your names and numbers will differ):

```text
DEVDB  OPEN
```

> **Warning:** This step changes the system.
**Observe:** Why must a cold backup be taken after shutdown immediate rather than shutdown abort?

<details><summary>Answer</summary>

Abort leaves the files inconsistent (needing recovery). Immediate checkpoints and closes cleanly so the files are consistent.

</details>

### RMANBKP-03: Configure RMAN and take first backups

*30 minutes, Beginner. Run as `oracle`.*

**Goal:** Set key options and back up spfile, control file, archive logs and the database.

**You need:** ARCHIVELOG mode database

**Step 1: Connect and inspect** (as `oracle`, RMAN)

```sql
rman target /
show all;
```

Sample output (your names and numbers will differ):

```text
connected to target database: DEVDB (DBID=1077441943)
```

**Step 2: Configure** (as `oracle`, RMAN)

```bash
configure controlfile autobackup on;
configure retention policy to recovery window of 7 days;
```

> **Warning:** This step changes the system.
**Step 3: Back up** (as `oracle`, RMAN)

```bash
backup spfile format='/u01/backup/spfile_%d_%T_%U';
backup current controlfile format='/u01/backup/controlfile_%d_%T_%U';
backup archivelog all format='/u01/backup/archivelog_%d_%T_%U';
backup database format='/u01/backup/full_database_%d_%T_%U';
```

> **Warning:** This step changes the system.
**Step 4: List** (as `oracle`, RMAN)

```bash
list backup summary;
```

Sample output (your names and numbers will differ):

```text
BP Key: 6  Status: AVAILABLE Compressed: NO Tag: TAG20240719T092025
```

**Predict:** Where does `backup spfile;` (no format) put its piece, and why does a control file piece also appear?

<details><summary>Answer</summary>

In the FRA. Control file autobackup is ON, so an autobackup piece is also created.

</details>

**Troubleshooting:** backup with format '/u01/backup/...' fails with 'No such file or directory'. Why?

<details><summary>Answer</summary>

The directory does not exist. Create it first; RMAN does not create directories for formats.

</details>

### RMANBKP-04: Tags, compression and archive log backups

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Use tags, compressed backupsets and not-backed-up-N-times logic.

**You need:** RMANBKP-03 done

**Step 1: Compressed archive log backup with a tag** (as `oracle`, RMAN)

```bash
backup as compressed backupset archivelog all not backed up 1 times tag 'ARCH_DAILY' format '/u01/backup/arc_%d_%s_%p_%t.rman';
```

> **Warning:** This step changes the system.
**Step 2: Run again and compare** (as `oracle`, RMAN)

```bash
backup as compressed backupset archivelog all not backed up 1 times tag 'ARCH_DAILY' format '/u01/backup/arc_%d_%s_%p_%t.rman';
list backup tag 'ARCH_DAILY';
```

Illustrative output (your names and numbers will differ):

```text
specification does not match any archived log in the repository
```

**Observe:** Why does the second run find nothing to back up?

<details><summary>Answer</summary>

Every log is already backed up once, so `not backed up 1 times` excludes them.

</details>

**Challenge:** Add a clause so the logs are deleted from disk after backup, and state one risk.

<details><summary>Answer</summary>

`delete input`. Risk: logs not yet applied on a standby or needed by another consumer are lost.

</details>

### RMANBKP-05: Level 0, level 1 and a schedule

*35 minutes, Intermediate. Run as `oracle`.*

**Goal:** Take incrementals and schedule them with cron.

**You need:** RMANBKP-03 done

**Step 1: Level 0 then level 1** (as `oracle`, RMAN)

```bash
backup incremental level 0 database plus archivelog tag 'LEVEL_0' format='/u01/backup/RMAN/LEVEL0/backup_%d_%T_%U';
backup incremental level 1 database plus archivelog tag 'LEVEL_1' format='/u01/backup/RMAN/LEVEL1/backup_%d_%T_%U';
backup incremental level 1 cumulative database tag 'LEVEL_1C';
```

> **Warning:** This step changes the system.
**Step 2: Compare sizes** (as `oracle`, OS shell)

```bash
ls -lh /u01/backup/RMAN/LEVEL0 /u01/backup/RMAN/LEVEL1
```

Illustrative output (your names and numbers will differ):

```text
LEVEL0: about 1.7G
LEVEL1: tens of MB
```

**Step 3: Schedule** (as `oracle`, OS shell)

```bash
crontab -e
# 0 22 * * SUN /u01/patches/scripts/RMAN_level_0.sh
# 0 22 * * MON-SAT /u01/patches/scripts/RMAN_level_1.sh
```

> **Warning:** This step changes the system.
**Predict:** On Wednesday you run a differential level 1. Which backups are needed to restore on Thursday morning?

<details><summary>Answer</summary>

The last level 0, the Monday and Tuesday level 1 backups, the Wednesday level 1 and the archive logs after it.

</details>

**Knowledge check:** Tick the true statements.

<details><summary>Answer</summary>

True: 1, 2 and 4.

</details>

### RMANBKP-06: Block change tracking and validation

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Enable BCT and validate backups and datafiles.

**You need:** Open database

**Step 1: Enable BCT** (as `oracle`, SQL*Plus)

```sql
select status from v$block_change_tracking;
alter database enable block change tracking using file '/u01/app/oracle/bct/devdb_bct.chg';
```

> **Warning:** This step changes the system.
**Step 2: Validate** (as `oracle`, RMAN)

```sql
backup validate database archivelog all;
restore database validate;
select * from v$database_block_corruption;
```

Illustrative output (your names and numbers will differ):

```text
no rows selected
```

**Challenge:** A validate run reports 2 corrupt blocks. Which command repairs them and what is needed?

<details><summary>Answer</summary>

`recover corruption list;` (or `recover datafile n block m;`). Needs ARCHIVELOG mode and a usable full or level 0 backup plus the archive logs.

</details>

### RMANBKP-07: Crosscheck, report and delete

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Find missing and obsolete backups and remove them safely.

**You need:** Backups from earlier labs

> **Warning:** delete noprompt removes files without asking. Run list or report first.
**Step 1: Check** (as `oracle`, RMAN)

```bash
crosscheck backup;
crosscheck archivelog all;
report obsolete;
```

**Step 2: Clean** (as `oracle`, RMAN)

```bash
delete noprompt expired backup;
delete noprompt expired archivelog all;
delete noprompt obsolete;
```

> **Warning:** This step changes the system.
**Troubleshooting:** You removed a backup file at OS level. How does RMAN learn about it?

<details><summary>Answer</summary>

Run crosscheck; the piece is marked EXPIRED, then `delete expired` removes its record.

</details>

**Observe:** What is the difference between EXPIRED and OBSOLETE?

<details><summary>Answer</summary>

Expired: the repository lists a file that is missing. Obsolete: the file exists but the retention policy no longer needs it.

</details>

### RMANBKP-08: Recovery catalog

*35 minutes, Advanced. Run as `oracle`.*

**Goal:** Create a catalog, register a database and resync.

**You need:** A second small database for the catalog (CATDB)

> **Warning:** Use a strong password and do not grant DBA or SYSDBA to the catalog owner.
**Step 1: Create the owner and catalog** (as `oracle`, SQL*Plus on CATDB, then RMAN)

```sql
create tablespace catalog_tbs datafile size 200M;
create user rman_cat identified by <password> default tablespace catalog_tbs quota unlimited on catalog_tbs;
grant recovery_catalog_owner to rman_cat;
rman catalog rman_cat@CATDB
create catalog;
```

> **Warning:** This step changes the system.
**Step 2: Register the target** (as `oracle`, RMAN)

```bash
rman target / catalog rman_cat@CATDB
register database;
resync catalog;
list incarnation;
```

Sample output (your names and numbers will differ):

```text
database registered in recovery catalog
starting full resync of recovery catalog
full resync complete
```

> **Warning:** This step changes the system.
**Troubleshooting:** `register database` returns RMAN-06428. What do you do?

<details><summary>Answer</summary>

The catalog schema has not been created: run `create catalog;` while connected to the catalog, then register.

</details>

**Knowledge check:** Tick the true statements.

<details><summary>Answer</summary>

True: 2, 3 and 4.

</details>

### RMANBKP-09: Monitor backups

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Check job history and FRA use with views.

**You need:** Backups taken

**Step 1: Job history** (as `oracle`, SQL*Plus)

```sql
select session_key, input_type, status, to_char(start_time,'yyyy-mm-dd hh24:mi') start_time, output_bytes_display from v$rman_backup_job_details order by session_key desc;
```

Illustrative output (your names and numbers will differ):

```text
SESSION_KEY INPUT_TYPE STATUS   START_TIME
12      DB INCR   COMPLETED 2024-07-19 09:48
```

**Step 2: FRA use** (as `oracle`, SQL*Plus)

```sql
select * from v$recovery_file_dest;
select * from v$recovery_area_usage;
```

**Your turn:** Write a query that lists only failed or warning backup jobs from the last 7 days.

<details><summary>Answer</summary>

`select * from v$rman_backup_job_details where start_time > sysdate-7 and status not in ('COMPLETED');`

</details>

### RMANBKP-10: Troubleshooting clinic

*20 minutes, Advanced. Run as `oracle`.*

**Goal:** Choose the first action for common backup failures.

**You need:** The error table from the slides

**Troubleshooting:** Case 1: ORA-19809 during backup. First action?

<details><summary>Answer</summary>

Check v$recovery_area_usage; report and delete obsolete; then raise db_recovery_file_dest_size if still needed.

</details>

**Troubleshooting:** Case 2: RMAN-06059 expected archived log not found. First action?

<details><summary>Answer</summary>

Crosscheck archivelog all; restore the log from backup if it exists; otherwise note the gap and take a new level 0.

</details>

**Troubleshooting:** Case 3: the backup runs from cron but nothing is created. First action?

<details><summary>Answer</summary>

Check the cron log and script log. Cron has no Oracle environment, so set ORACLE_HOME, ORACLE_SID and PATH in the script.

</details>

**Knowledge check:** Tick the best first step with a stack of RMAN errors.

<details><summary>Answer</summary>

Read the last error in the stack first.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Connect | `rman target /` |
| Settings | `show all;` |
| Retention | `configure retention policy to recovery window of 7 days;` |
| Autobackup | `configure controlfile autobackup on;` |
| Backup spfile / control file | `backup spfile; backup current controlfile;` |
| Archive logs | `backup archivelog all not backed up 1 times;` |
| Full database | `backup database plus archivelog;` |
| Level 0 / 1 | `backup incremental level 0\|1 database;` |
| Cumulative level 1 | `backup incremental level 1 cumulative database;` |
| Image copy | `backup as copy database;` |
| Validate | `backup validate database archivelog all;` |
| List | `list backup summary; list archivelog all;` |
| Housekeeping | `crosscheck backup; delete noprompt expired backup; delete noprompt obsolete;` |
| Catalog | `create catalog; register database; resync catalog;` |
| BCT | `alter database enable block change tracking using file 'f';` |

## Errors you may meet

| Error | First action |
|---|---|
| RMAN-06059 | Archived log missing: crosscheck, restore the log or accept the gap |
| ORA-19809 / ORA-19804 | FRA full: delete obsolete or enlarge the FRA |
| ORA-00257 | Archiver stuck: free FRA space |
| RMAN-06428 | Recovery catalog not created: create catalog |
| RMAN-03009 | Channel failure: read the lower errors in the stack |

## Check your understanding

**Knowledge check: strategy and settings**

1. Which tool backs up at block level?
   <details><summary>Answer</summary>

   RMAN

   </details>
2. Which backup type needs ARCHIVELOG mode?
   <details><summary>Answer</summary>

   Hot backup

   </details>
3. What is the Oracle default retention policy?
   <details><summary>Answer</summary>

   REDUNDANCY 1

   </details>
4. What is a backup tag?
   <details><summary>Answer</summary>

   A label for a backup

   </details>
5. Which file is not saved by RMAN?
   <details><summary>Answer</summary>

   Password file

   </details>

**Knowledge check: incrementals and care**

1. Can a full backup be the parent of a level 1?
   <details><summary>Answer</summary>

   No

   </details>
2. Which level 1 is the default?
   <details><summary>Answer</summary>

   Differential

   </details>
3. Command to find missing pieces?
   <details><summary>Answer</summary>

   crosscheck

   </details>
4. Command to remove unneeded backups?
   <details><summary>Answer</summary>

   delete obsolete

   </details>
5. Feature that speeds level 1?
   <details><summary>Answer</summary>

   Block change tracking

   </details>

### Key takeaways

- Write RPO and RTO first
- ARCHIVELOG for hot backups
- Level 0 plus level 1
- Validate and crosscheck
- Catalog for history
- Test your restores

## References

**Oracle documentation**

- Backup and Recovery User's Guide 19c
- Backup and Recovery Reference 19c
- Database Administrator's Guide: ARCHIVELOG mode

**material**

- RMAN folder: scenarios, tag option, catalog registration
