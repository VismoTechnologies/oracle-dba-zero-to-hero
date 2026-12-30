# Module 09: Multitenant Architecture

> CDB and PDB architecture, connections, creation, cloning, plug and unplug, users and services

## What you will learn

**Understand**

- Non-CDB versus CDB
- Root, seed and PDBs
- What is shared and what is separate

**Operate**

- Connect to root and to a PDB
- Open, close and save state
- Create, clone, unplug and plug

**Administer**

- Common and local users
- PDB services, listener and tnsnames
- GUID, CON_ID, CON_UID

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. Non-CDB is supported in 19c and desupported from 21c. SAVE STATE, ORACLE_PDB_SID, local undo and hot clones arrived in 12.1.0.2 and 12.2. PDB limit: 252 with the option on Enterprise Edition; 3 without; higher limits on some platforms.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Architecture by release

| Release | Architecture |
|---|---|
| 7i, 8i, 9i, 10g, 11g | Non-CDB only |
| 12c, 18c, 19c | Your choice: non-CDB or multitenant (CDB) |
| 21c | Multitenant only; non-CDB no longer supported |
| 23ai | Multitenant only |

> **Deep dive:** Oracle desupported the non-CDB architecture in 21c; the 19c non-CDB remains supported (Long Term Release).

### Multitenant architecture diagram

- One instance (SGA and background processes) serves the root, the seed and every PDB.
- Redo, control files and undo are shared at CDB level; each PDB has its own SYSTEM, SYSAUX and application datafiles.
- Metadata and object links connect the PDB dictionary to CDB$ROOT.

### What a CDB contains

- **CDB$ROOT (container ID 1):** Oracle-supplied metadata; common users live here
- **PDB$SEED (container ID 2):** Read-only template for new PDBs
- **User PDBs (ID 3 and up):** Each holds one application's data and local users
- **System container:** The root plus all PDBs together

**Example on DEVCDB**

- CDB$ROOT = 1, PDB$SEED = 2
- DEVPDB = 3, PDB1 = 4, PDB2 = 5
- PDB3 got ID 7 (a failed create used 6)
- Up to 252 PDBs per CDB with the option

### Non-CDB versus CDB

| Non-CDB (DEVDB) | CDB (DEVCDB, TESTCDB) |
|---|---|
| Instance, redo, control, spfile, password file | One instance for the root and many PDBs |
| One set of datafiles for one database | Shared redo, control file and spfile |
| Listener and tnsnames to one service | A PDB is mainly its own datafiles |
| Each database needs its own instance | Patch and upgrade once for the CDB |

> **Note:** Lab1 ran DEVDB (non-CDB, file system), DEVCDB and TESTCDB (multitenant); lab2 ran TESTDB (ASM).

### Advantages of multitenant

| Benefit | Why |
|---|---|
| Licensing and cost | Fewer instances; consolidate many databases on one set of resources |
| Maintenance | Patch, upgrade and back up the CDB once |
| Unplug and plug | Move a PDB between CDBs with downtime for the move only |
| Rapid provisioning | Clone a PDB in minutes instead of building a database |
| Isolation | Each PDB has its own users, objects and resource plan share |
| Compatibility | A client cannot tell a PDB from a non-CDB |

> **Note:** And Resource Manager can limit each PDB's CPU, I/O and memory.

### How many PDBs, and licensing

| Case | Limit |
|---|---|
| Multitenant option licensed (Enterprise Edition) | Up to 252 PDBs per CDB |
| No option, 19c Enterprise or Standard Edition 2 | Up to 3 user-created PDBs per CDB |
| Some engineered or cloud services | Higher limits (up to 4096) as stated by the platform |
| Setting | MAX_PDBS initialization parameter enforces a limit |

> **Warning:** Check the Licensing Information manual for your edition before creating a fourth PDB. The 252 figure is the licensed Enterprise Edition limit.

### Container IDs and identifiers

| Item | Meaning | Where to see it |
|---|---|---|
| CON_ID | Container number inside this CDB | v$containers, v$pdbs |
| CON_UID | Unique ID of the container | v$containers |
| DBID | Database ID of the container | v$containers |
| GUID | Global ID; also the service and directory name for the PDB's files | v$containers |
| NAME | Container name | v$containers, dba_pdbs |

> **Note:** And the 19c datafile page: select con_id, name, guid from v$containers order by con_id. The GUID also appears as an extra service in lsnrctl status.

### Is this a CDB, and what is inside (observed)

*SQL*Plus as sysdba on a 19c CDB*

```sql
SQL> select cdb from v$database;
YES
SQL> show pdbs
CON_ID CON_NAME  OPEN MODE  RESTRICTED
  2 PDB$SEED READ ONLY  NO
  3 DEVPDB  READ WRITE NO
SQL> select name, con_id, dbid, con_uid, guid from v$containers order by con_id;
SQL> select pdb_id, pdb_name, status from dba_pdbs order by 1;
```

