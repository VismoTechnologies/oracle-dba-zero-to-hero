# Module 14: Data Guard and Standby Databases

> Architecture, redo transport and apply, building a physical standby, switchover, failover and day-2 operations

## What you will learn

**Understand**

- Primary, standby and redo flow
- Physical, logical and snapshot standby
- Protection modes and transport modes

**Build**

- Prepare the primary and the standby host
- RMAN duplicate from active database
- Start redo apply and verify

**Operate**

- Switchover and failover
- Out-of-sync and FRA-full recovery
- Snapshot standby and Active Data Guard

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. SWITCHOVER ... VERIFY and RECOVER FROM SERVICE are 12c and later. Real-time apply is the default with standby redo logs; USING CURRENT LOGFILE is deprecated. Active Data Guard is licensed separately.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Without Data Guard versus with Data Guard

1. **Without:** LGWR writes online redo; ARCn archives to LOG_ARCHIVE_DEST_1
2. **With: transport:** LGWR (LNSn) or ARCn also sends redo to the standby: LOG_ARCHIVE_DEST_2
3. **Standby receives:** RFS writes redo into standby redo logs or archived logs
4. **Standby applies:** MRP (physical) or LSP (logical) applies the changes

### Data Guard architecture

- **Primary database:** READ WRITE; generates redo
- **Redo transport services:** ARCn or LGWR with LNSn; SYNC or ASYNC; AFFIRM or NOAFFIRM
- **Redo receive on standby:** RFS process; standby redo logs
- **Apply services:** MRP applies redo (Redo Apply); LSP applies SQL (SQL Apply)
- **Role management:** Switchover, failover, optionally with the broker

**Lab**

- Primary: oracledb, ORCL
- Standby: oraclesb, ORCLSB
- Both 19c, port 1522
- db_name ORCL for both; db_unique_name differs

### Three standby types

|   | Physical (default) | Snapshot | Logical |
|---|---|---|---|
| Open mode | MOUNT (or READ ONLY with Active Data Guard) | READ WRITE | OPEN, read write |
| Redo | Applied (Redo Apply) | Received but not applied | Converted to SQL and applied (SQL Apply) |
| In sync with primary | Yes | No while in snapshot mode | Not identical: can hold extra objects and data |
| Switchover | Yes | No (convert back first) | Yes in the Oracle docs |
| Failover | Yes, minimal or no data loss | Yes, with data loss | Possible |
| Typical use | DR and drills | Testing against real data | Rarely used; reporting with differences |

> **Warning:** Said logical standby cannot switch over.

### Conversions between types

- **Physical to snapshot and back:** ALTER DATABASE CONVERT TO SNAPSHOT STANDBY; ... CONVERT TO PHYSICAL STANDBY;
- **Physical to logical:** Possible (DBMS_LOGSTDBY.BUILD); steps in the docs
- **Logical to physical:** Not possible; rebuild the physical standby
- **Snapshot to logical:** Convert back to physical first

****

- Physical Standby is the default
- PS to SS and back is routine
- PS to LS is one way

### Three protection modes

| Mode | Transport | If the standby is lost | Data loss |
|---|---|---|---|
| Maximum Performance (default) | ASYNC | Primary keeps going | Possible, small |
| Maximum Availability | SYNC with AFFIRM | Primary waits up to NET_TIMEOUT, then continues as in Maximum Performance until the standby catches up | None while synchronized |
| Maximum Protection | SYNC with AFFIRM | Primary shuts down so no data is lost | None |

> **Warning:** Corrections to).

### Redo transport options

| Option | Meaning |
|---|---|
| ARCn | Copies completed archived logs to the standby |
| LGWR ASYNC | Redo written to local disk; LNSn reads and sends it without waiting |
| LGWR SYNC | Redo goes to the standby before commit returns |
| AFFIRM / NOAFFIRM | Wait for the standby to confirm the write to disk, or not |
| Real-time apply | Standby applies redo from standby redo logs as it arrives |

### Prepare the primary

| Step | Check or action |
|---|---|
| 1 | ARCHIVELOG mode: archive log list |
| 2 | Force logging: select force_logging, log_mode from v$database; alter database force logging; |
| 3 | Listener and tnsnames on the primary; both aliases ORCL and ORCLSB |
| 4 | Listener and tnsnames on the standby; static entry for ORCLSB with GLOBAL_DBNAME (the standby is not open) |
| 5 | Copy the password file from the primary to the standby (remote SYSDBA, redo transport) |

> **Note:** Listener port 1522 on both hosts in the lab.

### Standby listener with a static entry (observed)

*listener.ora on oraclesb*

