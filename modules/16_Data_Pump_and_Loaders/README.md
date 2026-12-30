# Module 16: Data Pump, SQL*Loader and External Tables

> Logical export and import, loading flat files and querying files from SQL

## What you will learn

**Data Pump**

- Export and import tables, schemas, full database
- Directory objects and parameter files
- Remap, exclude and parallel

**Control**

- Stop, attach, resume a job
- Network link imports
- Troubleshoot ORA-39xxx errors

**Load files**

- SQL*Loader control file, bad and log files
- Conventional versus direct path
- External tables with ORACLE_LOADER

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. Data Pump replaced exp and imp from 10g. The VERSION parameter targets older releases. Network import needs a database link. External tables with ORACLE_LOADER are read only; ORACLE_DATAPUMP can unload data.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### RMAN versus logical backup

|   | RMAN | Data Pump (expdp, impdp) |
|---|---|---|
| Works on | Physical files: spfile, control file, datafiles, archived logs | Logical objects: rows and DDL |
| Typical use | Backup and recovery | Move or copy tables and schemas, refresh a test system |
| Point in time | Yes | Only with FLASHBACK_SCN or TIME |
| Run from a standby | Yes (RMAN backup from DR) | No |

> **Note:** RMAN handles physical files; Data Pump handles objects inside the database.

### What Data Pump can move

| Object scope | Most used? | Notes |
|---|---|---|
| Tables | Most common | tables=SCHEMA.TABLE |
| Schemas (users) | Most common | schemas=NAME |
| Entire database | Yes | full=y |
| Tablespaces | For tablespace moves | tablespaces=... or transportable tablespaces |
| Views, procedures, functions, packages | Inside a schema or with INCLUDE | Come with the schema; INCLUDE or EXCLUDE can select them |

> **Warning:** Said tablespace export supports cross-platform restore (32 to 64 bit, Linux to Linux, Windows to Windows). A transportable tablespace needs the same endianness or an RMAN CONVERT; plain tablespace-mode export is logical.

### Data Pump architecture

- **Clients:** expdp, impdp, DBMS_DATAPUMP, Enterprise Manager
- **Data Pump job:** Master table plus worker processes (DW00 ...) in the database
- **Data movement engines:** Direct path, external table, network link, datafile copy (transportable)
- **Dump file set:** In a DIRECTORY on the database server

**Key points**

- Server-based, runs inside the instance
- Restartable and attachable
- Interfaces: command line, parfile, interactive, EM
- Modes: full, schema, table, tablespace, transportable

### Benefits of Data Pump

| Feature | What it gives |
|---|---|
| Fine-grained selection | INCLUDE, EXCLUDE, QUERY |
| Version control | VERSION= for an older target |
| Parallel execution | PARALLEL=n with multiple dump files (%U) |
| Estimation | ESTIMATE_ONLY=y |
| Network mode | NETWORK_LINK: no dump file needed |
| Remapping | REMAP_SCHEMA, REMAP_TABLE, REMAP_TABLESPACE, REMAP_DATAFILE |
| Compression and encryption | COMPRESSION=, ENCRYPTION= |
| Legacy mode | Accepts old exp/imp parameters |

### Set up a directory and export a table (observed)

1. **OS directory:** mkdir /u01/DUMP (oracle owner)
2. **Directory object:** CREATE OR REPLACE DIRECTORY TEST_DIR AS '/u01/DUMP';
3. **Grant:** GRANT READ, WRITE ON DIRECTORY TEST_DIR TO system;
4. **Export:** expdp system tables=MALLIK.STUDENT1 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=expdpSTUDENT.log

> **Note:** On DEVDB. The dump and log are written on the database server, not on the client.

### Table export (observed)

*As oracle on oraclelab1*

```bash
$ expdp system tables=MALLIK.STUDENT directory=TEST_DIR dumpfile=STUDENT.dmp logfile=expdpSTUDENT.log
ORA-39166: Object MALLIK.STUDENT was not found or could not be exported or imported.
ORA-31655: no data or metadata objects selected for job
$ expdp system tables=MALLIK.STUDENT1 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=expdpSTUDENT.log
Master table "SYSTEM"."SYS_EXPORT_TABLE_01" successfully loaded/unloaded
Dump file set for SYSTEM.SYS_EXPORT_TABLE_01 is: /u01/DUMP/STUDENT.dmp
Job "SYSTEM"."SYS_EXPORT_TABLE_01" successfully completed ... elapsed 0 00:00:17
```