> **Note:** On DEVCDB and on a RAC lab database (CDB$ROOT, PDB$SEED, PDB).

> **Warning:** On a non-CDB, show pdbs returns nothing useful: SP2-0382 on a PDB connection.

> **Tip:** STATUS NORMAL in dba_pdbs means the PDB is healthy; NEW means never opened.

### Create a CDB with DBCA

*dbca typical configuration*

```sql
Global database name: DEVCDB
Storage type: File System; files under {ORACLE_BASE}/oradata
Character set: AL32UTF8
[x] Create as Container database
Pluggable database name: DEVPDB
$ dbca
```

> **Note:** DEVCDB with DEVPDB and TESTCDB with TESTPDB were created this way; both screens are in the next slide.

> **Tip:** Use AL32UTF8 for the CDB so PDBs with other character sets can be plugged in.

> **Note:** In Advanced configuration you choose the number of PDBs and their names.

### DBCA: DEVCDB with DEVPDB (19c)

- 'Create as Container database' is ticked and the PDB name is DEVPDB.

- The administrative password is entered here; use your own strong password.

### Connect to the root and to a PDB

| Goal | Method |
|---|---|
| Root as SYSDBA | . oraenv (ORACLE_SID=DEVCDB); sqlplus / as sysdba |
| Switch to a PDB | alter session set container = DEVPDB; |
| Back to root | alter session set container = CDB$ROOT; |
| Start in a PDB | export ORACLE_PDB_SID=DEVPDB (12.2 and later), then sqlplus / as sysdba |
| Network login | sqlplus user/password@DEVPDB (service name of the PDB) |
| Show where you are | show con_name; show con_id; select sys_context('userenv','con_name') from dual; |

> **Note:** ; Only a common user with SET CONTAINER privilege can switch containers.

### Start and stop the CDB and PDBs

*maintenance*

```sql
$ . oraenv    # DEVCDB
SQL> shutdown immediate
SQL> startup
SQL> show pdbs
SQL> alter pluggable database all open;
SQL> alter pluggable database PDB2 close immediate;
SQL> alter pluggable database DEVPDB open;
SQL> alter pluggable database all save state;
```

> **Note:** After the CDB restarted a PDB showed MOUNTED until opened; PDB1 stayed MOUNTED in the listing.

> **Tip:** 2 and later) reopens chosen PDBs automatically at the next CDB start; DISCARD STATE undoes it.

> **Note:** A PDB can also be opened READ ONLY or RESTRICTED.

### PDB open modes

| Mode | Meaning |
|---|---|
| MOUNTED | Closed; no user access |
| READ WRITE | Normal use |
| READ ONLY | Queries only; used for the seed and for some maintenance |
| MIGRATE | Upgrade mode |
| RESTRICTED = YES | Only users with RESTRICTED SESSION may connect |

### Ways to create a PDB

1. **From the seed:** create pluggable database PDB1 admin user ...
2. **Clone a local PDB:** create pluggable database PDB2 from PDB1
3. **Clone a remote PDB:** ... from PDB@dblink
4. **Plug an unplugged PDB:** create pluggable database ... using 'x.xml'
5. **Plug a non-CDB:** DBMS_PDB.DESCRIBE then create pluggable ... using

> **Note:** Lists the same five methods; Each ends with ALTER PLUGGABLE DATABASE ... OPEN.

### 1. Create a PDB from the seed (observed)

*In CDB$ROOT*

```sql
SQL> create pluggable database PDB1;
ORA-65016: FILE_NAME_CONVERT must be specified
SQL> create pluggable database PDB1 admin user admin1 identified by <password>;
Pluggable database created.
SQL> alter pluggable database PDB1 open;
SQL> alter session set container = PDB1;
```

> **Note:** D the first statement fails; a PDB needs an admin user (the This lab uses the a password in the clear; use your own).

> **Note:** Without Oracle Managed Files or PDB_FILE_NAME_CONVERT, add FILE_NAME_CONVERT=('/pdbseed/','/pdb1/').

> **Warning:** The exact error for the first statement depends on file naming settings; ORA-65016 shown here is the usual one without OMF.

### 2. Clone a local PDB

*In CDB$ROOT*

```sql
SQL> create pluggable database PDB2 from PDB1;
SQL> alter pluggable database PDB2 open;
SQL> show pdbs
```

> **Note:** 2 and later) the source can stay open read/write (hot clone).

> **Tip:** Clone a golden PDB for each developer or test run.

> **Warning:** Clone only when disk space is available; the copy is a full copy unless snapshot copy storage is used.

### 3. Clone from a remote CDB

*DB link from DEVCDB to TESTCDB*

