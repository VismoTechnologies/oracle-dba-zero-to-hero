# Module 01: Database Architecture

> Instance, database, processes, files, connectivity and deployment types

## What you will learn

**Explain**

- Instance = memory + background processes
- Database = files on storage
- Logical and physical structures

**Choose**

- Standalone, Oracle Restart, RAC One Node or RAC
- Where the three tiers sit
- How versions and patches are numbered

**Check**

- Instance, database and listener status
- Processes, files and memory
- A daily health-check routine

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. lab used 19c on Linux with DEVDB. LREG took over listener registration from PMON in 12c. Process names and counts vary with options and version; query v$bgprocess on your own system.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### What is an Oracle Database server?

- **Database:** Storage files on disk: datafiles, control files, redo logs (like the books in a library)
- **Instance:** Memory (SGA and PGA) plus background processes (the librarians)
- **Server processes:** One per connected session in dedicated mode
- **Listener:** Accepts network connections and hands them to the instance

**Analogy**

- Human = client
- Books = database files
- Instance = memory and process that serve the books

### Instance versus database

|   | Instance | Database |
|---|---|---|
| Nature | Memory structures and processes | Files on storage |
| Exists | Only while started | On disk even when stopped |
| Names | ORACLE_SID, instance_name | DB name, DB_UNIQUE_NAME |
| Check | select instance_name, status from v$instance; | select name, open_mode from v$database; |
| Mapping | One instance opens one database (single instance) | In RAC, many instances open one database |

> **Note:** Oracle maps one instance to one database; MSSQL, DB2 and SAP HANA host many databases in one instance.

### Standalone versus RAC

| Standalone (non-clustered) | RAC (clustered) |
|---|---|
| One server, one instance, local or ASM storage | Servers 1 to N, instances I1 to In |
| Simple to run and patch | Shared storage (ASM) holds one database |
| Server failure means outage | Survives a node failure, scales out |

> **Note:** In RAC, several instances (I1 to In) open one shared database. A standalone server runs one instance per database.

### Oracle database types

|   | Standalone | Oracle Restart | RAC One Node | RAC |
|---|---|---|---|---|
| Storage | Local file system | ASM (DATA, RECO) | ASM (DATA, RECO) | ASM (DATA, RECO) |
| Servers | 1 | 1 | N (one active) | N (all active) |
| ASM needed | No | Yes | Yes, ASM1 to ASMn | Yes, ASM1 to ASMn |
| Instance number | 1 | 1 | 1 at a time | N |
| Instance name | PRODDB | PRODDB | PRODDB_1 to _n | PRODDB1 to PRODDBn |
| Auto restart | No | Yes | Yes | Yes |

> **Note:** Oracle Restart restarts the database, listener and ASM after a failure on a single server.

### How the homes are laid out

| Type | Grid home | Database homes |
|---|---|---|
| Standalone | None | DEVDB in /u01/app/oracle/dbhome1, TESTDB dbhome2, SITDB dbhome3, PRODDB dbhome4 |
| Oracle Restart | One grid home with ASM | Same four database homes |
| RAC One Node and RAC | /u01/app/oracle/grid on every node | dbhome1 on every node |

> **Note:** Folder names are a naming convention, not an Oracle rule. 0/dbhome_1 in the lab.

### Three-tier architecture

- Front end: browser, desktop or mobile client (presentation layer).
- Middle tier: application plus web server (middleware).
- Back end: the database tier; standalone or RAC can sit here.

### Questions worth asking

**On one server?**

- How many database servers can I install on a server?
- Can the instance and database be on different servers?
- Can several databases share one instance?

**Answers**

- Many Oracle homes and databases can share a server, each with its own SID
- Instance and database files can be on different hosts only with shared storage (RAC) or NFS
- One instance opens one database; use PDBs for many databases in one instance

**Limits**

- Datafile count, size and database size have documented limits
- Check Oracle Database Reference, Physical Database Limits, for your release

### Three tiers with standalone or RAC behind them

1. **Front end:** Client, web or mobile
2. **Middle tier:** Apps server and web server
3. **Listener or SCAN:** Standalone listener, or SCAN listeners on RAC
4. **Database tier:** Standalone instance or RAC instances

