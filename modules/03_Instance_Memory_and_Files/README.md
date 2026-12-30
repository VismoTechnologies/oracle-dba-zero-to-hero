# Module 03: Instance, Memory and Files

> SGA, PGA, background processes and the files that make a database

## What you will learn

**Memory**

- SGA and PGA components
- ASMM, AMM and manual management
- Granules and sizing parameters

**Processes**

- Server process and background processes
- LGWR, DBWn, CKPT, SMON, PMON, LREG, ARCn, RECO
- What kills an instance

**Files**

- Control, redo, archive, datafiles, temp
- pfile, spfile, password file
- Alert log and ADR

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c (19.3). CLMN and CLnn cleanup processes appear from 12.2. LREG replaced PMON listener registration in 12c. AMM (MEMORY_TARGET) is not compatible with HugePages on Linux; use ASMM for large systems.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Instance and database

- **Instance (logical, in memory):** SGA + PGA + background processes; created at startup
- **Database (physical, on disk):** Datafiles, control files, redo logs, archive logs, parameter and password files
- **Names:** Instance name DEVDB, database name DEVDB (same here, not always)
- **Storage:** DEVDB on the file system, TESTDB on ASM in the labs

**Key equation**

- Instance = memory + background processes
- Memory = SGA + PGA
- Processes = mandatory + non-mandatory

### PGA contents

| Area | Used for |
|---|---|
| Stack space | Session variables and call stack (example: about 3 MB) |
| UGA | User session data; in the PGA for dedicated server |
| Cursor and SQL area (private) | Private parts of cursors |
| Sort area, hash area | Sorting, joins, group by; spills to temp when too large |
| Bitmap work area | Bitmap merge and index work |

### PGA parameters

| Parameter | Meaning |
|---|---|
| PGA_AGGREGATE_TARGET | Target for total instance PGA; automatic PGA management uses it |
| PGA_AGGREGATE_LIMIT | Hard limit; Oracle terminates sessions to stay under it |
| WORKAREA_SIZE_POLICY | AUTO uses automatic work area sizing |

> **Important:** PGA_AGGREGATE_TARGET is a target that can be exceeded; PGA_AGGREGATE_LIMIT is the hard limit.

### SGA components

| Component | Purpose | Parameter |
|---|---|---|
| Database buffer cache | Data blocks cached from datafiles | DB_CACHE_SIZE |
| Shared pool | Library cache, data dictionary cache, result cache | SHARED_POOL_SIZE |
| Redo log buffer | Redo before LGWR writes it | LOG_BUFFER |
| Large pool | RMAN, shared server session memory, parallel execution | LARGE_POOL_SIZE |
| Java pool | Java in the database | JAVA_POOL_SIZE |
| Streams pool | Streams, GoldenGate, Data Pump | STREAMS_POOL_SIZE |
| KEEP, RECYCLE, nK pools | Optional buffer cache pools | DB_KEEP_CACHE_SIZE and others |

> **Note:** RMAN backups and restores, large I/O. Stream Pool: Oracle Streams, table-level replication, GoldenGate.

### SGA of the lab database

*SQL*Plus as sysdba; startup output observed on DEVDB (19.3, SGA about 3.5 GB)*

```sql
SQL> startup mount;
Total System Global Area 3690985856 bytes
Fixed Size         8903040 bytes
Variable Size       721420288 bytes
Database Buffers     2952790016 bytes
Redo Buffers        7872512 bytes
SQL> select name, round(value/1024/1024) mb from v$sga;
```

> **Note:** On DEVDB. Variable size holds shared pool, large pool and others.

> **Tip:** Sum of the four lines is the total SGA.

### SQL processing and the shared pool

- **Parse:** First execution: syntax, semantics and object checks; assign a SQL_ID
- **Soft or hard parse:** Same text found in the library cache is a soft parse and avoids rework
- **Execute and fetch:** Data blocks read into the buffer cache; PGA holds sort and result work
- **Text matters:** select * from emp; and SELECT * FROM EMP; are different cursors with different SQL_IDs

**Summary**

- Four spellings of the same query gave four SQL_IDs
- Use bind variables to share cursors

### What happens on an UPDATE and COMMIT

