# Module 12: Oracle Patching

> Release Updates, OPatch, opatchauto, datapatch, rollback and the patching process

## What you will learn

**Understand**

- Why we patch and how often
- Release Update, one-off, merge, CPU
- Binary patch versus database patch

**Perform**

- Prepare OPatch and run prechecks
- Patch the GI and the database home
- Run datapatch and verify

**Protect**

- Conflict handling cases
- Rollback
- Plan, backup and communicate

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. 12.1 and earlier used PSU and BP; 12.2 and later use Release Updates. OPatch no longer needs the OCM response file. datapatch -verbose is available from 12c. opatchauto applies to Grid environments.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Why patch

| Reason | Example |
|---|---|
| Bug fixes | Wrong results, crashes, hangs |
| Security and vulnerability fixes | Quarterly Critical Patch Update content |
| Enhancements | Small improvements delivered in Release Updates |
| Supportability | Support requires a recent patch level to log many issues |

> **Note:** Patches fix bugs, add enhancements and close security vulnerabilities. com.

### Patch types

| Type | Meaning | Notes |
|---|---|---|
| Release Update (RU) | Quarterly cumulative bundle of fixes and security fixes | 19c: RU 19.3 base; later RUs 19.4, 19.5 and so on |
| Release Update Revision (RUR) | Security and regression fixes on top of a previous RU | Offered for a limited time in 19c |
| One-off (interim) patch | Fix for one bug | May conflict with an RU |
| Merge patch (MLR/MOPatch) | Combines several one-offs into one | Used to resolve conflicts |
| CPU / security patch | Quarterly security content | Delivered inside the RU from 12.2 onward |
| PSU / Bundle Patch (BP) | Older terminology (12.1 and before; 12.2 uses RU) | lists them for history |

> **Warning:** 2 and later.

### Quarterly cadence

| Month | 19c release | Example |
|---|---|---|
| Apr 2019 | 19.3 | Base release; the lab started at this level |
| Jul and Oct 2019 | 19.4, 19.5 | Next RUs |
| Jan, Apr, Jul, Oct | RU every quarter | Released on the third Tuesday of Jan, Apr, Jul and Oct |
| Oct 2022 | 19.17 | Demonstration target (RU 19.17.0.0.221018) |
| Jul 2024 | 19.24 | Latest |

> **Note:** 22).

### Two kinds of patching

- **Binary patching:** Replaces files in the Oracle home or Grid home; done with OPatch or opatchauto
- **Database (SQL) patching:** Applies dictionary changes inside each database; done with datapatch
- **Both are required:** A home patched with OPatch is only half done until datapatch runs
- **Check both:** opatch lspatches (home) and dba_registry_sqlpatch (database)

**Labs**

- Lab1: DEVDB on file system: OH patch + datapatch
- Lab2: TESTDB on ASM: GI patch + OH patch + datapatch

### Where patches are in the lab

| Item | Path or tool |
|---|---|
| Oracle home | /u01/app/oracle/product/19.0.0.0/dbhome_1 |
| Grid home (lab2) | /u01/app/19.0.0.0/grid |
| Patch staging | /u01/patches/19.17/<patch number> |
| Patch metadata | <home>/.patch_storage and <home>/inventory/ContentsXML/comps.xml |
| Tools | opatch, opatchauto, datapatch (all under $ORACLE_HOME/OPatch) |

### Current patch level (observed)

*opatch lspatches before patching*

```bash
$ /u01/app/19.0.0.0/grid/OPatch/opatch lspatches
29585399;OCW RELEASE UPDATE 19.3.0.0.0
29517247;ACFS RELEASE UPDATE 19.3.0.0.0
29517242;Database Release Update : 19.3.0.0.190416
29401763;TOMCAT RELEASE UPDATE 19.0.0.0.0
$ /u01/app/oracle/product/19.0.0.0/dbhome_1/OPatch/opatch lspatches
29585399;OCW RELEASE UPDATE 19.3.0.0.0
29517242;Database Release Update : 19.3.0.0.190416
```

> **Note:** 3 level (April 2019). The GI home carries four components and the database home two.

> **Tip:** Lspatches lists patch ID and description; lsinv gives full detail.

> **Note:** Also had two dummy entries (11111, 22222) to simulate one-off patches for the conflict cases.

### The four-stage patching process