```bash
LISTENER_ORCLSB =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = oraclesb.localdomain.com)(PORT = 1522)))

SID_LIST_LISTENER_ORCLSB =
 (SID_LIST =
  (SID_DESC =
   (GLOBAL_DBNAME = ORCLSB)
   (ORACLE_HOME = /u01/app/oracle/product/19.0.0.0/dbhome_1)
   (SID_NAME = ORCLSB)))
```

> **Note:** The static SID_LIST lets RMAN connect to the instance while it is only in NOMOUNT (module 07).

> **Tip:** A dynamic listener entry would not exist before the standby has registered.

> **Note:** Ora on both sides lists ORCL and ORCLSB with the same port.

### Start the standby instance in NOMOUNT

*On oraclesb*

```sql
$ cat $ORACLE_HOME/dbs/initORCLSB.ora
db_name=ORCL
db_unique_name=ORCLSB
$ . oraenv    # ORCLSB
$ sqlplus / as sysdba
SQL> startup nomount pfile='$ORACLE_HOME/dbs/initORCLSB.ora';
```

> **Note:** A two-line pfile is enough; RMAN duplicate creates the real spfile.

> **Warning:** Db_name must equal the primary's; db_unique_name must differ.

> **Tip:** Create the adump and data directories on the standby host first.

### Parameters on the primary

*steps 7a to 7e*

```sql
SQL> alter system set log_archive_config='dg_config=(ORCL,ORCLSB)' scope=both;
SQL> alter system set log_archive_dest_1='location=USE_DB_RECOVERY_FILE_DEST' scope=both;
SQL> alter system set log_archive_dest_2='service=ORCLSB valid_for=(online_logfiles,primary_role) db_unique_name=ORCLSB' scope=both;
SQL> alter system set fal_server='ORCLSB' scope=both;
SQL> alter system set fal_client='ORCL' scope=both;
SQL> alter system set standby_file_management='AUTO' scope=both;
```

> **Note:** Maximum Performance form of log_archive_dest_2; add sync affirm for Availability or Protection.

> **Tip:** FAL (fetch archive log) lets the standby request a missed archived log.

> **Warning:** Standby_file_management=AUTO makes new datafiles on the primary appear on the standby automatically.

### log_archive_dest_2 variants

| Mode | Attributes |
|---|---|
| Maximum Performance | service=ORCLSB valid_for=(online_logfiles,primary_role) db_unique_name=ORCLSB |
| Max Availability | service=ORCLSB sync noaffirm timeout=120 valid_for=... (example) |
| Max Protection / Availability with AFFIRM | service=ORCLSB sync affirm valid_for=... db_unique_name=ORCLSB |
| State | log_archive_dest_state_2 = ENABLE \| DEFER |

> **Warning:** The example 'sync noaffirm timeout=120' is illustrative. In 19c use NET_TIMEOUT (not timeout) and set the protection mode with ALTER DATABASE SET STANDBY DATABASE TO MAXIMIZE AVAILABILITY | PROTECTION | PERFORMANCE.

### RMAN duplicate for standby (observed)

*Run from the primary host (the lab step 8)*

```bash
$ rman target sys/<password>@ORCL
RMAN> connect auxiliary sys/<password>@ORCLSB
RMAN> run {
 allocate channel p1 type disk;
 allocate channel p2 type disk;
 allocate auxiliary channel s1 type disk;
 allocate auxiliary channel s2 type disk;
 duplicate target database for standby from active database
  spfile parameter_value_convert 'ORCL','ORCLSB'
  set db_name='ORCL'
  set db_unique_name='ORCLSB'
  set db_file_name_convert '/u01/app/oracle/oradata/ORCL/datafile','/u01/app/oracle/oradata/ORCLSB/datafile'
  set log_file_name_convert '/u01/app/oracle/oradata/ORCL/onlinelog','/u01/app/oracle/oradata/ORCLSB/onlinelog',
   '/u01/app/oracle/fast_recovery_area/ORCL/onlinelog','/u01/app/oracle/fast_recovery_area/ORCLSB/onlinelog';
}
```

> **Note:** On the lab. This resolves the 'duplicate options to confirm' item from module 11.

> **Note:** FROM ACTIVE DATABASE copies over the network, no backup needed; SPFILE creates the standby spfile with the SET values.

> **Warning:** Add NOFILENAMECHECK when paths are identical (different hosts). Avoid passwords on the command line in shared shells.

### DUPLICATE ... FOR STANDBY options

| Option | Meaning |
|---|---|
| FOR STANDBY | Creates a standby control file and does not rename the database (db_name stays ORCL) |
| FROM ACTIVE DATABASE | Copy straight from the running primary (needs network and the password file); alternative is from backup |
| SPFILE ... SET ... | Create the standby spfile and override parameters |
| PARAMETER_VALUE_CONVERT | Search and replace inside parameter values (paths and names) |
| DB_FILE_NAME_CONVERT / LOG_FILE_NAME_CONVERT | Map datafile and online log paths |
| DORECOVER | Recover after the copy using available archived logs (default for non-standby is to recover) |
| NOFILENAMECHECK | Allow identical file names on a different host |
| USING COMPRESSED BACKUPSET, SECTION SIZE | Network and speed options in 12c and later |

