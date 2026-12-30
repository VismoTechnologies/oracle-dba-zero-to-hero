# Module 05: Startup, Shutdown and Parameters

> Startup stages, shutdown modes, srvctl, dynamic views and parameter management

## What you will learn

**Start and stop**

- NOMOUNT, MOUNT, OPEN and what each needs
- Four shutdown modes and when to use them
- SQL*Plus, srvctl and OEM

**Know the views**

- v$ dynamic performance views
- dba_, all_, user_ dictionary views
- Check instance versus database status

**Manage parameters**

- spfile versus pfile
- Static versus dynamic
- SCOPE, SID and ISSYS_MODIFIABLE

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. Counts of static and dynamic parameters differ by release. srvctl commands apply to Oracle Restart and RAC. STARTUP UPGRADE replaced STARTUP MIGRATE.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Startup stages

1. **SHUTDOWN:** Nothing needed
2. **NOMOUNT:** Instance started; needs the parameter file (spfile or pfile)
3. **MOUNT:** Control file opened; needs the control file
4. **OPEN:** Datafiles and redo logs opened; needs both

> **Note:** STARTUP runs all three steps; each step can be run alone.

### What each stage shows

| Stage | v$instance.status | v$database.open_mode | Needs |
|---|---|---|---|
| Shutdown | n/a | n/a | No prerequisite |
| NOMOUNT | STARTED | n/a | spfile or pfile |
| MOUNT | MOUNTED | MOUNTED | Control files |
| OPEN | OPEN | READ WRITE | Datafiles and redo logs |

> **Note:** At NOMOUNT, select from v$database fails with ORA-01507: database not mounted.

### Startup step by step (observed)

*SQL*Plus as sysdba on DEVDB*

```sql
SQL> startup nomount;
Total System Global Area 3690985856 bytes
SQL> select instance_name, status from v$instance;
SQL> select name, open_mode from v$database;
ORA-01507: database not mounted
SQL> alter database mount;
SQL> alter database open;
```

> **Note:** Instance STARTED at NOMOUNT; v$database is unavailable until the control file is mounted.

> **Tip:** Use NOMOUNT for create database or control file restore; MOUNT for archivelog mode change, RMAN restore and rename; OPEN for normal work.

### Operations by startup stage

| Stage | Typical DBA tasks |
|---|---|
| NOMOUNT | Create database; create or restore control file; restore spfile with RMAN |
| MOUNT | Enable or disable ARCHIVELOG; rename or move datafiles; RMAN restore and recover; flashback database; media recovery of SYSTEM |
| OPEN (read write) | All normal work |
| OPEN READ ONLY | Reporting on a copy or a standby; no changes allowed |

### STARTUP options

| Command | Effect |
|---|---|
| startup | NOMOUNT, MOUNT and OPEN in one step |
| startup nomount \| mount \| open | Stop at that stage |
| startup pfile='/path/init.ora' | Use a specific text parameter file |
| startup restrict | Open for users with RESTRICTED SESSION only |
| startup force | Shutdown abort, then startup (use with care) |
| startup open read only | Open without allowing changes |
| startup upgrade | Open in upgrade mode (module 13) |

> **Warning:** STARTUP FORCE does an abort first, so the next open needs crash recovery.

### Start with srvctl (Oracle Restart and RAC)

| Goal | Command |
|---|---|
| Step to NOMOUNT | srvctl start database -d TESTDB -o nomount |
| Step to MOUNT | srvctl start database -d TESTDB -o mount |
| Open | srvctl start database -d TESTDB -o open |
| Full start (SW > NM > M > O) | srvctl start database -d TESTDB |
| Status | srvctl status database -d TESTDB |
| Show config | srvctl config database -d TESTDB |

> **Note:** OEM can start and stop both standalone and RAC databases.

### Shutdown modes

