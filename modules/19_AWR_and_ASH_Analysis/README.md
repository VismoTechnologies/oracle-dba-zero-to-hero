# Module 19: AWR, ASH and ADDM Analysis

> Capture, generate and read the reports that explain what the database spent its time on

## What you will learn

**Capture**

- Snapshot interval and retention
- Manual snapshots
- Generate AWR, ASH and ADDM reports

**Read**

- DB time, elapsed time and average active sessions
- Load profile, efficiency, top events
- SQL ordered by elapsed and CPU time

**Decide**

- OS problem or database problem
- AWR for the trend, ASH for short events
- What to recommend

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is 19c. AWR is available from 10g with the Diagnostics Pack. Retention default is 7 days up to 11g and 8 days from 12c. In a PDB, AWR views use the AWR_PDB location when enabled.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Licence first

| Item | Fact |
|---|---|
| AWR, ASH, ADDM | Part of the Oracle Diagnostics Pack (Enterprise Edition option) |
| Control | CONTROL_MANAGEMENT_PACK_ACCESS = DIAGNOSTIC+TUNING (default on EE) |
| Without the pack | Use Statspack (free, snapshot-based) instead |
| Customer systems | Confirm the licence before you generate or share reports |

### Where to look

1. **Host problem?:** top, free, vmstat, iostat, sar, OS Watcher
2. **Database problem?:** AWR report is the first place
3. **Short or past event?:** ASH and dba_hist_active_sess_history
4. **Advice:** ADDM and SQL advisors

> **Note:** OS analysis is module 18. This module is the database side.

### What AWR is

- **MMON and MMNL:** Background processes take snapshots
- **SYSAUX tablespace:** WRH$ tables store statistics (owner SYS)
- **DBA_HIST_* views:** Query history directly
- **Reports and ADDM:** awrrpt.sql, awrddrpt.sql, addmrpt.sql

**Key points**

- Replaces Statspack
- System, session, segment, time-model and high-load SQL statistics
- Snapshots every 60 minutes by default
- Retention 8 days in 19c

### Snapshot settings (observed)

*DEVDB*

```sql
SQL> select extract(day from snap_interval)*24*60+extract(hour from snap_interval)*60+extract(minute from snap_interval) snapshot_interval,
 2 extract(day from retention)*24*60+extract(hour from retention)*60+extract(minute from retention) retention_interval, topnsql
 3 from dba_hist_wr_control;
SNAPSHOT_INTERVAL RETENTION_INTERVAL TOPNSQL
       60       11520 DEFAULT
SQL> EXEC dbms_workload_repository.modify_snapshot_settings(interval=>30);
PL/SQL procedure successfully completed.
 30  11520 DEFAULT
```

> **Note:** Retention is also a parameter of modify_snapshot_settings (minutes).

> **Warning:** The course material says 7 days of history by default; the 19c default is 8 days, as observed.

### Snapshot and report scripts

| Script or call | Use |
|---|---|
| @?/rdbms/admin/awrrpt.sql | AWR report, current instance |
| @?/rdbms/admin/awrrpti.sql | Choose the instance or DBID |
| @?/rdbms/admin/awrgrpt.sql | Global report for RAC |
| @?/rdbms/admin/awrddrpt.sql | Compare two periods |
| @?/rdbms/admin/awrsqrpt.sql | One SQL id across snapshots |
| @?/rdbms/admin/addmrpt.sql | ADDM report |
| @?/rdbms/admin/ashrpt.sql | ASH report |
| EXEC dbms_workload_repository.create_snapshot; | Manual snapshot |
| dbms_workload_repository.drop_snapshot_range(...) | Purge snapshots |

> **Note:** Awrddrpt, awrsqrpt and addmrpt.

### Generate an AWR report (observed)

*awrrpt.sql, html*

```sql
SQL> @?/rdbms/admin/awrrpt.sql
Enter value for report_type: html
Enter value for num_days: 2
Listing the last 2 days of Completed Snapshots
Snap Id Snap Started
  865 12 Aug 2024 08:30
  866 12 Aug 2024 09:30
Enter value for begin_snap: 865
Enter value for end_snap: 866
Enter value for report_name: mallik_awr_new.html
Report written to mallik_awr_new.html
```

> **Note:** One hour between snapshots 865 and 866 on 12-Aug-2024.

> **Tip:** pick a short time window (30 to 60 minutes) around the problem; split a large report into smaller ones.