> **Note:** A wrong table name gave ORA-39166 and ORA-31655; the correct name exported 176 KB.

> **Warning:** Passwords on the command line are visible in ps. Use a parameter file, a wallet or let the tool prompt.

### Common expdp parameters

| Parameter | Use |
|---|---|
| DIRECTORY, DUMPFILE, LOGFILE | Where the files go and what they are called |
| TABLES, SCHEMAS, FULL, TABLESPACES | What to export (one mode per job) |
| PARALLEL=4 with DUMPFILE=name_%U.dmp | Parallel workers need several dump files |
| EXCLUDE=STATISTICS, INCLUDE=... | Faster exports and smaller dumps |
| QUERY, SAMPLE | Partial data |
| FLASHBACK_SCN or FLASHBACK_TIME | Consistent export as of a time |
| COMPRESSION=ALL, FILESIZE | Size control |
| JOB_NAME, PARFILE | Naming and reuse |

### Import and TABLE_EXISTS_ACTION

| Value | Effect | Example |
|---|---|---|
| SKIP (default) | Leave the existing table untouched | ORA-39151: table exists... skipped |
| APPEND | Add rows to the existing table | Data appended; dependent metadata skipped |
| TRUNCATE | Delete rows then load | Table truncated; data loaded |
| REPLACE | Drop and recreate, then load | Completed successfully (17 seconds) |

> **Note:** STUDENT1. A typo 'TRUNCATEimpdp' gave LRM-00121: not an allowable value for table_exists_action.

### Import examples

```bash
$ impdp system tables=MALLIK.STUDENT1 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=impdpSTUDENT.log
$ impdp system ... TABLE_EXISTS_ACTION=APPEND
$ impdp system ... TABLE_EXISTS_ACTION=TRUNCATE
$ impdp system ... TABLE_EXISTS_ACTION=REPLACE
$ impdp system remap_table=MALLIK.STUDENT1:STUDENT2 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=impdpSTUDENT.log
Job "SYSTEM"."SYS_IMPORT_FULL_01" successfully completed
```

> **Note:** Remap_table created STUDENT2 from the STUDENT1 dump.

> **Note:** Without TABLES= the job ran in full mode (SYS_IMPORT_FULL_01).

> **Tip:** Sql to see the DDL without importing.

### Schema export and import with REMAP_SCHEMA

```sql
$ expdp system schemas=MALLIK directory=TEST_DIR dumpfile=MALLIK.dmp logfile=expdpMALLIK.log
$ impdp system schemas=MALLIK directory=TEST_DIR dumpfile=MALLIK.dmp logfile=impdpMALLIK.log
ORA-31684: Object type USER:"MALLIK" already exists
ORA-39151: Table "MALLIK"."STUDENT1" exists. ... skipped
SQL> drop user mallik cascade;
$ impdp system remap_schema=MALLIK:MALLIK1 directory=TEST_DIR dumpfile=MALLIK.dmp logfile=impdpMALLIK.log
```

> **Note:** Importing into the existing schema gave 3 errors, all expected. ORA-01940 (user connected) and ORA-01922 (CASCADE needed) appeared when dropping the user.

> **Tip:** REMAP_SCHEMA copies a schema under a new name without dropping the original.

> **Warning:** DROP USER CASCADE is destructive: export first and confirm the right database.

### Full database export and job control (observed)

*Stop, attach, continue*

```bash
$ expdp system full=Y directory=TEST_DIR dumpfile=DEVDB.dmp logfile=expdpDEVDB.log
^C
Export> STOP_JOB=IMMEDIATE
Are you sure you wish to stop this job ([yes]/no): yes
$ expdp ATTACH=SYS_EXPORT_FULL_01
Export> STATUS
Export> CONTINUE_CLIENT
Restarting "SYSTEM"."SYS_EXPORT_FULL_01"
Job ... successfully completed at Tue Aug 6 09:22:41 2024 elapsed 0 00:02:06
```

> **Note:** The full export stopped, showed State IDLING when re-attached, then continued and finished; dump file 28 MB.

> **Note:** CONTINUE_CLIENT resumes; START_JOB [=SKIP_CURRENT] restarts the job; KILL_JOB deletes it.

> **Tip:** Find jobs in dba_datapump_jobs.

### Interactive commands

| Command | Effect |
|---|---|
| STATUS | Show job state and worker progress |
| STOP_JOB[=IMMEDIATE] | Stop the job but keep the master table so it can restart |
| START_JOB[=SKIP_CURRENT] | Restart a stopped job |
| CONTINUE_CLIENT | Return to logging mode |
| PARALLEL=n | Change the number of workers |
| KILL_JOB | End and delete the job and its master table |
| EXIT_CLIENT | Leave the client; the job keeps running |