|   | ABORT | IMMEDIATE | TRANSACTIONAL | NORMAL |
|---|---|---|---|---|
| Allows new connections | No | No | No | No |
| Waits for sessions to end | No | No | No | Yes |
| Waits for transactions to end | No | No | Yes | Yes |
| Checkpoint and close files | No | Yes | Yes | Yes |
| Instance recovery at next start | Yes | No | No | No |

> **Note:** SHUTDOWN with no option is NORMAL; most DBAs use IMMEDIATE.

### Clean versus unclean shutdown

| NORMAL, TRANSACTIONAL, IMMEDIATE | ABORT, instance failure, STARTUP FORCE |
|---|---|
| Uncommitted work rolled back (IMMEDIATE) | Modified buffers not written |
| Buffer cache written to datafiles | Uncommitted changes not rolled back |
| Resources released | Redo reapplied and undo used on the way up |
| Consistent database; no instance recovery on the way up | Inconsistent database; crash recovery at start |

### Crash recovery in the alert log (observed)

*alert_DEVDB.log after shutdown abort and startup*

```sql
SQL> shut abort;
SQL> startup;
Beginning crash recovery of 1 threads
parallel recovery started with 2 processes
Started redo scan / Completed redo scan
read 3097 KB redo, 699 data blocks need recovery
Started redo application at Thread 1: logseq 18, block 3435
Completed redo application of 2.80MB
Completed crash recovery
```

> **Note:** 699 data blocks needed recovery after the abort.

> **Note:** SMON performs instance recovery automatically at open.

### Which shutdown mode when?

| Situation | Mode |
|---|---|
| Planned maintenance; users may be connected | IMMEDIATE |
| You must let running transactions finish | TRANSACTIONAL (with a timeout plan) |
| Waiting for every session to leave | NORMAL (can wait forever) |
| Instance hung, IMMEDIATE does not return | ABORT, then startup and check the alert log |
| Before a cold backup or patch | IMMEDIATE (never abort) |

> **Warning:** Never use ABORT before a cold backup; the files would be inconsistent.

### Server restart order with a listener

1. **Stop the listener:** lsnrctl stop (new connections stop first)
2. **Stop the database:** shutdown immediate
3. **Start the database:** startup
4. **Start the listener:** lsnrctl start; services register within about a minute

> **Note:** Sequence. On a standby: stop managed recovery (MRP) before the database and start it again last.

### oratab and automatic start

| Item | Detail |
|---|---|
| /etc/oratab | Lines ORACLE_SID:ORACLE_HOME:Y\|N; created by root.sh and DBCA |
| Y or N | Y tells dbstart to start the database at boot; N does not |
| dbstart / dbshut | Scripts in $ORACLE_HOME/bin that read oratab |
| Oracle Restart | srvctl enable database -d TESTDB; the grid stack starts it |
| systemd | Custom service units are common on Oracle Linux 7 |

> **Note:** 0/dbhome_1:N

### Dynamic performance views versus dictionary views

|   | Dynamic (V$) | Dictionary (DBA_, ALL_, USER_) |
|---|---|---|
| Source | Memory and control file | Data dictionary tables on disk |
| Available when | From NOMOUNT or MOUNT onwards | Only when the database is open |
| Use | Performance, current state, tuning | Regular administration and metadata |
| Reset | On instance restart | Persistent |
| Examples | v$datafile, v$tablespace | dba_data_files, dba_tablespaces |

> **Note:** Three levels: USER_ (own objects, anyone), ALL_ (accessible, anyone), DBA_ (everything, DBA).

### Data dictionary view families

- USER_ shows your objects, ALL_ shows objects you can access, DBA_ shows everything.
- The three families share column names.

### Data dictionary: usage examples

*SQL*Plus as sysdba*

```sql
SQL> SELECT username, account_status FROM dba_users WHERE account_status = 'OPEN';
SQL> SELECT table_name, tablespace_name FROM user_tables;
SQL> SELECT sequence_name, min_value, max_value, increment_by FROM all_sequences WHERE sequence_owner IN ('MDSYS','XDB');
SQL> DESCRIBE dba_indexes
SQL> select * from dictionary where table_name like 'DBA_TAB%';
```