> **Deep dive:** The first five were observed in the lab; DORECOVER, NOFILENAMECHECK and compression are added.

### Start redo shipping and apply

1. **Enable shipping on the primary:** alter system set log_archive_dest_state_2=enable scope=both;
2. **Start MRP on the standby:** alter database recover managed standby database disconnect from session;
3. **Force a switch:** alter system switch logfile; (on the primary)
4. **Check:** select sequence#, applied from v$archived_log order by 1;

> **Note:** Step 9. DEFER stops shipping; ENABLE starts it. 'recover managed standby database cancel' stops apply.

### Verify the standby

*On the standby*

```sql
SQL> select name, open_mode, database_role, protection_mode from v$database;
ORCLSB MOUNTED PHYSICAL STANDBY MAXIMUM PERFORMANCE
SQL> select sequence#, first_time, next_time, applied from v$archived_log where sequence# >= 21054;
SQL> select process, status, thread#, sequence# from v$managed_standby;
SQL> select name, value, time_computed from v$dataguard_stats where name in ('transport lag','apply lag');
```

> **Tip:** APPLIED = YES for each shipped log means the standby is in sync.

> **Note:** V$dataguard_stats and v$managed_standby added.

### Standby redo logs and real-time apply

*Source: the Data Guard docs; named in the lab title*

```sql
on the primary and the standby: one more group than online groups, same size
SQL> alter database add standby logfile thread 1 group 11 size 200m;
SQL> select group#, thread#, bytes/1024/1024 mb, status from v$standby_log;
on the standby with SRLs: real-time apply is the default for managed recovery
SQL> alter database recover managed standby database disconnect from session;
```

> **Note:** Standby redo logs let the standby write redo as it arrives (needed for SYNC and real-time apply).

> **Warning:** This course uses only archived-log shipping; SRLs were introduced through the topic title and notes without output.

> **Tip:** 'USING CURRENT LOGFILE' is deprecated: real-time apply is the default with SRLs.

### Switchover (planned role change)

1. **Check:** primary: select switchover_status from v$database; (TO STANDBY or SESSIONS ACTIVE)
2. **Verify (12c and later):** alter database switchover to ORCLSB verify;
3. **Convert primary:** alter database commit to switchover to standby;
4. **Start old primary as standby:** startup mount; alter database recover managed standby database disconnect from session;
5. **Convert standby:** standby: alter database commit to switchover to primary; alter database open;

> **Note:** Order: switch log, check status, VERIFY, commit to standby, then on ORCLSB commit to primary and open; set log_archive_dest_state_2 on the new primary.

### Switchover commands (observed)

*ORCL (primary) and ORCLSB (standby)*

```sql
primary
SQL> alter system switch logfile;
SQL> select switchover_status from v$database;
SQL> alter database switchover to ORCLSB verify;
SQL> alter database commit to switchover to standby;
SQL> startup mount;
old standby (new primary)
SQL> alter database recover managed standby database cancel;
SQL> alter database commit to switchover to primary;
SQL> alter database open;
SQL> alter system set log_archive_dest_state_2=enable scope=both sid='*';
```

> **Note:** After the switchover the old primary restarted in MOUNT as standby and archive sequences continued (21185, 21187, 21194 and so on).

> **Warning:** Typo seen in the lab: 'alter system swicth logfile' fails with a syntax error.

> **Tip:** The new standby needs log_archive_dest_2 pointing to the new standby and FAL values reversed; set them before the drill.

### Switchover versus failover

| Switchover | Failover |
|---|---|
| Planned; both databases healthy | Unplanned; primary lost |
| No data loss | Data loss possible (minimal in Maximum Availability or Protection: none) |
| Roles swap and can swap back | Old primary must be reinstated (flashback or rebuild) |
| Used for DR drills and maintenance | Standby becomes the new primary |

### Failover (observed outline)

1. **Stop apply:** alter database recover managed standby database cancel;
2. **Finish apply:** alter database recover managed standby database finish; (applies all received redo)
3. **Activate:** alter database activate standby database;
4. **Restart and check:** shutdown immediate; startup; select database_role from v$database;

> **Note:** The standby DEVDB ended as PRIMARY, READ WRITE. the lab focused on switchover; this failover output is from the later batch.

### After a failover

| Task | Action |
|---|---|
| Repoint applications | Update tnsnames or services to the new primary |
| Reinstate the old primary | FLASHBACK DATABASE to the SCN before failover then convert to standby (needs flashback on); otherwise rebuild with duplicate |
| Reset the transport | log_archive_dest_2 on the new primary, FAL, start apply on the new standby |
| Backups | Take a new backup after the role change; keep the RMAN configuration in sync |