### Parameter files and background runs

```bash
$ cat exp.par
tables=MALLIK.STUDENT1
directory=TEST_DIR
dumpfile=STUDENT1.dmp
logfile=expdpSTUDENT1.log
parallel=4
$ expdp system parfile=exp.par
$ nohup expdp system parfile=exp.par &
```

> **Note:** Dmp.

> **Tip:** A parfile keeps long option lists and passwords out of the command line history.

> **Warning:** PARALLEL=4 with one dump file gives little benefit; use %U in DUMPFILE.

### Network link import

| Step | Detail |
|---|---|
| 1 | Create a database link from the target to the source: CREATE DATABASE LINK PROD_TO_DEV ... |
| 2 | Run impdp (or expdp) with NETWORK_LINK=PROD_TO_DEV; no dump file is written for impdp |
| 3 | Add VERSION=12 (example) when the target is an older release |
| 4 | Directory is still needed for the log file |

> **Note:** Outline only; no output was captured. Link passwords must never appear in scripts.

### Data Pump versus original exp and imp

| Topic | exp / imp (legacy) | expdp / impdp |
|---|---|---|
| Runs on | Client | Server (inside the database) |
| Speed | Slow | Parallel, faster |
| Restart | No | Yes |
| Support | exp not supported for general use; imp only to read old dumps | Supported |
| Dump file location | Client OS | DIRECTORY on the server |

### Common Data Pump errors

| Error | Cause | Fix |
|---|---|---|
| ORA-39166 / ORA-31655 | Object name not found | Check owner and name |
| ORA-39151 | Table exists and TABLE_EXISTS_ACTION is SKIP | Choose APPEND, TRUNCATE or REPLACE |
| ORA-31684 | User exists | Expected on schema import; remap or ignore |
| ORA-39002 / ORA-39070 / ORA-39087 | Directory missing or no grant | CREATE DIRECTORY; GRANT READ, WRITE |
| ORA-39001 invalid argument | Bad parameter | Read the message |
| LRM-00121 | Bad value (typo) | Fix the parameter |
| ORA-01950 / ORA-01536 | No quota for the schema | Give quota on the target tablespace (module 08) |

> **Deep dive:** First four observed in the lab; remainder.

### Scenario: refresh DEV from PROD

- **Report:** We need PROD schema HR in DEV tonight.
- **DBA:** Export the schema with expdp on PROD. Copy the dump to DEV, create the directory, then impdp.
- **Report:** DEV already has HR.
- **DBA:** Either import with REMAP_SCHEMA to HR_NEW, or drop and recreate HR. Do not import over a live schema without a decision.
- **Report:** How do I keep it fast?
- **DBA:** PARALLEL with %U files, exclude statistics, and gather statistics after the import.

### SQL*Loader overview

1. **Input data file:** Rows in a text file
2. **Control file:** Describes the fields and the target table
3. **SQL*Loader (sqlldr):** Parses, rejects, loads
4. **Output:** Table rows, log, bad file, optional discard file

### Conventional versus direct path

|   | Conventional | Direct path |
|---|---|---|
| How | SQL INSERT with commits | Formatted data blocks written above the high water mark |
| Redo | Always generated | Only in specific cases (for example NOLOGGING) |
| Constraints | All enforced | Only PRIMARY KEY, UNIQUE and NOT NULL |
| Triggers | INSERT triggers fire | Do not fire |
| Speed | Slower | Faster |
| Table lock | Normal | Table is locked during the load |

> **Note:** Add direct=true on the command or in the parameter file.

### SQL*Loader run (observed)

*sqlldr*

```sql
SQL> create table emails_tbl (slno number, email_id varchar2(150) not null);
$ cat email.dat
1,john.doe@example.com
2,jane.doe@example.com
3,
Asasas
Asas
$ cat email.ctl
load data into table emails_tbl
insert fields terminated by ","
(slno, email_id)
$ cat email.par
userid=<user>/<password>
control=email.ctl
data=email.dat
log=email.log
bad=email.bad
direct=true
$ sqlldr parfile=email.par
```

> **Note:** Path used: Direct; 6 logical records read; 2 rows loaded; 4 rejected.

> **Note:** Insert': the INFILE clause comes from the command line here.

> **Warning:** Do not put real passwords in the parfile; use a wallet or prompt.