> **Warning:** Never choose snapshots that span an instance restart; AWR rejects that range.

### Order to read an AWR report

| # | Section | Question it answers |
|---|---|---|
| 1 | Database and host details | Which DB, version, CPUs, memory, RAC? |
| 2 | Snapshot details | Elapsed time and DB time |
| 3 | Load profile | How busy and doing what? |
| 4 | Instance efficiency | Parsing, hit ratios |
| 5 | Top foreground events | Where did the time go? |
| 6 | Time model | CPU, parse, SQL execute |
| 7 | Operating system statistics | Host CPU and memory |
| 8 | SQL ordered by elapsed and CPU | Which statements to tune |

> **Note:** OS stats are checked against the module 18 tools.

### Elapsed time, DB time, average active sessions

| Term | Meaning |
|---|---|
| Elapsed | Wall-clock length of the report interval |
| DB time | Total time user sessions spent in the database: CPU plus non-idle waits (background excluded) |
| Average active sessions | DB time divided by elapsed time |
| Example | 1774.69 / 29.69 = 59.7 active sessions |
| Observed (the lab) | 18.30 / 60.32 = 0.30 sessions |

> **Note:** 30 on 2 CPUs is light.

### Header of the lab report (observed)

*AWR snaps 865 to 866*

```bash
DB Name DEVDB Release 19.0.0.0.0 RAC NO CDB NO
Host oraclelab1 Linux x86 64-bit CPUs 2 Memory 11.42 GB
Begin Snap: 865 12-Aug-24 08:30:23 Sessions 54
End Snap:  866 12-Aug-24 09:30:43 Sessions 55
Elapsed: 60.32 (mins)
DB Time: 18.30 (mins)
Top ADDM Finding: Commits and Rollbacks AAS 0.30 99.99%
```

> **Note:** 30 minutes in a 60-minute window is a very light load.

> **Note:** ADDM attributed almost all of it to commits (log file sync).

### Load profile

| Metric | Meaning | report value |
|---|---|---|
| DB Time(s) per second | Average active sessions | 0.3 |
| Redo size | More redo means insert, update, delete | 1,346 bytes/s |
| Logical reads | Blocks read from cache | 15.7/s |
| Block changes | Blocks modified | 5.1/s |
| Physical reads and writes | Blocks read and written to disk | 0.0 and 0.4/s |
| User calls | parse, execute, fetch, close | 0.0/s |
| Parses and hard parses | Parses = soft + hard | 0.5/s and 0.0/s |
| Executes, logons, transactions | Workload rate | 0.8/s |

> **Note:** Report values. Compare the same report on a busy and a quiet period; the trend matters more than one number.

### Instance efficiency

| Metric | Meaning | report |
|---|---|---|
| Buffer Nowait %, Redo NoWait % | No waiting for buffers or redo space | 100 |
| Buffer Hit % | Blocks found in cache | 100 |
| Library Hit %, Soft Parse % | SQL reuse | 99, 98.4 |
| Execute to Parse % | Executions that reused a parse | 35.0 |
| Parse CPU to Parse Elapsed % | CPU part of parse time | 28.6 |
| Latch Hit % | Latches obtained without waiting | 99.9 |
| % Non-Parse CPU | CPU not spent parsing | 99.9 |

> **Warning:** A high buffer hit ratio never proves good performance; always read the wait events.

### Top foreground events (observed)

*Snaps 865 to 866*

```bash
Event       Waits Total Wait Time (s) Avg Wait % DB time Wait Class
log file sync     5     1,098.1   219.63 s   100.0  Commit
DB CPU              0.5           0.0
PGA memory operation 45      0     8.38 us   0.0  Other
Wait Class: System I/O 8,930 waits, 1,663 s, avg 186.19 ms
Wait Class: Commit   11 waits,  1,401 s, avg 127.36 s
Host CPU: %User 0.7 %System 0.3 %WIO 15.1 %Idle 98.7
```

> **Note:** Five log file sync waits averaged 219 seconds and made 100% of DB time; the CPU was idle.

> **Warning:** A commit that takes minutes points to storage or the VM (suspended or slow disk), not to SQL tuning.

> **Tip:** Correlate with iostat and the alert log for the same period.

### Wait classes and common events