1. **Server process:** Reads the block into the buffer cache, changes it
2. **Undo and redo:** Old value to undo; change vector to the log buffer
3. **COMMIT:** LGWR writes redo to disk; user sees success
4. **Later: DBWn:** Writes the dirty block to the datafile
5. **CKPT:** Records the checkpoint in headers

> **Note:** Commit does not wait for the datafile write. Redo makes the change durable; DBWn writes blocks later.

### Memory management methods

| Method | You set | Notes |
|---|---|---|
| Manual | SHARED_POOL_SIZE, DB_CACHE_SIZE, LOG_BUFFER, LARGE_POOL_SIZE, JAVA_POOL_SIZE; SGA_TARGET=0 | Full control; risk of imbalance |
| ASMM (automatic shared memory) | SGA_TARGET (and PGA_AGGREGATE_TARGET) | Oracle moves memory between SGA pools; best practice in the lab |
| AMM (automatic memory) | MEMORY_TARGET (and MEMORY_MAX_TARGET) | Oracle balances SGA and PGA; not compatible with HugePages on Linux |

> **Important:** Oracle's terms are ASMM for SGA_TARGET and AMM for MEMORY_TARGET.

### Check and change memory settings

*SQL*Plus as sysdba*

```sql
SQL> show parameter sga
SQL> show parameter pga
SQL> show parameter memory
SQL> alter system set sga_target = 3520M scope=both;
SQL> alter system set pga_aggregate_target = 1G scope=both;
SQL> select * from v$sga_dynamic_components;
SQL> select * from v$pgastat;
```

> **Note:** Values: sga_target 3520M, pga_aggregate_limit 2338M (different DBs differ).

> **Warning:** Sga_target cannot exceed sga_max_size. Raise sga_max_size first (needs a restart).

### Memory dictionary views

| View | Shows |
|---|---|
| V$SGA, V$SGAINFO | Total SGA and component sizes |
| V$SGA_DYNAMIC_COMPONENTS | Current and min/max size of resizable pools |
| V$SGA_RESIZE_OPS | History of automatic resize operations |
| V$PGASTAT, V$PGA_TARGET_ADVICE | PGA use and advice |
| V$MEMORY_DYNAMIC_COMPONENTS, V$MEMORY_TARGET_ADVICE | AMM view and advice |
| V$SHARED_POOL_ADVICE, V$DB_CACHE_ADVICE | What if the pool were larger |

### Granules and sizing limits

**Granule**

- SGA components grow and shrink in granules
- Granule size depends on SGA_MAX_SIZE (4 MB or 16 MB for small SGA, more for large)

**SGA_MAX_SIZE**

- Upper limit for the instance lifetime
- SGA_TARGET can change up to it, dynamically
- Default is the sum of components at startup

**MEMORY_MAX_TARGET**

- Upper limit for MEMORY_TARGET
- Not dynamic; set with scope=spfile
- Defaults to MEMORY_TARGET if omitted

### Mandatory background processes

| Process | Job | Example |
|---|---|---|
| PMON | Cleans up after failed sessions; before 12c also registered with the listener | ora_pmon_DEVDB |
| LREG | Registers instance and dispatchers with the listener (12c and later) | ora_lreg_DEVDB |
| SMON | Instance recovery, temp segment and extent cleanup | ora_smon_DEVDB |
| DBW0.. | Writes dirty buffers to datafiles | ora_dbw0_DEVDB |
| LGWR | Writes the redo log buffer | ora_lgwr_DEVDB |
| CKPT | Checkpoint information in control file and headers | ora_ckpt_DEVDB |
| MMON, MMNL | AWR snapshots and metrics | ora_mmon_DEVDB |
| RECO | Resolves in-doubt distributed transactions | ora_reco_DEVDB |

> **Important:** Commonly listed: five mandatory processes. Oracle 19c also lists LREG, MMON, MMNL, RECO and PMAN, plus MMAN, DIAG, VKTM, DBRM and PSP0 in the Reference.

### Background processes on DEVDB (observed)

*As root; ps output from the lab server oraclelab1*