### Read the log and bad file

*email.log extracts*

```bash
Record 3: Rejected - Error on table EMAILS_TBL, column EMAIL_ID.
Column not found before end of logical record (use TRAILING NULLCOLS)
Record 4: Rejected - Error on table EMAILS_TBL, column EMAIL_ID.
Record 6: Rejected - Error on table EMAILS_TBL, column SLNO.
 2 Rows successfully loaded.
 4 Rows not loaded due to data errors.
Total logical records read: 6
Total logical records rejected: 4
```

> **Note:** Log.

> **Tip:** TRAILING NULLCOLS lets a missing last field load as NULL. Here EMAIL_ID is NOT NULL so record 3 still fails.

> **Note:** Fix the data or the control file and reload only the bad file.

### Control file features

| Clause | Use |
|---|---|
| INFILE 'file' | Data location (inside the control file) |
| INSERT \| APPEND \| REPLACE \| TRUNCATE | Table load option; INSERT needs an empty table |
| FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"' | Delimiters |
| TRAILING NULLCOLS | Missing trailing fields become NULL |
| WHEN, POSITION, DATE masks | Field selection and formatting |
| BADFILE, DISCARDFILE, ERRORS=n | Reject handling |
| SKIP=n, LOAD=n | Header lines and row limits |

### External tables

1. **Files on the OS:** Text or Data Pump files outside the database
2. **DIRECTORY object:** Points to the OS folder
3. **External table definition:** Metadata only in the dictionary; TYPE ORACLE_LOADER or ORACLE_DATAPUMP
4. **SELECT:** Server process reads the files at query time; read only

### External table with ORACLE_LOADER (observed)

```sql
$ cat Countries1.txt
ENG,England,English
SCO,Scotland,English
IRE,Ireland,English
WAL,Wales,Welsh
$ cat Countries2.txt
FRA,France,French
GER,Germany,German
USA,Unites States of America,English
CREATE TABLE countries_ext (
 country_code VARCHAR2(5), country_name VARCHAR2(50), country_language VARCHAR2(50))
ORGANIZATION EXTERNAL (
 TYPE ORACLE_LOADER DEFAULT DIRECTORY TEST_DIR
 ACCESS PARAMETERS (RECORDS DELIMITED BY NEWLINE FIELDS TERMINATED BY ','
  MISSING FIELD VALUES ARE NULL
  (country_code CHAR(5), country_name CHAR(50), country_language CHAR(50)))
 LOCATION ('Countries1.txt','Countries2.txt'))
PARALLEL 5 REJECT LIMIT UNLIMITED;
```

> **Note:** Select * from countries_ext returned 7 rows from the two files.

> **Note:** Log and similar).

### Missing file error (observed)

*Countries1.txt renamed during the demo*

```sql
SQL> select * from countries_ext;
ORA-29913: error in executing ODCIEXTTABLEOPEN callout
ORA-29400: data cartridge error
KUP-04040: file Countries1.txt in TEST_DIR not found
$ mv Countries1.txt_backup Countries1.txt
SQL> select * from countries_ext;   -- works again
```

> **Note:** The table definition stays; the data comes from the files at query time.

> **Warning:** A query fails when any LOCATION file is missing. Use ORACLE_LOADER NOBADFILE / REJECT LIMIT options as needed.

> **Tip:** Check rejected rows in the bad and log files in the directory.

### Using external tables

| Task | Statement |
|---|---|
| Query | select * from extab_employees; |
| Join to an internal table | select e.employee_id, d.department_name from departments d, extab_employees e where d.department_id = e.department_id; |
| Load into a table | insert /*+ APPEND */ into hr.employees select * from extab_employees; |
| Unload with ORACLE_DATAPUMP | create table ext_emp_query_results organization external (type oracle_datapump default directory ext_dir location ('emp1.exp')) as select ... |
| Dictionary | dba_external_tables, dba_external_locations, dba_directories |

> **Note:** ORACLE_DATAPUMP external tables write and read binary files.

### SQL*Loader versus external tables versus Data Pump

|   | SQL*Loader | External table | Data Pump |
|---|---|---|---|
| Input | Text files | Text or Data Pump files | Data Pump dump files |
| Runs | Client utility | Inside SQL | Server utility |
| Transform | Control file options | Full SQL (joins, functions) | Remap options |
| Reuse | Run once per load | Query repeatedly | Move whole objects |
| Best for | One-time bulk load | ETL and ad hoc analysis of files | Database object movement |

### Best practices

**Data Pump**