| Event |   | Usually means |
|---|---|---|
| db file sequential read | User I/O | Single-block reads (index lookups) |
| db file scattered read | User I/O | Multi-block scans (full scans) |
| log file sync | Commit | Waiting for LGWR to write at commit |
| enq: TX - row contention | Application | Row locks (module 18) |
| buffer busy waits | Concurrency | Hot blocks |
| direct path read/write temp | User I/O | Sorts or hashes spilling to TEMP |
| library cache lock/pin, latch waits | Concurrency | Parsing or contention |

> **Note:** Concurrency waits dominating DB time need urgent review.

### Time model and OS statistics

| Section | Look for |
|---|---|
| DB time, DB CPU | Share of CPU in DB time |
| parse time elapsed, hard parse elapsed | Parsing overhead |
| sql execute elapsed time | Time running SQL |
| Background elapsed time | Not part of DB time |
| OS statistics: busy time, idle time, load | Host CPU and memory pressure |
| Host CPU %WIO | Disk wait on the host |

> **Note:** 1 explains the OS statistics section.

### SQL statistics sections

| Section | Use |
|---|---|
| SQL ordered by Elapsed Time | Statements that cost the most wall time |
| SQL ordered by CPU Time | CPU-heavy statements |
| SQL ordered by Gets, Reads, Executions | I/O and frequency |
| SQL ordered by Physical Reads (UnOptimized) | Flash cache and Exadata analysis |
| Segment statistics | Hot tables and indexes |
| Advisory statistics | Buffer cache, PGA and shared pool sizing |

> **Note:** . 1 (buffer cache advisory).

### Find a SQL statement in the history

*sql_id example*

```sql
SQL> select sql_id, plan_hash_value, executions_delta, round(elapsed_time_delta/1e6,1) secs
 2 from dba_hist_sqlstat where sql_id='8fgdzmkchnn1a' order by snap_id;
SQL> select * from table(dbms_xplan.display_awr('8fgdzmkchnn1a'));
SQL> @?/rdbms/admin/awrsqrpt.sql
```

> **Note:** Listed 8fgdzmkchnn1a in SQL ordered by Elapsed Time: an INSERT /*+ APPEND ... */ statement.

> **Note:** A changed plan_hash_value between snapshots signals a plan change.

> **Tip:** Take the sql_id into module 20 for tuning.

### ASH in two places

- **V$ACTIVE_SESSION_HISTORY:** In memory, one sample per second, about the last hour
- **DBA_HIST_ACTIVE_SESS_HISTORY:** On disk, one sample in ten (every 10 seconds), kept with AWR retention
- **Samples hold:** Session, SQL id, event, wait class, object, program, module, blocker

****

- Only active sessions are sampled
- Whole-database history in SGA, flushed when the buffer is 66% full
- Query V$ for the last hour; DBA_HIST for older
- Table is partitioned for purging

### AWR versus ASH

| Question | AWR | ASH |
|---|---|---|
| Granularity | Snapshot totals | Per-second samples of sessions |
| Strength | Top SQL and trends for an interval | Who did what at 10:05 yesterday |
| Weakness | Misses short statements that were not 'top' | A statement under about 10 seconds may not appear in the history |
| Banking SLA case | A 10-second SQL that took 1 minute may be absent | Find it by sample time and session |
| Window | Snapshot range | Last hour in memory, then disk history |

> **Note:** Example: the application team reports at 5 PM that a query was slow at 10 AM. If it ran longer than about 10 seconds you will find it in DBA_HIST_ACTIVE_SESS_HISTORY, otherwise you may not.

### ASH report and views

**

```sql
SQL> select * from v$sgastat where name like 'ASH buffers';
SQL> select min(sample_time), max(sample_time) from v$active_session_history;
SQL> @?/rdbms/admin/ashrpt.sql
SQL> @?/rdbms/admin/ashrpti.sql   -- another instance or RAC
SQL> select sql_id, event, count(*) from v$active_session_history
 2 where sample_time > sysdate-1/24 group by sql_id, event order by 3 desc;
```

> **Tip:** Each sample is about one second of DB time in the session.

> **Warning:** Verify the ASH buffer sizing rule for your release in the Performance Tuning Guide.

### Reading an ASH report

| Section | What it shows |
|---|---|
| Top User Events and Background Events | Waits and CPU across the period |
| Top Service/Module | Which application caused it |
| Top SQL with Top Events | Statements with their waits |
| Top Sessions | Heaviest sessions |
| Top Blocking Sessions | Lock or latch holders |
| Top DB Objects and Files | Hot segments |
| Activity Over Time | When the spike happened |