> **Note:** Examples.

> **Tip:** Dict (synonym for dictionary) lists all dictionary and V$ views.

### Ways to run SQL as a DBA

**Interactive**

- sqlplus hr/<password>
- SQL Developer, TOAD, OEM

**Scripts**

- sqlplus user @script.sql
- nohup sqlplus user @script.sql & for long jobs

**Shell script**

- sqlplus -s / as sysdba <<EOF ... EOF
- Wrap in a script and run under cron or nohup

> **Note:** A five-hour report query runs with nohup in the background.

### Batch SQL*Plus from a shell script

*As oracle; avoid passwords on the command line in real systems*

```sql
# batch_sqlplus.sh
sqlplus -s / as sysdba <<EOF
set pages 100 lines 200
select instance_name, status from v$instance;
select name, open_mode from v$database;
exit
EOF
$ nohup sh batch_sqlplus.sh > out.log 2>&1 &
```

> **Note:** Script used sqlplus hr/hr <<EOF with a here-document.

> **Warning:** Do not put real passwords in scripts; use OS authentication or a wallet.

### Parameter files

| Item | spfile | pfile |
|---|---|---|
| Name | spfileDEVDB.ora | initDEVDB.ora |
| Type | Binary, server side | Text |
| Changed by | ALTER SYSTEM SET | vi |
| Order at startup | First | Second |
| Check in use | show parameter spfile | Blank value means pfile |
| Backup | create pfile from spfile; | Copy the file |

> **Note:** ; location $ORACLE_HOME/dbs by default.

### Initialization parameter examples

- CONTROL_FILES, DB_FILES, PROCESSES, DB_BLOCK_SIZE and DB_CACHE_SIZE.
- DB_BLOCK_SIZE cannot be changed after database creation.

### Viewing parameters

*SQL*Plus as sysdba*

```sql
SQL> show parameter shared_pool_size
SQL> show parameter para
SQL> select name, value from v$parameter where name='processes';
SQL> select name, value from v$spparameter where isspecified='TRUE';
SQL> select name, value, isdefault from v$system_parameter where isdefault='FALSE';
```

> **Note:** Show parameter does a case-insensitive pattern match on the name.

> **Tip:** V$parameter is for your session; v$system_parameter is instance-wide; v$spparameter reads the spfile.

### Static and dynamic parameters

|   | Static | Dynamic |
|---|---|---|
| Change | In the parameter file only | ALTER SESSION or ALTER SYSTEM while open |
| Effect | After instance restart | Immediately or deferred to new sessions |
| Count | About 110 (varies by version) | About 234 (varies by version) |
| Example | processes, sessions, db_block_size | open_cursors, sga_target, nls_date_format |
| Identify | ISSYS_MODIFIABLE = FALSE | ISSYS_MODIFIABLE = IMMEDIATE or DEFERRED |

> **Important:** Counts depend on the release. Use v$parameter to count on your own system.

### How to identify static or dynamic

*SQL*Plus as sysdba; observed*

```sql
SQL> select name, value, isses_modifiable, issys_modifiable from v$parameter where name in ('processes','open_cursors');
processes   300 FALSE FALSE    <- static
open_cursors 300 TRUE  IMMEDIATE  <- dynamic
SQL> select issys_modifiable, count(*) from v$parameter group by issys_modifiable;
```

> **Note:** Processes is static (ISSYS_MODIFIABLE FALSE), open_cursors is dynamic (IMMEDIATE).

> **Note:** ISSES_MODIFIABLE shows whether ALTER SESSION can change it.

### SCOPE: where a change is applied

| SCOPE | Dynamic parameter | Static parameter |
|---|---|---|
| MEMORY | Running instance only; lost at restart | Not allowed (ORA-02095) |
| SPFILE | Next startup only | Allowed; takes effect at next startup |
| BOTH | Now and at next startup | Not allowed (ORA-02095) |