> **Note:** In RAC, clients use the SCAN name so nodes can change without changing client config.

### How a connection reaches the database

1. **Client:** SQL*Plus, SQL Developer, TOAD or an app
2. **tnsnames.ora:** Resolves the alias to host, port, service
3. **Listener:** listener.ora on the server, port 1521
4. **Server process:** Dedicated or shared
5. **Instance and database:** SGA, processes, datafiles

> **Note:** DBA path: log in to the server, then connect to the database with OS authentication (sqlplus / as sysdba).

### User, session and server process

- User process runs on the client; server process runs in the database server.
- The connection is the path; the session is the logged-in state on it.
- One connection can carry several sessions.

### tnsnames.ora entry

*Client side file in TNS_ADMIN; DEVDB lab example*

```bash
DEVDB =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = oraclelab1.localdomain.com)(PORT = 1521))
  (CONNECT_DATA =
   (SERVER = DEDICATED)
   (SERVICE_NAME = DEVDB)
  )
 )
```

> **Lab result:** Example on server oraclelab1 for DEVDB.

> **Note:** Host, port, protocol and service name are the four facts a client needs.

### listener.ora entry

*Server side file in TNS_ADMIN*

```bash
LISTENER =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = oraclelab1.localdomain.com)(PORT = 1521))
 )
ADR_BASE_LISTENER = /u01/app/oracle
```

> **Lab result:** Example. An documentation also shows an IPC EXTPROC1 address.

> **Note:** 0/dbhome_1/network/admin.

### Network files and tools

| Item | Where | Meaning |
|---|---|---|
| tnsnames.ora | Client | Alias to address and service name |
| listener.ora | Server | Listening endpoints of the listener |
| sqlnet.ora | Client and server | Naming methods, timeouts, encryption |
| TNS_ADMIN | Environment variable | Directory that holds the network files |
| netmgr, netca, OEM | GUI tools | Create the files; or edit them by hand |

### Listener status: up and down

*As oracle on oraclelab1; sample output*

```bash
$ lsnrctl status LISTENER
Alias           LISTENER
Version          TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Uptime          37 days 23 hr. 29 min. 43 sec
Service "DEVDB" has 1 instance(s).
 Instance "DEVDB", status READY, has 1 handler(s) for this service...
TNS-12541: TNS:no listener
TNS-12560: TNS:protocol adapter error
 Linux Error: 111: Connection refused
```

> **Note:** First run showed the listener up with services DEVDB and DEVDBXDB; a later run after a stop returned TNS-12541.

> **Tip:** READY means the instance registered with the listener.

### Dedicated versus shared server

|   | Dedicated | Shared |
|---|---|---|
| Process model | One server process per session | Dispatchers feed a pool of shared servers |
| Connect descriptor | SERVER = DEDICATED | SERVER = SHARED |
| Default | Yes | Needs DISPATCHERS and SHARED_SERVERS parameters |
| Good for | Most databases, batch, DBA sessions | Many short idle sessions |
| Check | select sid, server from v$session; | Same query shows DEDICATED, SHARED or NONE |

> **Important:** Oracle says dedicated is the default; shared server is an option you configure.

### Listener spawns a dedicated server

- Step 1: the client asks the listener for a connection.
- Step 2: the listener forks a dedicated server process.
- Step 3: the client then talks directly to the dedicated server.

### Shared server: dispatcher path

- The listener tells the client which dispatcher to use.
- The client talks to the dispatcher, not to the listener, from then on.

### Demo: how connections change the process count

*As oracle on the lab server*

```sql
$ ps -ef | grep ora | wc -l
$ sqlplus / as sysdba
$ ps -ef | grep ora | wc -l
SQL> select sid, serial#, server from v$session where type='USER';
```

> **Tip:** Compare the Oracle process count before and after connecting with SQL*Plus, TOAD or SQL Developer.

> **Note:** Each dedicated session adds one server process named oracle<SID> (LOCAL=YES) or (LOCAL=NO).

### Basic health queries

*SQL*Plus as sysdba; sample output for DEVDB*

```sql
SQL> select instance_name, status from v$instance;
DEVDB      OPEN
SQL> select name, open_mode from v$database;
DEVDB   READ WRITE
SQL> select banner from v$version;
SQL> select host_name, version, startup_time from v$instance;
```