> **Note:** show a sample report; this slide lists the standard sections.

### Find who blocked whom, from history

*dba_hist_active_sess_history*

```sql
SQL> create table test_a as select * from dba_hist_active_sess_history
 2 where sample_time between to_date('2016-03-26 00:05:00','yyyy-mm-dd hh24:mi:ss')
 3 and to_date('2016-03-26 00:19:00','yyyy-mm-dd hh24:mi:ss');
SQL> select session_id, session_state, blocking_session, program, sql_id, event
 2 from test_a where to_char(sample_time,'yyyy-mm-dd hh24:mi:ss')='2016-03-26 00:05:28'
 3 start with session_id=6339 connect by prior session_id=blocking_session;
```

> **Note:** : an ALTER TABLE session (6339) blocked others, with 'gc cr multi block request' waits on RAC.

> **Note:** The tree query follows blockers from a known session.

> **Tip:** Copy the window into a table before exporting it for analysis; ASH is a licensed view.

### ADDM

| Item | Detail |
|---|---|
| What | Automatic Database Diagnostic Monitor analyses each AWR snapshot pair |
| Output | Findings by impact (average active sessions), with recommendations |
| Run | @?/rdbms/admin/addmrpt.sql or dbms_addm.analyze_db |
|  | Finding 'Commits and Rollbacks', 0.30 AAS, 99.99% of activity |
| Use | Starting point, then confirm in AWR and ASH |

### Comparing two periods

| Technique | Use |
|---|---|
| awrddrpt.sql | Compare a good period with a bad period (same load shape) |
| Compare load profile | Did the workload change? |
| Compare top events | Which wait grew? |
| Compare top SQL | New SQL or plan change |
| AWR baselines | dbms_workload_repository.create_baseline protects a good period |

> **Deep dive:** A baseline is not purged with normal retention.

### Recommendations that follow the evidence

| Finding | Typical action |
|---|---|
| High DB CPU, one SQL | Tune the SQL, check plan and statistics (module 20) |
| db file scattered read | Missing index, stale statistics, full scans |
| log file sync, long | Storage latency, too many commits, redo on slow disk |
| Hard parse high | Literals instead of binds; cursor_sharing review |
| enq: TX row contention | Application locking (module 18) |
| direct path temp | Increase PGA or tune the sort |
| Memory advisor shows a better size | Resize SGA/PGA with a change record |

> **Warning:** Change one setting at a time and re-measure. AWR does not prove a cause by itself.

### Scenario: yesterday at 10 AM was slow

- **Report:** Reports were slow yesterday at 10.
- **DBA:** Is it still slow?
- **Report:** No.
- **DBA:** Then AWR for the 10 AM snapshot and ASH history. Start with the top events.
- **Report:** Log file sync is 100% of DB time.
- **DBA:** That is commit time. Check storage latency and the host at the same time before touching SQL.

### Best practices

**Capture**

- Keep 8 days or more of retention
- Take manual snapshots before and after a test
- Create a baseline of a good period

**Read**

- Start at DB time and top events
- Short windows, matching the problem
- Compare with a good period

**Report**

- Confirm the licence
- Remove host and user names before sharing
- State the evidence and the action

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### AWR-01: Check licence and settings

*20 minutes, Beginner. Run as `sysdba`.*

**Goal:** Confirm the pack setting and snapshot interval.

**You need:** Practice database

**Step 1: Pack setting** (as `sysdba`, SQL*Plus)

```sql
show parameter control_management_pack_access
```

Sample output (your names and numbers will differ):

```text
DIAGNOSTIC+TUNING
```

**Step 2: Interval and retention** (as `sysdba`, SQL*Plus)

```sql
select snap_interval, retention from dba_hist_wr_control;
```

Sample output (your names and numbers will differ):

```text
+00000 01:00:00.0  +00008 00:00:00.0
```

**Knowledge check:** Tick what needs the Diagnostics Pack.

<details><summary>Answer</summary>

The first three.

</details>

### AWR-02: Change snapshot settings

*20 minutes, Beginner. Run as `sysdba`.*

**Goal:** Set the interval to 30 minutes.

**You need:** AWR-01

**Step 1: Modify** (as `sysdba`, SQL*Plus)

```bash
exec dbms_workload_repository.modify_snapshot_settings(interval=>30);
```

Sample output (your names and numbers will differ):

```text
PL/SQL procedure successfully completed.
```