```bash
# ps -ef | grep DEVDB
ora_pmon_DEVDB ora_clmn_DEVDB ora_psp0_DEVDB ora_vktm_DEVDB ora_mman_DEVDB
ora_diag_DEVDB ora_dbrm_DEVDB ora_pman_DEVDB ora_dia0_DEVDB
ora_dbw0_DEVDB ora_lgwr_DEVDB ora_ckpt_DEVDB ora_smon_DEVDB
ora_lreg_DEVDB ora_mmon_DEVDB ora_mmnl_DEVDB ora_reco_DEVDB
ora_cjq0_DEVDB ora_smco_DEVDB ora_tmon_DEVDB ora_aqpc_DEVDB
oracleDEVDB (DESCRIPTION=(LOCAL=YES)(ADDRESS=(PROTOCOL=beq)))
```

> **Note:** More than fifty ora_ processes including workers w000, m000 and parallel p000...

> **Note:** The last line is a server process for a local bequeath connection.

### When do LGWR and DBWn write?

**LGWR**

- A user commits
- Every three seconds
- Log buffer one-third full or 1 MB of redo
- A log switch
- Before DBWn writes a dirty block

**DBWn**

- A checkpoint occurs
- No free buffers
- A tablespace goes offline or read only
- Shutdown (except abort)

**Also covered**

- Notes list 'datafile offline' and 'tablespace offline' for both
- Also: LGWR at commit, one-third full, every 3 seconds, before DBWn, before clean shutdown

> **Important:** Common misconception: 'DBWR writes when the buffer cache is one-third full' does not appear in the Oracle documentation. DBWn writes on checkpoints, when free buffers are needed and for the other events.

### Checkpoint and SCN

1. **Change happens:** Every change and commit gets an SCN
2. **SCN:** System Change Number, an ever-increasing clock
3. **CKPT:** Takes the checkpoint SCN
4. **Headers updated:** Datafile and control file headers carry the SCN
5. **Recovery start:** Instance recovery starts at the checkpoint position

> **Note:** ' are illustrative SCN numbers; real SCNs are much larger. current_scn.

### SMON and instance recovery

1. **Crash:** Power loss, shutdown abort, kill of a background process
2. **Startup:** Control file and datafiles out of sync
3. **Roll forward:** Redo applied for committed and uncommitted changes
4. **Roll back:** Uncommitted changes undone with undo
5. **Open:** Database consistent

> **Note:** SMON rolls forward committed and rolls back uncommitted transactions after a crash.

### PMON, LREG and RECO

**PMON group**

- Detects failed sessions
- Cleans buffer cache, locks and transaction table entries
- CLMN and CLnn do the cleanup work (12.2 and later)

**LREG**

- Registers the instance with the listener
- Polls until the listener is up
- Replaces PMON for this job from 12c

**RECO**

- Distributed transactions only
- Resolves in-doubt transactions automatically

> **Note:** ARCn runs only in ARCHIVELOG mode.

### Optional processes

| Process | Condition |
|---|---|
| ARCn | ARCHIVELOG mode enabled |
| CJQ0 and Jnnn | DBMS_SCHEDULER or job queue use |
| Wnnn, Mnnn, Qnnn | Space, manageability and queue workers |
| FBDA | Flashback Data Archive in use |
| Pnnn, PX servers | Parallel execution |
| ASMB, RBAL | Database uses ASM storage |

> **Note:** Example: ora_cjq0, ora_smco, ora_w00n, ora_m00n and ora_q00n processes on DEVDB.

### The database files

| File | Nature | the lab notes |
|---|---|---|
| Control file | Binary | Heart of the database: datafile and redo locations, SCN and sequence, creation time, archive logs, backups |
| Datafiles | Binary | system, sysaux, undo, temp (tempfile), users and application tablespaces |
| Online redo logs | Binary | Transaction information in groups of members |
| Archived redo logs | Binary | Copies of filled redo logs; only in ARCHIVELOG mode |
| spfile / pfile | Binary / text | Startup parameters |
| Password file | Binary | SYS password for remote authentication, also used for DR sync |
| Alert log, trace | Text | Diagnostics under ADR |

### Control file: where and what

*SQL*Plus as sysdba; paths observed on DEVDB (OMF)*