```sql
In DEVCDB: link to TESTCDB (system user or a common user)
SQL> create database link devcdb_to_testcdb connect to system identified by <password> using 'TESTCDB';
SQL> select global_name from global_name@devcdb_to_testcdb;
In TESTPDB (source): the connecting user needs the CREATE PLUGGABLE DATABASE privilege
SQL> grant create pluggable database to system;
In DEVCDB root:
SQL> create pluggable database PDB3 from TESTPDB@devcdb_to_testcdb;
```

> **Note:** Sequence.

> **Warning:** Never copy them; use your own.

> **Tip:** Remote hot clone needs local undo and ARCHIVELOG on the source; otherwise open the source read-only.

### 4. Unplug and plug

1. **Close the PDB:** alter pluggable database PDB1 close immediate;
2. **Unplug:** alter pluggable database PDB1 unplug into '/u01/app/oracle/PDB1.xml';
3. **Plug into the target CDB:** create pluggable database PDB4 using '/u01/app/oracle/PDB1.xml' nocopy tempfile reuse;
4. **Open and check:** alter pluggable database PDB4 open; show pdbs

> **Note:** The plain 'using' command is the 'wrong way' for a move on the same host; NOCOPY TEMPFILE REUSE was used. After unplug the source PDB stays in the CDB until you drop it: drop pluggable database PDB1 keep datafiles;

### COPY, NOCOPY and MOVE

| Clause | Effect |
|---|---|
| COPY (default) | Datafiles are copied to the new location (needs FILE_NAME_CONVERT unless OMF) |
| NOCOPY | Use the files where they are; correct for plugging the same files back or into a CDB sharing the storage |
| MOVE | Files are moved, not copied |
| TEMPFILE REUSE | Reuse existing temp files instead of failing when they exist |
| SOURCE_FILE_NAME_CONVERT | Maps old paths in the XML manifest to the real paths |

### Check compatibility before plugging

*Run in the target CDB root*

```sql
SET SERVEROUTPUT ON
DECLARE
 l_result BOOLEAN;
BEGIN
 l_result := DBMS_PDB.CHECK_PLUG_COMPATIBILITY(
        pdb_descr_file => '/u01/app/oracle/PDB1.xml',
        pdb_name    => 'PDB4');
 DBMS_OUTPUT.PUT_LINE(CASE WHEN l_result THEN 'compatible' ELSE 'incompatible' END);
END;
/
SQL> select name, cause, type, message, status from pdb_plug_in_violations;
```

> **Note:** If it says incompatible, read PDB_PLUG_IN_VIOLATIONS.

> **Tip:** Typical causes: different patch level, missing options, character set or endianness mismatch.

> **Warning:** A PDB with violations opens only in RESTRICTED mode.

### Requirements to plug a PDB or non-CDB

| Requirement | Detail |
|---|---|
| Same endianness | Byte order of source and target platforms must match |
| Release | Source 12.1.0.1 or higher; in 19c practice, same or older release then upgrade |
| Patch level | Same or lower than the target CDB |
| Options | Same or a subset of the options installed in the CDB |
| Character set | Same, or a subset compatible with the CDB (AL32UTF8 CDB accepts other PDB character sets) |

### 5. Convert a non-CDB into a PDB

1. **Make it read-only:** shutdown; startup mount; alter database open read only;
2. **Describe:** exec dbms_pdb.describe(pdb_descr_file => '/u01/patches/DEVDB.xml');
3. **Check compatibility:** dbms_pdb.check_plug_compatibility in the CDB
4. **Plug in:** create pluggable database DEVDB using '...xml' nocopy tempfile reuse;
5. **Clean up:** connect to the PDB and run @?/rdbms/admin/noncdb_to_pdb.sql

> **Note:** Non-CDB to CDB conversion is not supported; non-CDB to PDB is. Shut down and drop the old non-CDB after the move.

### Describe the non-CDB (12c screenshots)

- DESCRIBE writes the XML manifest.
- 1; the commands are the same in 19c.
- In 19c the AutoUpgrade tool or Data Pump can also move a non-CDB into a PDB.

### Plug the non-CDB and finish

- Create pluggable database ... xml' copy file_name_convert, then connect to the PDB.
- Sql.
- Run the script inside the new PDB, not in the root.

### DBCA can also manage PDBs

- Manage Pluggable Databases lets you create, unplug and delete PDBs from the GUI.
- The SQL commands are quicker to script and to repeat.

### Other creation methods (added)

| Method | Notes |
|---|---|
| Snapshot copy PDB | Clone using storage snapshots; needs supported storage |
| Refreshable clone | Read-only clone that syncs with its source on a schedule |
| Relocate | Move a PDB with almost no downtime across CDBs (RELOCATE AVAILABILITY MAX) |
| Proxy PDB | A local stand-in that forwards to a remote PDB |
| Data Pump | Export and import into a new PDB |