> **Warning:** This step changes the system.
**Step 2: Revert** (as `sysdba`, SQL*Plus)

```bash
exec dbms_workload_repository.modify_snapshot_settings(interval=>60);
```

> **Warning:** This step changes the system.
**Predict:** What happens to SYSAUX usage with a 30-minute interval?

<details><summary>Answer</summary>

It grows faster; watch the SYSAUX occupants.

</details>

### AWR-03: Take snapshots around a workload

*40 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Create a before and after pair.

**You need:** A workload script

**Step 1: Snapshot, run, snapshot** (as `sysdba`, SQL*Plus)

```sql
exec dbms_workload_repository.create_snapshot;
-- run a workload for 10 minutes
exec dbms_workload_repository.create_snapshot;
select snap_id, begin_interval_time from dba_hist_snapshot order by snap_id desc fetch first 4 rows only;
```

> **Warning:** This step changes the system.
**Observe:** Which two snap ids bracket your workload?

<details><summary>Answer</summary>

The last two ids created by your calls.

</details>

### AWR-04: Generate an AWR report

*30 minutes, Beginner. Run as `sysdba`.*

**Goal:** Create an html report.

**You need:** AWR-03

**Step 1: Run** (as `sysdba`, SQL*Plus)

```bash
@?/rdbms/admin/awrrpt.sql
-- html, 1 day, begin snap, end snap, report name
```

Sample output (your names and numbers will differ):

```text
Report written to <name>.html
```

**Troubleshooting:** The script says the snapshot range spans a restart. What now?

<details><summary>Answer</summary>

Pick two snapshots in the same instance incarnation.

</details>

### AWR-05: Read the header and load profile

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Compute average active sessions.

**You need:** AWR-04 report

**Step 1: Read** (as `oracle`, Browser)

```bash
# note elapsed, DB time, CPUs, load profile
```

**Challenge:** Compute AAS for elapsed 60.32 minutes and DB time 18.30 minutes.

<details><summary>Answer</summary>

18.30 / 60.32 = 0.30

</details>

**Observe:** Is that high for 2 CPUs?

<details><summary>Answer</summary>

No; the host was nearly idle.

</details>

### AWR-06: Top events and wait classes

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Classify the bottleneck.

**You need:** AWR report

**Step 1: Read** (as `oracle`, Browser)

```bash
# Top 10 Foreground Events, Wait Classes, Host CPU
```

**Troubleshooting:** Log file sync averages 219 seconds with an idle CPU. What do you check?

<details><summary>Answer</summary>

Disk latency and host I/O (iostat, VM or storage events) for that window.

</details>

### AWR-07: Find top SQL

*40 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Pick the costliest statement.

**You need:** AWR report

**Step 1: Query history** (as `sysdba`, SQL*Plus)

```sql
select sql_id, sum(elapsed_time_delta)/1e6 secs from dba_hist_sqlstat group by sql_id order by 2 desc fetch first 5 rows only;
select * from table(dbms_xplan.display_awr('<sql_id>'));
```

**Observe:** Does the plan_hash_value change over time?

<details><summary>Answer</summary>

Check dba_hist_sqlstat per snapshot for the same sql_id.

</details>

### AWR-08: ASH in memory

*30 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Query the last hour.

**You need:** Workload running

**Step 1: Top events** (as `sysdba`, SQL*Plus)

```sql
select min(sample_time), max(sample_time) from v$active_session_history;
select nvl(event,'ON CPU') event, count(*) from v$active_session_history where sample_time>sysdate-1/24 group by event order by 2 desc;
```

**Predict:** Is an idle session in ASH?

<details><summary>Answer</summary>

No; only active sessions are sampled.

</details>

### AWR-09: Generate an ASH report

*30 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Create an ASH report for a window.

**You need:** AWR-08

**Step 1: Run** (as `sysdba`, SQL*Plus)

```bash
@?/rdbms/admin/ashrpt.sql
-- html, begin time -30 minutes, duration 30
```

Sample output (your names and numbers will differ):

```text
Report written to ashrpt_1_<date>_<time>.html
```

**Observe:** Which section shows the busiest session?

<details><summary>Answer</summary>

Top Sessions.

</details>

### AWR-10: Blocking tree from ASH history

*45 minutes, Advanced. Run as `sysdba`.*

**Goal:** Use the hierarchy query.

**You need:** Lock demo from module 18

**Step 1: Create a lock** (as `oracle`, Two terminals)