### Day-2 problem: standby out of sync

| Case | Action |
|---|---|
| Archived logs not shipped | Network, password file, service name, tnsnames, listener on the standby. Toggle log_archive_dest_state_2 DEFER then ENABLE |
| Shipped but not applied | MRP down: restart managed recovery; check standby disk and alert log |
| A few logs missing | Restart shipping or MRP; copy the logs manually and register them |
| Many logs missing (for example 10000) | RMAN backup of the archived logs, copy and restore them on the standby |
| Logs gone from the primary | Roll forward: incremental backup from the primary (MOS 836986.1) or the 12c method recover standby database from service (MOS 1987763.1) |

> **Note:** 'DR goes out of sync' and the lab of the 2025 batch.

### Roll forward with RECOVER FROM SERVICE (12c and later)

*On the standby, method 2*

```bash
RMAN> connect target /
RMAN> recover managed standby database cancel;  -- SQL first to stop MRP
RMAN> recover database from service ORCL noredo using compressed backupset;
RMAN> restore standby controlfile from service ORCL;
RMAN> -- then mount, rename files if needed, and restart MRP
```

> **Note:** Replaces the manual incremental backup, copy and apply steps of the older method.

> **Warning:** Check the MOS note for the exact sequence (cancel MRP, mount, catalog files, restart MRP).

> **Tip:** Take a backup of the standby control file before replacing it.

### Day-2 problem: FRA full, database hangs

| Archive destination | Solutions in order |
|---|---|
| Inside the FRA (USE_DB_RECOVERY_FILE_DEST) | 1 Raise db_recovery_file_dest_size. 2 Crosscheck and delete expired backups, then obsolete. 3 Delete old archived logs after backup (crosscheck archivelog all; delete expired). 4 Move log_archive_dest_1 to another location |
| Outside the FRA (for example /u01/archive) | 1 Move or delete old archived logs (after backup; confirm shipped and applied). 2 Ask the storage team to enlarge the file system |
| On the standby | Same; and delete applied logs automatically (RMAN archivelog deletion policy applied on standby) |

> **Note:** (five fixes in order of risk).

### FRA clean-up commands

```sql
SQL> alter system set db_recovery_file_dest_size=20G scope=both;
RMAN> crosscheck backup;
RMAN> delete noprompt expired backup;
RMAN> delete noprompt obsolete;
RMAN> crosscheck archivelog all;
RMAN> delete noprompt expired archivelog all;
RMAN> delete archivelog all completed before 'sysdate-5';
SQL> alter system set log_archive_dest_1='location=/u01/archive' scope=both;
```

> **Warning:** Never delete archived logs that have not been shipped, applied and backed up.

> **Tip:** Set CONFIGURE ARCHIVELOG DELETION POLICY TO APPLIED ON STANDBY on the primary.

> **Note:** Module 10 covers backup deletion policies.

### Physical to snapshot standby and back

1. **Prerequisites:** Flashback enabled; recovery area available
2. **Convert:** stop MRP; alter database convert to snapshot standby;
3. **Open and use:** alter database open; run tests (READ WRITE)
4. **Convert back:** shutdown; startup mount; alter database convert to physical standby;
5. **Restart apply:** alter database recover managed standby database disconnect from session;

> **Note:** (2025 batch): database_role shows SNAPSHOT STANDBY; the standby keeps receiving redo during the test and applies it after the conversion back.

### Snapshot standby commands (observed)

*On the standby*

```sql
SQL> alter database recover managed standby database cancel;
SQL> alter database convert to snapshot standby;
SQL> alter database open;
SQL> select name, open_mode, db_unique_name, database_role from v$database;
ORCL READ WRITE ORCLSB SNAPSHOT STANDBY
SQL> shutdown immediate
SQL> startup mount
SQL> alter database convert to physical standby;
```

> **Lab result:** Output: OPEN_MODE READ WRITE with role SNAPSHOT STANDBY.

> **Warning:** Changes made during the snapshot period are discarded on the conversion back.

> **Tip:** A guaranteed restore point is created automatically.

### Active Data Guard

| Item | Detail |
|---|---|
| Meaning | Physical standby open READ ONLY while redo apply continues (read only with apply) |
| Commands | startup mount; alter database open; then alter database recover managed standby database disconnect from session; |
| Uses | Offload reports and queries, fast incremental backups, real-time query |
| Licence | Active Data Guard is a separately licensed option |

> **Note:** (2025 batch). Without apply the standby is just read only; with MRP running it is 'Read Only with Apply'.

### Logical standby (overview)