### Common user versus local user

| Common user (CDB level) | Local user (PDB level) |
|---|---|
| Name must start with C## (default prefix) | Created inside one PDB |
| Created in the root with CONTAINER=ALL | No C## prefix |
| Exists in every PDB | Known only in that PDB |
| For DBAs, never for applications | For application and developer teams |

> **Note:** C##mallik/mallik@DEVCDB for DBAs; mallik/mallik@DEVPDB for the dev team; mallik1/mallik1@PDB2 for UAT.

### Create users in root and PDB (observed)

```sql
SQL> create user mallik identified by <password>;  -- in CDB$ROOT
ORA-65096: invalid common user or role name
SQL> create user c##mallik identified by <password> container=all;
User created.
SQL> alter session set container=DEVPDB;
SQL> create user mallik identified by <password>;
SQL> grant create session to mallik;
```

> **Note:** A user without C## in the root gives ORA-65096; with C## it is created.

> **Note:** Logon failed with ORA-01045 until CREATE SESSION was granted (module 08).

> **Tip:** CONTAINER=ALL is the default in the root and CONTAINER=CURRENT the default in a PDB.

### Common and local privileges and roles

| Item | Behaviour |
|---|---|
| grant dba to c##x container=all | Privilege applies in every container |
| grant dba to c##x (root only) | Applies only in the root; the user cannot use it in PDBs |
| Common role | Name starts with C##; defined in the root, grantable commonly or locally |
| Local user in PDB | Can hold only local grants |
| Proxy of DBA tasks | A common user with SET CONTAINER can switch containers |

### Services: how a client reaches a PDB

- **Each PDB gets a default service:** Same name as the PDB; lower case in the listener
- **A GUID service also appears:** Used internally; seen in lsnrctl status
- **Listener registers them dynamically:** LREG sends root and PDB services (module 07)
- **Client uses SERVICE_NAME = pdb name:** Never a SID for a PDB

**Observed**

- Service devpdb, pdb1 to pdb4, testpdb
- Service DEVCDB and DEVCDBXDB for the root
- GUID services for each container
- One listener served DEVCDB and TESTCDB

### tnsnames.ora entries for CDB and PDBs

*Client file (the lab)*

```bash
DEVCDB =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = oraclelab1.localdomain.com)(PORT = 1521))
  (CONNECT_DATA = (SERVER = DEDICATED)(SERVICE_NAME = DEVCDB)))
DEVPDB =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = oraclelab1.localdomain.com)(PORT = 1521))
  (CONNECT_DATA = (SERVER = DEDICATED)(SERVICE_NAME = DEVPDB)))
```

> **Note:** Same host and port, different SERVICE_NAME. One listener serves all.

> **Tip:** Tnsping PDB1 checks the listener, not that the PDB is open (module 07).

> **Warning:** A closed PDB is not registered: connecting gives ORA-12514.

### Create a custom PDB service

*and the 19c admin notes*

```sql
SQL> alter session set container = DEVPDB;
SQL> exec dbms_service.create_service('HR','HR');
SQL> exec dbms_service.start_service('HR');
$ lsnrctl status
$ sqlplus mallik/<password>@HR
SQL> select con_id, name from v$active_services;
SQL> exec dbms_service.stop_service('HR');
SQL> exec dbms_service.delete_service('HR');
```

> **Note:** Service HR appeared in the listener and in v$active_services with CON_NAME DEVPDB.

> **Tip:** Separate services per application make PDB connections easy to see and manage.

> **Note:** Services created this way are not started again after a restart unless a trigger or srvctl starts them (srvctl add service -pdb in Grid).

### Dictionary views by scope

| View | Shows |
|---|---|
| DBA_* | Objects of the current container only |
| CDB_* | Objects of all open containers (from the root, with CON_ID) |
| V$CONTAINERS / V$PDBS | Containers and PDBs in the CDB |
| DBA_PDBS | PDB status and creation SCN |
| PDB_PLUG_IN_VIOLATIONS | Why a plug or open failed |
| V$SERVICES, V$ACTIVE_SERVICES | Services with the PDB name and CON_ID |

> **Note:** Closing notes list dba_ and v$ views. CDB_ views are.

### Where the PDB datafiles live (ASM)

*asmcmd on a RAC lab database*

```bash
ASMCMD> cd +DATA/ORCL
ASMCMD> ls -l
86B637B62FE07A65E053F706E80A27CA/  (root GUID)
BA9BE798A5647436E053E524230AE0BD/  (seed GUID)
BA9C19DC75CF1DC2E053E524230A9483/  (PDB GUID)
CONTROLFILE/ DATAFILE/ ONLINELOG/ PARAMETERFILE/ PASSWORD/ TEMPFILE/
```