> **Note:** DEVDB OPEN and READ WRITE.

> **Tip:** Instance status is about the instance; open_mode is about the database.

### Inside the instance

- **SGA:** Shared pool, buffer cache, redo log buffer, large pool, java pool, streams pool
- **PGA:** Per-process: stack space, UGA, sort and hash area, temp work
- **Background processes:** PMON group, LREG, SMON, DBWn, LGWR, CKPT, MMON, MMNL, RECO and more
- **Server processes:** Serve user sessions; use the PGA

**Equation**

- Instance = memory + processes
- Memory = SGA + PGA

### Database server architecture: overview

- Instance = SGA plus background processes (CKPT, SMON, PMON, DBWn, LGWR, RECO, ARCn).
- Database = control files, data files, online redo log files; archived redo logs are written outside.
- Follow the arrows: user process, listener, server process (with its PGA), then the SGA and the files.

### SGA components

| Component | What it holds |
|---|---|
| Database buffer cache | Copies of data blocks read from datafiles; KEEP, RECYCLE and nK pools are optional |
| Shared pool | Library cache (parsed SQL and PL/SQL), data dictionary cache, result cache |
| Redo log buffer | Redo entries waiting for LGWR |
| Large pool | RMAN, shared server and parallel execution memory |
| Java pool | Java code in the database |
| Streams pool | Streams, GoldenGate and Data Pump buffers |

> **Note:** Memory management and sizing are covered in module 03.

### Demo: look at memory parameters

*SQL*Plus as sysdba*

```sql
SQL> show parameter sga
SQL> show parameter pga
SQL> show parameter memory_target
SQL> select sum(value)/1024/1024 "TOTAL SGA (MB)" from v$sga;
SQL> select name, round(value/1024/1024) mb from v$sga;
```

> **Note:** Sum(value) of v$sga gives total SGA in MB.

> **Tip:** Sga_target and pga_aggregate_target are common settings; memory_target gives automatic memory management.

### Mandatory background processes in 19c

| Process | Purpose |
|---|---|
| PMON group (PMON, CLMN, CLnn) | Detect failed processes and clean up their resources |
| PMAN | Oversees shared server, pooled server and job queue processes |
| LREG | Registers the instance and dispatchers with the listener (PMON did this before 12c) |
| SMON | Instance recovery at startup, temp segment clean up, extent coalescing in dictionary-managed tablespaces |
| DBWn | Writes modified buffers to datafiles |
| LGWR | Writes the redo log buffer to the online redo log |
| CKPT | Updates control file and datafile headers with checkpoint information, signals DBWn |
| MMON and MMNL | AWR snapshots and metrics |
| RECO | Resolves failed distributed transactions |

> **Important:** More processes are mandatory than the five commonly listed. MMAN, DIAG, VKTM, DBRM and PSP0 are also on the mandatory list in the Reference.

### Optional background processes

| Process | Purpose |
|---|---|
| ARCn | Archives online redo logs when ARCHIVELOG mode is on |
| CJQ0 and Jnnn | Job queue coordinator and slaves for DBMS_SCHEDULER jobs |
| FBDA | Flashback Data Archive |
| SMCO | Space management coordinator |
| ASMB, RBAL | Present when the database uses ASM storage |
| I/O slaves and PX servers | Slave processes for I/O and parallel execution |

> **Note:** In Grid Infrastructure environments extra daemons exist too: ohasd, ocssd, orarootagent, oraagent, cssdagent, diskmon.

### When do DBWn, LGWR and CKPT act?

**DBWn writes when**

- A checkpoint occurs
- No free buffers remain
- A tablespace goes offline, read only or is dropped

**LGWR writes when**

- A user commits
- A log switch occurs
- Three seconds have passed
- The buffer is one-third full or holds 1 MB
- Before DBWn writes

**CKPT**

- Updates control file and datafile headers
- Signals DBWn to write
- Records the checkpoint position for recovery

### Demo: see the background processes

*As oracle on the lab server*