| Topic | Detail |
|---|---|
| Apply | SQL Apply: redo mined into logical change records (LCR) and applied as SQL |
| Open mode | Open read write; users can add objects and indexes outside the replicated tables |
| Create | Convert a physical standby with DBMS_LOGSTDBY.BUILD and ALTER DATABASE RECOVER TO LOGICAL STANDBY |
| Limits | Some data types and objects are not supported; check DBA_LOGSTDBY_UNSUPPORTED |
| Use | Rare; reporting with extra objects, rolling upgrade |

### Broker and monitoring (added)

| Tool | Use |
|---|---|
| Data Guard broker (dgmgrl) | Create a configuration, switchover, failover and show status from one command line |
| Fast-Start Failover | Automatic failover with an observer |
| v$dataguard_stats | Transport lag and apply lag |
| v$archive_dest_status | Per-destination status and errors |
| Alert log | Check RFS and MRP messages on both sides |

> **Deep dive:** Not covered in the lab. dg_broker_start and dgmgrl commands are in the 19c Broker guide.

### Scenario: the standby is 4 hours behind

- **Report:** v$dataguard_stats shows an apply lag of 4 hours.
- **DBA:** Is MRP running, and are the logs arriving?
- **Report:** Logs are arriving; MRP stopped after a standby disk filled up.
- **DBA:** Free the space, restart managed recovery, and watch the lag shrink. If logs were missing, check v$archive_gap.
- **Report:** What if the primary already deleted them?
- **DBA:** Then use RECOVER STANDBY DATABASE FROM SERVICE, or an incremental backup roll-forward.

### Common Data Guard errors

| Error | Cause | Action |
|---|---|---|
| ORA-16037 | Managed recovery cancelled by the user | Expected after 'cancel'; restart MRP |
| ORA-03135 connection lost contact (transport) | Network or listener problem | Check tnsping and the listener; toggle the destination |
| ORA-01109 on shutdown | Database not open (standby in MOUNT) | Normal; the instance still shuts down |
| ORA-02065 illegal option for ALTER SYSTEM | Wrong syntax or option in alter system | Check the attribute spelling (example) |
| ORA-16191 primary log shipping client not logged on | Password file or sys password mismatch | Copy the password file again |
| ORA-01507 not mounted | Standby instance not mounted for the command | Mount the standby |

### Best practices

**Design**

- Force logging and ARCHIVELOG
- Standby redo logs
- Same patch level and OS

**Operate**

- Use the broker
- Monitor lag, not just status
- Practise switchover every quarter

**Protect**

- Flashback on both
- RMAN archivelog deletion policy
- Back up the primary and the standby

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### DG-01: Primary readiness checks

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Confirm the primary is ready to feed a standby.

**You need:** Primary database ORCL

**Step 1: Checks** (as `oracle`, SQL*Plus)

```sql
archive log list
select force_logging, log_mode from v$database;
show parameter db_recovery
show parameter db_unique_name
```

**Step 2: Enable force logging if needed** (as `oracle`, SQL*Plus)

```sql
alter database force logging;
```

> **Warning:** This step changes the system.
**Predict:** Why does a standby need FORCE LOGGING?

<details><summary>Answer</summary>

NOLOGGING operations would not generate redo, so the standby would miss those changes.

</details>

**Knowledge check:** Tick the must-haves.

<details><summary>Answer</summary>

The first three.

</details>

### DG-02: Network files for both hosts

*35 minutes, Intermediate. Run as `oracle`.*

**Goal:** Configure listeners and tnsnames on primary and standby.

**You need:** Two hosts

**Step 1: Standby static listener** (as `oracle`, oraclesb)

```bash
vi $ORACLE_HOME/network/admin/listener.ora  # LISTENER_ORCLSB with SID_LIST
lsnrctl start LISTENER_ORCLSB
```

> **Warning:** This step changes the system.
**Step 2: tnsnames on both** (as `oracle`, both hosts)

```bash
vi $ORACLE_HOME/network/admin/tnsnames.ora  # ORCL and ORCLSB
tnsping ORCL
tnsping ORCLSB
```

Illustrative output (your names and numbers will differ):

```text
OK (10 msec)
```

> **Warning:** This step changes the system.
**Troubleshooting:** tnsping ORCLSB works but RMAN connect auxiliary fails with ORA-12528. Why?

<details><summary>Answer</summary>

The standby is in NOMOUNT with only a dynamic entry: use the static SID_LIST entry or start the instance first.

</details>

### DG-03: Standby instance in NOMOUNT

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Prepare the standby host for the duplicate.

**You need:** oraclesb; Password file copied

**Step 1: Files and directories** (as `oracle`, oraclesb)

```bash
scp oracledb:$ORACLE_HOME/dbs/orapwORCL $ORACLE_HOME/dbs/orapwORCLSB
mkdir -p /u01/app/oracle/oradata/ORCLSB /u01/app/oracle/admin/ORCLSB/adump
echo -e 'db_name=ORCL\ndb_unique_name=ORCLSB' > $ORACLE_HOME/dbs/initORCLSB.ora
```