> **Note:** Default SCOPE is BOTH when started with an spfile and MEMORY when started with a pfile.

### Changing a static parameter

*SQL*Plus as sysdba; observed in the lab*

```sql
SQL> alter system set processes=200 scope=both;
ORA-02095: specified initialization parameter cannot be modified
SQL> alter system set processes=310 scope=spfile;
SQL> shutdown immediate
SQL> startup
SQL> show parameter processes
```

> **Note:** SCOPE=BOTH fails for processes and sessions with ORA-02095.

> **Warning:** Sessions is derived from processes; change processes and let sessions follow unless you must set it.

### Changing dynamic parameters

*SQL*Plus as sysdba*

```sql
SQL> alter system set open_cursors=310 scope=memory;
SQL> alter system set open_cursors=310 scope=spfile;
SQL> alter system set open_cursors=310 scope=both comment='raised for app X' sid='*';
SQL> alter session set nls_date_format='mon dd yyyy';
SQL> alter system set sec_max_failed_login_attempts=2 comment='tighter security' scope=spfile;
```

> **Lab result:** Examples: NLS_DATE_FORMAT at session level and SEC_MAX_FAILED_LOGIN_ATTEMPTS with a comment in the spfile.

> **Tip:** Always add a COMMENT; it is stored in the spfile.

### Parameter housekeeping

| Task | Command |
|---|---|
| Reset to default | alter system reset open_cursors scope=spfile sid='*'; |
| Create spfile from pfile | create spfile from pfile='/tmp/initDEVDB.ora'; |
| Create pfile from spfile | create pfile='/tmp/initDEVDB.ora' from spfile; |
| Start with a pfile | startup pfile='/tmp/initDEVDB.ora' |
| List changed parameters | select name, value from v$system_parameter where isdefault='FALSE'; |
| Parameter history in alert log | Each ALTER SYSTEM is logged in alert_DEVDB.log |

> **Tip:** Take a pfile copy before any change.

### Password file location and storage

| Case | Password file stored in |
|---|---|
| Database on file system | Local $ORACLE_HOME/dbs/orapwDEVDB |
| Database on ASM | Local file by default; can be placed in a disk group |
| ASM instance | Local file or in the disk group |
| Create | orapwd file=orapwDEVDB password=<password> entries=10 |
| Check users | select * from v$pwfile_users; |

> **Warning:** Do not reuse it.

### Scenario: IMMEDIATE does not return

- **Report:** shutdown immediate has hung for 20 minutes.
- **DBA:** Is it rolling back a huge transaction?
- **Report:** Yes, a big delete was running.
- **DBA:** Wait if you can. If not, abort and let startup roll it back; do not kill processes at the OS.

### Scenario: the new value did not stick

- **Report:** I raised processes but the value is the same after restart.
- **DBA:** Did you use scope=spfile and is the instance using the spfile?
- **Report:** I changed initDEVDB.ora but the instance uses the spfile.
- **DBA:** Check show parameter spfile. Change the spfile, or recreate it from the pfile.

### Best practices

**Start and stop**

- Use IMMEDIATE for planned stops
- Avoid ABORT except for hangs
- Start listener after the database

**Parameters**

- Use an spfile
- Add COMMENT and SID
- Keep a pfile copy before changes

**Automation**

- oratab Y or srvctl enable for auto start
- Log every restart
- Test restart after patching

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### STARTSTOP-01: Walk through the startup stages

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Observe status at each stage.

**You need:** Practice database

**Step 1: Stop and start step by step** (as `oracle`, SQL*Plus)

```sql
shutdown immediate
startup nomount
select instance_name, status from v$instance;
select name, open_mode from v$database;
alter database mount;
select name, open_mode from v$database;
alter database open;
select name, open_mode from v$database;
```

Sample output (your names and numbers will differ):