1. **1 Assessment:** About 4 weeks ahead: read the patch README, download and unzip, run conflict checks
2. **2 Plan:** About 2 weeks ahead: write the step list for the patch day
3. **3 Prechecks:** About 1 week ahead: backup homes, space checks, conflict checks
4. **4 Patching:** On the day: apply, verify, datapatch, hand over

> **Note:** Promote through DEV, TEST, UAT or pre-prod and then PROD (SDLC order).

### Where to get the patch

| Step | Detail |
|---|---|
| Find the quarter's document | My Oracle Support: 'Critical Patch Update (CPU) Program <Month Year> Patch Availability Document (DB-only)' |
| Pick the combo | Section 'Oracle Database 19' lists the Database RU and the GI RU patch numbers |
| Download | RU zip, OPatch (patch 6880880) and any one-offs |
| Read the README | Prerequisites, minimum OPatch version, steps, known issues |
| Unzip as the right user | chown to oracle or grid so OPatch can read it |

> **Note:** 221018, patch 34416665, containing 34419443, 34444834, 34428761, 34580338 and 33575402.

### Inventory problems and checks

| Symptom | Check |
|---|---|
| OPatch cannot load the inventory for the home | Home missing from the central inventory, symbolic link in the path, or a damaged inventory.xml |
| XML error in inventory | opatch util LoadXML -xmlInput <inventory.xml> |
| Need more detail | export OPATCH_DEBUG=true, then rerun; log is under $ORACLE_HOME/cfgtoollogs/opatch |
| Inventory corrupt | Restore from backup, or re-attach the home (Oracle Support note 556834.1 describes the steps) |

### Inventory commands

| Task | Command |
|---|---|
| Installed patches | $ORACLE_HOME/OPatch/opatch lsinventory \| opatch lspatches |
| More detail | opatch lsinventory -detail \| -all (every home) \| -inactive |
| Attach a home | runInstaller -silent -attachHome ORACLE_HOME=<home> ORACLE_HOME_NAME=<name> |
| Detach a home | runInstaller -silent -detachHome ORACLE_HOME=<home> |
| Set the GI flag | runInstaller -updateNodeList ORACLE_HOME=<grid_home> CRS=true |
| Use another pointer file | opatch lsinventory -invPtrLoc <path>/oraInst.loc |

### Oracle inventory: central and local

| Item | Central inventory | Local (home) inventory |
|---|---|---|
| Where | oraInventory; pointer file /etc/oraInst.loc (Linux, AIX), /var/opt/oracle/oraInst.loc (Solaris, HP-UX), registry key inst_loc (Windows) | $ORACLE_HOME/inventory |
| Key files | ContentsXML/inventory.xml, logs directory | ContentsXML/comps.xml, oraclehomeproperties.xml |
| Holds | Every Oracle home installed on the host (with CRS flag for the GI home) | Components and patches of that one home |
| Updated by | Install, deinstall, attachHome, detachHome | Every OPatch apply or rollback |

> **Note:** OPatch reads the local inventory for patches and the central inventory to find the home. Back up both before patching.

### GI RU contents

| Patch | Component | Applies to |
|---|---|---|
| 34419443 | Database Release Update 19.17.0.0.221018 | GI home and DB home |
| 34444834 | OCW Release Update 19.17.0.0.0 | GI home and DB home |
| 34428761 | ACFS Release Update 19.17.0.0.0 | GI home |
| 34580338 | TOMCAT Release Update 19.0.0.0.0 | GI home |
| 33575402 | DBWLM Release Update 19.0.0.0.0 | GI home |

> **Note:** Lab1 DB home: 34419443 and 34444834. Lab2 GI home: all five; Lab2 DB home: the same two.

### Update OPatch first

*Before any patch*

```bash
$ cd /u01/app/19.0.0.0/grid
$ mv OPatch OPatch_backup_20230816
$ unzip /u01/patches/19.17/p6880880_190000_Linux-x86-64.zip -d /u01/app/19.0.0.0/grid
$ chown -R grid:oinstall OPatch
$ /u01/app/19.0.0.0/grid/OPatch/opatch version
```

> **Note:** Every RU README states a minimum OPatch version; the newest OPatch for 19c is patch 6880880.

> **Warning:** Use the OPatch built for your Oracle release and platform; patch 6880880 has separate downloads for each.

### Backup and checks before patching