```sql
SQL> show parameter control_files
/u01/app/oracle/oradata/DEVDB/controlfile/o1_mf_m7rw5z6r_.ctl,
/u01/app/oracle/fast_recovery_area/DEVDB/controlfile/o1_mf_m7rw5zf8_.ctl
SQL> select name from v$controlfile;
SQL> select type, records_total, records_used from v$controlfile_record_section where rownum<=5;
SQL> alter database backup controlfile to trace as '/tmp/control.txt';
```

> **Note:** Two control files on two locations (multiplexed): data area and FRA.

> **Warning:** Losing every copy needs recovery from backup; keep at least two.

### Datafiles and tempfiles

*SQL*Plus as sysdba; observed on DEVDB*

```sql
SQL> select name from v$datafile;
.../datafile/o1_mf_system_m7rw1m5x_.dbf
.../datafile/o1_mf_sysaux_m7rw3bbm_.dbf
.../datafile/o1_mf_undotbs1_m7rw4fgb_.dbf
.../datafile/o1_mf_users_m7rw4jln_.dbf
SQL> select name from v$tempfile;
.../datafile/o1_mf_temp_m7rw6ybo_.tmp
```

> **Note:** System, sysaux, undotbs1, users datafiles and one temp file.

> **Note:** System: metadata. Sysaux: repository, AWR, EM. Undo: old values. Temp: sorting. Users: end-user data.

### Online redo log groups and members

*SQL*Plus as sysdba; observed on DEVDB*

```sql
SQL> select group#, member from v$logfile order by group#;
1 .../oradata/DEVDB/onlinelog/o1_mf_1_m7rw6216_.log
1 .../fast_recovery_area/DEVDB/onlinelog/o1_mf_1_m7rw62cv_.log
2 ... three groups, two members each, one on data area, one on FRA
SQL> select group#, sequence#, bytes/1024/1024 mb, members, status from v$log;
SQL> select * from v$log_history order by sequence# desc;
```

> **Note:** Groups 1 to 3, two members each, one per location.

> **Tip:** Statuses: CURRENT, ACTIVE, INACTIVE; LGWR writes round robin.

### Log switch and archive

1. **Group 1 CURRENT:** LGWR writes redo
2. **Full: log switch:** alter system switch logfile or fills up
3. **Group 2 CURRENT:** Next group becomes current
4. **ARCn copies group 1:** Only in ARCHIVELOG mode
5. **Group 1 reused:** After checkpoint and archive complete

### Enable ARCHIVELOG mode (observed)

*SQL*Plus as sysdba; short outage, practice database*

```sql
SQL> archive log list
Database log mode       No Archive Mode
SQL> shutdown immediate
SQL> startup mount
SQL> alter database archivelog;
SQL> alter database open;
SQL> alter system switch logfile;
-rw-r----- 1 oracle oinstall 166M Jun 27 10:02 o1_mf_1_5_m7stty8p_.arc
```

> **Note:** First switch after enabling archived sequence 5 as a 166 MB file under fast_recovery_area/DEVDB/archivelog/2024_06_27.

> **Note:** Archive destination USE_DB_RECOVERY_FILE_DEST; FRA size 8256M in the lab database.

### Parameter file types

|   | pfile | spfile |
|---|---|---|
| Format | Text, edit with vi | Binary, edit with ALTER SYSTEM |
| Name | initDEVDB.ora | spfileDEVDB.ora |
| Location | $ORACLE_HOME/dbs | $ORACLE_HOME/dbs (or ASM) |
| Search order | Second | First: startup looks for spfile, then pfile |
| Convert | create pfile from spfile; | create spfile from pfile; |
| Check which is in use | show parameter spfile | A blank value means pfile |

> **Note:** Spfile has first preference, pfile second; if neither exists the instance does not start.

### What happens without a parameter file

*As oracle; practice database; observed in the lab*

```sql
$ cd $ORACLE_HOME/dbs
$ mv spfileDEVDB.ora spfileDEVDB.ora_backup
SQL> startup;
ORA-01078: failure in processing system parameters
LRM-00109: could not open parameter file '.../dbs/initDEVDB.ora'
$ mv spfileDEVDB.ora_backup spfileDEVDB.ora
SQL> startup;
SQL> create pfile from spfile;
```