- Use a parfile and a dedicated directory
- Export statistics separately, exclude from big jobs
- Check space for the dump files

**Loaders**

- Load a copy first, check the bad file
- Use direct path for big loads
- Keep control files in version control

**Security**

- No passwords on command lines
- Grant directory access to those who need it
- Protect dump files; they contain data

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### DP-01: Create the directory object

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Set up a place for dump files.

**You need:** Practice database

**Step 1: OS directory** (as `oracle`, OS)

```bash
mkdir -p /u01/DUMP
ls -ld /u01/DUMP
```

> **Warning:** This step changes the system.
**Step 2: Directory object** (as `oracle`, SQL*Plus)

```sql
CREATE OR REPLACE DIRECTORY TEST_DIR AS '/u01/DUMP';
GRANT READ, WRITE ON DIRECTORY TEST_DIR TO system;
select directory_name, directory_path from dba_directories where directory_name='TEST_DIR';
```

Sample output (your names and numbers will differ):

```text
Directory created.
Grant succeeded.
```

> **Warning:** This step changes the system.
**Predict:** Does the directory path have to exist at CREATE DIRECTORY time?

<details><summary>Answer</summary>

No. Oracle does not check it; the error ORA-29283 or ORA-39087 shows when you use it.

</details>

**Knowledge check:** Tick what an export needs.

<details><summary>Answer</summary>

The first three.

</details>

### DP-02: Export and import a table

*30 minutes, Beginner. Run as `oracle`.*

**Goal:** Export STUDENT1 and read the log.

**You need:** DP-01; MALLIK.STUDENT1

**Step 1: Create sample data** (as `oracle`, SQL*Plus)

```sql
create table student1 (stno number(3), stname varchar2(15), doa date, fess number);
insert into student1 values (1, 'MALLIK', '15-MAY-2024', 1000);
insert into student1 (stno, stname) values (2, 'JOHN');
commit;
```

> **Warning:** This step changes the system.
**Step 2: Export** (as `oracle`, OS)

```bash
expdp system tables=MALLIK.STUDENT1 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=expdpSTUDENT.log
ls -ltrh /u01/DUMP
more /u01/DUMP/expdpSTUDENT.log
```

Sample output (your names and numbers will differ):

```text
Dump file set for SYSTEM.SYS_EXPORT_TABLE_01 is: /u01/DUMP/STUDENT.dmp
successfully completed
```

**Step 3: Typo test** (as `oracle`, OS)

```bash
expdp system tables=MALLIK.STUDENT directory=TEST_DIR dumpfile=STUDENT2.dmp logfile=e2.log
```

Sample output (your names and numbers will differ):

```text
ORA-39166: Object MALLIK.STUDENT was not found
ORA-31655: no data or metadata objects selected for job
```

**Observe:** What is the master table called and where does it live?

<details><summary>Answer</summary>

SYSTEM.SYS_EXPORT_TABLE_01, in the exporting user's schema during the job.

</details>

### DP-03: TABLE_EXISTS_ACTION

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** See all four actions on an existing table.

**You need:** DP-02

**Step 1: Skip (default)** (as `oracle`, OS)

```bash
impdp system tables=MALLIK.STUDENT1 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=i1.log
```

Sample output (your names and numbers will differ):

```text
ORA-39151: Table "MALLIK"."STUDENT1" exists. ... skipped
```

**Step 2: Append, truncate, replace** (as `oracle`, OS)

```bash
impdp system tables=MALLIK.STUDENT1 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=i2.log TABLE_EXISTS_ACTION=APPEND
impdp system tables=MALLIK.STUDENT1 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=i3.log TABLE_EXISTS_ACTION=TRUNCATE
impdp system tables=MALLIK.STUDENT1 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=i4.log TABLE_EXISTS_ACTION=REPLACE
```

> **Warning:** This step changes the system.
**Step 3: Count rows after each** (as `oracle`, SQL*Plus)

```sql
select count(*) from mallik.student1;
```

**Predict:** How many rows after the APPEND?

<details><summary>Answer</summary>

4 (the 2 original rows plus the 2 from the dump).

</details>

**Challenge:** Which action is risky for dependent indexes and grants and why?

<details><summary>Answer</summary>

REPLACE drops and recreates the table; other options skip dependent metadata.

</details>

### DP-04: REMAP_TABLE and REMAP_SCHEMA

*35 minutes, Intermediate. Run as `oracle`.*

**Goal:** Copy a table and a schema under new names.

**You need:** DP-02; MALLIK schema export