```sql
$ ps -ef | grep ora
$ ps -ef | grep DEVDB
ora_pmon_DEVDB ora_clmn_DEVDB ora_lreg_DEVDB ora_smon_DEVDB
ora_dbw0_DEVDB ora_lgwr_DEVDB ora_ckpt_DEVDB ora_mmon_DEVDB ora_reco_DEVDB
SQL> select name, description from v$bgprocess where paddr <> '00' order by name;
SQL> select name, value from v$parameter where name = 'processes';
```

> **Note:** Illustrative: process names shown are the usual 19c names; your list also depends on options.

> **Note:** Ora_ prefix plus the process name plus the SID.

### Files that make up a database

| File | Purpose | Mandatory |
|---|---|---|
| Control file | Database structure, SCN, backup records | Yes |
| Datafiles | User and system data (SYSTEM, SYSAUX, UNDO, USERS) | Yes |
| Online redo log files | Record every change for recovery | Yes |
| Temp files | Sort and temporary work | Practically yes |
| Archived redo logs | Copies of filled redo logs | Only in ARCHIVELOG mode |
| Parameter file (spfile, pfile) | Startup parameters | Needed to start |
| Password file | SYSDBA and similar remote logins | Optional |
| Alert log and trace files | Messages and diagnostics | Created automatically |
| Backup files | RMAN or user backups | Strongly advised |

> **Note:** Which files are mandatory? Control file, datafiles and redo logs; archive logs are not mandatory.

### Demo: list the files

*SQL*Plus as sysdba and OS shell*

```sql
SQL> select name from v$controlfile;
SQL> select file_id, file_name, tablespace_name, bytes/1024/1024 mb from dba_data_files;
SQL> select member from v$logfile;
SQL> select name from v$tempfile;
SQL> select name, value from v$parameter where name = 'spfile';
$ ls -ltr /u01/app/oracle/oradata/DEVDB
```

> **Tip:** Check datafiles with dba_data_files and ls -ltr on the datafile directory.

> **Tip:** V$ views read the control file; dba_ views read the data dictionary.

### Logical and physical structures

- **Database:** The whole set of files
- **Tablespace (logical) maps to datafiles (physical):** A tablespace has one or more datafiles; a bigfile tablespace has one datafile up to 128 TB with 32K blocks
- **Segment, extent, data block:** Segments hold extents; extents hold contiguous blocks; the block is the smallest unit
- **Storage system:** File system, ASM, raw, NFS, SAN, NAS, Exadata

**Remember**

- Segments live in a tablespace
- Extents are made of data blocks
- Data blocks map to disk blocks

### Mandatory tablespaces

| Tablespace | Holds | Note |
|---|---|---|
| SYSTEM | Data dictionary and core functionality | Must be online; do not keep application data here |
| SYSAUX | Auxiliary components such as the EM repository and AWR | Must be online |
| UNDO | Undo data for read consistency and rollback | Needed in automatic undo management |
| TEMP | Temporary segments | Tempfiles, not datafiles |
| USERS | Default for application data in the lab | Optional |

> **Note:** SYSTEM and SYSAUX are created with the database and cannot be taken offline.

### Release numbers and patch numbers

| Release | Format | Example |
|---|---|---|
| 11g | 11.2.0.4 plus date stamp | 11.2.0.4.201014 is October 2020 |
| 12c | 12.2.0.1 plus date stamp | 12.2.0.1.201014 is October 2020 |
| 19c | 19.<RU>.0.0.<date> | 19.9.0.0.201014 is October 2020; 19.8 July; 19.7 April; 19.6 January |

### Installation types

| Type | Software | Database creation |
|---|---|---|
| Standalone on file system | Install the database home with OUI or silent | DBCA or silent DBCA |
| Standalone with ASM | Install the grid home first, then the database home | DBCA using ASM disk groups |
| RAC | Install the grid home on all nodes, then the database home | DBCA on the cluster |

> **Note:** Installation details are in module 02.

### Startup and shutdown overview

| Stage | What opens | Needs |
|---|---|---|
| SHUTDOWN | Nothing | - |
| NOMOUNT | Instance started (SGA and processes) | Parameter file (spfile or pfile) |
| MOUNT | Control file opened | Control file |
| OPEN | All datafiles and redo logs opened | Datafiles and redo log files |

> **Note:** Shutdown modes: abort, immediate, transactional, normal. Module 05 covers this in depth.

### Basic health checks (1): processes and listener

*OS shell on the database server*

