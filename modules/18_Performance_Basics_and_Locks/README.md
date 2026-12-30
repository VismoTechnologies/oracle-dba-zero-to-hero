# Module 18: Performance Basics, Locks and OS Analysis

> Find out whether the problem is a lock, the server, or the SQL, then fix it

## What you will learn

**Triage**

- DML slow: suspect locks
- SELECT slow: check OS, then SQL and plan
- Is it running now or did it run earlier?

**Locks**

- Find the blocker and the waiter
- Resolve with commit, rollback or kill
- Read ORA-00060

**OS tools**

- top, vmstat, free
- iostat, sar
- What each number means

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is 19c. v$session has FINAL_BLOCKING_SESSION from 11g. Deadlock detection is automatic in every release. HugePages and sar settings depend on the Linux distribution.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Triage: query is slow

1. **1. What type of statement?:** DML or SELECT
2. **2. DML: look for locks:** v$session, blockers
3. **3. SELECT: OS first:** CPU, memory, disk
4. **4. Then the database:** v$session_longops, v$sql, AWR, ASH

> **Note:** Opening: DML delays are usually locks; SELECT delays need OS and database analysis.

### Ask these first

| Question | Why it matters |
|---|---|
| Is the query still running? | Use live views (v$session, v$session_longops) |
| Or did it run in the past (yesterday)? | Use AWR, ASH and v$active_session_history |
| What is the SQL text and sql_id? | Needed for plan and history |
| Which tables are involved? | Check statistics, indexes and fragmentation |
| Did the plan change? | awr_sql_history style comparison, SQL baselines |
| What changed (patch, data, stats)? | Most regressions have a cause |

### recommendations checklist

| Action | Detail |
|---|---|
| Keep the database patched | Latest or N-1 Release Update (January, April, July, October) |
| Gather statistics | Table, index, schema; dictionary and fixed object statistics |
| Validate or rebuild indexes | Only when there is evidence |
| Table move or shrink | Reclaim space and reduce I/O |
| Check the execution plan | Plan change is a common cause |
| SQL profile | Last option; let the optimizer choose when it can |

> **Warning:** Rebuilding all indexes on a schedule is not a general tuning method. Rebuild or shrink only when measured.

### Common performance problem areas

| Area | Examples |
|---|---|
| Memory allocation | Small buffer cache, shared pool, PGA |
| I/O contention | Hot datafiles, slow disks |
| Application code | Bad SQL, missing indexes, row-by-row loops |
| Resource contention | Locks, latches, enqueues |
| Network | Latency, bandwidth, SQL*Net waits |

> **Note:** Memory management choices: AMM, ASMM or manual (see module 03).

### Views for performance work

| Group | Views |
|---|---|
| Statistics | v$sysstat, v$sesstat, v$system_event, v$session_event, v$service_event |
| Instance | v$database, v$instance, v$parameter, v$process, v$bgprocess |
| Disk | v$datafile, v$filestat, v$log, v$tempfile, v$tempseg_usage |
| Contention | v$lock, v$undostat, v$waitstat, v$latch |
| Memory | v$buffer_pool_statistics, v$librarycache, v$sgainfo, v$pgastat |
| Long running | v$session_longops |

### How locks work

- Transaction 1 changes many rows; each row lock lasts until COMMIT or ROLLBACK.
- Oracle locks at the lowest level (row), and does not escalate.
- Queries do not take row locks, so readers never block writers.

### DML locks

| Lock | Level | Taken by |
|---|---|---|
| TX | Transaction (row) | Each row you change; exclusive until commit or rollback |
| TM | Table, mode RX (row exclusive) | Every DML on the table |
| Enqueue queue | FIFO | Waiters queue up in order |
| Readers | None | Plain SELECT takes no row lock |

> **Note:** Summary: anybody can select; nobody can update the locked row; other rows are free; the table itself cannot be altered while the lock exists.

### A lock conflict

- At 9:00:05 transaction 2 waits for the row held since 9:00:00.
- 5 hours; users still wait.
- Typical causes: uncommitted changes, long transactions, unnecessarily high locking.

### Create a lock conflict (observed)

*two sessions on DEVDB*