> **Note:** With OMF each PDB has a directory named by its GUID.

> **Note:** The root datafiles are in the database's own DATAFILE directory; control files, redo and spfile belong to the CDB.

> **Tip:** Match the GUID folder to v$containers to find a PDB's files.

### What is shared and what is per PDB

| Item | Shared at CDB | Per PDB |
|---|---|---|
| Instance, SGA, background processes | Yes | No |
| Control files and redo logs | Yes | No |
| spfile and most parameters | Yes | Some parameters can be set per PDB (ALTER SYSTEM in the PDB) |
| SYSTEM, SYSAUX tablespaces | Root's own | Each PDB has its own |
| Undo | Shared undo (12.1) or local undo (12.2 and later) | Local undo per PDB |
| Temp tablespace | Root's default | Each PDB can have its own |
| Users and application data | Common users | Local users and objects |

### Backup and recovery of a CDB (preview)

| Task | RMAN command |
|---|---|
| Back up the whole CDB | backup database; |
| Back up one PDB | backup pluggable database PDB1; |
| Restore one PDB | restore pluggable database PDB1; recover pluggable database PDB1; |
| Point-in-time for a PDB | Needs local undo or an auxiliary instance (module 11) |

> **Deep dive:** Connect RMAN to the root; module 10 and 11 cover RMAN in detail.

### Scenario: a developer cannot connect to PDB2

- **Report:** The UAT team says PDB2 refuses logins with ORA-12514.
- **DBA:** Is PDB2 open?
- **Report:** show pdbs says MOUNTED.
- **DBA:** A MOUNTED PDB registers no service. Open it and save state.
- **Report:** Open worked. Will it be open after the next reboot?
- **DBA:** Only if you ran save state while it was open.

### Best practices

**Design**

- Use multitenant for new 19c databases
- Do not create application users in the root
- Plan PDB names and services up front

**Operate**

- Save state for production PDBs
- Use local undo (12.2 and later)
- Check pdb_plug_in_violations after every plug

**Move**

- Always run the compatibility check
- Keep the XML manifest with the datafiles
- Drop the source PDB only after validation

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### CDB-01: Inspect a CDB

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Identify root, seed and PDBs and their IDs.

**You need:** Lab CDB such as DEVCDB

**Step 1: Set the environment and connect** (as `oracle`, OS and SQL*Plus)

```sql
. oraenv  # DEVCDB
sqlplus / as sysdba
select cdb from v$database;
show pdbs
select name, con_id, dbid, con_uid, guid from v$containers order by con_id;
```

Sample output (your names and numbers will differ):

```text
YES
PDB$SEED READ ONLY
DEVPDB READ WRITE
```

**Observe:** What are the container IDs of the root and the seed?

<details><summary>Answer</summary>

1 and 2.

</details>

**Predict:** What does show pdbs print on a non-CDB?

<details><summary>Answer</summary>

Nothing useful; on a PDB connection SP2-0382 says the command is not available.

</details>

### CDB-02: Switch containers and find yourself

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Move between root and PDB.

**You need:** Lab CDB with DEVPDB open

**Step 1: Switch** (as `oracle`, SQL*Plus)

```sql
show con_name
alter session set container = DEVPDB;
show con_name
show con_id
alter session set container = CDB$ROOT;
show con_name
```

**Step 2: Use ORACLE_PDB_SID** (as `oracle`, OS)

```sql
export ORACLE_PDB_SID=DEVPDB
sqlplus / as sysdba
show con_name
```

**Knowledge check:** Tick the ways to reach a PDB.

<details><summary>Answer</summary>

The first three. The SID is the CDB's, not the PDB's.

</details>

### CDB-03: Open, close and save state

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Control PDB state across a restart.

**You need:** Lab CDB with two PDBs

**Step 1: Close and open** (as `oracle`, SQL*Plus)

```sql
alter pluggable database PDB2 close immediate;
show pdbs
alter pluggable database PDB2 open;
alter pluggable database all open;
```

> **Warning:** This step changes the system.
**Step 2: Restart with and without save state** (as `oracle`, SQL*Plus)

```sql
alter pluggable database DEVPDB save state;
shutdown immediate
startup
show pdbs
```

Illustrative output (your names and numbers will differ):

```text
DEVPDB READ WRITE
PDB2 MOUNTED
```

> **Warning:** This step changes the system.
**Predict:** Which PDBs are open after the restart and why?

<details><summary>Answer</summary>

Only those with saved state; the others stay MOUNTED.

</details>

### CDB-04: Create a PDB from the seed

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create PDB1 and see why an admin user is needed.

**You need:** Lab CDB; Space for one PDB

**Step 1: Try without an admin user** (as `oracle`, SQL*Plus)

```sql
create pluggable database PDB1;
```

Sample output (your names and numbers will differ):

```text
ORA-65016 or a similar error 
```