```bash
$ ps -ef | grep smon
$ ps -ef | grep pmon
$ ps -ef | grep listener
$ lsnrctl status
$ lsnrctl status LISTENER_NAME
$ tnsping DEVDB
$ sqlplus mallik/<password>@DEVDB
```

> **Tip:** Check smon and pmon, then the listener, then a service connection.

> **Tip:** Bin; crsctl check crs; crsctl stat res -t.

### Basic health checks (2): space and instance

*OS shell and SQL*Plus*

```sql
$ df -h
$ asmcmd lsdg
SQL> select instance_name, status from v$instance;
SQL> select name, open_mode from v$database;
SQL> select max(sequence#) from v$archived_log;
SQL> select instance_name, status, to_char(startup_time,'DD-MON-YY HH24:MI') startup from v$instance;
```

> **Tip:** Check /u01, /oradata, /oraarch and /oraredo for free space.

> **Note:** ASM: set the environment to +ASM (standalone) or +ASM1, +ASM2 (RAC node), then run asmcmd lsdg to check +DATA and +RECO.

### Basic health checks (3): objects and components

*SQL*Plus as sysdba*

```sql
SQL> select owner, object_name, object_type from dba_objects where status='INVALID';
SQL> select comp_name, version, status from dba_registry;
SQL> select owner, index_name, status from dba_indexes where status = 'UNUSABLE';
SQL> select count(*) from dba_data_files;
SQL> show parameter dump
```

> **Tip:** Check invalid objects, registry component status and unusable indexes.

> **Tip:** Then open the alert log (adrci) and look for ORA- errors.

### Basic health checks (4): backup and DR

*OS shell and SQL*Plus*

```sql
$ adrci
ADRCI> show alert -tail 50
RMAN> list backup summary;
SQL> select max(sequence#) from v$log;
SQL> select max(sequence#) from v$archived_log;
SQL> select * from v$archive_gap;
SQL> select sequence#, applied, status from v$archived_log order by 1;
```

> **Tip:** Check RMAN level 0 and level 1 success; on a standby, compare sequence numbers and gaps.

> **Note:** A failed backup needs the RMAN log, not just a rerun.

### Scenario: nobody can connect

- **Report:** Users report ORA-12541 no listener.
- **DBA:** Is the database up? Check pmon and v$instance first.
- **Report:** Instance is OPEN. lsnrctl says TNS-12541.
- **DBA:** Start the listener: lsnrctl start. Then verify services show READY.

### Scenario: wrong database

- **Report:** My query shows no data. Am I on DEV or PROD?
- **DBA:** Check select name from v$database; and select host_name from v$instance;
- **Report:** It is PROD.
- **DBA:** Stop. Confirm with the change owner before you run anything else.

### Best practices

**Identify**

- Always check ORACLE_SID, host and database name before any change
- Show the SID in the shell prompt

**Monitor**

- Run a daily health check and keep results
- Alert on listener, instance, space and backup status

**Document**

- Record homes, ports, DBIDs and file locations
- Keep a diagram of tiers and hosts

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### ARCH-01: Check instance, database and listener

*15 minutes, Beginner. Run as `oracle`.*

**Goal:** Check the three layers that must be healthy.

**You need:** Lab server with DEVDB

**Step 1: Instance and database** (as `oracle`, SQL*Plus)

```sql
sqlplus / as sysdba
select instance_name, status from v$instance;
select name, open_mode from v$database;
```

Sample output (your names and numbers will differ):

```text
DEVDB  OPEN
DEVDB  READ WRITE
```

**Step 2: Listener** (as `oracle`, OS shell)

```bash
lsnrctl status LISTENER
```

Sample output (your names and numbers will differ):

```text
Alias LISTENER
Service "DEVDB" has 1 instance(s).
Instance "DEVDB", status READY
```

**Predict:** If the listener is down, can you still connect on the server with sqlplus / as sysdba?

<details><summary>Answer</summary>

Yes. A local bequeath connection does not use the listener.

</details>

**Knowledge check:** Tick the true statements.

<details><summary>Answer</summary>

True: 2 and 3.

</details>

### ARCH-02: Count processes before and after a connection

*15 minutes, Beginner. Run as `oracle`.*

**Goal:** See that every dedicated session adds a server process.