```text
ORA-01507: database not mounted
DEVDB MOUNTED
DEVDB READ WRITE
```

> **Warning:** This step changes the system.
**Predict:** At NOMOUNT, which of the two selects works and why?

<details><summary>Answer</summary>

v$instance works; v$database needs the control file, which is read at MOUNT.

</details>

**Knowledge check:** Tick what MOUNT needs.

<details><summary>Answer</summary>

Control file (the parameter file was needed earlier).

</details>

### STARTSTOP-02: Four shutdown modes

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Compare behaviour with a connected session.

**You need:** Practice database; Two terminals

**Step 1: Session holds a transaction** (as `oracle`, terminal 2)

```bash
sqlplus hr/<password>
update employees set salary=salary where employee_id=100;
```

> **Warning:** This step changes the system.
**Step 2: Try transactional then immediate** (as `oracle`, terminal 1)

```sql
shutdown transactional
# waits for the transaction; commit in terminal 2 then watch
startup
shutdown immediate
```

> **Warning:** This step changes the system.
**Observe:** What happened to the hr session when immediate ran?

<details><summary>Answer</summary>

The uncommitted change was rolled back and the session was disconnected.

</details>

### STARTSTOP-03: Shutdown abort and crash recovery

*25 minutes, Advanced. Run as `oracle`.*

**Goal:** Read crash recovery messages in the alert log.

**You need:** Practice database only

> **Warning:** Abort on a practice database only.
**Step 1: Abort and start** (as `oracle`, SQL*Plus)

```sql
shutdown abort
startup
```

> **Warning:** This step changes the system.
**Step 2: Read the alert log** (as `oracle`, OS)

```bash
grep -i -A8 'crash recovery' $ORACLE_BASE/diag/rdbms/devdb/DEVDB/trace/alert_DEVDB.log | tail -20
```

Sample output (your names and numbers will differ):

```text
Beginning crash recovery of 1 threads
Completed crash recovery
```

**Observe:** How much redo was applied and how many blocks needed recovery?

<details><summary>Answer</summary>

The alert log lists the redo size and data blocks (example: 3097 KB redo, 699 blocks).

</details>

### STARTSTOP-04: Restart order with the listener

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Stop and start in the right order.

**You need:** Practice server

**Step 1: Down** (as `oracle`, OS and SQL*Plus)

```sql
lsnrctl stop
sqlplus / as sysdba
shutdown immediate
```

> **Warning:** This step changes the system.
**Step 2: Up** (as `oracle`, OS and SQL*Plus)

```sql
startup
exit
lsnrctl start
lsnrctl status
```

> **Warning:** This step changes the system.
**Predict:** Why start the listener after the database?

<details><summary>Answer</summary>

So LREG can register the services immediately; otherwise users connect before the database is open.

</details>

### STARTSTOP-05: Start and stop with srvctl

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Use srvctl on the ASM-based lab.

**You need:** oraclelab2 with Oracle Restart

**Step 1: Stages** (as `oracle`, OS)

```bash
srvctl stop database -d TESTDB -o immediate
srvctl start database -d TESTDB -o nomount
srvctl start database -d TESTDB -o mount
srvctl start database -d TESTDB -o open
srvctl status database -d TESTDB
```

> **Warning:** This step changes the system.
**Observe:** What is the default stop option for srvctl stop database?

<details><summary>Answer</summary>

IMMEDIATE.

</details>

### STARTSTOP-06: Dynamic and dictionary views

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Compare a V$ view with its DBA_ view.

**You need:** Lab database

**Step 1: Query** (as `oracle`, SQL*Plus)

```sql
select name from v$tablespace;
select tablespace_name from dba_tablespaces;
select file#, name from v$datafile;
select file_id, file_name from dba_data_files;
```

**Predict:** Which of the four statements works at MOUNT?

<details><summary>Answer</summary>

The v$ queries. dba_ views need the database open.

</details>