> **Warning:** This step changes the system.
**Step 2: Start** (as `oracle`, oraclesb)

```sql
. oraenv  # ORCLSB
sqlplus / as sysdba
startup nomount pfile='$ORACLE_HOME/dbs/initORCLSB.ora';
```

> **Warning:** This step changes the system.
**Observe:** What does v$instance.status show?

<details><summary>Answer</summary>

STARTED.

</details>

### DG-04: Primary standby parameters

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Set log_archive_config, dest_2, FAL and file management.

**You need:** Primary

**Step 1: Set** (as `oracle`, primary)

```sql
alter system set log_archive_config='dg_config=(ORCL,ORCLSB)' scope=both;
alter system set log_archive_dest_2='service=ORCLSB valid_for=(online_logfiles,primary_role) db_unique_name=ORCLSB' scope=both;
alter system set log_archive_dest_state_2=defer scope=both;
alter system set fal_server='ORCLSB' scope=both;
alter system set fal_client='ORCL' scope=both;
alter system set standby_file_management='AUTO' scope=both;
```

> **Warning:** This step changes the system.
**Predict:** Why leave log_archive_dest_state_2 DEFERred until the duplicate finishes?

<details><summary>Answer</summary>

There is no standby yet; shipping would only produce errors.

</details>

### DG-05: Build the standby with RMAN duplicate

*90 minutes, Advanced. Run as `oracle`.*

**Goal:** Create ORCLSB from the running primary.

**You need:** DG-02 to DG-04; Disk space for a full copy

**Step 1: Connect and duplicate** (as `oracle`, primary host, RMAN)

```bash
rman target sys/<password>@ORCL auxiliary sys/<password>@ORCLSB
run { allocate channel p1 type disk; allocate auxiliary channel s1 type disk; duplicate target database for standby from active database spfile parameter_value_convert 'ORCL','ORCLSB' set db_name='ORCL' set db_unique_name='ORCLSB' set db_file_name_convert '<primary datafile dir>','<standby datafile dir>' set log_file_name_convert '<primary log dir>','<standby log dir>'; }
```

Illustrative output (your names and numbers will differ):

```text
Finished Duplicate Db
```

> **Warning:** This step changes the system.
**Observe:** Which database name appears in v$database on the standby?

<details><summary>Answer</summary>

ORCL (db_name); db_unique_name is ORCLSB.

</details>

**Troubleshooting:** Duplicate stops with RMAN-06136 or ORA-19504 file exists. First action?

<details><summary>Answer</summary>

Check the convert paths and clean the standby directories; use NOFILENAMECHECK only when paths intentionally match.

</details>

### DG-06: Start shipping and apply

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Get the standby in sync.

**You need:** DG-05 completed

**Step 1: Enable shipping and apply** (as `oracle`, primary, standby)

```sql
alter system set log_archive_dest_state_2=enable scope=both;
alter system switch logfile;
alter database recover managed standby database disconnect from session;
```

> **Warning:** This step changes the system.
**Step 2: Compare** (as `oracle`, standby)

```sql
select sequence#, first_time, next_time, applied from v$archived_log order by 1;
select name, open_mode, database_role from v$database;
```

Sample output (your names and numbers will differ):

```text
ORCLSB MOUNTED PHYSICAL STANDBY
```

**Predict:** What does APPLIED = NO mean for the newest log?

<details><summary>Answer</summary>

Received but not yet applied, or MRP is not running.

</details>

### DG-07: Protection modes

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Change the protection mode and read the effect.

**You need:** Working standby; Standby redo logs for SYNC

**Step 1: Add SRLs and set SYNC** (as `oracle`, primary and standby)

```sql
alter database add standby logfile thread 1 group 11 size 200m;
alter system set log_archive_dest_2='service=ORCLSB sync affirm net_timeout=30 valid_for=(online_logfiles,primary_role) db_unique_name=ORCLSB' scope=both;
```

> **Warning:** This step changes the system.
**Step 2: Raise the mode** (as `oracle`, primary)

```sql
alter database set standby database to maximize availability;
select protection_mode, protection_level from v$database;
```

> **Warning:** This step changes the system.
**Challenge:** Which of the three modes can stop the primary and why would you accept it?

<details><summary>Answer</summary>

Maximum Protection: zero data loss is more important than availability (with two standbys recommended).

</details>

### DG-08: Switchover and switch back

*50 minutes, Advanced. Run as `oracle`.*

**Goal:** Run the DR drill both ways.

**You need:** Synced standby

**Step 1: Primary side** (as `oracle`, ORCL)

```sql
alter system switch logfile;
select switchover_status from v$database;
alter database switchover to ORCLSB verify;
alter database commit to switchover to standby;
startup mount;
```