> **Warning:** This step changes the system.
**Step 2: Create with an admin user** (as `oracle`, SQL*Plus)

```sql
create pluggable database PDB1 admin user admin1 identified by <password>;
alter pluggable database PDB1 open;
show pdbs
alter session set container = PDB1;
show user
```

> **Warning:** This step changes the system.
**Observe:** What is the container ID of PDB1?

<details><summary>Answer</summary>

The next free ID.

</details>

**Challenge:** Which clause is needed on a file system without OMF?

<details><summary>Answer</summary>

FILE_NAME_CONVERT (or PDB_FILE_NAME_CONVERT set).

</details>

### CDB-05: Clone a PDB locally

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create PDB2 from PDB1.

**You need:** PDB1 from CDB-04

**Step 1: Clone and open** (as `oracle`, SQL*Plus)

```sql
alter session set container = CDB$ROOT;
create pluggable database PDB2 from PDB1;
alter pluggable database PDB2 open;
show pdbs
```

> **Warning:** This step changes the system.
**Step 2: Compare** (as `oracle`, SQL*Plus)

```sql
select con_id, name, guid from v$containers order by 1;
```

**Predict:** Will the clone have the same GUID as the source?

<details><summary>Answer</summary>

No; a clone gets a new GUID, DBID and CON_UID.

</details>

**Try it yourself:** Create a table in PDB1 before cloning and look for it in PDB2.

<details><summary>Answer</summary>

The table exists in PDB2 with the same data (PDB1 was quiesced or read-only in 12.1; local undo allows hot clone).

</details>

### CDB-06: Clone from a remote CDB

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Create PDB3 in DEVCDB from TESTPDB in TESTCDB.

**You need:** DEVCDB and TESTCDB; Listener and tnsnames

**Step 1: Prepare the source** (as `oracle`, TESTCDB, TESTPDB)

```sql
alter session set container = TESTPDB;
grant create pluggable database to system;
```

> **Warning:** This step changes the system.
**Step 2: Link and clone** (as `oracle`, DEVCDB root)

```sql
create database link devcdb_to_testcdb connect to system identified by <password> using 'TESTCDB';
select global_name from global_name@devcdb_to_testcdb;
create pluggable database PDB3 from TESTPDB@devcdb_to_testcdb;
alter pluggable database PDB3 open;
```

> **Warning:** This step changes the system.
**Troubleshooting:** The clone fails with a privilege error. What is missing?

<details><summary>Answer</summary>

CREATE PLUGGABLE DATABASE on the source PDB for the link user, and local undo or read-only source.

</details>

### CDB-07: Unplug and plug

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Move PDB1 from DEVCDB to TESTCDB.

**You need:** Two CDBs; Shared or copied storage

**Step 1: Unplug** (as `oracle`, DEVCDB root)

```sql
alter pluggable database PDB1 close immediate;
alter pluggable database PDB1 unplug into '/u01/app/oracle/PDB1.xml';
show pdbs
```

> **Warning:** This step changes the system.
**Step 2: Check and plug** (as `oracle`, TESTCDB root)

```sql
# run DBMS_PDB.CHECK_PLUG_COMPATIBILITY for PDB1.xml
create pluggable database PDB4 using '/u01/app/oracle/PDB1.xml' nocopy tempfile reuse;
alter pluggable database PDB4 open;
select name, cause, message from pdb_plug_in_violations;
```

> **Warning:** This step changes the system.
**Step 3: Drop the source** (as `oracle`, DEVCDB root)

```bash
drop pluggable database PDB1 keep datafiles;
```

> **Warning:** This step changes the system.
**Observe:** What state is PDB1 in after unplug?

<details><summary>Answer</summary>

MOUNTED but unplugged: it only appears in dba_pdbs with that status until dropped.

</details>

**Challenge:** Why KEEP DATAFILES and not INCLUDING DATAFILES?

<details><summary>Answer</summary>

The target PDB uses the same files with NOCOPY; deleting them would destroy it.

</details>

### CDB-08: Convert a non-CDB into a PDB

*60 minutes, Advanced. Run as `oracle`.*

**Goal:** Plug DEVDB into DEVCDB as a PDB.

**You need:** DEVDB (non-CDB); DEVCDB (CDB); Same release and patch level

**Step 1: Describe the non-CDB** (as `oracle`, DEVDB)

```sql
shutdown immediate
startup mount
alter database open read only;
exec dbms_pdb.describe(pdb_descr_file => '/u01/patches/DEVDB.xml');
shutdown immediate
```

> **Warning:** This step changes the system.
**Step 2: Check compatibility** (as `oracle`, DEVCDB root)

```bash
# run DBMS_PDB.CHECK_PLUG_COMPATIBILITY for DEVDB.xml, pdb_name DEVDB
```

