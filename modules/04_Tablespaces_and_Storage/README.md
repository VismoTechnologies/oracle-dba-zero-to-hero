# Module 04: Tablespaces and Storage

> Blocks, extents, segments, tablespaces, datafiles, bigfile, OMF and space problems

## What you will learn

**Understand**

- Datafile, tablespace, segment, extent, block
- Block size and its effect
- High water mark, row chaining and migration

**Manage**

- Create, resize, extend and drop tablespaces
- Move and rename datafiles
- Bigfile, temp, undo and OMF

**Care for**

- Quotas and default tablespaces
- Free space and growth
- Fix common space errors

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. Locally managed tablespaces with ASSM are the default. Online datafile move needs 12c or later. ALTER TABLE MOVE ONLINE needs 12.2 or later. lab used 8K blocks and OMF on DEVDB.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Logical versus physical storage

- **Tablespace (logical):** A named container for segments; assigned to users
- **Segment:** Storage for one object: table, index, partition, LOB, undo, temp
- **Extent:** A set of contiguous data blocks added to a segment
- **Data block:** Smallest unit of I/O and storage (2K to 32K; default 8K)
- **Datafile (physical):** OS or ASM file that stores the tablespace

**Chain**

- Datafiles > tablespaces
- Tablespaces > segments
- Segments > extents
- Extents > blocks

### How table data is stored

- **A user creates a table:** mallik creates STUDENT and EMP in the USERS tablespace
- **Table = segment:** STUDENT segment and EMP segment inside USERS
- **Segment grows in extents:** Extents of various sizes made of 8K blocks
- **Stored in users01.dbf:** The datafile of the USERS tablespace

**Notes**

- mallik/mallik default tablespace USERS
- USERS is stored in one or more datafiles

### Segments, extents and blocks

| Term | Definition |
|---|---|
| Segment | Collection of extents for one database object; lives in one tablespace |
| Extent | Collection of data blocks allocated together; 64 KB, 96 KB and so on in the slide example |
| Data block | Smallest unit; maps to one or more OS disk blocks |
| Datafile | Physical file that holds the blocks of a tablespace |
| Tablespace | Logical group of one or more datafiles |

> **Note:** Segments are collections of extents; extents are collections of data blocks.

### Database block layout

- **Block header:** Block address, type, transaction slots (ITL)
- **Table and row directory:** Which tables and rows are in the block
- **Free space:** Shared by new rows and growth of updated rows
- **Row data:** Row pieces stored from the bottom of the block upwards

**Growth**

- Header grows down
- Row data grows up
- Free space sits in the middle

> **Note:** See Oracle Database Concepts, data blocks.

### Block size: what to choose

| Smaller blocks (8K) | Larger blocks (16K, 32K) |
|---|---|
| Good for OLTP and many small DML operations | Good for reporting, warehouse scans and wide rows |
| Less buffer cache waste per row read | Fewer I/Os per scan |
| Max smallfile datafile 32 GB | Max smallfile datafile 64 GB or 128 GB |

> **Note:** View: 8K for OLTP, 16K or 32K for OLAP. The default db_block_size is set at database creation and cannot be changed.

### Maximum datafile size by block size

| Block size | Smallfile tablespace | Bigfile tablespace |
|---|---|---|
| 2K | 4194303 blocks x 2K = 8 GB | 8 TB |
| 4K | 16 GB | 16 TB |
| 8K | 32 GB | 32 TB |
| 16K | 64 GB | 64 TB |
| 32K | 128 GB | 128 TB |

> **Important:** A bigfile tablespace with 8K blocks holds a 32 TB datafile; with 32K blocks 128 TB.

### Which block size does this database use?

*SQL*Plus as sysdba; observed on DEVDB*

```sql
SQL> show parameter db_block_size
db_block_size            integer   8192
SQL> select tablespace_name, block_size, status, contents, bigfile from dba_tablespaces;
SQL> select name, bytes/1024/1024 mb, block_size from v$datafile;
```

> **Note:** Dbf about 5 MB at that time.

> **Note:** 32 GB per datafile at 8K blocks: ten terabytes would need 320 files in a smallfile tablespace (example).

### Tablespaces in a typical database

| Tablespace | Contains | Notes |
|---|---|---|
| SYSTEM | Data dictionary, core objects | Mandatory, always online, no application data |
| SYSAUX | AWR, EM, other components | Mandatory, always online |
| UNDOTBS1 | Undo for rollback and read consistency | Automatic undo management |
| TEMP | Sort, hash and temp table work | Tempfiles |
| USERS | Default permanent tablespace for users | mallik uses it |
| EXAMPLE | Sample schemas (optional) | Lab database |