> **Warning:** This step changes the system.
**Step 2: Standby side** (as `oracle`, ORCLSB)

```sql
alter database recover managed standby database cancel;
select switchover_status from v$database;
alter database commit to switchover to primary;
alter database open;
```

> **Warning:** This step changes the system.
**Step 3: Start apply on the old primary** (as `oracle`, ORCL)

```sql
alter database recover managed standby database disconnect from session;
select sequence#, applied from v$archived_log order by 1;
```

> **Warning:** This step changes the system.
**Observe:** Which role does each database report now?

<details><summary>Answer</summary>

ORCLSB PRIMARY (READ WRITE), ORCL PHYSICAL STANDBY (MOUNTED).

</details>

**Challenge:** Switch back and compare the archived log sequences on both sides.

<details><summary>Answer</summary>

Sequences continue without gaps; applied=YES on the standby.

</details>

### DG-09: Failover and reinstate

*60 minutes, Advanced. Run as `oracle`.*

**Goal:** Activate the standby and rebuild the old primary.

**You need:** Flashback enabled on the primary; Practice standby only

> **Warning:** Practice environment only: failover is a one-way decision.
**Step 1: Simulate the loss** (as `oracle`, primary)

```sql
shutdown abort
```

> **Warning:** This step changes the system.
**Step 2: Activate** (as `oracle`, standby)

```sql
alter database recover managed standby database cancel;
alter database recover managed standby database finish;
alter database activate standby database;
shutdown immediate
startup
select name, open_mode, database_role from v$database;
```

Sample output (your names and numbers will differ):

```text
READ WRITE PRIMARY
```

> **Warning:** This step changes the system.
**Step 3: Reinstate the old primary** (as `oracle`, old primary)

```bash
# flashback to the SCN of failover (standby_became_primary_scn), then convert to physical standby, or rebuild with DG-05
```

> **Warning:** This step changes the system.
**Predict:** How much data can be lost in Maximum Performance?

<details><summary>Answer</summary>

Redo not yet shipped at the failure time; a small amount.

</details>

### DG-10: Out-of-sync recovery

*60 minutes, Advanced. Run as `oracle`.*

**Goal:** Fix a standby that fell behind.

**You need:** Standby; Ability to stop shipping

**Step 1: Create the gap** (as `oracle`, primary and standby)

```sql
alter system set log_archive_dest_state_2=defer scope=both;
alter system switch logfile;  # repeat a few times
alter system set log_archive_dest_state_2=enable scope=both;
```

> **Warning:** This step changes the system.
**Step 2: Detect** (as `oracle`, standby)

```sql
select * from v$archive_gap;
select sequence#, applied from v$archived_log order by 1;
```

**Step 3: Roll forward from service (12c)** (as `oracle`, standby)

```bash
# cancel MRP, then in RMAN:
recover database from service ORCL noredo using compressed backupset;
restore standby controlfile from service ORCL;
```

> **Warning:** This step changes the system.
**Troubleshooting:** The needed archived logs were deleted on the primary. Which method now?

<details><summary>Answer</summary>

Roll forward with incremental backup or recover database from service.

</details>

### DG-11: FRA full drill

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Clear a full recovery area without data loss.

**You need:** Practice database; Small FRA

**Step 1: Read the symptoms** (as `oracle`, SQL*Plus)

```sql
show parameter db_recovery_file_dest
select * from v$recovery_file_dest;
select * from v$flash_recovery_area_usage;
```

**Step 2: Fix in order** (as `oracle`, RMAN and SQL*Plus)

```sql
alter system set db_recovery_file_dest_size=20G scope=both;
crosscheck backup; delete noprompt expired backup; delete noprompt obsolete;
crosscheck archivelog all; delete noprompt expired archivelog all;
```

> **Warning:** This step changes the system.
**Predict:** Which message in the alert log shows a full FRA?

<details><summary>Answer</summary>

ORA-19809: limit exceeded for recovery files / ORA-19804.

</details>

**Troubleshooting:** Archive destination is /u01/archive and it is 100 percent full. First action?

<details><summary>Answer</summary>

Move or delete old archived logs (after backup and confirming they are applied), then have storage enlarge the mount point.

</details>

### DG-12: Snapshot standby

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Open the standby read write for testing and convert back.

**You need:** Synced standby; Flashback enabled

**Step 1: Convert** (as `oracle`, standby)

```sql
alter database recover managed standby database cancel;
alter database convert to snapshot standby;
alter database open;
select name, open_mode, database_role from v$database;
```

Sample output (your names and numbers will differ):

```text
READ WRITE SNAPSHOT STANDBY
```

> **Warning:** This step changes the system.
**Step 2: Test and return** (as `oracle`, standby)

```sql
create table dg_test (n number);
shutdown immediate
startup mount
alter database convert to physical standby;
alter database recover managed standby database disconnect from session;
```