**Step 1: Remap a table** (as `oracle`, OS)

```bash
impdp system remap_table=MALLIK.STUDENT1:STUDENT2 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=i5.log
```

> **Warning:** This step changes the system.
**Step 2: Export and remap a schema** (as `oracle`, OS)

```bash
expdp system schemas=MALLIK directory=TEST_DIR dumpfile=MALLIK.dmp logfile=expdpMALLIK.log
impdp system remap_schema=MALLIK:MALLIK1 directory=TEST_DIR dumpfile=MALLIK.dmp logfile=impdpMALLIK.log
```

Sample output (your names and numbers will differ):

```text
successfully completed
```

> **Warning:** This step changes the system.
**Step 3: Check** (as `oracle`, SQL*Plus)

```sql
select owner, table_name from dba_tables where owner in ('MALLIK','MALLIK1');
```

**Observe:** What did the import create automatically for MALLIK1?

<details><summary>Answer</summary>

The user MALLIK1 (with the remapped objects) if it did not exist and the importing user has the privilege.

</details>

### DP-05: Schema import into an existing user

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Read the expected errors, then recreate cleanly.

**You need:** MALLIK.dmp

**Step 1: Import over the same schema** (as `oracle`, OS)

```bash
impdp system schemas=MALLIK directory=TEST_DIR dumpfile=MALLIK.dmp logfile=impdpMALLIK.log
```

Sample output (your names and numbers will differ):

```text
ORA-31684: Object type USER:"MALLIK" already exists
completed with 3 error(s)
```

**Step 2: Drop and import (practice only)** (as `oracle`, SQL*Plus and OS)

```bash
drop user mallik cascade;
impdp system schemas=MALLIK directory=TEST_DIR dumpfile=MALLIK.dmp logfile=impdpMALLIK.log
```

> **Warning:** This step changes the system.
**Troubleshooting:** DROP USER fails with ORA-01940. First action?

<details><summary>Answer</summary>

Find and kill the user's sessions (v$session), then retry.

</details>

### DP-06: Full export, stop and resume

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Use job control on a full export.

**You need:** Practice database; Disk space

**Step 1: Start and stop** (as `oracle`, OS)

```bash
expdp system full=Y directory=TEST_DIR dumpfile=DEVDB.dmp logfile=expdpDEVDB.log
# press Ctrl+C
Export> STOP_JOB=IMMEDIATE
```

> **Warning:** This step changes the system.
**Step 2: Attach and continue** (as `oracle`, OS)

```bash
expdp ATTACH=SYS_EXPORT_FULL_01
Export> STATUS
Export> CONTINUE_CLIENT
```

Sample output (your names and numbers will differ):

```text
State: IDLING
Job ... successfully completed ... elapsed 0 00:02:06
```

> **Warning:** This step changes the system.
**Step 3: List jobs** (as `oracle`, SQL*Plus)

```sql
select owner_name, job_name, operation, state from dba_datapump_jobs;
```

**Predict:** What happens to the master table when you STOP_JOB?

<details><summary>Answer</summary>

It is kept so the job can restart; KILL_JOB removes it.

</details>

### DP-07: Parameter file and background export

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Run the exp.par file.

**You need:** DP-02

**Step 1: Write the parfile** (as `oracle`, OS)

```bash
cat > exp.par <<'EOF'
tables=MALLIK.STUDENT1
directory=TEST_DIR
dumpfile=STUDENT1.dmp
logfile=expdpSTUDENT1.log
EOF
```

> **Warning:** This step changes the system.
**Step 2: Run it** (as `oracle`, OS)

```bash
expdp system parfile=exp.par
nohup expdp system parfile=exp.par > run.out 2>&1 &
```

Sample output (your names and numbers will differ):

```text
Dump file set for SYSTEM.SYS_EXPORT_TABLE_01 is: /u01/DUMP/STUDENT1.dmp
```

**Knowledge check:** Tick the advantages of a parfile.

<details><summary>Answer</summary>

Reusable, readable, works with nohup. It does not hide a password you put in it.

</details>

### DP-08: Speed: parallel and exclude

*35 minutes, Advanced. Run as `oracle`.*

**Goal:** Compare timings.

**You need:** A schema with data

**Step 1: Baseline** (as `oracle`, OS)

```bash
time expdp system schemas=HR directory=TEST_DIR dumpfile=hr1.dmp logfile=hr1.log
```

**Step 2: Parallel plus exclude** (as `oracle`, OS)