> **Note:** Critical datafiles quiz: SYSTEM, SYSAUX and UNDO; a lost temp file is easy to replace.

### Locally managed versus dictionary managed

|   | Locally managed (LMT) | Dictionary managed (DMT) |
|---|---|---|
| Extent tracking | Bitmap in the datafile header | Free and used extent tables in the data dictionary |
| Speed | No dictionary updates | Recursive SQL on allocate and free |
| Fragmentation | Uniform or system-allocated sizes | Needs coalescing |
| Status | Default and recommended | Deprecated; cannot be created if SYSTEM is local |

> **Note:** Extent_management). New tablespaces are locally managed.

### Extent and segment space options

**Extent management**

- AUTOALLOCATE: Oracle picks sizes (64K, 1M, 8M, 64M)
- UNIFORM SIZE n: every extent n bytes

**Segment space management**

- AUTO (ASSM): bitmaps, recommended
- MANUAL: freelists, old style

**Needs ASSM**

- Shrink space
- Bigfile (except undo, temp, system)
- Online segment shrink

### Create a tablespace

*SQL*Plus as sysdba; commands from the lab*

```sql
SQL> CREATE TABLESPACE test1 DATAFILE '/u01/app/oracle/oradata/DEVDB/datafile/test1.dbf' SIZE 10M;
SQL> CREATE TABLESPACE test7 DATAFILE '/u01/app/oracle/oradata/DEVDB/test7.dbf' SIZE 10M
 EXTENT MANAGEMENT LOCAL UNIFORM SIZE 1M;
SQL> CREATE TABLESPACE test8 DATAFILE '/u01/app/oracle/oradata/DEVDB/test8.dbf' SIZE 10M AUTOEXTEND ON;
SQL> select tablespace_name, file_name, bytes from dba_data_files;
```

> **Note:** Lab: TEST1 to TEST9 tablespaces with small sizes.

> **Warning:** SIZE is required for a file when OMF is not on: CREATE TABLESPACE ... DATAFILE 'x'; fails.

### Grow a tablespace

*SQL*Plus as sysdba*

```sql
SQL> alter database datafile '/u01/app/oracle/oradata/DEVDB/datafile/test1.dbf' resize 100M;
SQL> alter database datafile '/u01/app/oracle/oradata/DEVDB/datafile/test1.dbf' autoextend on next 10M maxsize 2G;
SQL> alter tablespace test1 add datafile '/u01/app/oracle/oradata/DEVDB/datafile/test1b.dbf' size 100M autoextend on;
SQL> select file_name, autoextensible, maxbytes/1024/1024 max_mb from dba_data_files;
```

> **Note:** Order: resize manually, then autoextend, then add another datafile when the file reaches its maximum.

> **Warning:** Always set MAXSIZE with AUTOEXTEND so one runaway load cannot fill the disk.

### Tablespace is full: what do I do?

1. **Autoextend on?:** dba_data_files.autoextensible
2. **Room under maxbytes?:** Otherwise raise maxsize or resize
3. **At 32 GB (8K block)?:** Smallfile limit reached
4. **Add a datafile:** alter tablespace ... add datafile
5. **Or move data:** Table move, purge, compress

> **Note:** When every datafile is at its limit, the only choice left is a new datafile.

### Bigfile tablespace

*SQL*Plus as sysdba; observed in the lab*

```sql
SQL> CREATE TABLESPACE test2 DATAFILE '/u01/.../ts_test2.dbf' SIZE 33G;
fails with 8K blocks: a smallfile cannot exceed 32 GB
SQL> CREATE BIGFILE TABLESPACE test2 DATAFILE '/u01/.../ts_test2.dbf' SIZE 33G;
SQL> select tablespace_name, bigfile from dba_tablespaces;
SQL> alter tablespace test2 resize 100G;
```

> **Note:** SIZE 33G needed BIGFILE; one datafile only.

> **Warning:** Check free disk before creating huge files; the OS may allocate the full size.

### Smallfile versus bigfile

| Smallfile (normal) | Bigfile |
|---|---|
| Several datafiles per tablespace | Exactly one datafile up to 32 TB at 8K |
| Each file up to 32 GB at 8K blocks | Fewer files to manage; operations by tablespace |
| Classic choice, flexible | Intended for ASM or striped volumes |