### STARTSTOP-07: Find static and dynamic parameters

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Classify parameters with ISSYS_MODIFIABLE.

**You need:** Lab database

**Step 1: Query** (as `oracle`, SQL*Plus)

```sql
select name, value, isses_modifiable, issys_modifiable from v$parameter where name in ('processes','sessions','open_cursors','sga_target');
select issys_modifiable, count(*) from v$parameter group by issys_modifiable;
```

**Observe:** How many parameters are IMMEDIATE, DEFERRED and FALSE on your system?

<details><summary>Answer</summary>

Counts differ per release; FALSE is static, IMMEDIATE and DEFERRED are dynamic.

</details>

### STARTSTOP-08: Change a dynamic parameter

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Use SCOPE and COMMENT.

**You need:** Practice database

**Step 1: Change** (as `oracle`, SQL*Plus)

```sql
show parameter open_cursors
alter system set open_cursors=310 scope=memory comment='test';
select name, value from v$parameter where name='open_cursors';
select name, value from v$spparameter where name='open_cursors';
```

> **Warning:** This step changes the system.
**Predict:** What does v$spparameter show after SCOPE=MEMORY?

<details><summary>Answer</summary>

The old value, because the spfile was not changed.

</details>

### STARTSTOP-09: Change a static parameter

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Edit processes the right way.

**You need:** Practice database

**Step 1: Try both** (as `oracle`, SQL*Plus)

```sql
alter system set processes=200 scope=both;
```

Sample output (your names and numbers will differ):

```text
ORA-02095: specified initialization parameter cannot be modified
```

> **Warning:** This step changes the system.
**Step 2: Use SPFILE and restart** (as `oracle`, SQL*Plus)

```sql
alter system set processes=310 scope=spfile;
shutdown immediate
startup
show parameter processes
```

> **Warning:** This step changes the system.
**Challenge:** Which other parameter changes automatically when processes changes?

<details><summary>Answer</summary>

sessions (and transactions), derived from processes if not set explicitly.

</details>

### STARTSTOP-10: pfile and spfile conversion

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Create each file from the other.

**You need:** Practice database

**Step 1: Convert** (as `oracle`, SQL*Plus)

```sql
create pfile='/tmp/initDEVDB.ora' from spfile;
create spfile='/tmp/spfileTEST.ora' from pfile='/tmp/initDEVDB.ora';
show parameter spfile
```

> **Warning:** This step changes the system.
**Observe:** Open /tmp/initDEVDB.ora. Which lines start with an asterisk and why?

<details><summary>Answer</summary>

Lines like *.db_name set a value for all instances; SID-specific lines (DEVDB.x) apply to one.

</details>

### STARTSTOP-11: Run SQL from a shell script

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create and run a batch script in the background.

**You need:** Lab database

**Step 1: Write and run** (as `oracle`, OS)

```sql
cat > batch_sqlplus.sh <<'EOS'
sqlplus -s / as sysdba <<EOF
select instance_name, status from v\$instance;
exit
EOF
EOS
nohup sh batch_sqlplus.sh > out.log 2>&1 &
cat out.log
```

> **Warning:** This step changes the system.
**Your turn:** Add a line that prints the database name too.

<details><summary>Answer</summary>

select name, open_mode from v\$database; inside the here-document.

</details>

### STARTSTOP-12: oratab and autostart

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Read oratab and enable autostart for a lab database.

**You need:** Lab server

**Step 1: Read** (as `oracle`, OS)

```bash
cat /etc/oratab
ls $ORACLE_HOME/bin/dbstart $ORACLE_HOME/bin/dbshut
```

Sample output (your names and numbers will differ):

```text
DEVDB:/u01/app/oracle/product/19.0.0.0/dbhome_1:N
```

**Challenge:** What do you change in oratab to start DEVDB at boot with dbstart?

<details><summary>Answer</summary>

Change N to Y, then call dbstart from a boot script or systemd unit.