```bash
time expdp system schemas=HR directory=TEST_DIR dumpfile=hr_%U.dmp logfile=hr2.log parallel=4 exclude=statistics
```

> **Warning:** This step changes the system.
**Observe:** Did parallel help on a tiny schema?

<details><summary>Answer</summary>

Probably not: gains appear with large data and several dump files.

</details>

### DP-09: SQL*Loader basics

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Reproduce the load and read the reject reasons.

**You need:** MALLIK schema

**Step 1: Create files** (as `oracle`, OS and SQL*Plus)

```sql
create table emails_tbl (slno number, email_id varchar2(150) not null);
vi email.dat email.ctl email.par  # contents as on the slides, with a placeholder password
```

> **Warning:** This step changes the system.
**Step 2: Load** (as `oracle`, OS)

```bash
sqlldr parfile=email.par
more email.log
cat email.bad
```

Sample output (your names and numbers will differ):

```text
Path used: Direct
2 Rows successfully loaded.
4 Rows not loaded due to data errors.
```

**Observe:** Why was record 3 ('3,') rejected?

<details><summary>Answer</summary>

The email_id field is missing before end of record and EMAIL_ID is NOT NULL; TRAILING NULLCOLS would not help.

</details>

**Your turn:** Repeat with direct=false and compare the log header.

<details><summary>Answer</summary>

Path used: Conventional; a bind array size is shown and redo is generated.

</details>

### DP-10: SQL*Loader improvements

*35 minutes, Advanced. Run as `oracle`.*

**Goal:** Handle optional fields and skip the header.

**You need:** DP-09

**Step 1: Improved control file** (as `oracle`, OS)

```bash
vi email2.ctl
# load data infile 'email.dat' append into table emails_tbl fields terminated by ',' trailing nullcols (slno, email_id)
sqlldr parfile=email.par control=email2.ctl
```

> **Warning:** This step changes the system.
**Step 2: Reload only the bad file** (as `oracle`, OS)

```bash
cp email.bad email_fix.dat
# correct the lines then load again
```

**Challenge:** Which option loads a file with a header line?

<details><summary>Answer</summary>

OPTIONS (SKIP=1) at the top of the control file or SKIP=1 on the command line.

</details>

### DP-11: External table with ORACLE_LOADER

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Query two text files with SQL.

**You need:** TEST_DIR; Two country files

**Step 1: Create the files and table** (as `oracle`, OS and SQL*Plus)

```bash
vi /u01/DUMP/Countries1.txt /u01/DUMP/Countries2.txt
# create table countries_ext ... ORGANIZATION EXTERNAL (TYPE ORACLE_LOADER ...) LOCATION ('Countries1.txt','Countries2.txt');
```

> **Warning:** This step changes the system.
**Step 2: Query** (as `oracle`, SQL*Plus)

```sql
select * from countries_ext;
select count(*) from countries_ext;
```

Sample output (your names and numbers will differ):

```text
7 rows selected.
```

**Step 3: Break it** (as `oracle`, OS and SQL*Plus)

```sql
mv /u01/DUMP/Countries1.txt /u01/DUMP/Countries1.txt_backup
select * from countries_ext;
mv /u01/DUMP/Countries1.txt_backup /u01/DUMP/Countries1.txt
```

Sample output (your names and numbers will differ):

```text
ORA-29913
ORA-29400
KUP-04040: file Countries1.txt in TEST_DIR not found
```

> **Warning:** This step changes the system.
**Predict:** If you append a new line to Countries2.txt, is it visible at once?

<details><summary>Answer</summary>

Yes; the files are read at query time.

</details>

### DP-12: Load from an external table and unload with ORACLE_DATAPUMP

*45 minutes, Advanced. Run as `oracle`.*

**Goal:** Use external tables for ETL.

**You need:** DP-11; HR schema

**Step 1: Direct path insert** (as `oracle`, SQL*Plus)

```sql
create table countries_int as select * from countries_ext where 1=0;
insert /*+ APPEND */ into countries_int select * from countries_ext;
commit;
```

> **Warning:** This step changes the system.
**Step 2: Unload to a Data Pump file** (as `oracle`, SQL*Plus)

```sql
create table ext_emp_results organization external (type oracle_datapump default directory test_dir location ('emp1.exp')) as select first_name, last_name from hr.employees;
select count(*) from ext_emp_results;
```

> **Warning:** This step changes the system.
**Observe:** What is in the dictionary for the external table?

<details><summary>Answer</summary>

Only its definition (dba_external_tables, dba_external_locations); the data stays in the files.