```sql
-- Session 1 (user HR)
SQL> UPDATE employees SET salary=salary+100 WHERE employee_id=100;
1 row updated.
-- Session 2 (same user or another)
SQL> UPDATE employees SET salary=salary+200 WHERE employee_id=100;
(hangs: waiting for session 1)
-- Session 1
SQL> commit;
session 2 now continues: 1 row updated.
```

> **Note:** Session 2 stayed blocked until session 1 ended its transaction.

> **Note:** A lock on row 100 lets others update other rows, but not row 100.

> **Warning:** Passwords for lab users are not reproduced here; use your lab accounts.

### Find and clear the blocker (observed)

*As SYSDBA*

```sql
SQL> select SID, SERIAL#, USERNAME from V$SESSION where SID in (select BLOCKING_SESSION from V$SESSION);
 SID SERIAL# USERNAME
 18  25064 HR
SQL> alter system kill session '18,25064' immediate;
System altered.
$ tail -f $ORACLE_BASE/diag/rdbms/devdb/DEVDB/trace/alert_DEVDB.log
KILL SESSION for sid=(18, 25064):
 Mode = KILL HARD SAFE
 Result = ORA-0
```

> **Note:** The blocker (SID 18) was found and killed; the alert log recorded the kill.

> **Warning:** Kill is an emergency step. First ask the user to commit or roll back.

> **Tip:** A killed session rolls back its open transaction; a large one can take a long time.

### Better blocker queries

| Need | Query |
|---|---|
| Who waits and for whom | select sid, serial#, username, blocking_session, event, seconds_in_wait from v$session where blocking_session is not null; |
| Final blocker (19c) | select sid, final_blocking_session from v$session where final_blocking_session is not null; |
| Waiter SQL | select s.sid, q.sql_text from v$session s join v$sql q on s.sql_id=q.sql_id where s.blocking_session is not null; |
| Locks held | select * from v$lock where block=1 or request>0; |
| Kill on RAC | alter system kill session 'sid,serial#,@inst' immediate; |

### Resolve a lock conflict

| Step | Action |
|---|---|
| 1 | Identify blocker and waiters, and what the blocker is doing |
| 2 | Contact the user or application owner; ask for COMMIT or ROLLBACK |
| 3 | If urgent and agreed: ALTER SYSTEM KILL SESSION ... IMMEDIATE |
| 4 | If the process lingers, find the OS process (v$process.spid) and follow your site policy |
| 5 | Fix the cause: commit sooner, shorter transactions, index foreign keys |

> **Note:** 'KILL SESSION ... IMMEDIATE' marks the session and returns without waiting.

### Deadlock ORA-00060 (observed)

*two sessions*

```sql
-- Session 1
SQL> UPDATE employees SET salary=salary+100 WHERE employee_id=100;
-- Session 2
SQL> UPDATE employees SET salary=salary+200 WHERE employee_id=200;
-- Session 1
SQL> UPDATE employees SET salary=salary+100 WHERE employee_id=200;  -- waits
-- Session 2
SQL> UPDATE employees SET salary=salary+200 WHERE employee_id=100;
ORA-00060: deadlock detected while waiting for resource
```

> **Note:** One session received ORA-00060; the other continued once the first statement was rolled back.

> **Note:** Oracle writes a trace file with the deadlock graph in the diag trace directory.

> **Warning:** Only the failing statement is rolled back, not the whole transaction.

### How Oracle handles a deadlock

| Topic | Fact |
|---|---|
| Detection | Automatic and quick: the enqueue wait is checked about every 3 seconds |
| Action | Oracle ends one session's statement with ORA-00060; the other session proceeds |
| The DBA | Does not kill anything; the application must commit or roll back |
| Trace | alert log mentions ORA-00060 and the trace file name |
| Cause | Same rows locked in opposite order; unindexed foreign keys |

> **Warning:** Neither is right: detection is within seconds (about 3), and only a statement in one session is rolled back.

### Avoiding locks and deadlocks

| Practice | Detail |
|---|---|
| Short transactions | Commit as soon as the business rule allows |
| Consistent order | Always lock tables and rows in the same order |
| Index foreign keys | Prevents table-level locks on parent and child |
| Use SELECT ... FOR UPDATE NOWAIT or WAIT n | Fail fast instead of hanging |
| No user think time | Do not hold locks while a user decides |

### OS analysis toolkit