**You need:** Lab server

**Step 1: Before** (as `oracle`, OS shell)

```bash
ps -ef | grep ora | wc -l
```

**Step 2: Connect** (as `oracle`, second terminal)

```bash
sqlplus / as sysdba
```

**Step 3: After** (as `oracle`, first terminal)

```bash
ps -ef | grep ora | wc -l
ps -ef | grep 'oracleDEVDB'
```

Illustrative output (your names and numbers will differ):

```text
oracle ... oracleDEVDB (LOCAL=YES)
```

**Observe:** How many processes were added and why?

<details><summary>Answer</summary>

Typically one: the dedicated server process for the new session (plus the grep itself).

</details>

### ARCH-03: Find and read the network files

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Locate TNS_ADMIN and read listener.ora and tnsnames.ora.

**You need:** Lab server

**Step 1: Find TNS_ADMIN** (as `oracle`, OS shell)

```bash
echo $TNS_ADMIN
echo $ORACLE_HOME
ls $ORACLE_HOME/network/admin
```

**Step 2: Read the files** (as `oracle`, OS shell)

```bash
cat $ORACLE_HOME/network/admin/listener.ora
cat $ORACLE_HOME/network/admin/tnsnames.ora
```

**Observe:** Which of the two files holds the SERVICE_NAME?

<details><summary>Answer</summary>

tnsnames.ora, in CONNECT_DATA. The listener.ora lists endpoints, not service aliases.

</details>

**Troubleshooting:** TNS_ADMIN is empty. Where does Oracle look?

<details><summary>Answer</summary>

In $ORACLE_HOME/network/admin, the default location.

</details>

### ARCH-04: Stop and start the listener

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** See TNS-12541 and recover from it.

**You need:** Practice listener only

> **Warning:** Only stop a listener on your practice server.
**Step 1: Stop and test** (as `oracle`, OS shell)

```bash
lsnrctl stop LISTENER
lsnrctl status LISTENER
```

Sample output (your names and numbers will differ):

```text
TNS-12541: TNS:no listener
TNS-12560: TNS:protocol adapter error
Linux Error: 111: Connection refused
```

> **Warning:** This step changes the system.
**Step 2: Start and wait for registration** (as `oracle`, OS shell)

```bash
lsnrctl start LISTENER
lsnrctl status LISTENER
```

Illustrative output (your names and numbers will differ):

```text
Service "DEVDB" has 1 instance(s).
Instance "DEVDB", status READY
```

> **Warning:** This step changes the system.
**Predict:** Right after lsnrctl start, the service may be missing. Why?

<details><summary>Answer</summary>

LREG registers the instance within about a minute; status shows UNKNOWN or no service until then.

</details>

### ARCH-05: Dedicated and shared sessions

*15 minutes, Intermediate. Run as `oracle`.*

**Goal:** Read the server type of current sessions.

**You need:** Lab server

**Step 1: Sessions** (as `oracle`, SQL*Plus)

```sql
select sid, serial#, username, server from v$session where type='USER';
```

Illustrative output (your names and numbers will differ):

```text
SID SERIAL# USERNAME SERVER
42 1234  SYS   DEDICATED
```

**Challenge:** Which parameters would you set to enable shared server?

<details><summary>Answer</summary>

DISPATCHERS and SHARED_SERVERS (then clients use SERVER=SHARED or the default of the service).

</details>

### ARCH-06: Memory overview

*15 minutes, Beginner. Run as `oracle`.*

**Goal:** Read SGA and PGA settings.

**You need:** Lab server

**Step 1: Parameters and size** (as `oracle`, SQL*Plus)

```sql
show parameter sga
show parameter pga
show parameter memory_target
select sum(value)/1024/1024 "TOTAL SGA (MB)" from v$sga;
```

**Observe:** Which of sga_target, memory_target is set to non-zero on your system?

<details><summary>Answer</summary>

Depends on how DBCA set it; automatic memory management uses memory_target, otherwise sga_target and pga_aggregate_target.

</details>

### ARCH-07: Background processes

*15 minutes, Beginner. Run as `oracle`.*

**Goal:** List the running background processes two ways.

**You need:** Lab server

**Step 1: OS view** (as `oracle`, OS shell)