</details>

**Troubleshooting:** The external table returns no rows but the file has data. First action?

<details><summary>Answer</summary>

Read the log and bad files in the directory; check delimiters and field definitions and the REJECT LIMIT.

</details>

### DP-13: Data Pump troubleshooting drill

*35 minutes, Advanced. Run as `oracle`.*

**Goal:** Fix five failures from the error text.

**You need:** Lab

**Step 1: Partner injects faults** (as `oracle`, Lab)

```bash
# examples: revoke directory grant, wrong table name, no quota on the target tablespace, full disk, typo in a parameter
```

> **Warning:** This step changes the system.
**Step 2: Diagnose** (as `oracle`, OS and SQL*Plus)

```sql
more /u01/DUMP/*.log
select * from dba_directories;
select * from dba_datapump_jobs;
```

**Troubleshooting:** ORA-39087: directory name TEST_DIR is invalid. First action?

<details><summary>Answer</summary>

Check the directory exists in dba_directories (spelling and case) and that you have READ, WRITE.

</details>

**Troubleshooting:** The job stays in NOT RUNNING state in dba_datapump_jobs. First action?

<details><summary>Answer</summary>

Attach and continue or KILL_JOB; orphaned master tables can be dropped after the job is removed.

</details>

**Knowledge check:** Tick the best first step.

<details><summary>Answer</summary>

Read the log file.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Directory | `create directory d as '/path'; grant read, write on directory d to u;` |
| Table export | `expdp u tables=S.T directory=d dumpfile=t.dmp logfile=t.log` |
| Schema export | `expdp u schemas=S ... ; full=y for all` |
| Import actions | `TABLE_EXISTS_ACTION=SKIP\|APPEND\|TRUNCATE\|REPLACE` |
| Remap | `REMAP_SCHEMA=A:B ; REMAP_TABLE=S.T:T2 ; REMAP_TABLESPACE` |
| Job control | `STOP_JOB; expdp ATTACH=job; CONTINUE_CLIENT; KILL_JOB` |
| Parallel | `parallel=4 dumpfile=x_%U.dmp` |
| SQL*Loader | `sqlldr parfile=x.par (control, data, log, bad, direct)` |
| External table | `ORGANIZATION EXTERNAL (TYPE ORACLE_LOADER DEFAULT DIRECTORY d ACCESS PARAMETERS (...) LOCATION ('f'))` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-39166 / ORA-31655 | Object not found: check owner and name |
| ORA-39151 | Table exists: TABLE_EXISTS_ACTION |
| ORA-31684 | User exists: expected or REMAP_SCHEMA |
| ORA-39087 / ORA-39002 | Directory missing or not granted |
| KUP-04040 / ORA-29913 | External table file missing in directory |
| SQL*Loader rejected rows | Read email.log and the bad file; fix data or control file |

## Check your understanding

**Data Pump and loaders**

1. Where is the dump file written?
   <details><summary>Answer</summary>

   In the database server's directory object

   </details>
2. Which TABLE_EXISTS_ACTION values exist?
   <details><summary>Answer</summary>

   SKIP, APPEND, TRUNCATE, REPLACE

   </details>
3. How do you pause and resume a job?
   <details><summary>Answer</summary>

   STOP_JOB, then expdp ATTACH=job and CONTINUE_CLIENT or START_JOB

   </details>
4. Which SQL*Loader mode is faster?
   <details><summary>Answer</summary>

   Direct path

   </details>
5. What does an external table store in the dictionary?
   <details><summary>Answer</summary>

   Metadata only

   </details>
6. Which error means a file in the directory is missing?
   <details><summary>Answer</summary>

   KUP-04040 with ORA-29913

   </details>
7. Can you run expdp from a standby?
   <details><summary>Answer</summary>

   No

   </details>

### Key takeaways

- Directory object first, then expdp or impdp
- Tables, schemas, full: choose the mode
- REMAP and TABLE_EXISTS_ACTION control import
- STOP_JOB and ATTACH make jobs restartable
- SQL*Loader loads files; check bad and log files
- External tables query files through SQL

## References

**Oracle documentation**

- Database Utilities 19c: Data Pump Export and Import, SQL*Loader, External Tables
- SQL Language Reference: CREATE TABLE ... ORGANIZATION EXTERNAL
- Database Error Messages 19c

**material**

- (real runs)

**Related modules**

- 08 Users (quotas)
- 10 RMAN
- 13 Upgrade (Data Pump as a method)
- 09 Multitenant (PDB import)