</details>

### STARTSTOP-13: Startup and parameter troubleshooting clinic

*25 minutes, Advanced. Run as `oracle`.*

**Goal:** Pick the first action for common startup problems.

**You need:** The slides

**Troubleshooting:** Case 1: ORA-01034 Oracle not available. First action?

<details><summary>Answer</summary>

Check ORACLE_SID and that the instance is running (ps -ef | grep smon); start it if down.

</details>

**Troubleshooting:** Case 2: ORA-00205 at mount. First action?

<details><summary>Answer</summary>

The control file is missing or damaged; see the control file recovery in module 11.

</details>

**Troubleshooting:** Case 3: ORA-01157 at open. First action?

<details><summary>Answer</summary>

A datafile is missing; check v$datafile, restore and recover it (module 11).

</details>

**Knowledge check:** Tick the best first step with any failed startup.

<details><summary>Answer</summary>

Read the alert log.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Start | `startup [nomount\|mount\|open] [pfile='f']` |
| Stage up | `alter database mount; alter database open;` |
| Stop | `shutdown immediate \| transactional \| normal \| abort` |
| srvctl | `srvctl start\|stop\|status database -d DB` |
| Status | `select status from v$instance; select open_mode from v$database;` |
| Show param | `show parameter name` |
| Static or dynamic | `select issys_modifiable from v$parameter where name='x';` |
| Change | `alter system set p=v scope=memory\|spfile\|both comment='c';` |
| Reset | `alter system reset p scope=spfile;` |
| Convert | `create pfile from spfile; create spfile from pfile;` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-01507 | Database not mounted: mount first |
| ORA-01078 / LRM-00109 | Parameter file missing: restore or create |
| ORA-02095 | Static parameter: use SCOPE=SPFILE and restart |
| ORA-01034 | Instance not running or wrong SID |
| ORA-00205 / ORA-01157 | Control file or datafile missing: restore |
| ORA-01109 | Database not open: open it |

## Check your understanding

**startup and shutdown**

1. Which files are needed to go from NOMOUNT to MOUNT?
   <details><summary>Answer</summary>

   Control file(s)

   </details>
2. Which file does NOMOUNT need?
   <details><summary>Answer</summary>

   spfile or pfile

   </details>
3. Which shutdown does not need recovery later?
   <details><summary>Answer</summary>

   NORMAL, TRANSACTIONAL, IMMEDIATE

   </details>
4. What status does v$instance show at NOMOUNT?
   <details><summary>Answer</summary>

   STARTED

   </details>
5. Default SHUTDOWN mode with no option?
   <details><summary>Answer</summary>

   NORMAL

   </details>

**parameters**

1. Which file does the instance look for first?
   <details><summary>Answer</summary>

   spfile

   </details>
2. How do you find if a parameter is static?
   <details><summary>Answer</summary>

   ISSYS_MODIFIABLE = FALSE in v$parameter

   </details>
3. What error does SCOPE=BOTH give for a static parameter?
   <details><summary>Answer</summary>

   ORA-02095

   </details>
4. Can many parameters be changed without shutting down?
   <details><summary>Answer</summary>

   True, the dynamic ones

   </details>
5. Can the database be managed with OEM or SQL*Plus?
   <details><summary>Answer</summary>

   True, both

   </details>

### Key takeaways

- Three stages: NOMOUNT, MOUNT, OPEN
- IMMEDIATE is the normal stop
- ABORT needs crash recovery
- V$ is live, DBA_ is stored
- Static needs restart
- SCOPE decides where a change goes

## References

**Oracle documentation**

- Database Administrator's Guide 19c: Starting Up and Shutting Down
- Database Reference: initialization parameters, V$PARAMETER
- Oracle Clusterware and Oracle Restart: srvctl

**material**

- 
- How to identify any parameter as static or dynamic

**Related modules**

- 03 Instance, memory and files
- 06 ASM
- 10 RMAN Backup