| Check | Command |
|---|---|
| Back up the GI home | cd /u01/app/19.0.0.0; tar -cvzf grid.tar.gz grid |
| Back up the Oracle home | cd /u01/app/oracle/product/19.0.0.0; tar -cvzf dbhome_1.tar.gz dbhome_1 |
| Back up the databases | RMAN full backup (module 10) and a restore point if useful |
| Space check | opatch prereq CheckSystemSpace -phBaseDir <patch dir> -oh <home> |
| Conflict check | opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <patch dir> -oh <home> |
| Invalid objects and registry | dba_registry, invalid SYS objects |

> **Note:** Prechecks, one week ahead. Run each prereq once per sub-patch directory inside the RU.

### Conflict cases

- **Case 1a: no conflict, bug not in the new RU:** Apply the RU; keep the old one-offs (11111 and 22222 stay)
- **Case 1b: no conflict, bugs fixed in the new RU:** Roll back the old one-offs, apply the RU, end with the RU only
- **Case 2a: conflict, roll back and go on:** Apply the RU, then get new one-offs from Support, second downtime
- **Case 2b: conflict, cancel:** Get the new one-offs first, reschedule, apply RU plus new one-offs

**Decision rule**

- Always run the conflict check
- A merge patch resolves a conflict
- Do not roll back a fix you still need
- Ask Oracle Support for a one-off on the new RU

### Patch the GI home

1. **1 Stop:** root: crsctl stop has
2. **2 Unlock:** root: crs/install/roothas.sh -prepatch
3. **3 Permissions:** root: chown -R grid:oinstall /u01/patches/19.17
4. **4 Prechecks:** grid: opatch version, lspatches, prereq checks
5. **5 Apply:** grid: opatch apply -oh <grid home> -local -silent <each patch dir>
6. **6 Verify:** lspatches; lsinv | grep applied
7. **7 Lock and start:** root: roothas.sh -postpatch; crsctl check has

> **Note:** On lab2 (Oracle Restart). HAS means standalone. pl -prepatch and -postpatch (19c Patching notes).

### Apply to the GI home (observed)

*lab2, five patches in the RU*

```bash
$ opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/patches/19.17/34416665/34419443 -oh /u01/app/19.0.0.0/grid
$ opatch prereq CheckSystemSpace -phBaseDir /u01/patches/19.17/34416665/34419443 -oh /u01/app/19.0.0.0/grid
$ opatch apply -oh /u01/app/19.0.0.0/grid -local -silent /u01/patches/19.17/34416665/34419443
repeat for 34444834, 34428761, 34580338, 33575402
```

> **Note:** Each sub-patch is applied one at a time with -local -silent.

> **Warning:** Rsp. Current OPatch no longer needs an OCM response file.

> **Tip:** In 19c prefer opatchauto, which handles the order and the stop and start for you.

### Patch the database home

1. **1 Stop:** Stop the databases, the listener and services (srvctl stop home in Grid environments)
2. **2 Permissions:** root: chown -R oracle:oinstall /u01/patches/19.17
3. **3 Update OPatch and precheck:** oracle: unzip 6880880; opatch version; prereq checks
4. **4 Apply:** opatch apply -oh <home> -silent <patch dir> for each patch
5. **5 Verify:** opatch lspatches; lsinv | grep applied
6. **6 Start:** Start the home, the listener and the databases

> **Note:** On lab1 (file system) the two patches 34419443 and 34444834 go in the DB home.

### Home patching sequence

1. **1. Prechecks:** OPatch version, opatch lspatches, conflict check, space
2. **2. Stop:** Stop databases, listener and the GI stack as needed
3. **3. Apply:** opatch apply, or opatchauto for GI and RAC
4. **4. Post:** datapatch -verbose, then verify lspatches and the registry

> **Note:** Database home: prechecks as oracle, apply, post steps.

### datapatch: the database step

*After the home is patched and the database is open*

```sql
$ cd $ORACLE_HOME/OPatch
$ ./datapatch -verbose
SQL> set lines 200 pages 1000
SQL> col status for a12
SQL> col description for a55
SQL> select patch_id, status, action_time, description from dba_registry_sqlpatch order by action_time;
```

> **Note:** This lab uses the registry$sqlpatch in the 2019 notes and dba_registry_sqlpatch; the view is the supported one.