**Step 3: Plug in and clean up** (as `oracle`, DEVCDB root and the PDB)

```sql
create pluggable database DEVDB using '/u01/patches/DEVDB.xml' nocopy tempfile reuse;
alter session set container = DEVDB;
@?/rdbms/admin/noncdb_to_pdb.sql
alter pluggable database DEVDB open;
```

> **Warning:** This step changes the system.
**Predict:** What happens if you skip noncdb_to_pdb.sql?

<details><summary>Answer</summary>

The PDB keeps full dictionary copies and cannot open normally (or opens restricted); the script converts them to links.

</details>

**Troubleshooting:** Plug in reports incompatible. Where do you look?

<details><summary>Answer</summary>

pdb_plug_in_violations.

</details>

### CDB-09: Common and local users

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create users at both levels and log in to each.

**You need:** DEVCDB with DEVPDB

**Step 1: Try an invalid common user** (as `oracle`, root)

```sql
create user mallik identified by <password>;
```

Sample output (your names and numbers will differ):

```text
ORA-65096: invalid common user or role name
```

> **Warning:** This step changes the system.
**Step 2: Create common and local** (as `oracle`, root and DEVPDB)

```sql
create user c##mallik identified by <password> container=all;
grant create session to c##mallik container=all;
alter session set container = DEVPDB;
create user mallik identified by <password>;
grant create session to mallik;
```

> **Warning:** This step changes the system.
**Step 3: Log in to each** (as `oracle`, OS)

```bash
sqlplus c##mallik/<password>@DEVCDB
sqlplus mallik/<password>@DEVPDB
```

**Predict:** Can c##mallik log in to DEVPDB?

<details><summary>Answer</summary>

Yes if granted CREATE SESSION with CONTAINER=ALL; the common user exists in every PDB.

</details>

**Knowledge check:** Tick what an application team should get.

<details><summary>Answer</summary>

A local user and the PDB service name.

</details>

### CDB-10: Listener, tnsnames and PDB services

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Connect by service name and read the registered services.

**You need:** DEVCDB and PDBs

**Step 1: Read the listener** (as `oracle`, OS)

```bash
lsnrctl status
lsnrctl services
```

**Step 2: Add tnsnames entries and test** (as `oracle`, OS)

```bash
vi $ORACLE_HOME/network/admin/tnsnames.ora  # DEVCDB, DEVPDB, PDB2
tnsping DEVPDB
sqlplus mallik/<password>@DEVPDB
```

> **Warning:** This step changes the system.
**Observe:** Which services belong to the root and which to PDBs?

<details><summary>Answer</summary>

DEVCDB and DEVCDBXDB belong to the root; devpdb, pdb1 and so on belong to PDBs; the GUID-named ones are internal per-container services.

</details>

**Troubleshooting:** ORA-12514 for PDB2 only. First action?

<details><summary>Answer</summary>

Check show pdbs; open the PDB (and save state).

</details>

### CDB-11: Create and drop a PDB service

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create service HR in DEVPDB and use it.

**You need:** DEVPDB open

**Step 1: Create and start** (as `oracle`, DEVPDB)

```sql
alter session set container = DEVPDB;
exec dbms_service.create_service('HR','HR');
exec dbms_service.start_service('HR');
```

> **Warning:** This step changes the system.
**Step 2: Use and inspect** (as `oracle`, OS and SQL*Plus)

```sql
lsnrctl status
sqlplus mallik/<password>@HR
select con_id, con_name, name from v$active_services;
```

Sample output (your names and numbers will differ):

```text
3 DEVPDB HR
```

**Step 3: Stop and delete** (as `oracle`, DEVPDB)

```bash
exec dbms_service.stop_service('HR');
exec dbms_service.delete_service('HR');
```

> **Warning:** This step changes the system.
**Predict:** Will HR still be running after a CDB restart?

<details><summary>Answer</summary>

No, unless it is started again (trigger, or srvctl service on Grid).

</details>

### CDB-12: Find the PDB datafiles

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Locate each container's files.

**You need:** Lab CDB

**Step 1: List files by container** (as `oracle`, root)

```sql
select con_id, file_name from cdb_data_files order by 1;
select con_id, name from v$tempfile order by 1;
select name, guid from v$containers;
```

**Step 2: On ASM** (as `oracle`, asmcmd)

```bash
asmcmd ls -l +DATA/<DB_UNIQUE_NAME>
```

Sample output (your names and numbers will differ):

```text
a directory per container GUID
```

**Observe:** Which control file and redo logs does a PDB use?

<details><summary>Answer</summary>

The CDB's; PDBs have no control file or redo logs of their own.

</details>

### CDB-13: Back up and restore one PDB

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Use RMAN at PDB level.

**You need:** ARCHIVELOG CDB; Practice PDB

**Step 1: Back up** (as `oracle`, RMAN)