> **Warning:** This step changes the system.
**Observe:** Does dg_test survive the conversion back?

<details><summary>Answer</summary>

No; changes made in snapshot mode are discarded.

</details>

### DG-13: Active Data Guard

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Open the standby read only with apply (licence required).

**You need:** Standby; Active Data Guard licence

**Step 1: Stop apply, open, start apply** (as `oracle`, standby)

```sql
alter database recover managed standby database cancel;
alter database open;
alter database recover managed standby database disconnect from session;
select open_mode from v$database;
```

Illustrative output (your names and numbers will differ):

```text
READ ONLY WITH APPLY
```

> **Warning:** This step changes the system.
**Knowledge check:** Tick what you can do on an Active Data Guard standby.

<details><summary>Answer</summary>

Run reports, take backups and apply redo; inserts are not allowed.

</details>

### DG-14: Data Guard troubleshooting drill

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Diagnose five faults from symptoms.

**You need:** Lab pair

**Step 1: Partner injects faults** (as `oracle`, Lab)

```bash
# examples: wrong password file, stop listener, fill the archive destination, cancel MRP, wrong service name
```

> **Warning:** This step changes the system.
**Step 2: Diagnose** (as `oracle`, both hosts)

```sql
select dest_id, status, error from v$archive_dest where dest_id=2;
select process, status, sequence# from v$managed_standby;
tail -f $ORACLE_BASE/diag/rdbms/orclsb/ORCLSB/trace/alert_ORCLSB.log
```

**Troubleshooting:** v$archive_dest shows ERROR ORA-12541 for dest 2. First action?

<details><summary>Answer</summary>

Start the standby listener, then toggle dest_state_2.

</details>

**Troubleshooting:** ORA-16191 on the primary alert log. First action?

<details><summary>Answer</summary>

Copy the primary password file to the standby again.

</details>

**Knowledge check:** Tick the first thing to check for a stalled standby.

<details><summary>Answer</summary>

Shipping and MRP.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Check primary | `archive log list; select force_logging, log_mode from v$database;` |
| Dest | `log_archive_dest_2='service=S valid_for=(online_logfiles,primary_role) db_unique_name=S'` |
| Build | `duplicate target database for standby from active database spfile ... set ...;` |
| Apply | `alter database recover managed standby database disconnect from session; ... cancel;` |
| Status | `select name, open_mode, database_role, protection_mode from v$database;` |
| Switchover | `switchover to S verify; commit to switchover to standby; ... commit to switchover to primary;` |
| Failover | `recover managed standby database finish; activate standby database;` |
| Snapshot | `convert to snapshot standby; ... convert to physical standby;` |
| Gap | `v$archive_gap; recover database from service P noredo;` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-12541 / 12528 on transport | Listener down or static entry missing on the standby |
| ORA-16191 | Password file mismatch |
| ORA-19809 / 19804 | Recovery area full |
| ORA-16037 | MRP cancelled by user (expected) |
| ORA-01153 / ORA-01109 | Standby mount state commands issued in the wrong state |
| RMAN-06136 / ORA-19504 | Duplicate file-name conflict: check convert settings |

## Check your understanding

**Data Guard**

1. Default protection mode?
   <details><summary>Answer</summary>

   Maximum Performance

   </details>
2. Which process applies redo on a physical standby?
   <details><summary>Answer</summary>

   MRP (managed recovery process)

   </details>
3. Open mode of a physical standby?
   <details><summary>Answer</summary>

   MOUNT (READ ONLY with Active Data Guard)

   </details>
4. Which RMAN clause builds the standby over the network?
   <details><summary>Answer</summary>

   duplicate target database for standby from active database

   </details>
5. How do you check sync status?
   <details><summary>Answer</summary>

   v$archived_log APPLIED, v$dataguard_stats lag

   </details>
6. Maximum Protection and the standby lost: what happens?
   <details><summary>Answer</summary>

   The primary shuts down

   </details>
7. Which conversion is not possible?
   <details><summary>Answer</summary>

   Logical standby back to physical

   </details>

### Key takeaways

- Primary generates, standby applies
- Physical, snapshot and logical types
- Performance, Availability and Protection modes
- Build: prepare, nomount, duplicate, start MRP
- Switchover is planned; failover is not
- Fix lag and FRA-full by cause

## References

**Oracle documentation**

- Data Guard Concepts and Administration 19c
- Data Guard Broker 19c
- RMAN Reference: DUPLICATE
- MOS 836986.1 and 1987763.1: rolling forward a standby

**material**

- 
- (failover, ADG, snapshot standby)
- Resetlogs on Primary where Standby in place (Word document)

**Related modules**

- 07 Oracle Net (static registration)
- 10 and 11 RMAN (duplicate, delete policies)
- 12 Patching (standby-first)