> **Tip:** A successful row shows STATUS SUCCESS and ACTION APPLY.

> **Warning:** Datapatch needs the instance open (and all PDBs open for the PDB step). Run it after every home patch, also on a new database.

### Catbundle versus datapatch

| Release | Post-install SQL step | Checks |
|---|---|---|
| 11g and earlier | catbundle.sql (Bundle Patch) or catupgrd for older patches | Registry history view |
| 12c and later | datapatch -verbose, run from $ORACLE_HOME/OPatch | dba_registry_sqlpatch (module 12) |
| Before patching | datapatch -prereq | Confirms the home and database are ready |
| OJVM | select version, status from dba_registry where comp_id='JAVAVM'; | Apply the matching OJVM bundle |

> **Warning:** The course notes show datapatch -apply <ids> -force with -bundle_series. Use those options only when Oracle Support asks for them.

### Database checks before and after datapatch

| Check | Query or command |
|---|---|
| Component status | select comp_name, version, status from dba_registry; |
| Invalid SYS objects | select owner, object_name, object_type from dba_objects where status='INVALID' and owner like '%SYS%'; |
| Recompile | @?/rdbms/admin/utlrp.sql (or utlprp.sql 16 for 16 parallel jobs) |
| Patch rows | dba_registry_sqlpatch |
| Inventory | opatch lsinventory \| grep applied |

> **Note:** Pre and post steps.

### opatchauto

| Item | Detail |
|---|---|
| Who runs it | root; it works for Grid Infrastructure and Oracle Restart |
| Whole stack | opatchauto apply <patch dir> patches the Grid home and all the Oracle homes it finds |
| One home | opatchauto apply <patch dir> -oh <home> |
| Two homes | -oh <grid home>,<db home> |
| Analyze only | -analyze; runs prerequisite and conflict checks, changes nothing |
| Rollback | opatchauto rollback <patch dir> -oh <home> |

> **Deep dive:** The lab and the 19c Grid Infrastructure patching guide. On a non-Grid database home, run opatch directly.

### What opatchauto does on the lab server

1. **Stop:** Databases, DB home, then HAS and ASM
2. **Patch:** Grid home, then Oracle home
3. **Start:** HAS and ASM, DB home, databases
4. **SQL patch:** datapatch on the database (run manually in the lab)

> **Note:** Outline. -oh limits the work to one home; for the database home only, the ASM stack is not touched.

### Roll back a patch

*rollback steps*

```bash
$ opatch lspatches
$ opatch rollback -oh /u01/app/19.0.0.0/grid -local -silent -id 34419443
$ opatch rollback -oh /u01/app/oracle/product/19.0.0.0/dbhome_1 -local -silent -id 34444834
or with opatchauto
# opatchauto rollback /u01/patches/19.17/34416665 -oh /u01/app/oracle/product/19.0.0.0/dbhome_1
$ cd $ORACLE_HOME/OPatch; ./datapatch -verbose
```

> **Note:** Roll back every patch the RU installed (five in the GI home, two in the DB home), in reverse dependency order, or let opatchauto do it.

> **Warning:** After rolling back the home, run datapatch again so the database SQL changes are rolled back too.

> **Tip:** Know your patch IDs from lspatches before you start.

### Cluster and standby patching (overview)

| Environment | Approach |
|---|---|
| RAC | Rolling patch one node at a time with opatchauto; datapatch once from one node |
| CDB with PDBs | Patch the home; run datapatch -verbose; use -PDBS PDB1,PDB2 for specific PDBs; all PDBs must be open |
| Data Guard | Patch the standby home first, apply the SQL changes from the primary; standby-first for RUs (see Data Guard module) |
| Out-of-place | Clone the home, patch the copy, switch the databases; shorter downtime (Fleet Patching, switchgrid) |

> **Deep dive:** Introduced CDB and standby patching; details.

### Data Guard standby patching (understanding)

| Step | Action |
|---|---|
| 1 | Stop managed recovery on the standby; shut down the standby |
| 2 | Patch the standby Oracle home with OPatch; start the standby (mount) and restart managed recovery |
| 3 | Patch the primary home; restart the primary |
| 4 | Run datapatch -verbose on the primary only; the SQL changes reach the standby with redo |
| 5 | Verify apply lag and patch levels |

> **Deep dive:** Confirm the note number for your RU in the README.

### Patch verification queries