```bash
ps -ef | grep DEVDB | grep ora_
```

**Step 2: Database view** (as `oracle`, SQL*Plus)

```sql
select name, description from v$bgprocess where paddr <> '00' order by name;
```

**Observe:** Find LREG, PMON, SMON, DBW0, LGWR and CKPT in both lists. Which did you not find of five?

<details><summary>Answer</summary>

LREG, CLMN, MMON, MMNL and RECO are examples; they are mandatory in 19c too.

</details>

### ARCH-08: Files of the database

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** List every file type of the practice database.

**You need:** Lab server

**Step 1: Query** (as `oracle`, SQL*Plus)

```sql
select name from v$controlfile;
select file_name, tablespace_name from dba_data_files;
select member from v$logfile;
select name from v$tempfile;
```

**Step 2: OS view** (as `oracle`, OS shell)

```bash
ls -ltr /u01/app/oracle/oradata/DEVDB
```

**Knowledge check:** Tick the mandatory files.

<details><summary>Answer</summary>

Control file, datafiles and online redo logs. Archive logs only in ARCHIVELOG mode.

</details>

### ARCH-09: Logical structures

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Connect tablespace, segment, extent and block.

**You need:** Lab database with HR or SCOTT

**Step 1: Tablespaces** (as `oracle`, SQL*Plus)

```sql
select tablespace_name, block_size, status from dba_tablespaces;
```

**Step 2: Segments and extents** (as `oracle`, SQL*Plus)

```sql
select segment_name, segment_type, bytes/1024 kb, extents from dba_segments where owner='HR' and rownum<=5;
select extent_id, blocks from dba_extents where owner='HR' and segment_name='EMPLOYEES';
```

**Observe:** What is the block size and how many blocks does one extent contain?

<details><summary>Answer</summary>

Block size is usually 8 KB. Blocks per extent is the value in dba_extents.

</details>

### ARCH-10: Daily health check

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Run the health-check routine and note the results.

**You need:** Lab server

**Step 1: Run the checks** (as `oracle`, OS and SQL*Plus)

```sql
ps -ef | grep smon
lsnrctl status
df -h
select instance_name, status from v$instance;
select owner, object_name from dba_objects where status='INVALID';
select comp_name, status from dba_registry;
```

**Your turn:** Put the checks into a shell script that prints OK or FAIL per check.

<details><summary>Answer</summary>

Use grep on the command output and print a line per check; exit non-zero on any FAIL.

</details>

### ARCH-11: Versions and patches

*15 minutes, Beginner. Run as `oracle`.*

**Goal:** Read your release and patch level.

**You need:** Lab server

**Step 1: Query** (as `oracle`, SQL*Plus and OS)

```sql
select banner_full from v$version;
$ORACLE_HOME/OPatch/opatch lspatches
```

**Predict:** What release update number does 19.9.0.0.201014 represent?

<details><summary>Answer</summary>

Release Update 19.9 from October 2020.

</details>

### ARCH-12: Names: instance, database and service

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Tell the different names apart.

**You need:** Lab server

**Step 1: Query** (as `oracle`, SQL*Plus)

```sql
select instance_name from v$instance;
select name, db_unique_name from v$database;
show parameter service_names
select name from v$services;
```

**Observe:** In a RAC database with two instances, what would be the same and what different?

<details><summary>Answer</summary>

The database name is the same; instance names differ (DEVDB1, DEVDB2).

</details>

### ARCH-13: Connectivity troubleshooting clinic

*20 minutes, Advanced. Run as `oracle`.*

**Goal:** Pick the first action for common connection errors.

**You need:** The slides

**Troubleshooting:** Case 1: TNS-12541 no listener. First action?

<details><summary>Answer</summary>

Check the instance is up, then start the listener with lsnrctl start.

</details>

**Troubleshooting:** Case 2: ORA-12154 could not resolve the connect identifier. First action?

<details><summary>Answer</summary>

Check tnsnames.ora alias spelling and TNS_ADMIN, or use tnsping.

</details>

**Troubleshooting:** Case 3: ORA-12514 listener does not know the service. First action?

<details><summary>Answer</summary>

Check lsnrctl status for the service, instance registration (LREG) and the SERVICE_NAME used.

</details>

**Knowledge check:** Tick the best first step with any connection problem.