- **top:** Load average, tasks, CPU split, memory, busy processes
- **vmstat:** Run queue (r), blocked (b), swap in and out, I/O, CPU
- **free:** Memory and swap
- **iostat:** Device tps, throughput, %iowait
- **sar:** History collected by sysstat; can replay the past

**Monitoring suites**

- OEM, OS Watcher, ExaWatcher
- Nagios
- Use history before asking about 'yesterday'

### top output

- Summary lines: uptime, load average, tasks, CPU, memory, swap.
- Task list: PID, user, priority, virtual and resident memory, %CPU, command.
- Press 1 for each CPU; M sorts by memory; P by CPU.

### top on the lab server (observed)

*oraclelab1, 2 CPUs, 19.17*

```bash
$ top
load average: 0.09, 0.03, 0.01
Tasks: 464 total, 1 running, 370 sleeping, 0 stopped, 0 zombie
%Cpu(s): 0.8 us, 0.2 sy, 0.0 ni, 98.7 id, 0.2 wa
KiB Mem : 11973444 total, 339820 free, 3004188 used, 8629436 buff/cache
KiB Swap: 15728636 total, 15626748 free, 101888 used
$ lscpu | grep -E '^CPU\(s\)'
CPU(s): 2
```

> **Note:** 7% idle, tiny load, no swapping.

> **Note:** Rule: sustained load above about twice the CPU count (2 x 2 = 4) is a concern.

> **Warning:** Common guidance is load above the number of CPUs that stays high, so use 2 x CPUs only as a loose upper limit.

### Reading top correctly

| Item | Meaning | Watch for |
|---|---|---|
| load average (1, 5, 15 min) | Average runnable plus uninterruptible tasks | Above CPU count for long |
| us / sy | User and kernel CPU | High sy: kernel or I/O overhead |
| wa | CPU waiting for I/O | High: slow or busy disks |
| st | Steal time (VM) | High: host overcommitted |
| zombie | Defunct process whose parent has not collected it | Many: fix the parent; a reboot is rarely needed |

> **Warning:** A zombie is a finished process (state Z). Uninterruptible sleep is state D (the vmstat b column) and is a sign of I/O waits.

### vmstat

- R = running, b = blocked (uninterruptible sleep).
- Si and so show swap in and out per second; they should stay near zero.
- Vmstat 5 gives a live view every 5 seconds.

### vmstat and free (observed)

*oraclelab1*

```bash
$ vmstat
r b  swpd  free buff  cache si so bi bo in cs us sy id wa st
2 0 101888 341048   8 8629428  0 0 19 51  9 9 1 1 97 1 0
$ free -g
   total used free shared buff/cache available
Mem:   11  2  0   4     8     4
Swap:  14  0  14
```

> **Note:** No swap activity (si, so = 0); 'free' is small but 'available' is 4 GB because buff/cache can be reclaimed.

> **Warning:** Do not read 'free' alone as memory pressure; use 'available'.

> **Note:** Heavy swap: size the SGA and PGA correctly and enable HugePages (module 03).

### iostat

- Top: CPU split including %iowait. Bottom: tps and throughput per device.
- Iostat -x shows await and %util, which tell you more than tps.
- Heavy I/O sources commonly listed: RMAN, export/import, SQL*Loader.

### iostat in the lab (observed)

*oraclelab1*

```bash
$ iostat
avg-cpu: %user 0.92 %nice 0.01 %system 0.79 %iowait 0.90 %steal 0.00 %idle 97.38
sda  tps 4.31 kB_read/s 37.90 kB_wrtn/s 100.77
$ iostat -d /dev/sda 2 10
sda tps 18.00 kB_read/s 2.00 kB_wrtn/s 292.00  (a short burst)
$ df -h /
/dev/mapper/ol-root 84G 79G 6.0G 93% /
```

> **Note:** Light I/O with one burst. The root file system was 93% used.

> **Warning:** A file system above 90% full is its own risk; clean up before it fills.

> **Tip:** Iostat 1 10 style loops show bursts that single snapshots hide.

### sar history

- Sar reads the daily files and shows CPU every 10 minutes.
- Look for the LINUX RESTART marker.
- Use sar -u, -r, -d, -n ALL, and -f /var/log/sa/saDD for a given day.

### sar quick reference

| Option | Reports |
|---|---|
| sar -u | CPU utilisation |
| sar -r | Memory |
| sar -S | Swap |
| sar -d -p | Disk devices |
| sar -n DEV | Network interfaces |
| sar -q | Run queue and load |
| sar -s 09:00:00 -e 10:00:00 | A time window |
| sar -f /var/log/sa/sa09 | Data for day 9 |