*After patching*

```sql
$ opatch lspatches
$ opatch lsinventory | grep -i 'applied\|description'
SQL> select patch_id, patch_uid, version, action, status, description from dba_registry_sqlpatch order by action_time;
SQL> select * from v$version;
SQL> select comp_id, version, status from dba_registry;
```

> **Note:** Check version, applied patches and registry status together.

> **Tip:** Keep a patch report (date, RU, one-offs, rollback plan) per environment.

> **Warning:** 0 banner; use patch queries for the RU level.

### Scenario: opatch prereq reports a conflict

- **Report:** CheckConflictAgainstOHWithDetail says patch 34419443 conflicts with our one-off 11111.
- **DBA:** Is bug 11111 fixed in the new RU?
- **Report:** The README says no.
- **DBA:** Then it is case 2. Open a request for a one-off on 19.17 or a merge patch. Do not cancel the RU forever, but do not roll back the fix without a plan.
- **Report:** Can we patch and add the one-off later?
- **DBA:** Yes with a second downtime; the other option is to reschedule once the new one-off is ready.

### Troubleshooting a failed OPatch

**Before it starts**

- OPatch too old: update 6880880
- Home still has running processes
- Wrong user or permissions on the patch directory

**During**

- Space shortage in the home or /tmp
- Inventory locks (stale lock files)
- Files in use: stop all home processes

**After**

- Inventory shows no patch: check lspatches
- datapatch fails: check invalid objects and open PDBs
- Restore the home from the tar backup if needed

> **Deep dive:** OPatch logs are in <home>/cfgtoollogs/opatch; datapatch logs in $ORACLE_BASE/cfgtoollogs/sqlpatch.

### Best practices

**Process**

- Patch DEV first, then TEST, UAT, PROD
- Start assessment a month ahead
- Write and rehearse the plan

**Technical**

- Always update OPatch
- Back up homes and databases
- Run conflict and space checks

**Quality**

- Run datapatch every time
- Verify with lspatches and dba_registry_sqlpatch
- Test rollback on non-production

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### PATCH-01: Read the patch level

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Record the patch level of homes and databases.

**You need:** Lab1 or lab2

**Step 1: Home level** (as `oracle`, OS)

```bash
$ORACLE_HOME/OPatch/opatch version
$ORACLE_HOME/OPatch/opatch lspatches
$ORACLE_HOME/OPatch/opatch lsinventory | grep -i applied
```

Sample output (your names and numbers will differ):

```text
29585399;OCW RELEASE UPDATE 19.3.0.0.0
29517242;Database Release Update : 19.3.0.0.190416
```

**Step 2: Database level** (as `oracle`, SQL*Plus)

```sql
select patch_id, status, description from dba_registry_sqlpatch order by action_time;
select comp_name, version, status from dba_registry;
```

**Observe:** Which release update is the lab on before patching?

<details><summary>Answer</summary>

19.3 (April 2019) in the lab; check your own output.

</details>

### PATCH-02: Assess a patch

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Read the README and build the patch list for a quarter.

**You need:** Patch zip and README (from your support account)

**Step 1: Unzip and read** (as `oracle`, OS)

```bash
mkdir -p /u01/patches/19.17
unzip p34416665_190000_Linux-x86-64.zip -d /u01/patches/19.17
ls /u01/patches/19.17/34416665
more /u01/patches/19.17/34416665/README.html
```

> **Warning:** This step changes the system.
**Step 2: List the sub-patches** (as `oracle`, OS)

```bash
ls -l /u01/patches/19.17/34416665
```

**Knowledge check:** Tick what the README gives you.

<details><summary>Answer</summary>

The first three.

</details>

**Challenge:** Write the list of patches that go into the GI home and the database home.

<details><summary>Answer</summary>

From the; DB home gets 34419443 and 34444834.

</details>

### PATCH-03: Update OPatch

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Replace OPatch with the latest build safely.

**You need:** OPatch zip (patch 6880880)

**Step 1: Back up and replace** (as `oracle`, OS)

```bash
cd $ORACLE_HOME
mv OPatch OPatch_backup_$(date +%Y%m%d)
unzip /u01/patches/19.17/p6880880_190000_Linux-x86-64.zip -d $ORACLE_HOME
$ORACLE_HOME/OPatch/opatch version
```

