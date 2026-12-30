# Module 06: Oracle ASM (Automatic Storage Management)

> ASM architecture, disk groups, redundancy, rebalance, ASMCMD, ACFS and troubleshooting

**Primary version:** Oracle 19c. Lab server: `oraclelab2` (Grid Infrastructure for a standalone server with ASM).

## Concepts

### Why ASM? Fewer layers between data and disks

- ASM: volume manager + file system for database files

> **Note:** ASM = instance only (memory + background processes). It has no datafiles of its own.

> **Tip:** Fewer layers mean fewer things to tune, patch and fail.

### The big idea: ASM is not in the I/O path

- Metadata: open file, extent map (slow, small)
- Data I/O goes straight to the disks (fast, large)

> **Note:** ASM hands out the map. The database does the I/O itself. That is why ASM performs like raw devices.

### The I/O path in motion: ask once, then go direct

- ASM is idle here: not in the data path.
- Illustrative: numbers only show the idea.

### ASM benefits: what you get out of the box

- Failed database and ASM instances restart automatically when Grid Infrastructure (HAS) is installed.
- External = no copy. Normal = 1 original + 1 copy. High = 1 original + 2 copies.
- Data is spread across all disks of the group to balance the I/O load.
- High-speed read/write plus ASM Cluster File System for non-database files.

> **Note:** Real-world: one pool of raw LUNs serves DEVDB, TESTDB and UATDB. Each database shares disk groups instead of owning separate volumes.

### ASM storage components: from datafile to disk

- Logical view (database)  →  physical view (disks)

> **Lab Result:** /dev/sdc1  →  ASMLib label ASMDISK2  →  ASM disk DATA_0000  →  disk group +DATA  →  +DATA/TESTDB/DATAFILE/SYSTEM.256.1172655059

### ASM instance vs database instance

- Memory (SGA + PGA) + background processes
- Same, plus an ASM cache in the SGA
- None: instance and metadata only
- ORA-01507: database not mounted

> **Deep Dive:** Instructor figure: ASM has ~89 parameters, a database ~450. Check: SELECT COUNT(*) FROM v$parameter;

### Inside the ASM instance: memory and the process crew

- Standard processes also run in ASM:
- Plans rebalances and opens disks
- asm_pmon_+ASM   asm_rbal_+ASM   asm_gmon_+ASM
- ora_asmb_TESTDB  ora_rbal_TESTDB   (database side)

### ASM instance parameters: a small, focused set

- init+ASM.ora  (observed in the lab)
- *.asm_diskstring='/dev/oracleasm/disks/*'
- ASM. The only required parameter
- Disk groups mounted at startup
- Default rebalance speed (1 in lab)
- Memory for ASM operations (12M)