> **Important:** View: bigfile for OLAP or warehouse, smallfile for OLTP. Oracle's guidance is about storage: use bigfile with ASM or striped volumes; avoid on systems that cannot stripe.

### Datafile size limits by block size

- Smallfile: 4194303 blocks per file, so 8 GB at 2K up to 128 GB at 32K.
- Bigfile: 4294967295 blocks, up to 128 TB with 32K blocks.

### Oracle-Managed Files (OMF)

**Idea**

- Specify operations by object, not by file name
- Oracle names and places the files
- Oracle deletes the files when the object is dropped

**Parameters**

- DB_CREATE_FILE_DEST: datafiles and temp files
- DB_CREATE_ONLINE_LOG_DEST_n: redo and control files
- DB_RECOVERY_FILE_DEST: fast recovery area

**Effect**

- CREATE TABLESPACE test3; works with no file clause
- File names look like o1_mf_test3_<id>_.dbf
- Disable by setting the parameter to ''

> **Note:** OMF is on in the lab database for ASM and when db_create_file_dest is set.

### OMF initialization parameters

- DB_CREATE_FILE_DEST: default location for datafiles and temp files.
- DB_CREATE_ONLINE_LOG_DEST_n: redo log files and control files.
- DB_RECOVERY_FILE_DEST: default fast recovery area.

### Enable and disable OMF (lab)

*SQL*Plus as sysdba; practice database*

```sql
SQL> show parameter db_create_file_dest
SQL> alter system set db_create_file_dest='/u01/app/oracle/oradata' scope=both sid='*';
SQL> create tablespace test4;
SQL> alter system set db_create_file_dest='' scope=both sid='*';
SQL> create tablespace test5;
ORA-02199: missing DATAFILE/TEMPFILE clause
SQL> create tablespace test5 datafile '/u01/app/oracle/oradata/DEVDB/datafile/test5.dbf' size 1M;
```

> **Note:** With OMF off, a file name and SIZE were required.

> **Tip:** With OMF the default datafile size is 100 MB, autoextend on, unlimited.

### Datafile and tablespace operations

| Goal | Command |
|---|---|
| Take a tablespace offline or online | alter tablespace t offline normal; alter tablespace t online; |
| Read only | alter tablespace t read only; alter tablespace t read write; |
| Rename a tablespace | alter tablespace t rename to t2; |
| Move a datafile online (12c+) | alter database move datafile '/old/f.dbf' to '/new/f.dbf'; |
| Rename with the old method | alter tablespace t offline; mv file; alter tablespace t rename datafile 'old' to 'new'; alter tablespace t online; |
| Drop a datafile (empty) | alter tablespace t drop datafile '/path/f.dbf'; |
| Drop tablespace and files | drop tablespace t including contents and datafiles; |

> **Warning:** SYSTEM and active undo cannot go offline. DROP TABLESPACE without INCLUDING CONTENTS fails if objects exist; without AND DATAFILES the OS file stays (non-OMF).

### Drop tablespaces (lab)

*SQL*Plus as sysdba; practice database*

```sql
SQL> CREATE TABLESPACE test3 DATAFILE '/u01/app/oracle/oradata/DEVDB/test3.dbf' SIZE 1M;
SQL> drop tablespace test3;
SQL> drop tablespace test3 including contents;
SQL> drop tablespace test3 including contents and datafiles;
SQL> SELECT tablespace_name, file_name, status FROM dba_data_files;
```

> **Note:** This lab uses the three forms to show what remains on disk.

> **Warning:** Only the last form removes the OS file when OMF is not used.

### Temporary tablespaces

| Item | Detail |
|---|---|
| Purpose | Sorts, hash joins, temporary tables and indexes that do not fit in PGA |
| File type | Tempfiles (v$tempfile, dba_temp_files); not in backups of datafiles |
| Default | ALTER DATABASE DEFAULT TEMPORARY TABLESPACE name; |
| Group | Several temp tablespaces can form a group for parallel workloads |
| Create | CREATE TEMPORARY TABLESPACE temp2 TEMPFILE '/path/t2.dbf' SIZE 500M; |
| Check use | select * from v$tempseg_usage; |

### Undo tablespace

| Item | Detail |
|---|---|
| Purpose | Holds old values for rollback, read consistency and flashback |
| Parameters | UNDO_MANAGEMENT=AUTO; UNDO_TABLESPACE=UNDOTBS1; UNDO_RETENTION=900 seconds default |
| Create | CREATE UNDO TABLESPACE undotbs2 DATAFILE '...' SIZE 500M; |
| Switch | ALTER SYSTEM SET undo_tablespace=undotbs2; |
| Size | Large enough for peak transactions and retention |