> **Note:** Instance would not start; after the spfile was put back it started normally.

> **Warning:** Do this on a practice database only.

### Password file

*As oracle*

```sql
$ orapwd file=$ORACLE_HOME/dbs/orapwDEVDB password=<password> entries=10
SQL> select * from v$pwfile_users;
$ ls -l $ORACLE_HOME/dbs/orapw*
```

> **Note:** The password file authenticates SYSDBA and similar privileges for remote connections and is used for primary and standby synchronisation.

> **Warning:** Never use or publish real passwords.

### Alert log and ADR

| Item | Location or command |
|---|---|
| ADR base | /u01/app/oracle |
| ADR home | /u01/app/oracle/diag/rdbms/devdb/DEVDB |
| Alert log | $ADR_HOME/trace/alert_DEVDB.log (text) and alert/log.xml |
| Trace files | $ADR_HOME/trace |
| List the paths | select name, value from v$diag_info; |
| Command-line tool | adrci; show alert -tail 50 |

> **Note:** V$diag_info listed Diag Trace and Diag Alert under /u01/app/oracle/diag/rdbms/devdb/DEVDB. One alert log per database instance.

### Crash recovery demo

*As oracle on a practice database only*

```sql
$ ps -ef | grep smon
$ kill -9 <pid of ora_smon_DEVDB>
SQL> startup;
The instance had died; startup performs crash recovery from the online redo logs
```

> **Note:** This lab uses the kill -9 on SMON to show an instance failure.

> **Warning:** Never kill a background process on a real database. It terminates the instance.

### Data dictionary views

| Prefix | Meaning | Example |
|---|---|---|
| USER_ | Objects you own | user_tables |
| ALL_ | Objects you can access | all_tables |
| DBA_ | All objects, needs privilege | dba_tables |
| V$ / GV$ | Dynamic performance views from memory and control file | v$session, v$instance |

> **Note:** Dba_users, user_tables and all_sequences were used in the examples.

### Scenario: instance will not start

- **Report:** startup fails with ORA-01078 and LRM-00109.
- **DBA:** Which parameter file does it look for?
- **Report:** spfileDEVDB.ora is missing.
- **DBA:** Restore it from backup, or build an initDEVDB.ora and create the spfile.

### Scenario: the first redo member is gone

- **Report:** alert log reports a missing redo member.
- **DBA:** Does the group have another member?
- **Report:** Yes, there are two members.
- **DBA:** Database keeps running. Drop the bad member and add a new one.

### Best practices

**Memory**

- Use ASMM (SGA_TARGET) and PGA_AGGREGATE_TARGET
- Set a hard PGA limit
- Use HugePages on large Linux SGA instead of AMM

**Files**

- Multiplex control files and redo
- Use spfile and keep a text pfile copy
- Back up the password file and wallet

**Operations**

- Read the alert log daily
- Never kill background processes
- Record DBID and file locations

### Data dictionary views by scope

- USER_ shows your objects, ALL_ shows objects you can access, DBA_ shows everything.
- The three families share column names.

### Who can see what

- Each user sees different rows from USER_TABLES, ALL_TABLES and DBA_TABLES.
- Only privileged users can query DBA_ views.

### Query processing: select and insert

- Client c1 and c2 each run 'select EMP': a server process with its own PGA parses the statement in the shared pool (library cache, then dictionary cache).
- Blocks are read into the database buffer cache; the insert from c3 generates redo in the log buffer.
- LGWR writes the redo to redo1/redo2; DBWR writes the changed EMP blocks to the datafile later.

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### INSTMEM-01: Read the SGA and PGA

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** See sizes and management mode of the memory structures.

**You need:** Lab database

**Step 1: Parameters** (as `oracle`, SQL*Plus)

```sql
show parameter sga
show parameter pga
show parameter memory
```

**Step 2: Sizes** (as `oracle`, SQL*Plus)

```sql
select name, round(value/1024/1024) mb from v$sga;
select component, current_size/1024/1024 mb from v$sga_dynamic_components where current_size>0;
```

**Observe:** Is your database using ASMM, AMM or manual management? How do you know?

<details><summary>Answer</summary>