> **Warning:** This step changes the system.
**Predict:** Why keep the old OPatch directory?

<details><summary>Answer</summary>

To restore it if the new OPatch fails or the README needs another version.

</details>

### PATCH-04: Prechecks and backups

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Run the one-week-ahead checklist.

**You need:** Lab home; Free disk space

**Step 1: Back up the home** (as `oracle`, OS)

```bash
cd /u01/app/oracle/product/19.0.0.0
tar -cvzf dbhome_1.tar.gz dbhome_1
ls -lh dbhome_1.tar.gz
```

> **Warning:** This step changes the system.
**Step 2: Space and conflict checks** (as `oracle`, OS)

```bash
$ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseDir /u01/patches/19.17/34416665/34419443 -oh $ORACLE_HOME
$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/patches/19.17/34416665/34419443 -oh $ORACLE_HOME
```

Illustrative output (your names and numbers will differ):

```text
Prereq "checkConflictAgainstOHWithDetail" passed.
Prereq "checkSystemSpace" passed.
```

**Predict:** What do you do if the conflict check fails?

<details><summary>Answer</summary>

Read the detail, choose a conflict case, and involve Support for a merge patch.

</details>

### PATCH-05: Patch the database home with OPatch

*60 minutes, Advanced. Run as `oracle`.*

**Goal:** Apply the RU to the lab1 Oracle home (DEVDB).

**You need:** Lab1; Backup from PATCH-04; Practice database only

> **Warning:** Do this only on the practice server.
**Step 1: Stop the stack** (as `oracle`, SQL*Plus and OS)

```sql
lsnrctl stop LISTENER_DEVDB
sqlplus / as sysdba
shutdown immediate
```

> **Warning:** This step changes the system.
**Step 2: Apply** (as `oracle`, OS)

```bash
cd /u01/patches/19.17/34416665/34419443
$ORACLE_HOME/OPatch/opatch apply -silent
cd ../34444834
$ORACLE_HOME/OPatch/opatch apply -silent
```

Illustrative output (your names and numbers will differ):

```text
OPatch succeeded.
```

> **Warning:** This step changes the system.
**Step 3: Verify and start** (as `oracle`, OS)

```sql
$ORACLE_HOME/OPatch/opatch lspatches
sqlplus / as sysdba
startup
exit
lsnrctl start LISTENER_DEVDB
```

> **Warning:** This step changes the system.
**Observe:** What does lspatches show now?

<details><summary>Answer</summary>

The 19.17 DB RU and OCW RU entries (and the old entries are gone).

</details>

### PATCH-06: Run datapatch

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Apply the SQL part and verify it.

**You need:** PATCH-05 completed; Database open

**Step 1: Before** (as `oracle`, SQL*Plus)

```sql
select comp_name, version, status from dba_registry;
select count(*) from dba_objects where status='INVALID' and owner like '%SYS%';
@?/rdbms/admin/utlrp.sql
```

**Step 2: datapatch** (as `oracle`, OS)

```bash
cd $ORACLE_HOME/OPatch
./datapatch -verbose
```

> **Warning:** This step changes the system.
**Step 3: After** (as `oracle`, SQL*Plus)

```sql
select patch_id, status, action_time, description from dba_registry_sqlpatch order by action_time;
```

Illustrative output (your names and numbers will differ):

```text
34419443 SUCCESS Database Release Update : 19.17.0.0.221018
```

**Troubleshooting:** datapatch reports a PDB was not open. What do you do?

<details><summary>Answer</summary>

Open all PDBs (or use -PDBS) and rerun datapatch.

</details>

### PATCH-07: Patch the Grid home (Oracle Restart)

*75 minutes, Advanced. Run as `root and grid`.*

**Goal:** Apply the five-patch RU to the lab2 Grid home.

**You need:** Lab2 with ASM; Practice only

> **Warning:** This stops ASM and all databases on lab2.
**Step 1: Stop and unlock** (as `root`, OS)

```bash
/u01/app/19.0.0.0/grid/bin/crsctl stop has
/u01/app/19.0.0.0/grid/crs/install/roothas.sh -prepatch
chown -R grid:oinstall /u01/patches/19.17
```

> **Warning:** This step changes the system.
**Step 2: Apply each patch** (as `grid`, OS)