### Users, default tablespace and quota

| Task | Command |
|---|---|
| Default tablespace of a user | select username, default_tablespace, temporary_tablespace from dba_users where username='MALLIK'; |
| Set default | alter user mallik default tablespace users; |
| Give quota | alter user mallik quota 500M on users; |
| Unlimited quota | alter user mallik quota unlimited on users; |
| See quotas | select * from dba_ts_quotas where username='MALLIK'; |

> **Note:** Quota limits the space a user may consume in a tablespace; mallik had USERS as the default tablespace.

### High water mark (HWM)

- **Below the HWM:** Blocks that were formatted for the segment
- **Above the HWM:** Unformatted blocks never used
- **Full table scan:** Reads every block up to the HWM, even if rows were deleted
- **Reset it:** TRUNCATE, ALTER TABLE MOVE, or SHRINK SPACE

**Key point**

- Fragmentation after heavy DML
- Fix: table move, table shrink, export and import

> **Important:** Common misconception: 'any insert always goes above the HWM'. A conventional insert reuses free space below the HWM; direct-path inserts load above it.

### Row chaining and row migration

|   | Chaining | Migration |
|---|---|---|
| When | A row is too big for one block (at insert) | An update makes a row grow and the block is full |
| What | Row split into pieces across blocks | Whole row moves to another block; a pointer stays |
| Remedy | Larger block size tablespace for wide rows | Higher PCTFREE; reorganise the table |
| Detect | ANALYZE ... LIST CHAINED ROWS; table fetch continued row | Same |
|  | Move EMP to a 16K tablespace | alter table emp pctfree 30; |

> **Important:** Common misconception: 'pct_free = 3k/2k'. PCTFREE is a percentage of the block (for example 20 or 30), not a size.

### A 16K tablespace and moving a table

*SQL*Plus as sysdba*

```sql
SQL> alter system set db_16k_cache_size = 64M scope=both;
SQL> CREATE TABLESPACE test_16k_ts DATAFILE '/u01/oradata/TSH1/test_16k_ts01.dbf' SIZE 10M BLOCKSIZE 16K;
SQL> create table mallik.emp_16k (slno number, name varchar2(15)) tablespace test_16k_ts;
SQL> alter table mallik.emp move tablespace test_16k_ts;
SQL> alter table mallik.emp pctfree 30;
```

> **Important:** Without db_16k_cache_size the create fails with ORA-29339: tablespace block size does not match configured block sizes.