> **Important:** In the lab, asm_diskstring is /dev/oracleasm/disks/* (ASMLib). Sample values such as /dev/sda1 on other slides are examples only. Disks outside asm_diskstring are invisible to ASM.

> **Deep Dive:** ASM_PREFERRED_READ_FAILURE_GROUPS is used in stretched or extended clusters so each node reads from its local failure group. Not set in this lab.

> **Tip:** Check the live values any time: show parameter asm

### Grid Infrastructure startup: what starts what

- oraagent / orarootagent / cssdagent
```
# crsctl check has
```
- CRS-4638: Oracle High Availability Services is online
```
# crsctl stop has
```
```
# crsctl start has
```
```
# systemctl status oracle-ohasd
```

> **Important:** The slide shows an /etc/inittab respawn entry for init.ohasd. That is the older mechanism. On Oracle Linux 7 it is started by systemd.

> **Note:** Troubleshooting reference: MOS Doc ID 1050908.1 (Troubleshoot Grid Infrastructure Startup Issues).

### From power-on to open database: the startup train

- ohasd (Oracle High Availability Services) starts the stack.
- CSS provides cluster synchronization services.
- Disk groups mount automatically.
- The database opens. Users connect.
- Fully automatic with Oracle Restart / HAS.

### Disk groups: one ASM, many databases

- The disk group is the unit you manage: create, mount, grow, drop.

### Inside a disk group: allocation units and extents

- Sizes: 1, 2, 4, 8, 16, 32 or 64 MB
- Chosen when the group is created

> **Lab Result:** SQL-created groups: AU = 1,048,576 bytes (1 MB). Installer-created DATA, OCR and RECO: 4,194,304 bytes (4 MB). The default depends on how the group is created.

### Zoom out: every layer you meet in ASM

- ASM instance: serves many disk groups to many databases
- Disk group: the unit you create, size, mirror and mount
- Failure group: disks that can fail together
- Allocation unit: 1, 2, 4, 8, 16, 32 or 64 MB (set when the group is created)
- A file is a set of extents, an extent is one or more AUs, spread over the disks.

### How a database finds its data: the extent map protocol

- 3  Database reads and writes the disks directly
- 4  After a rebalance ASM sends the updated map

> **Note:** Because the database caches the extent map, ASM is not on the data path after the file is opened.

### Advanced: variable extent sizes and ASM metadata

- Extent size grows with file size
- Partnership and Status Table (PST)

> **Deep Dive:** Not demonstrated in the labs. Extent sizes apply to large files only and need compatible.rdbms 11.1+. Confirm in the Oracle documentation for your version.

### Striping: coarse-grained and fine-grained

- FINE (low latency, 128 KB stripes)
- Whole AUs, one disk after another
- Small stripes across the AUs of the group

> **Important:** Classic Oracle documentation lists control files and online redo logs as fine-grained. The 19c lab showed ONLINELOG = COARSE. Check yours: SELECT name, stripe FROM v$asm_template;

### Striping in motion: one file, four disks

- Start: the file waits in memory
- Round-robin: every disk gets 2 AUs. The load is balanced without any planning.
- Illustrative animation of coarse-grained striping.

### Failure groups: where the mirror copy lives

- Failure group 1  (controller 1)
- Failure group 2  (controller 2)
- The mirror is never in the same failure group as the primary
- Lose a whole failure group and the data is still there

> **Tip:** No FAILGROUP clause? Each disk becomes its own failure group. Fine for a lab, but in production define failure groups per controller or array.

### When a disk fails: offline, repair timer, re-mirror

- Copies re-created from surviving mirrors
- disk_repair_time (check: lsattr)
- Time to bring the disk back or replace it.

> **Tip:** Disk back in time → fast mirror resync: only extents changed while offline are copied.

> **Warning:** Timer expires → ASM drops the disk and rebalances onto the remaining disks.

> **Deep Dive:** failgroup_repair_time (default 24 h) works the same way for a whole failure group. Not demonstrated in the labs.

### Disk failure in motion: the show goes on

- Database instance: reads and writes
- All four disks online. Every extent has two copies, on different disks.
- Disk 3 fails. ASM takes it OFFLINE. The database does not notice.
- Reads are served from the mirror copies.
- Repair timer runs. If the disk returns in time, only changed extents are resynced.
- Timer ended: ASM recreates the lost copies on the surviving disks.
- Redundancy restored. No application error.
- repair timer (disk_repair_time)

### Rebalance: how ASM spreads data when disks change

- Database stays online throughout
- ASM_POWER_LIMIT = 1 in the lab
- Higher power = faster, more I/O
```
ALTER DISKGROUP dgroupA REBALANCE POWER 4;
```
```
SELECT * FROM v$asm_operation;
```

> **Deep Dive:** Higher power can be set per command with REBALANCE POWER n (range depends on version and compatible.asm).

### Rebalance in motion: add a disk, watch extents move

```
ALTER DISKGROUP data ADD DISK '/dev/oracleasm/disks/D5' REBALANCE POWER 1;
```
```
$ asmcmd lsop
```
- Group_Name  Operation  State  Power
- DATA        REBAL      RUN    1
```
$ asmcmd lsop
```
- Only enough data moves to even out the load: roughly one extent in four here.
- Illustrative animation. Real rebalance moves many extents in parallel.

### Disk group attributes you should know

- Minimum ASM version that can mount the group
- Minimum database version that can use it
- Wait before dropping an offline disk
- version-dependent (see lsattr)
- Hint for data, recovery or system placement
- Logical sector size of the group
```
SQL> select name, value from v$asm_attribute where group_number = 1 order by name;
```
```
SQL> ALTER DISKGROUP data SET ATTRIBUTE 'compatible.asm' = '19.0';
```

> **Warning:** Compatibility can only be advanced, never lowered.

### ASM in a cluster: one ASM instance per node

- CSS + group services keep both ASM instances in step

> **Note:** Click 4: foreground and DBW0 processes do their I/O directly to the disks. ASM stays out of the data path.

### One ASM instance, many Oracle homes and versions

- Grid home 19c: ASM instance + CSS

> **Tip:** Rule of thumb: Grid / ASM version is equal to or newer than every database it serves. compatible.rdbms (on the disk group) must not be above the oldest database.

### Two views of the same storage: database and ASM

- ASM file  (+DATA/TESTDB/DATAFILE/SYSTEM.256...)
- File numbers: 1 to 255 are ASM internal (metadata) files, for example the ASM parameter file REGISTRY.253. User files start at 256: SYSTEM.256, SYSAUX.257, UNDOTBS1.258, Current.260.

### Inside an ASM disk: metadata zone and file data

- AU 0 ... AU 2 (metadata zone, simplified)
- AU 3 onward: database file extents (datafile, redo, control file ...)
- Disk header: who am I, which disk group
- Free space table: which AUs are free
- Allocation table: which AUs are used
- Partnership and status table: who is online, who partners with whom
- File directory: where each ASM file's extents are
- Disk directory: the disks in the group
- Active change directory: log of metadata changes
- Continuing operations directory: rebalance and other long operations

> **Deep Dive:** Metadata is copied for safety on newer versions (physical metadata replication, compatible.asm 12.1 or higher). kfed read shows the header.

> **Note:** In the lab: 4 MB AUs on DATA, OCR and RECO, 1 MB on SQL-created groups. The AU size is fixed when the group is created.

### What ASM stores, what it does not, and file names

- Online redo logs, archived logs
- RMAN backup sets, image copies
- Anything that is not an Oracle file type
- ASM supports very large files, so a bigfile tablespace is practical. Check the limits for your release.

> **Lab Result:** Example: SYSTEM.256.1172655059, REGISTRY.253.1172654269 (ASM parameter file).

### See the extent map yourself: X$KFFXP

```
SQL> select xnum_kffxp ext, lxn_kffxp copy, disk_kffxp disk, au_kffxp au
```
- 2  from x$kffxp where group_kffxp = 1 and number_kffxp = 256 order by 1, 2;
- EXT  COPY  DISK    AU     <- illustrative
- -- external redundancy: one copy only (COPY 0)
- -- normal redundancy would also show COPY 1 on another failure group
- 0 primary, 1 and 2 mirror copies
- which allocation unit on that disk

> **Warning:** X$ tables are internal. Learning aid only.

### ASM tools by job: install, administer, debug

```
oracleasm
```
- Linux with ASMLib: createdisk, listdisks
```
asmcmd
```
- files and disk groups from the shell
```
srvctl / crsctl
```
- Oracle Restart and clusterware

### Lab environment: oraclelab2

- oraclelab2  (VirtualBox VM: Oracle Linux, 2 CPU, 8000 MB RAM)
- Operating system: Oracle Linux (el7 packages)
- Existing disk groups (installer, AU 4 MB)
- Practice disks: /dev/sde ... /dev/sdp  (12 x 1 GB, raw)
- root: fdisk, oracleasm, crsctl
- oracle: sqlplus / as sysasm, asmcmd, srvctl
- Environment: . oraenv (+ASM or TESTDB)
- ASMLib disks: /dev/oracleasm/disks/
- oraclelab1: standalone DB, no Grid (contrast only)

### How ASM gets stable disk names: three options

```
oracleasm createdisk labels a partition
```
- Devices appear under /dev/oracleasm/disks/
- Package oracleasm-support (el7)
- Rules map a device to a fixed name
- Set owner and group (oracle:asmadmin)
- Deprecated from 19c (Oracle docs)
- Filtering off on Linux kernel 5.14+

> **Note:** Whatever you use, the goal is the same: a stable path in asm_diskstring, owned by the Grid owner and group.

### Disk discovery: asm_diskstring and the ORA-15031 trio

- asm_diskstring = '/dev/oracleasm/disks/*'
```
oracleasm/D1
```
```
oracleasm/D2
```
```
oracleasm/D3
```
```
SQL> ALTER DISKGROUP dgroupA ADD DISK '/dev/sdn1';
```
- ORA-15032: not all alterations performed
- ORA-15031: disk specification '/dev/sdn1' matches no disks
- ORA-15014: location '/dev/sdn1' is not in the discovery set   <- illustrative
- Diskstring does not match the path (ORA-15031)
- Device binding changed after reboot
- OS header or ASMLib label missing

> **Note:** An empty asm_diskstring means the OS-specific default (for example /dev/raw/raw*, ORCL:* with ASMLib, /dev/rdsk/* on Solaris, /dev/rhdisk* on AIX). Several strings can be listed, so different storage types can be used side by side.

### Preparing a disk for ASM: raw disk to ASM disk

```
oracleasm
```
```
oracleasm createdisk D1 /dev/sde1
```
- /dev/oracleasm/disks/D1
```
oracleasm listdisks
```

> **Warning:** fdisk and createdisk change disks. Run lsblk first. Never touch sda, sdb, sdc or sdd (OS and existing ASM disks).

> **Important:** Plan vs demo: the plan lists D6 = sdk1 and D12. The demo used D6 = sdj1 and only D1-D11. Device letters vary per VM.

### Lab prep: add practice disks in VirtualBox

- 1  File > Tools > Virtual Media Manager
- 2  Create Virtual Hard Disk: choose VDI
- 3  Name Disk1.vdi, set the size, Finish

> **Warning:** Check the size field before Finish. The annotated screenshot says 1 GB but the field shows 3.00 GB. Practice disks are 1 GB each.

> **Tip:** After creating the disks: power off the VM, attach them in VM Settings > Storage, boot, then run lsblk to confirm /dev/sde to /dev/sdp.

### Starting and stopping ASM: four ways, one best practice

```
srvctl
```
```
srvctl stop asm  |  srvctl start asm  |  srvctl status asm
```
- oracle  |  sqlplus / as sysasm
- shutdown immediate   |   startup
- oracle  |  asmcmd
- shutdown --immediate   |   startup
```
crsctl stop has  |  crsctl start has  |  crsctl check has
```

> **Warning:** SHUTDOWN ABORT on an ASM instance that serves running databases crashes them. Stop the databases first.

### Demo: kill SMON and compare Oracle Restart

- oraclelab1: standalone, no Grid Infrastructure
- No restart agent. The instance stays down until the DBA starts it.
- oraclelab2: Oracle Restart (HAS) + ASM
- ora_smon_TESTDB   RESTARTED (new PID)
- ps -ef | grep smon  →  new PID 30823 appears within about a minute

> **Warning:** Lab only. kill -9 on an Oracle background process crashes the instance. Never do this on production.

### crsctl stop has / start has: the dependency dance

- ora.testdb.db   (database)   STOPPED
- ora.DATA / RECO / OCR .dg   (disk groups)   STOPPED
- ora.asm   (ASM instance)   STOPPED
- ora.asm   (ASM instance)   ONLINE
- ora.DATA / RECO / OCR .dg   (disk groups)   ONLINE
- ora.testdb.db   (database)   ONLINE
- ora.testdb.db   (database)   ONLINE
- ora.DATA / RECO / OCR .dg   (disk groups)   ONLINE
- ora.asm   (ASM instance)   ONLINE
```
# crsctl stop has
```
- CRS-2677: Stop of 'ora.testdb.db' succeeded
- CRS-2677: Stop of 'ora.DATA.dg' succeeded
- CRS-2677: Stop of 'ora.asm' succeeded
- CRS-2677: Stop of 'ora.cssd' succeeded
- CRS-4133: Oracle High Availability Services has been stopped.
```
# crsctl check has
```
- CRS-4639: Could not contact Oracle High Availability Services
```
# crsctl start has
```
- CRS-4123: Oracle High Availability Services has been started.

> **Lab Result:** Stopped with srvctl first? HAS does not restart that resource. Start it yourself: srvctl start database -d TESTDB

### The domino chain: why stop and start order matters

```
srvctl stop asm  ->  PRCR-1065 / CRS-2974: dependent resources are still online
```
- STOP: top down. The database falls first, HAS last.
- START: bottom up. HAS, CSS, ASM, disk groups, then the database.

### ASMCMD: a file-system view of ASM

```
$ . oraenv     #c (enter +ASM)
```
```
$ asmcmd -p
```
- State    Type   Rebal  AU       Total_MB  Free_MB  Name
- MOUNTED  EXTERN N      4194304  20476     17372    DATA/
- MOUNTED  EXTERN N      4194304  3068      2968     OCR/
- MOUNTED  EXTERN N      4194304  10236     9500     RECO/
- ASMCMD [+DATA/TESTDB] > cd CONTROLFILE
- ASMCMD [..CONTROLFILE] > ls -l
- CONTROLFILE UNPROT  FINE    Y  Current.260.1172655169
- ASMCMD [..CONTROLFILE] > cd ../DATAFILE ; ls -l
- DATAFILE    UNPROT  COARSE  Y  SYSTEM.256.1172655059

> **Tip:** Other handy commands: lsdsk (disk paths), iostat -G data (I/O per disk group).

### Creating disk groups: three attempts, three lessons

- ORA-15018
- ORA-15167: requires at least 2 failure groups; found only 1
- ORA-15018
- ORA-15167: requires at least 3 failure groups; found only 2

> **Tip:** No FAILGROUP clause? Every disk becomes its own failure group. That is why 2 disks gave 2 failure groups in attempt 3.

### Anatomy of CREATE DISKGROUP

```
CREATE DISKGROUP dgroupB HIGH REDUNDANCY
```
- FAILGROUP FG1 DISK '/dev/oracleasm/disks/D3' NAME DGB_D3
- FAILGROUP FG2 DISK '/dev/oracleasm/disks/D4' NAME DGB_D4
- FAILGROUP FG3 DISK '/dev/oracleasm/disks/D5' NAME DGB_D5
- dgroupB  |  EXTERNAL, NORMAL or HIGH
- Disk path from asm_diskstring; NAME is optional
- HIGH needs at least 3, NORMAL at least 2
- ATTRIBUTE (optional, advanced)
- Sets au_size, compatible.asm and more

> **Important:** AU size is set with ATTRIBUTE 'au_size'='4M'. Allowed: 1, 2, 4, 8, 16, 32, 64 MB. The form AU_SIZE=3M is invalid.

> **Warning:** A comma is required between disk paths in a DISK list. Missing it gave ORA-00933 in the lab.

### Inside CREATE DISKGROUP: what the alert log shows

- Assigning number (4,0) to disk D1; initializing header on grp 4
- GMON updating group 4; PST update grp = 4 completed successfully
- cache mounting group; allocating F1X0 on disks
- diskgroup must now be re-mounted prior to first use
- SUCCESS: diskgroup DGROUPA was created ... was mounted
- diskgroup resource ora.DGROUPA.dg is online
- Run tail -f alert_+ASM.log in a second terminal while you create a disk group.

> **Lab Result:** Source: /u01/app/oracle/diag/asm/+asm/+ASM/trace/alert_+ASM.log (observed lines, shortened).

### The V$ASM views: everything links by GROUP_NUMBER

```
SQL> select group_number, name from v$asm_diskgroup;
```
```
SQL> select group_number, name, path from v$asm_disk;
```
- 0   (blank)   /dev/oracleasm/disks/D7
- 4   D1        /dev/oracleasm/disks/D1
```
SQL> select * from v$asm_operation;
```

> **Tip:** GROUP_NUMBER 0 = visible to ASM but not in any disk group.

> **Tip:** v$asm_operation empty = no rebalance running.

### Add and drop disks, then watch the rebalance

```
SQL> ALTER DISKGROUP dgroupA ADD DISK
```
- 2  '/dev/oracleasm/disks/D8',
- 3  '/dev/oracleasm/disks/D9';
- Rebalance in progress  (v$asm_operation)
```
SQL> ALTER DISKGROUP dgroupA DROP DISK '/dev/oracleasm/disks/D8';
```
- ORA-15032: not all alterations performed
- ORA-15054: disk "/DEV/ORACLEASM/DISKS/D8" does not exist in diskgroup "DGROUPA"
```
SQL> ALTER DISKGROUP dgroupA DROP DISK DGROUPA_0002;
```

> **Important:** DROP DISK takes the ASM disk NAME (V$ASM_DISK.NAME), unquoted. The disk is released only when the rebalance finishes. Speed up with ALTER DISKGROUP dgroupA REBALANCE POWER 4;

> **Deep Dive:** UNDROP DISKS cancels a pending drop while the rebalance is still running. Not demonstrated in the lab.

### The ASM alert log, live: add a disk, watch it happen

```
SQL> ALTER DISKGROUP DATA ADD DISK '/dev/oracleasm/disks/D5'
```
- NOTE: Assigning number (1,3) to disk (/dev/oracleasm/disks/D5)
- NOTE: initializing header on grp 1 disk DATA_0003
- NOTE: requesting all-instance disk validation for group=1
- NOTE: initiating PST update: grp = 1
- NOTE: PST update grp = 1 completed successfully
- NOTE: starting rebalance of group 1 (DATA) at power 1
- Starting background process ARB0
- NOTE: assigning ARB0 to group 1 with 1 parallel I/O
- SUCCESS: rebalance completed for group 1 (DATA)
- 3  The partner status table is updated
- 4  Rebalance begins at the set power
- Typical lines, abridged. Ids and wording vary by release.

### Replacing a faulty disk: one rebalance or two?

- Total time: two full rebalances
- REBALANCE  (ADD + DROP together)
- Total time: one rebalance (recommended)
- -- two statements, two rebalances
```
ALTER DISKGROUP dgroupA ADD DISK '/dev/oracleasm/disks/D10';
```
```
ALTER DISKGROUP dgroupA DROP DISK DGROUPA_0003;
```
- -- one statement, one rebalance
```
ALTER DISKGROUP dgroupA
```
- ADD DISK '/dev/oracleasm/disks/D10'
- A disk in controller 2 is throwing errors. I will swap it in one statement.

### Dropping a disk group safely: the decision path

- Is a database using it? (V$ASM_CLIENT)
- YES: ORA-15039 + ORA-15053

> **Warning:** DROP DISKGROUP ... INCLUDING CONTENTS deletes every file in the group and cannot be undone. Never run it on DATA, RECO or OCR of a working database. +OCR holds the ASM SPFILE in this lab.

### Disk group health: mounted, dismounted, offline

- ASM is running but TESTDB will not open!
- Let me check whether the disk group is mounted.
```
SQL> select name, state, offline_disks from v$asm_diskgroup;
```
- NAME   STATE       OFFLINE_DISKS
- DATA   DISMOUNTED  0     <- illustrative
```
SQL> ALTER DISKGROUP data MOUNT;
```
- Diskgroup altered.   <- illustrative
```
$ asmcmd mount DATA        #c (ASMCMD alternative)
```
- Not mounted: run ALTER DISKGROUP ... MOUNT
- Disks missing: check paths and permissions
```
SQL> select name, mode_status, mount_status, header_status from v$asm_disk;
```

> **Tip:** Practice dismount/mount on a practice group (for example dgroupA), not on DATA.

### Capacity planning: raw space vs usable space

- Observed in the lab (asmcmd lsdg, free vs usable MB)
- Usable = (Free − Required mirror free) ÷ copies
- Lab: 1940 ÷ 2 = 970    2910 ÷ 3 = 970    1992 ÷ 1
- Planning example: 10 TB database

> **Tip:** Keep free space for rebalance and mirror re-creation. A group at 98% full cannot recover from a disk failure.

### The rising sea: capacity before it hurts

- WARNING: plan capacity now. Add disks.
- CRITICAL: new allocations can fail (ORA-15041).
- Click: add disks. The same data now has more room, and the level falls.

### Scenario 1: the 2 AM alert, +DATA is 92% full

- Alert: +DATA is 92% full. Let me add space online.
```
select name, total_mb, free_mb, round((1-free_mb/total_mb)*100,1) pct_used from v$asm_diskgroup;
```
- fdisk + oracleasm createdisk NEW1 /dev/sdX1   (as root)
```
ALTER DISKGROUP data ADD DISK '/dev/oracleasm/disks/NEW1' REBALANCE POWER 4;
```
```
select * from v$asm_operation;    (no rows = done)
```
```
asmcmd lsdg      (Free_MB and Usable_file_MB increased)
```

> **Tip:** No downtime: databases keep running while ASM rebalances in the background.

> **Note:** Not captured in the lab except the add-disk and rebalance commands (labs ASM-05 and ASM-06).

### Scenario 2: new storage array, zero downtime

```
ALTER DISKGROUP data
```
- ADD  DISK '/dev/oracleasm/disks/NEW*'
- DROP DISK OLD_0000, OLD_0001, OLD_0002, OLD_0003

> **Deep Dive:** Wait for v$asm_operation to return no rows before unpresenting the old LUNs.

### Scenario 3: the database will not start after a reboot

- TESTDB will not start after the server reboot!
```
srvctl status asm      ps -ef | grep asm_smon
```
- Fix: srvctl start asm
```
select name, state from v$asm_diskgroup;
```
- Fix: ALTER DISKGROUP data MOUNT;
```
oracleasm listdisks      show parameter asm_diskstring
```
- Fix: check labels, owner and asm_diskstring
- alert_+ASM.log   and   the database alert log
- Fix: read the first error, not the last

> **Note:** Typical symptoms: ORA-15077, ORA-15040, ORA-15042. Follow the chain: ASM, disk groups, disks, logs.

### What you cannot change in place, and the fix

- Possible with downtime (renamedg)
```
CREATE DISKGROUP datac ... with the wanted redundancy / au_size
```
```
ALTER DATABASE MOVE DATAFILE '<file>' TO '+DATAC';
```
- control files, redo logs, temp files, SPFILE
- DROP DISKGROUP data;   (only when empty)

> **Important:** Before 12c the move was manual: datafile offline, copy (RMAN or DBMS_FILE_TRANSFER), rename, recover, online. Use ASM names from V$DATAFILE, not the example path.

> **Warning:** Practise only on a scratch disk group (lab ASM-10).

### Troubleshooting cheat sheet: errors seen in the labs

- ORA-15018 + ORA-15167
- Too few failure groups for the redundancy
- Normal: 2+ failure groups. High: 3+
- ORA-00933
- Missing comma between disk paths
- ORA-15032 + ORA-15054
- ORA-15039 + ORA-15053
- Move or drop files; never INCLUDING CONTENTS on real data
```
srvctl stop asm with disk groups online
```
- Stop databases, then srvctl stop asm -f
- ORA-01507 (on +ASM)

### Beyond the lab: ASM in RAC, Flex ASM and ACFS

- Shared disk groups (+DATA, +RECO, +OCR)
- All nodes share the same disk groups.
- Fewer ASM instances than nodes; databases connect remotely.
- Cluster file system on ADVM volumes inside ASM.

> **Deep Dive:** Overview only. These features are not part of the hands-on labs.

### ASMCMD toolkit: the full command map

- cd  ls  pwd  du  find  cp  mkdir  rm  mkalias  rmalias  lsof  lsct
- lsdg  mkdg  chdg  chkdg  dropdg  mount  umount  rebal  remap  iostat
- lsdsk  lsod  offline  online  stamp  stamplist
- lsattr  setattr  lstmpl  mktmpl  chtmpl  rmtmpl
- spget  spset  spcopy  spbackup  dsget  dsset  lsop  startup  shutdown
- md_backup  md_restore  pwcreate  pwcopy  pwget  pwset  amdu_extract

> **Note:** Also in 19c: afd_* (Filter Driver), chfg / mkfg / lsfg (file groups), chqg / mkqg (quota groups), volcreate (ADVM), mapau / mapextent (find where an extent lives). ASMCMD has no ALTER DISKGROUP.

### Protect the map: ASM metadata backup and restore

```
$ asmcmd md_backup /tmp/asm_all_dgs.bkp
```
```
$ asmcmd md_backup /tmp/data_dg.bkp -G DATA
```
```
asmcmd md_restore --full   -G DATA --silent /tmp/asm_all_dgs.bkp
```
```
asmcmd md_restore --nodg   -G DATA --silent /tmp/asm_all_dgs.bkp
```
```
asmcmd md_restore --newdg -o 'DATA:DATA2' --silent /tmp/data_dg.bkp
```
- Create the disk group again and restore its metadata
- Group exists: restore metadata only
- Create a copy under a different name

> **Warning:** Metadata only. Your datafiles are not in this backup. Use RMAN for the data.

> **Tip:** Also back up the ASM parameter file and password file: asmcmd spbackup and asmcmd pwcopy.

> **Deep Dive:** ACFS file data and ACFS CRS resource information are not part of md_backup (Oracle documentation).

### Rebalance under control: power, lsop and rebal -w

```
SQL> ALTER DISKGROUP data REBALANCE POWER 4;
```
```
SQL> ALTER DISKGROUP data REBALANCE POWER 0;   #c -- disables
```
```
$ asmcmd rebal --power 4 -w DATA   #c -- wait until done
```
```
$ asmcmd lsop
```
- Group_Name  Operation  State  Power
- DATA        REBAL      RUN    4
```
$ asmcmd rebal --modify 1 DATA   #c -- change speed, do not restart
```
- extents move between disks while the database runs

> **Tip:** One statement = one rebalance. ASM moves only data proportional to the storage added.

> **Warning:** A higher power finishes sooner but competes with database I/O. Raise it in a quiet window.

### Compatibility: one-way, plus more redundancy modes

- compatible.asm   (advance first)
```
asmcmd lsattr -lm -G DATA
```
```
asmcmd setattr -G DATA compatible.asm 19.0
```
- copies chosen per file group (12.2+)
- for extended clusters, copies per site (12.2+)

> **Warning:** Never advance compatible.rdbms above the oldest database software that must still use the group.

### Who may do what: SYSASM, SYSOPER, SYSDBA

- Full administration: create, drop and alter disk groups, add and drop disks, start and stop ASM
- OSOPER for ASM group (often asmoper)
- Start and stop the instance, mount and dismount, online and offline disks. No create or drop.
- OSDBA for ASM group (often asmdba)
- Restricted access. Used by databases to read and write their own files in ASM.
- uid=1001(oracle) gid=1001(oinstall) groups=1001(oinstall),1002(dba),1003(asmadmin),1004(asmdba)  <- illustrative

> **Note:** ORA-01031 on `sqlplus / as sysasm` usually means the OS user is not in the OSASM group.

### The DBA diagnostic toolbox for ASM

- Discover what disks ASM can see, even when ASM is down
- Print the ASM disk header (is it valid? which group?)
- kfed read /dev/oracleasm/disks/D1
- Dump metadata or extract files from disks, even if the group will not mount
- amdu -diskstring '/dev/oracleasm/disks/*' -dump DATA
- Check disk group metadata for errors
```
asmcmd chkdg DATA
```
- Which processes have which disks open
```
asmcmd lsod -G DATA
```
- First place to look after any failure

> **Warning:** kfed repair, amdu extracts and chkdg --repair touch metadata. Use them with Oracle Support, never as a first reaction.

### ASMCA: the graphical way to build disk groups

- asmca  (as the Grid owner, needs an X display)
- Shows state, size, redundancy for every group
- Name, redundancy, tick the candidate disks
- AU size and compatibility attributes
- ASMCA runs CREATE DISKGROUP for you

> **Tip:** Either way ASM runs the same CREATE DISKGROUP statement. ASMCA can show the SQL before you click OK.

> **Lab Result:** DATA, OCR and RECO (installer) = 4 MB AU. dgroupA, B and C (SQL) = 1 MB AU.

### Putting ASM to work: database files and the FRA

```
SQL> show parameter db_create_file_dest
```
```
SQL> ALTER SYSTEM SET db_create_file_dest='+DATA' SCOPE=BOTH;
```
```
SQL> CREATE TABLESPACE lab_ts DATAFILE SIZE 100M;
```
```
SQL> select name from v$datafile where name like '%LAB_TS%';
```
- +DATA/TESTDB/DATAFILE/lab_ts.275.1172999999   <- illustrative
```
SQL> DROP TABLESPACE lab_ts INCLUDING CONTENTS AND DATAFILES;
```
- -- Fast Recovery Area: size FIRST, then destination
```
SQL> ALTER SYSTEM SET db_recovery_file_dest_size=8G SCOPE=BOTH;
```
```
SQL> ALTER SYSTEM SET db_recovery_file_dest='+RECO' SCOPE=BOTH;
```
```
SQL> archive log list
```
```
SQL> alter system switch logfile;
```
- Oracle chooses the name. You never type +DATA/.../file.dbf
- Archived logs and backups land in +RECO automatically
- Watch RECO free space: a full FRA stops archiving

> **Warning:** Do the tablespace test only on a practice database. Dropping with DATAFILES removes the file from ASM.

### Plan before you build: storage recommendations

- At least two: DATA and FRA (RECO)
- Separate GIMR group (clusters)
- LUN count at least 4 x active I/O paths
- Equal size and equal performance
- RAID stripe: power of 2, at most the AU
- Discover only the multipath device
- Duplicate paths cause an error
- Default: each disk its own group
- Group by controller, shelf or array
- With voting files: 3 (normal) or 5 (high)
- Device names and permissions must survive reboots
- ASMLib, udev or ASMFD (see device options)
- Owner oracle or grid, group asmadmin
- Oracle 19c ASM Administrator's Guide: Exploring Considerations for Oracle ASM Storage

### Disk states: what HEADER_STATUS tells you

- Prepared by ASMLib or ASMFD tooling, free to use
- Was a member, dropped cleanly, reusable
- Header of another product, not used without FORCE
```
SQL> select path, header_status, mode_status, mount_status, state
```
- 2  from v$asm_disk order by path;
- PATH                         HEADER_STATUS MODE_ST MOUNT_S STATE   <- illustrative
- /dev/oracleasm/disks/D1       PROVISIONED   ONLINE  CLOSED  NORMAL
- /dev/oracleasm/disks/ASMDISK2 MEMBER        ONLINE  CACHED  NORMAL

> **Tip:** Limits and rules: 10,000 disks per discovery; no duplicate paths to one disk; restrict asm_diskstring to speed up discovery and mounts.

> **Note:** MOUNT_STATUS: CLOSED (seen, not open), CACHED (open in a mounted group), MISSING (was a member, not found). MODE_STATUS: ONLINE or OFFLINE.

> **Lab Result:** ASM-04 and ASM-13 show PROVISIONED and GROUP_NUMBER 0 for the practice disks.

### ASM instance start-up and shut-down modes

- Instance only. No disk groups mounted.
- Mounts disk groups in asm_diskgroups. No OPEN state.
- Maintenance: groups mounted restricted, no database clients.
- SHUT-DOWN (database instances still connected)
- Waits until every client disconnects.
- Does not wait, but returns ORA-15097 if databases are connected. ASM stays up.
- ASM stops now. Connected database instances abort. Recovery at next start.

> **Warning:** Stop the databases (and unmount ACFS file systems) first. Use srvctl stop asm; add -f only when you know what depends on ASM.

> **Lab Result:** srvctl stop asm without -f was refused (PRCR-1065, CRS-2974) because ora.DATA.dg depends on ASM.

### Online maintenance: check, resize, replace, offline

```
ALTER DISKGROUP dgroupA CHECK ALL NOREPAIR;
```
- Verify metadata. Say REPAIR only when you intend to fix.
```
ALTER DISKGROUP dgroupA RESIZE ALL SIZE 900M;
```
- Change the size ASM uses. Fails if larger than the device.
```
ALTER DISKGROUP dgroupA REPLACE DISK DGROUPA_0001 WITH '/dev/oracleasm/disks/D10' POWER 3;
```
- One operation instead of ADD then DROP.
```
ALTER DISKGROUP dgroupA OFFLINE DISK DGROUPA_0001 DROP AFTER 2h;
```
- Planned work: ASM waits 2 hours before dropping.
```
ALTER DISKGROUP dgroupA ONLINE DISK DGROUPA_0001 POWER 2 WAIT;
```
- Fast mirror resync: only changed extents are copied.

> **Warning:** Always write REPAIR or NOREPAIR. Run these on a practice group first. (lab ASM-15, illustrative).

### Recovery tools: force mount, scrub, rename, force drop

```
ALTER DISKGROUP data MOUNT FORCE;
```
- Mount with reduced redundancy. Needs one good copy of every extent.
```
ALTER DISKGROUP data SCRUB REPAIR WAIT;
```
```
ALTER DISKGROUP data SCRUB STOP;
```
- Find and repair logical corruption using a mirror copy. Watch V$ASM_OPERATION.
- renamedg phase=one dgname=fra1 newdgname=fra2 asm_diskstring='/devices/disk*' config=/tmp/fra2.conf
- renamedg phase=two dgname=fra1 newdgname=fra2 config=/tmp/fra2.conf
- Group must be dismounted on all nodes. Update Clusterware and databases afterwards.
- DROP DISKGROUP data FORCE INCLUDING CONTENTS;
- Only for a group that cannot be mounted. Destroys the group.

> **Warning:** FORCE DROP destroys the disk group. Get approval and Oracle Support guidance first.

### ASM files: names, aliases, directories and templates

```
ALTER DISKGROUP data ADD DIRECTORY '+DATA/TESTDB/MYFILES';
```
```
ALTER DISKGROUP data ADD ALIAS '+DATA/TESTDB/MYFILES/users01.dbf'
```
- FOR '+DATA/TESTDB/DATAFILE/USERS.259.1172655109';
```
ALTER DISKGROUP data ADD TEMPLATE reliable ATTRIBUTES (HIGH FINE);
```
```
CREATE TABLESPACE t_rel DATAFILE '+DATA(reliable)' SIZE 50M;
```
```
select name, redundancy, stripe from v$asm_template where group_number = 1;
```
- +DATA   (ASM names it, template applies)

> **Note:** Aliases and directories are not Oracle Managed Files: ASM does not delete them for you.

> **Lab Result:** Example: control file FINE, data files COARSE.

### ASM File Access Control: who may open which file

```
ALTER DISKGROUP data SET ATTRIBUTE 'access_control.enabled' = 'true';
```
```
ALTER DISKGROUP data SET ATTRIBUTE 'access_control.umask' = '026';
```
```
ALTER DISKGROUP data ADD USERGROUP 'prod_grp' WITH MEMBER 'oracle1', 'oracle2';
```
```
ALTER DISKGROUP data ADD USER 'oracle3';
```
```
ALTER DISKGROUP data SET OWNERSHIP OWNER='oracle1', GROUP='prod_grp'
```
- FOR FILE '+DATA/TESTDB/DATAFILE/USERS.259.1172655109';
```
ALTER DISKGROUP data SET PERMISSION OWNER=read write, GROUP=read only, OTHER=none
```
- FOR FILE '+DATA/TESTDB/DATAFILE/USERS.259.1172655109';
- owner, group, permissions per file

> **Warning:** Turning it on does not protect files that already exist. Set permissions on them too.

> **Note:** Requires SYSASM. Views: V$ASM_USER, V$ASM_USERGROUP, V$ASM_USERGROUP_MEMBER, V$ASM_FILE.

### Migrating a database to ASM with RMAN (outline)

- RMAN> BACKUP AS COPY DATABASE FORMAT '+DATA';
- RMAN> SWITCH DATABASE TO COPY;
- RMAN> SQL "ALTER DATABASE OPEN";
- -- tempfile: SET NEWNAME FOR TEMPFILE n TO '+DATA'; SWITCH TEMPFILE ALL;

> **Tip:** Old files remain cataloged as copies: a ready fallback if you must go back.

> **Warning:** Redo logs are not copied by RMAN. Plan their move. Rehearse on a test database first.

> **Deep Dive:** Also in the Oracle chapter: moving a datafile between disk groups with RMAN, migrating the FRA, and migrating back from ASM.

### ACFS and ADVM: a file system on top of ASM

- ADVM volume   /dev/asm/acfs_script-251
- ACFS file system   formatted with mkfs -t acfs
- Mount point   /script   on every node
- point-in-time read-only or read-write copies
- snapshot-based copy to a standby site
- datafiles and redo in the lab, use ASM disk groups

> **Important:** ACFS needs compatible.asm and compatible.advm at 11.2 or higher, and the ACFS drivers loaded. Some ACFS features (Security Vault, auditing, ACFS on Windows) are deprecated in 19c.

### ACFS in action: volume to mount to resize

```
asmcmd volcreate -G RECO -s 5G acfs_script
```
```
asmcmd volinfo -G RECO acfs_script
```
- mkfs -t acfs /dev/asm/acfs_script-251
- acfsutil registry -a /dev/asm/acfs_script-251 /script -u oracle   (root)
- df -h  ->  /dev/asm/acfs_script-251  5.0G  /script
- acfsutil size 10G /script   ->  df shows 10G
```
srvctl stop filesystem ... ; acfsutil rmfs ... ; asmcmd voldelete ...
```
- Volume Device: /dev/asm/acfs_script-251
- Usage: ACFS    Mountpath: /script
- acfsutil registry: mount point /script successfully added
- ACFS file system /script is mounted on nodes oraclelab1,oraclelab2

> **Lab Result:** Two-node cluster: size grew 5120 MB to 10240 MB online, no downtime.

> **Warning:** Use root for mkdir and registry. A normal user gets permission denied. Do not remove a file system that is in use.

### Flex ASM and Flex disk groups in more detail

- Database-only nodes connect to a remote ASM instance over the ASM network
```
srvctl config asm
```
```
srvctl modify asm -count 3
```
```
asmcmd showclustermode
```
- File group  (one per database or PDB)
- own redundancy: mirror, high, parity (19c)

> **Deep Dive:** Flex and Extended redundancy need compatible.asm 12.2 or higher. Overview only; not run in the lab.

### Clusterware files in ASM: OCR and voting files

- at least 3 failure groups (quorum allowed)
```
crsctl query css votedisk
```
- -- you cannot: crsctl add votedisk (when voting files are in ASM)

> **Important:** Oracle recommends a separate disk group for OCR + voting files and another for the Grid Infrastructure Management Repository.

> **Lab Result:** Example: ASM refused to remove the open OCR file (ORA-15028 ... currently being accessed). Do not delete OCR files by hand.

### ASM error atlas: code, meaning, first action

- ORA-15031 / 15014
- ORA-15032 + 15054
- ORA-15018 + 15167
- ORA-15039 + 15053
- ORA-15001
- ORA-15040 / 15042
- Disk missing, group incomplete
- Restore the disk or MOUNT FORCE
- ORA-15063
- ORA-15025
- ORA-15041
- ORA-15055 / 15077
- ORA-15097
- Read the first error in the stack. Check the ASM alert log next.

### Five ways to administer ASM, and what to monitor

- as sysasm: complete control, scripts
```
srvctl / crsctl
```
- Oracle Restart and clusterware
- monitoring, alerts, a central console
- V$ASM_DISKGROUP_STAT / V$ASM_DISK_STAT
- frequent monitoring (low overhead)
- Offline disks (OFFLINE_DISKS > 0)
- Running rebalance and its power

> **Tip:** Disk group numbers are assigned at mount time and can change. Join and report on names.

### ASM password file, users and auditing

- Stored in a disk group (shared). One file serves all ASM instances in the cluster.
- pwcreate, pwcopy, pwmove, pwget, pwset, lspwusr, orapwusr
- syslog and operating-system audit trail; ASMCMD aud* commands manage retention
```
asmcmd pwget --asm
```
```
asmcmd lspwusr
```
```
asmcmd pwcopy --asm +OCR/orapwasm /tmp/orapwasm.bak
```
- -- illustrative; pwcopy was only mentioned in the course notes

> **Warning:** Back up the password file before you change users.

### Patching and upgrading: what it means for ASM

- Back up: OCR, spfile, md_backup
- Check: compatibility, cluster health
- Patch Grid home (rolling, OPatchAuto)
- Verify: crsctl check, lsdg, alert log
- Later: advance compatible.* when ready

> **Warning:** Raising compatible.asm or compatible.rdbms is one-way. Do it last, after everything runs on the new version.

> **Tip:** Single node (Oracle Restart): plan an outage. Cluster: patch rolling, one node at a time.

## Hands-on labs

| Lab | Title | You practise |
|---|---|---|
| ASM-01 | Explore the ASM instance | Connect as SYSASM, see processes and parameters |
| ASM-02 | Start, stop and Oracle Restart | srvctl, crsctl, kill SMON |
| ASM-03 | Browse ASM with ASMCMD | lsdg, ls, cd, striping column |
| ASM-04 | Prepare disks for ASM | fdisk, oracleasm, VirtualBox disks |
| ASM-05 | Create disk groups | External, normal, high, failure groups |
| ASM-06 | Add, drop and replace disks | Rebalance, DROP by name, one-statement replace |
| ASM-07 | Health, capacity and mount | States, usable space, dismount and mount |
| ASM-08 | Map disks and read the alert log | Major,minor numbers, alert_+ASM.log |
| ASM-09 | Drop disk groups and clean up | ORA-15053 protection, safe cleanup |
| ASM-10 | Migrate a datafile between groups | MOVE DATAFILE, new redundancy or AU size |
| ASM-11 | ASMCMD toolkit and metadata backup | lsattr, lsop, chkdg, md_backup, spbackup |
| ASM-12 | Use ASM for database files | OMF, tablespace in +DATA, FRA in +RECO |
| ASM-13 | Disk discovery and the extent map | asm_diskstring, kfod, ORA-15031, X$KFFXP |
| ASM-14 | ACFS: a shared file system on ASM | volcreate, mkfs, registry, acfsutil size |
| ASM-15 | Online maintenance on a practice group | CHECK, REPLACE DISK, OFFLINE DROP AFTER |
| ASM-16 | Troubleshooting clinic: read the error | ORA-15xxx, PRCR-1065, ORA-15097 |

Suggested order: ASM-04 (prepare disks) before ASM-05 to ASM-07; ASM-09 (drop) last. ASM-10 to ASM-16 are advanced. Run them on a practice disk group only.

## Key commands

```bash
asmcmd lsdg                         # disk groups and free space
asmcmd lsdsk -k                     # disks and their paths
srvctl status asm                   # ASM instance state under Oracle Restart
crsctl stat res -t                  # all registered resources
```

```sql
select group_number, name, state, type, total_mb, free_mb from v$asm_diskgroup;
select group_number, disk_number, name, path, mode_status from v$asm_disk;
alter diskgroup DATA add disk '/dev/oracleasm/disks/ASMDISK4' rebalance power 4;
```

## References

- Oracle Automatic Storage Management Administrator's Guide 19c
- Oracle Grid Infrastructure Installation and Upgrade Guide 19c