```bash
/u01/app/19.0.0.0/grid/OPatch/opatch apply -oh /u01/app/19.0.0.0/grid -local -silent /u01/patches/19.17/34416665/34419443
# repeat for 34444834, 34428761, 34580338, 33575402
/u01/app/19.0.0.0/grid/OPatch/opatch lspatches
```

> **Warning:** This step changes the system.
**Step 3: Lock and start** (as `root`, OS)

```bash
/u01/app/19.0.0.0/grid/crs/install/roothas.sh -postpatch
/u01/app/19.0.0.0/grid/bin/crsctl check has
ps -ef | grep smon
```

> **Warning:** This step changes the system.
**Predict:** Why does the Grid home need an unlock and a lock step?

<details><summary>Answer</summary>

Grid files are owned by root; prepatch unlocks them for the patch and postpatch re-secures them.

</details>

### PATCH-08: opatchauto with -analyze

*40 minutes, Advanced. Run as `root`.*

**Goal:** Run the check phase then the full automated patch.

**You need:** Lab2; Patch staged

**Step 1: Analyze** (as `root`, OS)

```bash
/u01/app/19.0.0.0/grid/OPatch/opatchauto apply /u01/patches/19.17/34416665 -analyze
```

Illustrative output (your names and numbers will differ):

```text
OPatchAuto successful.
```

**Step 2: Apply** (as `root`, OS)

```bash
/u01/app/19.0.0.0/grid/OPatch/opatchauto apply /u01/patches/19.17/34416665
su - oracle -c '$ORACLE_HOME/OPatch/datapatch -verbose'
```

> **Warning:** This step changes the system.
**Observe:** Which homes did opatchauto patch with no -oh option?

<details><summary>Answer</summary>

The Grid home and every Oracle home registered on the server.

</details>

### PATCH-09: Conflict cases (paper exercise)

*30 minutes, Intermediate. Run as `n/a`.*

**Goal:** Decide the action for each of the four cases.

**You need:** The conflict slide

**Step 1: Work the cases** (as `oracle`, Notebook)

```bash
# Case 1a and 1b: no conflict
# Case 2a and 2b: conflict
```

**Challenge:** Current: 19.3 + one-offs 11111 and 22222. Target 19.17. Conflict found with 11111. Write the two options and the end state of each.

<details><summary>Answer</summary>

Option 1: roll back 11111 and 22222, apply 19.17, get new one-offs and apply in a second downtime. End: 19.17 plus new 11111 and 22222. Option 2: cancel, get new one-offs first, apply 19.17 then the new ones in one window. Same end state.

</details>

**Knowledge check:** Tick the first thing to run.

<details><summary>Answer</summary>

Conflict check.

</details>

### PATCH-10: Roll back a patch

*45 minutes, Advanced. Run as `oracle`.*

**Goal:** Roll back the RU from the database home and database.

**You need:** PATCH-05 and PATCH-06 completed

**Step 1: Stop and roll back** (as `oracle`, OS)

```sql
lsnrctl stop LISTENER_DEVDB
sqlplus / as sysdba
shutdown immediate
$ORACLE_HOME/OPatch/opatch rollback -silent -id 34419443
$ORACLE_HOME/OPatch/opatch rollback -silent -id 34444834
```

> **Warning:** This step changes the system.
**Step 2: Start and datapatch** (as `oracle`, OS and SQL*Plus)

```sql
sqlplus / as sysdba
startup
exit
cd $ORACLE_HOME/OPatch; ./datapatch -verbose
select patch_id, action, status from dba_registry_sqlpatch order by action_time;
```

Illustrative output (your names and numbers will differ):

```text
34419443 ROLLBACK SUCCESS
```

> **Warning:** This step changes the system.
**Observe:** Which action appears in dba_registry_sqlpatch after the rollback?

<details><summary>Answer</summary>

ROLLBACK with STATUS SUCCESS, next to the earlier APPLY row.

</details>

### PATCH-11: CDB and PDB patching

*45 minutes, Advanced. Run as `oracle`.*

**Goal:** Run datapatch for a CDB and selected PDBs.

**You need:** DEVCDB with PDBs; Home already patched

**Step 1: Open all PDBs** (as `oracle`, SQL*Plus)

```sql
alter pluggable database all open;
show pdbs
```

> **Warning:** This step changes the system.
**Step 2: datapatch** (as `oracle`, OS)