```bash
rman target /
backup pluggable database PDB2;
list backup of pluggable database PDB2;
```

**Step 2: Restore and recover** (as `oracle`, RMAN)

```sql
alter pluggable database PDB2 close immediate;
restore pluggable database PDB2;
recover pluggable database PDB2;
alter pluggable database PDB2 open;
```

Illustrative output (your names and numbers will differ):

```text
Finished restore
media recovery complete
```

> **Warning:** This step changes the system.
**Predict:** Do other PDBs need to close for this?

<details><summary>Answer</summary>

No; only the PDB being restored.

</details>

### CDB-14: Multitenant troubleshooting drill

*35 minutes, Advanced. Run as `oracle`.*

**Goal:** Diagnose PDB faults from the symptom.

**You need:** Lab CDB

**Step 1: Partner injects faults** (as `oracle`, CDB)

```bash
# examples: close a PDB, drop its service, create a user without C## in the root, plug a PDB with violations
```

> **Warning:** This step changes the system.
**Step 2: Diagnose** (as `oracle`, root)

```sql
show pdbs
select name, cause, message from pdb_plug_in_violations;
select name, pdb from v$services;
lsnrctl services
```

**Troubleshooting:** A new PDB opens only in RESTRICTED mode. First action?

<details><summary>Answer</summary>

Read pdb_plug_in_violations and fix the listed items (patch level, options, parameters).

</details>

**Troubleshooting:** ORA-65096 when creating a user in the root. Fix?

<details><summary>Answer</summary>

Use the C## prefix, or create the user in the PDB as a local user.

</details>

**Knowledge check:** Tick the best first step.

<details><summary>Answer</summary>

Check show pdbs and the open mode.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Where am I | `show con_name; show con_id; show pdbs` |
| Switch | `alter session set container = PDB1;` |
| Open/close | `alter pluggable database X open\|close immediate; ... all open;` |
| Save state | `alter pluggable database X save state;` |
| Create | `create pluggable database P admin user a identified by pw;` |
| Clone | `create pluggable database P2 from P1;` |
| Unplug | `alter pluggable database P unplug into '/x.xml';` |
| Plug | `create pluggable database P using '/x.xml' nocopy tempfile reuse;` |
| Non-CDB | `dbms_pdb.describe; plug; @?/rdbms/admin/noncdb_to_pdb.sql` |
| Common user | `create user c##u identified by pw container=all;` |
| Service | `dbms_service.create_service / start_service` |
| Violations | `select * from pdb_plug_in_violations;` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-65096 | Invalid common user: add C## or create inside the PDB |
| ORA-65016 / ORA-65005 | File name conversion needed: FILE_NAME_CONVERT or OMF |
| ORA-65011 | PDB does not exist: check name and show pdbs |
| ORA-65020 | PDB already closed |
| ORA-12514 on a PDB | PDB closed or service not registered |
| ORA-65090 | Operation only allowed from the root |
| Opens in RESTRICTED mode | Plug-in violations: read pdb_plug_in_violations |

## Check your understanding

**multitenant**

1. What is container ID 2?
   <details><summary>Answer</summary>

   PDB$SEED, the read-only template

   </details>
2. Can you convert a non-CDB into a CDB?
   <details><summary>Answer</summary>

   No. You plug it in as a PDB

   </details>
3. Common user prefix?
   <details><summary>Answer</summary>

   C##

   </details>
4. Which view shows all open containers' objects?
   <details><summary>Answer</summary>

   CDB_ views (from the root)

   </details>
5. Why does a closed PDB give ORA-12514?
   <details><summary>Answer</summary>

   A closed PDB registers no service

   </details>
6. Which command keeps a PDB open after restart?
   <details><summary>Answer</summary>

   alter pluggable database ... save state

   </details>
7. Max PDBs with the option on Enterprise Edition?
   <details><summary>Answer</summary>

   252 (3 without the option)

   </details>

### Key takeaways

- One instance, many PDBs
- Seed is ID 2; user PDBs start at 3
- Common users C##, local users inside the PDB
- Services identify PDBs; closed PDB has no service
- Clone, plug, unplug and convert are all CREATE PLUGGABLE DATABASE
- Save state to reopen after restart

## References

**Oracle documentation**

- Multitenant Administrator's Guide 19c
- Multitenant Concepts (Overview of the Multitenant Architecture)
- SQL Language Reference: CREATE and ALTER PLUGGABLE DATABASE
- Licensing Information: Oracle Multitenant

**material**

- 
- 19c PDB and CDB Basic Administration
- Multitenant Architecture: PDB and CDB Datafile Structure

**Related modules**

- 07 Oracle Net Services (services)
- 08 Users and security
- 11 RMAN restore (PDB recovery)
- 13 Upgrade (non-CDB to PDB)