```bash
update hr.employees set salary=salary+1 where employee_id=100;  -- terminal 1, then wait 2 minutes
update hr.employees set salary=salary+1 where employee_id=100;  -- terminal 2
```

> **Warning:** This step changes the system.
**Step 2: Query** (as `sysdba`, SQL*Plus)

```sql
select session_id, blocking_session, event, sql_id from v$active_session_history where blocking_session is not null and sample_time>sysdate-1/24;
```

**Observe:** Which event shows for the waiter?

<details><summary>Answer</summary>

enq: TX - row lock contention.

</details>

### AWR-11: ADDM and baseline

*40 minutes, Advanced. Run as `sysdba`.*

**Goal:** Run ADDM and protect a good period.

**You need:** Two snapshots

**Step 1: ADDM** (as `sysdba`, SQL*Plus)

```bash
@?/rdbms/admin/addmrpt.sql
```

**Step 2: Baseline** (as `sysdba`, SQL*Plus)

```sql
exec dbms_workload_repository.create_baseline(start_snap_id=>&b, end_snap_id=>&e, baseline_name=>'GOOD_DAY');
select baseline_name from dba_hist_baseline;
```

> **Warning:** This step changes the system.
**Challenge:** Why create a baseline?

<details><summary>Answer</summary>

It keeps those snapshots beyond retention for later comparison.

</details>

### AWR-12: Write the findings

*45 minutes, Advanced. Run as `oracle`.*

**Goal:** Produce a one-page analysis.

**You need:** Any AWR report

**Step 1: Template** (as `oracle`, Document)

```bash
# Problem window, DB time, AAS, top 3 events, top 3 SQL, OS evidence, recommendation, next measurement
```

**Knowledge check:** Tick what the report must contain.

<details><summary>Answer</summary>

The first three.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Settings | `select * from dba_hist_wr_control;` |
| Interval | `exec dbms_workload_repository.modify_snapshot_settings(interval=>30);` |
| Snapshot | `exec dbms_workload_repository.create_snapshot;` |
| AWR | `@?/rdbms/admin/awrrpt.sql` |
| Compare | `@?/rdbms/admin/awrddrpt.sql` |
| SQL report | `@?/rdbms/admin/awrsqrpt.sql` |
| ASH | `@?/rdbms/admin/ashrpt.sql` |
| ADDM | `@?/rdbms/admin/addmrpt.sql` |
| AAS | `DB time / elapsed` |
| History | `dba_hist_snapshot, dba_hist_sqlstat, dba_hist_active_sess_history` |

## Errors you may meet

| Error | First action |
|---|---|
| Snapshot range spans a restart | Choose snapshots from one instance run |
| Invalid snapshot id | List snapshots first (dba_hist_snapshot) |
| Empty AWR report | Snapshot too short or no activity |
| SYSAUX full | Lower retention or purge, check occupants |
| Feature not licensed | Confirm Diagnostics Pack |

## Check your understanding

**AWR and ASH**

1. How do you compute average active sessions?
   <details><summary>Answer</summary>

   DB time divided by elapsed time

   </details>
2. Default snapshot interval and retention in 19c?
   <details><summary>Answer</summary>

   60 minutes and 8 days

   </details>
3. Which view holds the last hour of ASH?
   <details><summary>Answer</summary>

   V$ACTIVE_SESSION_HISTORY

   </details>
4. Which ASH view keeps older data?
   <details><summary>Answer</summary>

   DBA_HIST_ACTIVE_SESS_HISTORY

   </details>
5. What does a long log file sync suggest?
   <details><summary>Answer</summary>

   Slow commit I/O

   </details>
6. Which script compares two periods?
   <details><summary>Answer</summary>

   awrddrpt.sql

   </details>
7. What licence do they need?
   <details><summary>Answer</summary>

   Diagnostics Pack

   </details>

### Key takeaways

- AWR keeps snapshots; ASH keeps per-second samples
- DB time over elapsed time gives average active sessions
- Read top events before SQL
- ASH finds short or past events
- ADDM gives a first opinion
- Confirm the Diagnostics Pack licence

## References

**Oracle documentation**

- Performance Tuning Guide 19c: AWR, ASH, ADDM
- Database Reference: DBA_HIST views
- Licensing Information User Manual

**material**

- AWR run (snaps 865 to 866)

**Related modules**

- 18 Performance Basics
- 20 SQL Tuning
- 14 Data Guard (Statspack on standby)