```bash
cd $ORACLE_HOME/OPatch
./datapatch -verbose
./datapatch -PDBS PDB1,PDB2 -verbose
```

> **Warning:** This step changes the system.
**Step 3: Verify per container** (as `oracle`, SQL*Plus)

```sql
select con_id, patch_id, status from cdb_registry_sqlpatch order by con_id, action_time;
```

**Predict:** What happens to a PDB that was closed during datapatch?

<details><summary>Answer</summary>

It is skipped; open it and rerun datapatch for that PDB.

</details>

### PATCH-12: Patching runbook and drill

*50 minutes, Advanced. Run as `oracle`.*

**Goal:** Write the patching plan and walk through it.

**You need:** Lab1

**Step 1: Write the runbook** (as `oracle`, Document)

```bash
# sections: assessment, plan, prechecks, patching, verification, rollback, communication
```

**Step 2: Dry run with -analyze or prereq only** (as `oracle`, OS)

```bash
opatch prereq CheckConflictAgainstOHWithDetail ...
opatch prereq CheckSystemSpace ...
```

**Troubleshooting:** opatch apply stops: 'Prerequisite check CheckActiveFilesAndExecutables failed'. First action?

<details><summary>Answer</summary>

Stop all processes using the home (database, listener, tools) and retry.

</details>

**Troubleshooting:** datapatch ends with errors about invalid objects. First action?

<details><summary>Answer</summary>

Run utlrp.sql, check dba_objects for invalid SYS objects, then rerun datapatch.

</details>

**Knowledge check:** Tick the best order.

<details><summary>Answer</summary>

Assess, plan, precheck, patch.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Level | `opatch lspatches; opatch lsinventory` |
| Check | `opatch prereq CheckConflictAgainstOHWithDetail\|CheckSystemSpace -phBaseDir <dir> -oh <home>` |
| Apply | `opatch apply -oh <home> -local -silent <dir>` |
| Auto | `opatchauto apply <dir> [-oh <home>] [-analyze]` |
| SQL part | `$ORACLE_HOME/OPatch/datapatch -verbose` |
| Verify | `select * from dba_registry_sqlpatch; dba_registry` |
| Rollback | `opatch rollback -id <patch>; datapatch -verbose` |
| GI standalone | `crsctl stop has; roothas.sh -prepatch ... -postpatch; crsctl check has` |
| PDBs | `datapatch -PDBS PDB1,PDB2` |

## Errors you may meet

| Error | First action |
|---|---|
| Prerequisite check failed (conflict) | Read the detail; choose a conflict case; request a merge patch |
| OPatch version too low | Update with patch 6880880 |
| Not enough space | Free space in the home, /tmp and inventory |
| Files in use | Stop database, listener and home processes |
| datapatch skipped a PDB | Open the PDB and rerun with -PDBS |
| lspatches shows old level | Wrong home or ORACLE_HOME set; check inventory |

## Check your understanding

**patching**

1. What is the quarterly patch vehicle for 19c?
   <details><summary>Answer</summary>

   Release Update (RU)

   </details>
2. Which tool patches the home and which patches the database?
   <details><summary>Answer</summary>

   OPatch or opatchauto for the home; datapatch for the database

   </details>
3. Which patch number is OPatch?
   <details><summary>Answer</summary>

   6880880

   </details>
4. Name the four process stages.
   <details><summary>Answer</summary>

   Assessment, plan, prechecks, patching

   </details>
5. Must you run datapatch after a home patch?
   <details><summary>Answer</summary>

   Yes, on every database using that home

   </details>
6. What does -analyze do?
   <details><summary>Answer</summary>

   Runs checks only; applies nothing

   </details>
7. What does rollback need besides opatch rollback?
   <details><summary>Answer</summary>

   datapatch to undo the SQL changes

   </details>

### Key takeaways

- Quarterly Release Updates
- Assess a month ahead, plan, precheck, patch
- OPatch first: update and prerequisite checks
- GI home then DB home
- datapatch finishes the job
- Know the rollback and conflict cases

## References

**Oracle documentation**

- OPatch User's Guide
- Oracle Database 19c Release Update README for your RU
- Database Upgrade and Patching docs: datapatch
- My Oracle Support: CPU Patch Availability Document

**Related modules**

- 06 ASM (GI home)
- 10 and 11 RMAN (backup)
- 13 Database upgrade
- 14 Data Guard