> **Note:** 'sar -all', 'sar -ALL' and 'sar ALL' printed the usage help; the right form is sar -A (all) or -n ALL. The sysstat package must be installed and enabled.

### HugePages and memory pages

| Item | Fact |
|---|---|
| Normal Linux page | 4 KB on x86_64 |
| HugePages | 2 MB on x86_64 (1 GB on some systems); fixed, not swapped |
| Why | Smaller page tables, less memory management, better for large SGAs |
| Check | grep Huge /proc/meminfo |
| Oracle | USE_LARGE_PAGES; works with ASMM and not with AMM |

> **Warning:** Day notes list 512 bytes, 1 MB and 2 MB. The Linux page is 4 KB; 512 bytes is a disk sector.

### Read the SQL and plan (PT notes)

| Step | Query or action |
|---|---|
| Running SQL | v$session joined to v$sqlarea on sql_address and hash value |
| Rows processed | v$sesstat joined to v$statname where name like '%row%' |
| SQL text | select sql_text from v$sql where hash_value=:h |
| Plan | v$sql_plan or DBMS_XPLAN.DISPLAY_CURSOR(sql_id) |
| Progress | v$session_longops: time_remaining, opname, target |
| History | AWR and ASH (modules 19) |

> **Note:** Webinar-06 document. Use sql_id in 19c; the hash_value joins are the older style.

### Statistics gathering

| Command | Use |
|---|---|
| exec dbms_stats.gather_schema_stats('HR'); | Schema statistics |
| exec dbms_stats.gather_table_stats('HR','EMPLOYEES'); | One table |
| exec dbms_stats.gather_dictionary_stats; | Data dictionary |
| exec dbms_stats.gather_fixed_objects_stats; | X$ and fixed views, at a representative load |
| dbms_stats.gather_database_stats | Whole database |

> **Warning:** Gather_schema_stats()' with no arguments; the schema name is required. The 19c auto stats job already runs nightly.

### Scenario: the batch update hangs

- **Report:** My update has been running 30 minutes.
- **DBA:** Does it use CPU or is it waiting?
- **Report:** The server looks idle.
- **DBA:** Then check blocking_session in v$session.
- **Report:** Session 18 is the blocker, an old HR session.
- **DBA:** Ask the user to commit. If they cannot be reached and it is agreed, kill it and tell them what was rolled back.

### Best practices

**Method**

- Collect evidence before changing anything
- Change one thing at a time
- Record before and after numbers

**Locks**

- Short transactions
- Consistent lock order
- Kill only with approval

**OS**

- Keep sar data for a week or more
- Watch load, swap, %iowait, disk full
- Use HugePages for large SGAs

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### PERF-01: Triage worksheet

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Apply the triage flow to three cases.

**You need:** None

**Step 1: Classify** (as `oracle`, Paper)

```bash
# Case A: UPDATE hangs. Case B: SELECT slow after a patch. Case C: report ran fast yesterday.
```

**Predict:** What do you check first for each case?

<details><summary>Answer</summary>

A: blockers. B: plan change, statistics, OS. C: AWR and ASH history for yesterday.

</details>

### PERF-02: Create and see a lock conflict

*30 minutes, Beginner. Run as `oracle`.*

**Goal:** Block a second session.

**You need:** HR sample schema; Two terminals

**Step 1: Session 1** (as `oracle`, Terminal 1)

```bash
update hr.employees set salary=salary+100 where employee_id=100;
```

> **Warning:** This step changes the system.
**Step 2: Session 2** (as `oracle`, Terminal 2)

```bash
update hr.employees set salary=salary+200 where employee_id=100;
```

Sample output (your names and numbers will differ):

```text
(session hangs)
```

> **Warning:** This step changes the system.
**Step 3: Release** (as `oracle`, Terminal 1)

```bash
rollback;
```

> **Warning:** This step changes the system.
**Observe:** What happens in Terminal 2 after the rollback?

<details><summary>Answer</summary>

It continues and updates 1 row.

</details>

### PERF-03: Find the blocker

*30 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Identify blocker and waiter.

**You need:** PERF-02 state

**Step 1: Blocking session** (as `sysdba`, SQL*Plus)