If memory_target is not 0 it is AMM; if sga_target is not 0 and memory_target is 0 it is ASMM; if both are 0 it is manual.

</details>

### INSTMEM-02: Change SGA_TARGET safely

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Resize the SGA within SGA_MAX_SIZE.

**You need:** ASMM database; Practice system

**Step 1: Check limits** (as `oracle`, SQL*Plus)

```sql
show parameter sga_max_size
show parameter sga_target
```

**Step 2: Change** (as `oracle`, SQL*Plus)

```sql
alter system set sga_target = <smaller than sga_max_size>M scope=both;
select * from v$sga_resize_ops order by start_time desc fetch first 5 rows only;
```

> **Warning:** This step changes the system.
**Predict:** What error do you get if sga_target is above sga_max_size?

<details><summary>Answer</summary>

ORA-02097 / ORA-00823: sga_target cannot be above sga_max_size. Raise sga_max_size and restart.

</details>

### INSTMEM-03: Parse and SQL_ID

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Show that different text gives different cursors.

**You need:** HR sample schema

**Step 1: Run four spellings** (as `oracle`, SQL*Plus)

```sql
select * from hr.employees;
SELECT * FROM hr.employees;
select * from HR.employees;
select * from hr.employees ;
```

**Step 2: Find them** (as `oracle`, SQL*Plus)

```sql
select sql_id, executions, sql_text from v$sql where upper(sql_text) like 'SELECT * FROM %EMPLOYEES%' and sql_text not like '%v$sql%';
```

**Observe:** How many rows and why?

<details><summary>Answer</summary>

Several rows, one per distinct text. Case and spacing change the SQL_ID; bind variables avoid this.

</details>

### INSTMEM-04: Background processes by name

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Match processes to jobs.

**You need:** Lab server

**Step 1: OS and database** (as `oracle`, OS and SQL*Plus)

```sql
ps -ef | grep ora_ | grep DEVDB | awk '{print $8}'
select name, description from v$bgprocess where paddr <> '00' order by name;
```

**Knowledge check:** Tick the processes you find on your 19c instance.

<details><summary>Answer</summary>

lreg, pmon and mmon. arc only appears in ARCHIVELOG mode.

</details>

### INSTMEM-05: Control file inspection

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Find what the control file knows.

**You need:** Lab database

**Step 1: Query** (as `oracle`, SQL*Plus)

```sql
show parameter control_files
select name from v$controlfile;
select type, records_total, records_used from v$controlfile_record_section;
alter database backup controlfile to trace as '/tmp/control.txt';
```

**Your turn:** Open /tmp/control.txt and list three things the script contains.

<details><summary>Answer</summary>

CREATE CONTROLFILE statement, datafile list, redo log groups, and archive and recovery commands.

</details>

### INSTMEM-06: Redo logs: switch and observe

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Watch groups change status and sequence.

**You need:** Practice database

**Step 1: Before and after** (as `oracle`, SQL*Plus)

```sql
select group#, sequence#, status, archived from v$log;
alter system switch logfile;
select group#, sequence#, status, archived from v$log;
```

> **Warning:** This step changes the system.
**Observe:** Which group became CURRENT and what happened to the previous one?

<details><summary>Answer</summary>

The next group became CURRENT; the old one is ACTIVE until the checkpoint completes, then INACTIVE (and archived in ARCHIVELOG mode).

</details>

### INSTMEM-07: Enable ARCHIVELOG mode

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Turn on archiving and see the first archive file.

**You need:** Practice database

> **Warning:** Restarts the database. Practice system only.
**Step 1: Change the mode** (as `oracle`, SQL*Plus)

```sql
archive log list
shutdown immediate
startup mount
alter database archivelog;
alter database open;
alter system switch logfile;
archive log list
```

Sample output (your names and numbers will differ):

```text
Database log mode       Archive Mode
Automatic archival       Enabled
```

> **Warning:** This step changes the system.
**Step 2: See the file** (as `oracle`, OS)

```bash
ls -ltrh $ORACLE_BASE/fast_recovery_area/DEVDB/archivelog/*/
```

Sample output (your names and numbers will differ):

```text
-rw-r----- 1 oracle oinstall 166M ... o1_mf_1_5_..._.arc
```