> **Warning:** After MOVE, rebuild unusable indexes (alter index ... 2 and later.

### Space reclaim methods

| Method | Command | Needs |
|---|---|---|
| Table move | alter table t move [online]; | Indexes rebuilt; downtime for DML if not ONLINE |
| Shrink space | alter table t enable row movement; alter table t shrink space [cascade]; | ASSM tablespace; no downtime |
| Export and import | expdp then impdp (module 16) | Outage window |
| Truncate | truncate table t; | Removes all rows |
| Resize datafile | alter database datafile 'f' resize n; | Free space at the end of the file |

### Dictionary views for storage

| View | Shows |
|---|---|
| DBA_TABLESPACES, V$TABLESPACE | Tablespace type, block size, bigfile, status |
| DBA_DATA_FILES, V$DATAFILE | Datafiles, size, autoextend, file id |
| DBA_TEMP_FILES, V$TEMPFILE | Tempfiles |
| DBA_FREE_SPACE | Free extents in permanent tablespaces |
| DBA_SEGMENTS, DBA_EXTENTS | Allocated space by segment and extent |
| DBA_TABLESPACE_USAGE_METRICS | Used percent per tablespace including autoextend |
| DBA_TS_QUOTAS, DBA_USERS | Quotas and default tablespaces |

> **Note:** V$tablespace, v$datafile, dba_data_files, dba_users.

### How full are my tablespaces?

*SQL*Plus as sysdba*

```sql
SQL> select tablespace_name, round(used_percent,1) used_pct, round(tablespace_size*8192/1024/1024) size_mb
   from dba_tablespace_usage_metrics order by used_percent desc;
SQL> select tablespace_name, round(sum(bytes)/1024/1024) free_mb from dba_free_space group by tablespace_name;
SQL> select segment_name, segment_type, round(bytes/1024/1024) mb from dba_segments where owner='MALLIK' order by bytes desc;
```

> **Note:** Dba_tablespace_usage_metrics reports sizes in blocks and accounts for autoextend.

> **Tip:** Alert at 85 percent used; critical at 95 percent.

### Common space errors

| Error | Meaning | Action |
|---|---|---|
| ORA-01653 | Table cannot extend: tablespace full | Resize, add datafile or free space |
| ORA-01654 | Index cannot extend | Same as above |
| ORA-01652 | Unable to extend temp segment | Grow TEMP or tune the sort |
| ORA-01650 / ORA-30036 | Rollback or undo cannot extend | Grow undo or tune the load |
| ORA-01658 | Cannot create initial extent | Free space missing |
| ORA-01536 | Space quota exceeded | Raise the user quota |
| ORA-01549 | Tablespace not empty on drop | Use INCLUDING CONTENTS |
| ORA-29339 | Block size has no matching cache | Set db_nk_cache_size |

> **Note:** ORA-02199 (missing DATAFILE clause) was seen in the lab with OMF disabled.

### Scenario: ORA-01653 on month-end load

- **Report:** The month-end load fails with ORA-01653 on table SALES.
- **DBA:** Which tablespace is it and is autoextend on?
- **Report:** DATA_TS, autoextend on, but maxsize 32G reached.
- **DBA:** Add a datafile, then review growth. Or use a bigfile tablespace for the next one.

### Scenario: the 10 TB table

- **Report:** We need a 10 TB SALES table.
- **DBA:** A smallfile tablespace at 8K needs about 320 datafiles.
- **Report:** That is a lot of files.
- **DBA:** Use a bigfile tablespace on ASM: one 10 TB datafile, managed as one unit.

### Best practices

**Design**

- Separate tablespaces for data, index, LOB and temp
- Use locally managed with ASSM
- Do not put application data in SYSTEM or SYSAUX

**Operate**

- Autoextend with a MAXSIZE
- Monitor used percent and growth
- Use OMF for consistent naming

**Protect**

- Back up before drop or move
- Test shrink on a copy first
- Document block sizes and nK caches

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### TBS-01: Read the tablespace and datafile layout

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Map tablespaces to datafiles and users.

**You need:** Lab database

**Step 1: Query** (as `oracle`, SQL*Plus)

```sql
show parameter db_block_size
select tablespace_name, block_size, status, bigfile from dba_tablespaces;
select tablespace_name, file_name, bytes/1024/1024 mb, autoextensible from dba_data_files;
select username, default_tablespace, temporary_tablespace from dba_users where username='HR';
```

Illustrative output (your names and numbers will differ):

```text
db_block_size integer 8192
USERS  o1_mf_users_..dbf
```

**Observe:** Which tablespace does the HR user use for tables by default?

<details><summary>Answer</summary>

The value of default_tablespace, typically USERS.

</details>

### TBS-02: Create, resize and drop a tablespace

*30 minutes, Beginner. Run as `oracle`.*

**Goal:** Practice the basic lifecycle.

**You need:** Practice database

**Step 1: Create** (as `oracle`, SQL*Plus)

```sql
create tablespace test1 datafile '/u01/app/oracle/oradata/DEVDB/datafile/test1.dbf' size 10M;
select tablespace_name, file_name, bytes from dba_data_files where tablespace_name='TEST1';
```

> **Warning:** This step changes the system.
**Step 2: Resize and autoextend** (as `oracle`, SQL*Plus)

```sql
alter database datafile '/u01/app/oracle/oradata/DEVDB/datafile/test1.dbf' resize 100M;
alter database datafile '/u01/app/oracle/oradata/DEVDB/datafile/test1.dbf' autoextend on next 10M maxsize 500M;
```

> **Warning:** This step changes the system.
**Step 3: Drop** (as `oracle`, SQL*Plus and OS)

```bash
drop tablespace test1 including contents and datafiles;
ls /u01/app/oracle/oradata/DEVDB/datafile/test1.dbf
```

> **Warning:** This step changes the system.
**Predict:** What does ls show after the drop, and why?

<details><summary>Answer</summary>

No such file: AND DATAFILES removed the OS file.

</details>

### TBS-03: Add a datafile and read the limits

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Extend a tablespace by adding a file.

**You need:** Practice database

**Step 1: Add** (as `oracle`, SQL*Plus)

```sql
create tablespace test8 datafile '/u01/app/oracle/oradata/DEVDB/test8.dbf' size 10M autoextend on;
alter tablespace test8 add datafile '/u01/app/oracle/oradata/DEVDB/test8_2.dbf' size 100m autoextend on;
alter database datafile '/u01/app/oracle/oradata/DEVDB/test8_2.dbf' resize 200M;
```

> **Warning:** This step changes the system.
**Step 2: Check** (as `oracle`, SQL*Plus)

```sql
select file_name, bytes/1024/1024 mb, maxbytes/1024/1024 max_mb from dba_data_files where tablespace_name='TEST8';
```

**Knowledge check:** Tick the true statements.

<details><summary>Answer</summary>

True: 1 and 3.

</details>

### TBS-04: Bigfile tablespace

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** See why a 33 GB smallfile fails and a bigfile works.

**You need:** Practice database with free disk or sparse files

> **Warning:** Check free disk before running. The file may allocate fully.
**Step 1: Try both** (as `oracle`, SQL*Plus)

```sql
create tablespace test9 datafile '/u01/app/oracle/oradata/DEVDB/test9.dbf' size 33G;
create bigfile tablespace test9 datafile '/u01/app/oracle/oradata/DEVDB/test9.dbf' size 33G;
select tablespace_name, bigfile from dba_tablespaces where tablespace_name='TEST9';
drop tablespace test9 including contents and datafiles;
```

Illustrative output (your names and numbers will differ):

```text
ORA-01144: File size (4325376 blocks) exceeds maximum of 4194303 blocks
```

> **Warning:** This step changes the system.
**Observe:** What limit did the first create hit?

<details><summary>Answer</summary>

The 4194303 block limit per smallfile datafile: 32 GB at 8K.

</details>

### TBS-05: OMF on and off

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create tablespaces with and without OMF.

**You need:** Practice database

**Step 1: OMF on** (as `oracle`, SQL*Plus)

```sql
alter system set db_create_file_dest='/u01/app/oracle/oradata' scope=both;
create tablespace test4;
select file_name from dba_data_files where tablespace_name='TEST4';
```

> **Warning:** This step changes the system.
**Step 2: OMF off** (as `oracle`, SQL*Plus)

```sql
alter system set db_create_file_dest='' scope=both;
create tablespace test5;
create tablespace test5 datafile '/u01/app/oracle/oradata/DEVDB/datafile/test5.dbf' size 1M;
```

Illustrative output (your names and numbers will differ):

```text
ORA-02199: missing DATAFILE/TEMPFILE clause
```

> **Warning:** This step changes the system.
**Observe:** What did the OMF file name look like?

<details><summary>Answer</summary>

o1_mf_test4_<unique>_.dbf under .../DEVDB/datafile.

</details>

### TBS-06: Move and rename a datafile online

*25 minutes, Advanced. Run as `oracle`.*

**Goal:** Relocate a datafile without taking it offline.

**You need:** Practice tablespace and 12c+

**Step 1: Move** (as `oracle`, SQL*Plus)

```sql
alter database move datafile '/u01/app/oracle/oradata/DEVDB/test8.dbf' to '/u01/app/oracle/oradata/DEVDB/test8_moved.dbf';
select file_name from dba_data_files where tablespace_name='TEST8';
```

> **Warning:** This step changes the system.
**Challenge:** How would you do this on 11g?

<details><summary>Answer</summary>

Take the tablespace offline, move the file with mv, run alter tablespace rename datafile, then bring it online.

</details>

### TBS-07: Block sizes: 16K tablespace

*25 minutes, Advanced. Run as `oracle`.*

**Goal:** Create a non-default block size tablespace.

**You need:** Practice database

**Step 1: Try without cache** (as `oracle`, SQL*Plus)

```sql
create tablespace test_16k_ts datafile '/u01/app/oracle/oradata/DEVDB/test_16k_ts01.dbf' size 10M blocksize 16K;
```

Illustrative output (your names and numbers will differ):

```text
ORA-29339: tablespace block size 16384 does not match configured block sizes
```

> **Warning:** This step changes the system.
**Step 2: Fix and create** (as `oracle`, SQL*Plus)

```sql
alter system set db_16k_cache_size=64M scope=both;
create tablespace test_16k_ts datafile '/u01/app/oracle/oradata/DEVDB/test_16k_ts01.dbf' size 10M blocksize 16K;
create table mallik.emp_16k (slno number, name varchar2(15)) tablespace test_16k_ts;
```

> **Warning:** This step changes the system.
**Predict:** Why must the 16K cache exist first?

<details><summary>Answer</summary>

Blocks of that size must be cached; the standard cache only holds db_block_size blocks.

</details>

### TBS-08: Row chaining and migration

*35 minutes, Advanced. Run as `oracle`.*

**Goal:** Create migrated rows and see the effect of PCTFREE.

**You need:** Practice schema

**Step 1: Create and update** (as `oracle`, SQL*Plus)

```sql
create table mallik.mig (id number, note varchar2(2000)) pctfree 1;
insert into mallik.mig select level, 'x' from dual connect by level<=2000;
commit;
update mallik.mig set note = rpad('y',1500,'y');
commit;
```

> **Warning:** This step changes the system.
**Step 2: Detect** (as `oracle`, SQL*Plus)

```sql
@?/rdbms/admin/utlchain.sql
analyze table mallik.mig list chained rows into chained_rows;
select count(*) from chained_rows where table_name='MIG';
```

Illustrative output (your names and numbers will differ):

```text
COUNT(*) > 0 (migrated rows are listed too)
```

> **Warning:** This step changes the system.
**Step 3: Fix** (as `oracle`, SQL*Plus)

```sql
alter table mallik.mig pctfree 30;
alter table mallik.mig move;
```

> **Warning:** This step changes the system.
**Observe:** Why does a higher PCTFREE reduce migration?

<details><summary>Answer</summary>

Each block keeps free space for rows to grow during update, so rows do not have to move.

</details>

### TBS-09: Shrink a fragmented table

*30 minutes, Advanced. Run as `oracle`.*

**Goal:** Reclaim space after deletes.

**You need:** ASSM tablespace; Practice schema

**Step 1: Create waste** (as `oracle`, SQL*Plus)

```sql
create table mallik.waste tablespace users as select * from dba_objects;
delete from mallik.waste where mod(object_id,2)=0;
commit;
select blocks from dba_segments where owner='MALLIK' and segment_name='WASTE';
```

> **Warning:** This step changes the system.
**Step 2: Shrink** (as `oracle`, SQL*Plus)

```sql
alter table mallik.waste enable row movement;
alter table mallik.waste shrink space cascade;
select blocks from dba_segments where owner='MALLIK' and segment_name='WASTE';
```

> **Warning:** This step changes the system.
**Predict:** Does shrink need downtime?

<details><summary>Answer</summary>

No. It works online, but it needs row movement enabled and an ASSM tablespace.

</details>

### TBS-10: Quotas and default tablespace

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Limit what a user can store.

**You need:** Practice user

**Step 1: Create user and quota** (as `oracle`, SQL*Plus)

```sql
create user qtest identified by <password> default tablespace users quota 1M on users;
grant create session, create table to qtest;
select * from dba_ts_quotas where username='QTEST';
```

> **Warning:** This step changes the system.
**Step 2: Hit the quota** (as `oracle`, SQL*Plus)

```sql
connect qtest/<password>
create table big as select * from all_objects;
```

Illustrative output (your names and numbers will differ):

```text
ORA-01536: space quota exceeded for tablespace 'USERS'
```

**Troubleshooting:** A user reports ORA-01536. What is the fix and why not just grant unlimited tablespace?

<details><summary>Answer</summary>

Raise the quota on that tablespace. Unlimited tablespace is a broad system privilege; avoid it.

</details>

### TBS-11: Temp and undo tablespaces

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create and switch temp and undo tablespaces.

**You need:** Practice database

**Step 1: Temp** (as `oracle`, SQL*Plus)

```sql
create temporary tablespace temp2 tempfile '/u01/app/oracle/oradata/DEVDB/temp2.dbf' size 200M;
alter database default temporary tablespace temp2;
select property_value from database_properties where property_name='DEFAULT_TEMP_TABLESPACE';
```

> **Warning:** This step changes the system.
**Step 2: Undo** (as `oracle`, SQL*Plus)

```sql
show parameter undo
select tablespace_name, status from dba_tablespaces where contents='UNDO';
```

> **Warning:** This step changes the system.
**Challenge:** How do you return the default temp tablespace to TEMP and drop TEMP2?

<details><summary>Answer</summary>

alter database default temporary tablespace temp; then drop tablespace temp2 including contents and datafiles;

</details>

### TBS-12: Space monitoring report

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Write the daily space check.

**You need:** Lab database

**Step 1: Run the checks** (as `oracle`, SQL*Plus)

```sql
select tablespace_name, round(used_percent,1) used_pct from dba_tablespace_usage_metrics order by 2 desc;
select tablespace_name, round(sum(bytes)/1024/1024) free_mb from dba_free_space group by tablespace_name;
select owner, segment_name, round(bytes/1024/1024) mb from dba_segments order by bytes desc fetch first 10 rows only;
```

**Your turn:** Add a WHERE clause that lists only tablespaces above 85 percent.

<details><summary>Answer</summary>

where used_percent > 85 on dba_tablespace_usage_metrics.

</details>

### TBS-13: Space troubleshooting clinic

*25 minutes, Advanced. Run as `oracle`.*

**Goal:** Pick the first action for common space errors.

**You need:** The error table from the slides

**Troubleshooting:** Case 1: ORA-01653 unable to extend table. First action?

<details><summary>Answer</summary>

Identify the tablespace, check autoextend and maxbytes, then resize or add a datafile.

</details>

**Troubleshooting:** Case 2: ORA-01652 temp segment. First action?

<details><summary>Answer</summary>

Check v$tempseg_usage for the heavy session, grow TEMP and tune the SQL.

</details>

**Troubleshooting:** Case 3: DROP TABLESPACE fails with ORA-01549. First action?

<details><summary>Answer</summary>

Use INCLUDING CONTENTS after confirming nothing needed remains; AND DATAFILES to remove files.

</details>

**Knowledge check:** Tick the best habit.

<details><summary>Answer</summary>

Autoextend with MAXSIZE.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Create | `create tablespace t datafile 'f' size 100M autoextend on maxsize 2G;` |
| Add file | `alter tablespace t add datafile 'f' size 100M;` |
| Resize | `alter database datafile 'f' resize 500M;` |
| Autoextend | `alter database datafile 'f' autoextend on next 10M maxsize 2G;` |
| Move file | `alter database move datafile 'old' to 'new';` |
| Bigfile | `create bigfile tablespace t datafile 'f' size 33G;` |
| OMF | `alter system set db_create_file_dest='/path';` |
| Drop | `drop tablespace t including contents and datafiles;` |
| Quota | `alter user u quota 500M on t;` |
| Shrink | `alter table t enable row movement; alter table t shrink space;` |
| Usage | `select * from dba_tablespace_usage_metrics;` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-01653 / 01654 | Cannot extend table or index: add space |
| ORA-01652 | Cannot extend temp segment: grow TEMP |
| ORA-01536 | User quota exceeded: raise quota |
| ORA-29339 | Block size cache missing: set db_nk_cache_size |
| ORA-01549 | Tablespace not empty: INCLUDING CONTENTS |
| ORA-02199 | Missing DATAFILE clause (OMF off) |

## Check your understanding

**structures**

1. What is the smallest unit of storage?
   <details><summary>Answer</summary>

   Data block

   </details>
2. Which object is a collection of extents?
   <details><summary>Answer</summary>

   Segment

   </details>
3. Max smallfile datafile with 8K blocks?
   <details><summary>Answer</summary>

   32 GB

   </details>
4. Max bigfile datafile with 8K blocks?
   <details><summary>Answer</summary>

   32 TB

   </details>
5. Which parameter turns OMF datafile placement on?
   <details><summary>Answer</summary>

   db_create_file_dest

   </details>

**operations**

1. Which clause drops the OS files too?
   <details><summary>Answer</summary>

   AND DATAFILES

   </details>
2. Which error shows a block size without a cache?
   <details><summary>Answer</summary>

   ORA-29339

   </details>
3. Row migration is fixed with what setting?
   <details><summary>Answer</summary>

   Higher PCTFREE

   </details>
4. Which tablespaces must always be online?
   <details><summary>Answer</summary>

   SYSTEM and SYSAUX

   </details>
5. Is OMF helpful for ease of administration?
   <details><summary>Answer</summary>

   True

   </details>

### Key takeaways

- Datafile > tablespace > segment > extent > block
- Choose block size at creation
- Bigfile = one big datafile
- OMF names and cleans files
- Set MAXSIZE on autoextend
- Watch the HWM, chaining and migration

## References

**Oracle documentation**

- Database Administrator's Guide 19c: Managing Tablespaces, Managing Datafiles and Tempfiles
- Database Concepts 19c: Logical storage structures
- Database Reference: DBA_TABLESPACES and related views

**material**

- 
- Blog: ORA-29339 tablespace block size

**Related modules**

- 05 Startup and parameters
- 06 ASM
- 16 Data Pump