```sql
select sid, serial#, username from v$session where sid in (select blocking_session from v$session);
```

Sample output (your names and numbers will differ):

```text
SID 18 SERIAL# 25064 HR
```

**Step 2: Waiters and events** (as `sysdba`, SQL*Plus)

```sql
select sid, username, blocking_session, event, seconds_in_wait from v$session where blocking_session is not null;
```

**Observe:** Which wait event does the waiter show?

<details><summary>Answer</summary>

enq: TX - row lock contention.

</details>

### PERF-04: Kill a blocker

*25 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Clear the lock and read the alert log.

**You need:** PERF-03

**Step 1: Kill** (as `sysdba`, SQL*Plus)

```sql
alter system kill session '<sid>,<serial#>' immediate;
```

Sample output (your names and numbers will differ):

```text
System altered.
```

> **Warning:** This step changes the system.
**Step 2: Alert log** (as `oracle`, OS)

```bash
tail -50 $ORACLE_BASE/diag/rdbms/<db>/<sid>/trace/alert_<sid>.log
```

Sample output (your names and numbers will differ):

```text
KILL SESSION for sid=(18, 25064):
Mode = KILL HARD SAFE
```

**Challenge:** Which message does the killed session get on its next call?

<details><summary>Answer</summary>

ORA-00028: your session has been killed.

</details>

### PERF-05: Cause a deadlock

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Read ORA-00060 and the trace.

**You need:** Two terminals

**Step 1: Lock rows** (as `oracle`, T1 and T2)

```bash
T1: update hr.employees set salary=salary+100 where employee_id=100;
T2: update hr.employees set salary=salary+200 where employee_id=200;
```

> **Warning:** This step changes the system.
**Step 2: Cross** (as `oracle`, T1 then T2)

```bash
T1: update hr.employees set salary=salary+100 where employee_id=200;
T2: update hr.employees set salary=salary+200 where employee_id=100;
```

Sample output (your names and numbers will differ):

```text
ORA-00060: deadlock detected while waiting for resource
```

> **Warning:** This step changes the system.
**Step 3: Trace** (as `oracle`, OS)

```bash
grep -l 'deadlock graph' $ORACLE_BASE/diag/rdbms/*/*/trace/*.trc | tail -1
```

**Observe:** How long until ORA-00060 appeared?

<details><summary>Answer</summary>

A few seconds (about 3), not 60.

</details>

### PERF-06: Read top

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Name each section and value.

**You need:** Linux server

**Step 1: Run top** (as `oracle`, OS)

```bash
top
lscpu | grep -E '^CPU\(s\)'
```

**Knowledge check:** Tick the values to note.

<details><summary>Answer</summary>

The first four.

</details>

### PERF-07: vmstat and free

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Check run queue and swap.

**You need:** Linux

**Step 1: Sample** (as `oracle`, OS)

```bash
vmstat 5 5
free -m
```

**Observe:** Are si and so zero?

<details><summary>Answer</summary>

On an idle system yes; non-zero means swapping.

</details>

### PERF-08: iostat and disk space

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Measure disk activity.

**You need:** sysstat package

**Step 1: Run** (as `oracle`, OS)

```bash
iostat -x 2 5
df -h
```

**Step 2: Generate load** (as `oracle`, OS)

```bash
dd if=/dev/zero of=/tmp/io_test bs=1M count=500 && rm /tmp/io_test
```

> **Warning:** This step changes the system.
**Your turn:** What changes in iostat while the file is written?

<details><summary>Answer</summary>

kB_wrtn/s and %util rise.

</details>

### PERF-09: sar history

*25 minutes, Intermediate. Run as `root`.*

**Goal:** Replay yesterday.

**You need:** sysstat enabled

**Step 1: Enable and read** (as `root`, OS)

```bash
systemctl enable --now sysstat
sar -u
sar -r
sar -q
```

> **Warning:** This step changes the system.
**Troubleshooting:** sar says 'Cannot open /var/log/sa/saDD'. Why?

<details><summary>Answer</summary>

sysstat is not running or the file for that day is missing.

</details>

### PERF-10: Long operations and running SQL

*30 minutes, Intermediate. Run as `sysdba`.*

**Goal:** See what a session is doing.

**You need:** A long query

**Step 1: Longops** (as `sysdba`, SQL*Plus)