<details><summary>Answer</summary>

tnsping the alias first.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Instance status | `select instance_name, status from v$instance;` |
| Database mode | `select name, open_mode from v$database;` |
| Version | `select banner_full from v$version;` |
| Listener | `lsnrctl status; lsnrctl start\|stop` |
| Resolve alias | `tnsping DEVDB` |
| Processes | `ps -ef \| grep ora_` |
| Sessions | `select sid, server from v$session;` |
| Files | `v$controlfile, dba_data_files, v$logfile, v$tempfile` |
| Memory | `show parameter sga\|pga\|memory_target` |
| Patches | `opatch lspatches` |
| Network files | `$ORACLE_HOME/network/admin (TNS_ADMIN)` |

## Errors you may meet

| Error | First action |
|---|---|
| TNS-12541 | No listener: start it with lsnrctl start |
| ORA-12154 | Alias not resolved: check tnsnames.ora and TNS_ADMIN |
| ORA-12514 | Service not registered: check lsnrctl status and LREG |
| ORA-12505 | SID not known to the listener: check service or SID name |
| ORA-01034 | Oracle not available: instance not started, check ORACLE_SID |

## Check your understanding

**RAC and tiers**

1. How many RAC nodes can one cluster have?
   <details><summary>Answer</summary>

   Oracle 19c supports up to 100 nodes; the old 8-node idea is out of date (confirm in the RAC Administration guide)

   </details>
2. Name the three tiers
   <details><summary>Answer</summary>

   Presentation, business logic, data

   </details>
3. Which tier does the DBA own?
   <details><summary>Answer</summary>

   Data tier

   </details>
4. Is a database server mandatory in tier 2?
   <details><summary>Answer</summary>

   No; middleware is the app and web server

   </details>
5. Which architectures exist in industry?
   <details><summary>Answer</summary>

   One, two, three and n-tier

   </details>

**memory and processes**

1. Which region holds shared SQL and the library cache?
   <details><summary>Answer</summary>

   Shared pool

   </details>
2. What does PMON do?
   <details><summary>Answer</summary>

   Process cleanup and recovery after a process failure

   </details>
3. What writes the redo buffer to the redo log?
   <details><summary>Answer</summary>

   LGWR

   </details>
4. What does this course calls mandatory processes?
   <details><summary>Answer</summary>

   SMON, PMON, CKPT, DBWR, LGWR

   </details>
5. Which memory holds the stack space of one session?
   <details><summary>Answer</summary>

   PGA

   </details>

**structures**

1. What determines the size of the database?
   <details><summary>Answer</summary>

   The datafiles (sum of file sizes)

   </details>
2. What is the smallest unit of Oracle storage?
   <details><summary>Answer</summary>

   Data block

   </details>
3. Which structure is a collection of extents?
   <details><summary>Answer</summary>

   Segment

   </details>
4. Can a bigfile tablespace have two datafiles?
   <details><summary>Answer</summary>

   No, only one (up to 128 TB)

   </details>
5. Which files are mandatory?
   <details><summary>Answer</summary>

   Control files, datafiles, redo logs

   </details>

**connectivity**

1. Which file is on the server: tnsnames.ora or listener.ora?
   <details><summary>Answer</summary>

   listener.ora

   </details>
2. What does TNS_ADMIN point to?
   <details><summary>Answer</summary>

   Directory with network files

   </details>
3. Can a database have more than one listener?
   <details><summary>Answer</summary>

   Yes

   </details>
4. Can a client use more than one tnsnames.ora?
   <details><summary>Answer</summary>

   Yes, via TNS_ADMIN or different paths

   </details>
5. What does TNS-12541 mean?
   <details><summary>Answer</summary>

   No listener running

   </details>

### Key takeaways

- Instance = memory + processes
- Database = files
- Standalone, Restart, One Node, RAC
- Dedicated is the default
- More mandatory processes than five
- Check instance, database and listener first

## References

**Oracle documentation**

- Database Concepts 19c: process architecture
- Database Reference: physical database limits
- Net Services Administrator's Guide

**My Oracle Support**

- Release Schedule of Current Database Releases (Doc ID 742060.1)
- Release Update Introduction and FAQ (Doc ID 2285040.1)