**Predict:** Why was the archive file 166 MB although few changes were made?

<details><summary>Answer</summary>

Redo log files have a fixed size (about 200 MB by default); a switch archives the whole group content written so far.

</details>

### INSTMEM-08: pfile and spfile

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Convert between the two and prove the search order.

**You need:** Practice database

**Step 1: Create a pfile** (as `oracle`, SQL*Plus)

```sql
show parameter spfile
create pfile='/tmp/initDEVDB.ora' from spfile;
```

> **Warning:** This step changes the system.
**Step 2: Start from the pfile** (as `oracle`, SQL*Plus)

```sql
shutdown immediate
startup pfile='/tmp/initDEVDB.ora'
show parameter spfile
shutdown immediate
startup
```

> **Warning:** This step changes the system.
**Observe:** What did show parameter spfile show when started with the pfile?

<details><summary>Answer</summary>

An empty value, because the instance did not use an spfile.

</details>

### INSTMEM-09: Missing parameter file

*20 minutes, Advanced. Run as `oracle`.*

**Goal:** Reproduce and fix ORA-01078 and LRM-00109.

**You need:** Practice database

> **Warning:** You rename the spfile. Practice database only.
**Step 1: Break** (as `oracle`, OS and SQL*Plus)

```sql
shutdown immediate
mv $ORACLE_HOME/dbs/spfileDEVDB.ora $ORACLE_HOME/dbs/spfileDEVDB.ora_backup
startup
```

Sample output (your names and numbers will differ):

```text
ORA-01078: failure in processing system parameters
LRM-00109: could not open parameter file
```

> **Warning:** This step changes the system.
**Step 2: Fix** (as `oracle`, OS and SQL*Plus)

```sql
mv $ORACLE_HOME/dbs/spfileDEVDB.ora_backup $ORACLE_HOME/dbs/spfileDEVDB.ora
startup
```

> **Warning:** This step changes the system.
**Troubleshooting:** You have no backup of the spfile. What are your options?

<details><summary>Answer</summary>

Build a pfile by hand from the alert log (it lists non-default parameters), create the spfile from it, or restore the spfile with RMAN autobackup.

</details>

### INSTMEM-10: Password file

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create a password file and read its users.

**You need:** Practice database

**Step 1: Create and check** (as `oracle`, OS and SQL*Plus)

```sql
cd $ORACLE_HOME/dbs
orapwd file=orapwTEST1 password=<password> entries=5
ls -l orapw*
select * from v$pwfile_users;
```

> **Warning:** This step changes the system.
**Challenge:** What happens to remote SYSDBA logins if the password file is missing?

<details><summary>Answer</summary>

They fail (ORA-01017 or ORA-01031) while local OS-authenticated SYSDBA still works.

</details>

### INSTMEM-11: Alert log and ADR

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Find and read the alert log.

**You need:** Lab database

**Step 1: Locate** (as `oracle`, SQL*Plus and OS)

```sql
select name, value from v$diag_info where name in ('Diag Trace','Diag Alert');
tail -50 <Diag Trace>/alert_DEVDB.log
adrci
show alert -tail 20
```

**Observe:** Find the last startup and the SGA size lines in the alert log.

<details><summary>Answer</summary>

Search for 'Starting ORACLE instance' and the memory lines that follow.

</details>

### INSTMEM-12: Instance recovery demo

*25 minutes, Advanced. Run as `oracle`.*

**Goal:** See crash recovery after an instance failure.

**You need:** Practice database only

> **Warning:** kill -9 terminates the instance. Practice database only.
**Step 1: Crash** (as `oracle`, OS)

```bash
ps -ef | grep ora_smon
kill -9 <pid>
```

> **Warning:** This step changes the system.
**Step 2: Restart and read the alert log** (as `oracle`, SQL*Plus and OS)

```sql
startup
tail -100 <Diag Trace>/alert_DEVDB.log | grep -i 'recovery'
```

**Predict:** Is any committed data lost?

<details><summary>Answer</summary>

No. Redo for committed transactions was written by LGWR; instance recovery rolls it forward.

</details>

### INSTMEM-13: Instance and files troubleshooting clinic