```sql
select sid, opname, target, round(time_remaining/60,1) mins_left from v$session_longops where time_remaining>0;
select sid, sql_id, status, event from v$session where username is not null;
```

**Observe:** What does time_remaining tell you?

<details><summary>Answer</summary>

Seconds left, estimated by Oracle for the long operation.

</details>

### PERF-11: Statistics and plan check

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Show the plan before and after stats.

**You need:** HR schema

**Step 1: Plan** (as `oracle`, SQL*Plus)

```sql
explain plan for select * from hr.employees where department_id=50;
select * from table(dbms_xplan.display);
```

**Step 2: Gather** (as `oracle`, SQL*Plus)

```bash
exec dbms_stats.gather_table_stats('HR','EMPLOYEES');
```

> **Warning:** This step changes the system.
**Step 3: Compare** (as `oracle`, SQL*Plus)

```sql
explain plan for select * from hr.employees where department_id=50;
select * from table(dbms_xplan.display);
```

**Predict:** Will a three-row table change plans after stats?

<details><summary>Answer</summary>

Usually not; the optimizer may still choose a full scan.

</details>

### PERF-12: Incident drill

*45 minutes, Advanced. Run as `oracle`.*

**Goal:** Diagnose three injected faults.

**You need:** Lab partner

**Step 1: Partner injects** (as `oracle`, Lab)

```bash
# a held lock, a full file system, a CPU-heavy loop
```

> **Warning:** This step changes the system.
**Step 2: Diagnose** (as `oracle`, OS and SQL*Plus)

```sql
top; df -h; vmstat 2 5
select sid, blocking_session from v$session where blocking_session is not null;
```

**Troubleshooting:** Which tool shows the full file system first?

<details><summary>Answer</summary>

df -h

</details>

**Knowledge check:** Tick safe first actions.

<details><summary>Answer</summary>

Read the evidence; contact the owner.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Blocker | `select sid, serial#, username from v$session where sid in (select blocking_session from v$session);` |
| Kill | `alter system kill session 'sid,serial#' immediate;` |
| Waiters | `select sid, event, blocking_session from v$session where blocking_session is not null;` |
| Long ops | `select sid, opname, time_remaining from v$session_longops where time_remaining>0;` |
| CPU | `top; vmstat 5; sar -u` |
| Memory | `free -m; vmstat; sar -r` |
| Disk | `iostat -x 2 5; df -h` |
| Stats | `exec dbms_stats.gather_schema_stats('S');` |
| Plan | `select * from table(dbms_xplan.display_cursor('sql_id'));` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-00060 | Deadlock; fix lock order in the application |
| ORA-00054 | Resource busy NOWAIT; retry or find the holder |
| ORA-00028 | Your session has been killed |
| ORA-01555 | Snapshot too old; undo sizing and long queries |
| Waiters stuck on enq: TX | Find and resolve the blocker |
| File system 100% | Clean up logs and trace files |

## Check your understanding

**locks and OS**

1. Which view shows the blocking session?
   <details><summary>Answer</summary>

   v$session (BLOCKING_SESSION)

   </details>
2. Does a SELECT take a row lock?
   <details><summary>Answer</summary>

   No

   </details>
3. What does ORA-00060 mean?
   <details><summary>Answer</summary>

   Deadlock detected; one statement was rolled back

   </details>
4. What is a zombie process?
   <details><summary>Answer</summary>

   A finished process the parent has not collected

   </details>
5. Which vmstat columns show swapping?
   <details><summary>Answer</summary>

   si and so

   </details>
6. What does a high %iowait mean?
   <details><summary>Answer</summary>

   CPU waiting on I/O

   </details>
7. Which tool shows history?
   <details><summary>Answer</summary>

   sar

   </details>

### Key takeaways

- Triage first: DML or SELECT, running now or earlier
- Locks live until commit or rollback
- Deadlocks are detected in seconds; the application fixes the cause
- top, vmstat, free, iostat, sar tell you about the server
- Gather statistics and check plans before rebuilding
- Kill a session only with agreement

## References

**Oracle documentation**

- Concepts: Data Concurrency and Consistency
- Performance Tuning Guide 19c
- Reference: V$SESSION, V$LOCK

**material**

- (real runs)

**Related modules**

- 03 Memory
- 19 AWR and ASH
- 20 SQL Tuning