*20 minutes, Advanced. Run as `oracle`.*

**Goal:** Pick the first action for common instance problems.

**You need:** The slides

**Troubleshooting:** Case 1: ORA-04031 unable to allocate shared memory. First action?

<details><summary>Answer</summary>

Check the shared pool and SGA settings, use the advice views, reduce literal SQL; do not just restart.

</details>

**Troubleshooting:** Case 2: ORA-00600 after a crash. First action?

<details><summary>Answer</summary>

Read the alert log and trace file, check the first error, and open a support case with the incident package.

</details>

**Troubleshooting:** Case 3: sessions killed with ORA-04036. First action?

<details><summary>Answer</summary>

Check PGA_AGGREGATE_LIMIT, find the memory-heavy session in v$process and tune the SQL.

</details>

**Knowledge check:** Tick the best habit.

<details><summary>Answer</summary>

Read the alert log first.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| SGA size | `select name, value from v$sga;` |
| Memory mode | `show parameter memory_target\|sga_target` |
| PGA | `show parameter pga` |
| Processes | `select name from v$bgprocess where paddr<>'00';` |
| Control files | `select name from v$controlfile;` |
| Redo | `select group#, member from v$logfile;` |
| Archive mode | `archive log list` |
| Switch log | `alter system switch logfile;` |
| spfile in use | `show parameter spfile` |
| Convert | `create pfile from spfile; create spfile from pfile;` |
| Password file | `orapwd file=... entries=n` |
| Alert log | `select value from v$diag_info where name='Diag Trace';` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-01078 / LRM-00109 | Parameter file missing: restore spfile or create pfile |
| ORA-04031 | Not enough shared memory: check shared pool, use advice views |
| ORA-04036 | PGA limit exceeded: check pga_aggregate_limit and heavy sessions |
| ORA-00600 | Internal error: read trace, open support case |
| ORA-00257 | Archiver stuck: free archive or FRA space |

## Check your understanding

**memory**

1. Which memory region holds shared SQL and the library cache?
   <details><summary>Answer</summary>

   Shared pool

   </details>
2. Which parameter is a hard limit on PGA?
   <details><summary>Answer</summary>

   PGA_AGGREGATE_LIMIT

   </details>
3. Which parameter enables ASMM?
   <details><summary>Answer</summary>

   SGA_TARGET

   </details>
4. Which parameter enables AMM?
   <details><summary>Answer</summary>

   MEMORY_TARGET

   </details>
5. Does a different case in SQL text create a new SQL_ID?
   <details><summary>Answer</summary>

   Yes

   </details>

**processes**

1. Which process writes the log buffer to disk?
   <details><summary>Answer</summary>

   LGWR

   </details>
2. Which process cleans up a failed user session?
   <details><summary>Answer</summary>

   PMON group

   </details>
3. Which process registers with the listener from 12c?
   <details><summary>Answer</summary>

   LREG

   </details>
4. Which process archives redo logs?
   <details><summary>Answer</summary>

   ARCn

   </details>
5. What does CKPT update?
   <details><summary>Answer</summary>

   Control file and datafile headers

   </details>

**files**

1. Which is the first parameter file Oracle looks for?
   <details><summary>Answer</summary>

   spfile

   </details>
2. What kind of file is the spfile?
   <details><summary>Answer</summary>

   Binary

   </details>
3. Which file stores datafile and redo locations?
   <details><summary>Answer</summary>

   Control file

   </details>
4. Which tool creates the password file?
   <details><summary>Answer</summary>

   orapwd

   </details>
5. Where is the alert log?
   <details><summary>Answer</summary>

   ADR trace directory

   </details>

### Key takeaways

- Instance = memory + processes
- SGA shared, PGA private
- ASMM uses SGA_TARGET, AMM uses MEMORY_TARGET
- LGWR protects commits, DBWn writes later
- Control and redo files should be multiplexed
- spfile first, then pfile

## References

**Oracle documentation**

- Database Administrator's Guide 19c: Managing Memory
- Database Concepts 19c: Process architecture, Memory architecture
- Database Reference: initialization parameters

**material**

- 

**Related modules**

- 01 Architecture and connectivity
- 04 Tablespaces
- 05 Startup and parameters
