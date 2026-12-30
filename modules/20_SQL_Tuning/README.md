# Module 20: SQL Tuning: Statistics, Plans, Advisor, Profiles and Trace

> From a slow statement to a measured fix

## What you will learn

**Find and read**

- sql_id and plan_hash_value
- EXPLAIN PLAN, DISPLAY_CURSOR, DISPLAY_AWR
- Spot full scans and plan changes

**Fix**

- Statistics, indexes, table move and shrink
- SQL Tuning Advisor
- SQL profile and plan baseline as last steps

**Prove**

- Before and after numbers
- Session trace and tkprof
- Change notes

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is 19c (19.17). TABLE MOVE ONLINE needs 12.2 or later. SQL plan baselines exist from 11g. Automatic statistics gathering runs in the nightly maintenance window. SQL Tuning Advisor needs the Tuning Pack.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Tuning workflow (the lab)

1. **Identify:** SQL text, sql_id, tables involved
2. **Check:** Statistics, indexes, plan
3. **Fix the basics:** Stats, index, move, shrink, patch
4. **Plan control:** Advisor, profile, baseline

> **Note:** Order: recommendations first, plan profiling last.

### Find the SQL id

| Method | Statement |
|---|---|
| From AWR (best) | SQL ordered by Elapsed Time (module 19) |
| From the shared pool | select sql_id, plan_hash_value from v$sql where sql_text like 'select * from mallik.student1'; |
| From ASH | select sql_id, count(*) from v$active_session_history group by sql_id order by 2 desc; |
| From a session | select sql_id from v$session where sid=:sid; |

> **Note:** Student1', plan hash value 3630931592, hash_value 1999137011.

### Identifiers are different things

| Id | Meaning |
|---|---|
| sql_id | 13-character id of the statement text |
| hash_value | Older numeric hash of the text |
| plan_hash_value | Hash of the execution plan; changes when the plan changes |
| child_number | Cursor versions of the same sql_id |

> **Note:** Trap: the v$sql_plan query using plan hash 3630931592 as hash_value returned no rows; with hash_value 1999137011 it returned the plan. Use sql_id and DBMS_XPLAN instead.

### EXPLAIN PLAN and DISPLAY_CURSOR (observed)

*17*

```sql
SQL> EXPLAIN PLAN FOR select * from mallik.student1;
SQL> select plan_table_output from table(dbms_xplan.display('plan_table',null,'basic'));
Plan hash value: 3630931592
| Id | Operation     | Name   |
| 0 | SELECT STATEMENT  |     |
| 1 | TABLE ACCESS FULL | STUDENT1 |
SQL> select * from mallik.student1;
SQL> select plan_table_output from table(dbms_xplan.display_cursor(null,null,'basic'));
EXPLAINED SQL STATEMENT: select * from mallik.student1
```

> **Note:** Both methods showed TABLE ACCESS FULL of STUDENT1 (17 rows, cost 4).

> **Note:** EXPLAIN PLAN is an estimate; DISPLAY_CURSOR shows the plan that actually ran.

> **Tip:** Add 'ALLSTATS LAST' after setting STATISTICS_LEVEL=ALL or the GATHER_PLAN_STATISTICS hint for real row counts.

### Ways to get a plan

| Method | Use | Caveat |
|---|---|---|
| EXPLAIN PLAN + DBMS_XPLAN.DISPLAY | Plan without running | Estimate; bind peeking not applied |
| DBMS_XPLAN.DISPLAY_CURSOR(sql_id,child) | Plan of a cached cursor | Must still be in the shared pool |
| DBMS_XPLAN.DISPLAY_AWR(sql_id) | Plans from history | Diagnostics Pack |
| v$sql_plan / dba_hist_sql_plan | Raw plan rows | Join on sql_id |
| SQL Monitor report | Long running SQL | Tuning Pack |

> **Note:** Others.

### Reading a plan

| Item | Meaning |
|---|---|
| Id and indentation | Parent and child steps; the most indented runs first |
| TABLE ACCESS FULL | Reads all blocks below the high-water mark |
| INDEX RANGE/UNIQUE SCAN, BY INDEX ROWID | Index access then table fetch |
| Cost, Rows, Bytes | Optimizer estimates, not measurements |
| Predicate information | Access versus filter conditions |
| Joins: NESTED LOOPS, HASH JOIN, MERGE JOIN | Join method chosen by the optimizer |

> **Warning:** A full scan is not always bad: for 17 rows or when most rows are needed it is the right plan.

### Predicate on EMPLOYEES (observed)

*HR.EMPLOYEES*

```sql
SQL> EXPLAIN PLAN FOR select * from HR.EMPLOYEES where EMPLOYEE_ID=198;
SQL> select plan_table_output from table(dbms_xplan.display('plan_table',null,'basic'));
Plan hash value: 1445457117
| 1 | TABLE ACCESS FULL | EMPLOYEES |
SQL> EXPLAIN PLAN FOR select * from HR.EMPLOYEES where FIRST_NAME='Donald';
Plan hash value: 1445457117  -- same full scan
```

> **Note:** Both predicates gave a full scan with the same plan hash value.

> **Warning:** In the standard HR schema, EMPLOYEE_ID has a primary key index, so a unique scan is expected. A full scan means no usable index, stale statistics, or a very small table. Check dba_indexes before drawing a conclusion.

> **Tip:** Lab task: create an index on FIRST_NAME and compare.

### Statistics checks (the lab recommendations)

| Task | Statement |
|---|---|
| Table stats and staleness | select owner, table_name, last_analyzed, stale_stats from dba_tab_statistics where table_name='EMPLOYEES'; |
| All stale tables | select owner, table_name from dba_tab_statistics where stale_stats='YES'; |
| Index stats | select index_name, stale_stats, last_analyzed from dba_ind_statistics where table_name='EMPLOYEES'; |
| Gather table | exec dbms_stats.gather_table_stats('MALLIK','STUDENT1'); |
| Gather index | exec dbms_stats.gather_index_stats('HR','EMP_JOB_IX'); |
| Gather schema | exec dbms_stats.gather_schema_stats('MALLIK'); |

> **Note:** A table counts as stale when more than about 10% of its rows changed.

### Statistics options

| Option | Note |
|---|---|
| estimate_percent => AUTO_SAMPLE_SIZE | Default and recommended; fast and accurate in 11g and later |
| estimate_percent => 100 | Commonly used; slow on big tables, rarely needed |
| method_opt => 'FOR ALL COLUMNS SIZE AUTO' | Histograms chosen automatically |
| cascade | Include indexes |
| Dictionary and fixed objects | gather_dictionary_stats, gather_fixed_objects_stats |

### SQL Tuning Advisor (observed)

*task my_tuning_task_1*

```sql
DECLARE l_task VARCHAR2(100);
BEGIN
 l_task := DBMS_SQLTUNE.create_tuning_task(sql_id=>'2hdq6ntm1azw7', scope=>DBMS_SQLTUNE.scope_comprehensive,
      time_limit=>500, task_name=>'my_tuning_task_1', description=>'Tuning task for 2hdq6ntm1azw7');
END; /
SQL> EXEC DBMS_SQLTUNE.execute_tuning_task(task_name=>'my_tuning_task_1');
SQL> set long 65536 longchunksize 65536 linesize 100
SQL> select dbms_sqltune.report_tuning_task('my_tuning_task_1') from dual;
```

> **Note:** STUDENT1 are stale', with the gather_table_stats call as the recommendation.

> **Warning:** SQL Tuning Advisor needs the Tuning Pack (and Diagnostics Pack).

> **Note:** Scope_comprehensive can also propose a SQL profile, indexes and restructuring.

### After gathering statistics (observed)

*task my_tuning_task_2*

```sql
SQL> execute dbms_stats.gather_table_stats('MALLIK','STUDENT1')
SQL> select owner, table_name, stale_stats from dba_tab_statistics where stale_stats='YES' and owner='MALLIK';
no rows selected
SQL> exec dbms_sqltune.execute_tuning_task(task_name=>'my_tuning_task_2');
SQL> select dbms_sqltune.report_tuning_task('my_tuning_task_2') from dual;
There are no recommendations to improve the statement.
```

> **Note:** The second task found nothing to improve after the statistics were refreshed.

> **Tip:** A repeatable lesson: run the advisor, apply the safe recommendation, run it again.

> **Note:** Drop_tuning_task when done.

### Rebuild an index

| Statement | Use |
|---|---|
| select owner, index_name, status from dba_indexes where status='INVALID'; | Find unusable indexes (partitions: dba_ind_partitions) |
| alter index HR.EMP_EMP_ID_PK rebuild online; | Small tables; sessions can continue |
| alter index HR.EMP_EMP_ID_PK rebuild; | Large index in a quiet window |
| alter index X coalesce; | Merge leaf blocks |
| alter index X rebuild parallel nologging; alter index X noparallel logging; |  |

> **Warning:** Rebuild only for a reason (unusable, fragmentation measured, move to another tablespace).

### Table move and shrink

| Statement | Notes |
|---|---|
| alter table HR.EMPLOYEES enable row movement; | Required for shrink |
| alter table HR.EMPLOYEES shrink space; | Compacts rows and lowers the high-water mark online |
| alter table HR.EMPLOYEES shrink space cascade; | Also shrinks dependent indexes |
| alter table HR.EMPLOYEES disable row movement; | Undo the setting |
| alter table HR.EMPLOYEES move; | Offline move: indexes become UNUSABLE |
| alter table HR.EMPLOYEES move online; | 12.2 and later; maintains indexes |

> **Warning:** After a plain MOVE all indexes become UNUSABLE and must be rebuilt. Shrink needs ASSM tablespaces.

### Invalid and unusable objects

| Check | Fix |
|---|---|
| select owner, object_name, object_type from dba_objects where status='INVALID'; | @?/rdbms/admin/utlrp.sql recompiles (also after patching) |
| Unusable indexes | alter index ... rebuild |
| Effect on speed | PL/SQL is recompiled at first use; unusable indexes are skipped or error |

> **Note:** Commands added.

### Solution checklist

| Action | When |
|---|---|
| Patch (opatch lsinventory first) | Known bug or old Release Update |
| Dictionary and fixed object statistics | After upgrade or major change; fixed objects at a typical load |
| Table move or shrink | Space wasted below the HWM |
| Index rebuild or coalesce | Unusable or shown to be bloated |
| Statistics with higher sample | Skewed data |
| SQL profile | Last option |

### Plan stability: three tools

1. **SQL profile:** Extra statistics hints from the Tuning Advisor; plan can still adapt
2. **SQL plan baseline (SPM):** Pins accepted plans; no extra licence
3. **SQL patch:** Adds a hint to a statement without changing code
4. **Stored outline:** Deprecated; avoid

### Force a known good plan

| Step | Detail |
|---|---|
| 1 | Run awr_sql_history.sql with the sql_id to list every plan_hash_value and its elapsed time |
| 2 | Pick the best plan (example: 12345 took 5 min; 98765 took 15 min; 23735 took 1 hour) |
| 3 | Run coe_xfr_sql_profile.sql with the sql_id and the best plan hash value |
| 4 | It writes coe_xfr_sql_profile_<sqlid>_<planhash>.sql; run that script to create the profile |

> **Warning:** Describes this; no output was captured. sql is a site script. Without them, use dba_hist_sqlstat and DBMS_SPM.

### Equivalent with built-in tools

*Added*

```sql
SQL> select snap_id, plan_hash_value, executions_delta, round(elapsed_time_delta/1e6/greatest(executions_delta,1),2) secs_per_exec
 2 from dba_hist_sqlstat where sql_id='&sql_id' order by snap_id;
SQL> var n number
SQL> exec :n := dbms_spm.load_plans_from_cursor_cache(sql_id=>'&sql_id', plan_hash_value=>&good_plan);
SQL> select sql_handle, plan_name, enabled, accepted from dba_sql_plan_baselines;
```

> **Note:** A plan baseline keeps the optimizer on an accepted plan; it can evolve to a better one after verification.

> **Warning:** Forcing a plan can hide data growth. Review profiles and baselines regularly.

### Session trace (the lab)

| Step | Detail |
|---|---|
| 1 | Find the session: select sid, serial# from v$session where username='HR'; |
| 2 | Trace it: execute dbms_system.set_sql_trace_in_session(42,27549,TRUE); |
| 3 | Run the workload and stop the trace |
| 4 | Locate the trace file (v$diag_info 'Default Trace File') and format it with tkprof |
| Own session | alter session set sql_trace=true; |

> **Warning:** DBMS_SYSTEM is unsupported. SESSION_TRACE_ENABLE(session_id, serial_num, waits=>TRUE, binds=>FALSE) and SESSION_TRACE_DISABLE.

### Trace and tkprof

*Supported method*

```sql
SQL> exec dbms_monitor.session_trace_enable(session_id=>42, serial_num=>27549, waits=>TRUE, binds=>FALSE);
-- run the statements
SQL> exec dbms_monitor.session_trace_disable(session_id=>42, serial_num=>27549);
SQL> select value from v$diag_info where name='Default Trace File';
$ tkprof <trace_file>.trc out.txt sys=no sort=prsela,exeela,fchela
count  cpu  elapsed  disk  query  current  rows
```

> **Note:** Tkprof shows parse, execute and fetch time with row counts and the wait events.

> **Warning:** Tracing adds overhead; trace one session for a short time.

> **Tip:** Delete trace files afterwards; they can hold literal values.

### Common causes of bad plans

| Cause | Fix |
|---|---|
| Stale or missing statistics | Gather statistics (observed in the lab) |
| Missing or unusable index | Create or rebuild |
| Bind peeking and skew | Adaptive cursor sharing, histograms |
| Parameter or version change | Compare optimizer_features_enable and patches |
| Implicit data type conversion | Fix the comparison types |
| Function on an indexed column | Rewrite or add a function-based index |

### Typical SQL fixes

| Symptom | Try |
|---|---|
| Full scan on a selective filter | Index, statistics |
| Row-by-row loop in PL/SQL | Set-based SQL or BULK COLLECT |
| Literals everywhere | Bind variables |
| SELECT * on wide tables | Select only needed columns |
| Large sorts to TEMP | Index, PGA, rewrite |
| Lock waits | Module 18 |

### Scenario: report slower after the weekend

- **Report:** The monthly report went from 5 minutes to an hour.
- **DBA:** Same sql_id, different plan_hash_value?
- **Report:** Yes, a new plan.
- **DBA:** Stale stats after the weekend load? Refresh them and re-test; if the old plan was faster, load it into a baseline.
- **Report:** Do I use a profile?
- **DBA:** Only after statistics and indexes are ruled out, and record the change.

### Best practices

**Method**

- Measure before and after
- One change at a time
- Test on a copy first

**Safety**

- Confirm Tuning Pack licence
- Avoid forcing plans broadly
- Keep rollback notes

**Habits**

- Use sql_id, not guesses
- Read the predicate section
- Share a short summary with the application team

### SQL trace and event 10046

| Level | Adds |
|---|---|
| 1 | Standard SQL trace (parse, execute, fetch) |
| 4 | Bind variable values |
| 8 | Wait events |
| 12 | Binds and waits |

> **Note:** Enable on your session: ALTER SESSION SET EVENTS '10046 trace name context forever, level 12'; stop with ... level 0 or 'off'. Simple form: ALTER SESSION SET sql_trace=TRUE.

### Enable tracing safely

| Need | Method |
|---|---|
| Another session | DBMS_MONITOR.SESSION_TRACE_ENABLE(session_id, serial_num, waits=>TRUE, binds=>TRUE) |
| Service or module | DBMS_MONITOR.SERV_MOD_ACT_TRACE_ENABLE(service_name, module_name, action_name) |
| Own session, named file | ALTER SESSION SET tracefile_identifier='demo'; |
| Timed statistics | TIMED_STATISTICS=TRUE (default with STATISTICS_LEVEL=TYPICAL) |
| Trace size | MAX_DUMP_FILE_SIZE (default UNLIMITED) |
| File location | select value from v$diag_info where name='Default Trace File'; |

> **Warning:** SET_SQL_TRACE_IN_SESSION is unsupported; use DBMS_MONITOR.

### Raw trace file lines

| Line | Meaning |
|---|---|
| PARSING IN CURSOR | Statement text, cursor number, user id (uid), hash and sql_id |
| PARSE, EXEC, FETCH | c = CPU, e = elapsed, p = physical reads, cr = consistent gets, cu = current gets, r = rows (times in microseconds from 11g) |
| WAIT | Event name, elapsed (ela) and parameters p1, p2, p3 |
| STAT | Row source plan with row counts |
| BINDS | Bind values (levels 4 and 12) |

### tkprof

| Option | Use |
|---|---|
| tkprof trace.trc out.txt | Format a trace file |
| sys=no | Hide recursive SYS SQL |
| sort=prsela,exeela,fchela | Order by elapsed time |
| explain=user/pass | Not recommended (password on the command line); the plan is already in the trace |
| aggregate=no | Do not merge identical statements |

> **Tip:** Read the totals first: a large gap between cpu and elapsed means waiting. Check the query column for logical I/O.

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### TUNE-01: Find a sql_id

*25 minutes, Beginner. Run as `sysdba`.*

**Goal:** Identify your statement.

**You need:** MALLIK.STUDENT1

**Step 1: Run and find** (as `sysdba`, SQL*Plus)

```sql
select * from mallik.student1;
select sql_id, plan_hash_value from v$sql where sql_text like 'select * from mallik.student1%';
```

Sample output (your names and numbers will differ):

```text
100ksqjvkhu7m 3630931592
```

**Observe:** What is the difference between sql_id and plan_hash_value?

<details><summary>Answer</summary>

sql_id identifies the text; plan_hash_value identifies the plan.

</details>

### TUNE-02: EXPLAIN PLAN versus DISPLAY_CURSOR

*30 minutes, Beginner. Run as `sysdba`.*

**Goal:** Compare the two outputs.

**You need:** TUNE-01

**Step 1: Both** (as `sysdba`, SQL*Plus)

```sql
explain plan for select * from mallik.student1;
select plan_table_output from table(dbms_xplan.display('plan_table',null,'basic'));
select * from mallik.student1;
select plan_table_output from table(dbms_xplan.display_cursor(null,null,'basic'));
```

Sample output (your names and numbers will differ):

```text
TABLE ACCESS FULL | STUDENT1
```

**Predict:** Can the two plans differ?

<details><summary>Answer</summary>

Yes: binds, statistics or parameters at run time can differ from the estimate.

</details>

### TUNE-03: Index versus full scan

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Change the plan with an index.

**You need:** HR schema

**Step 1: Check** (as `oracle`, SQL*Plus)

```sql
select index_name, column_name from dba_ind_columns where table_owner='HR' and table_name='EMPLOYEES';
```

**Step 2: Test** (as `oracle`, SQL*Plus)

```sql
explain plan for select * from hr.employees where first_name='Donald';
create index hr.emp_fname_ix on hr.employees(first_name);
explain plan for select * from hr.employees where first_name='Donald';
select * from table(dbms_xplan.display);
drop index hr.emp_fname_ix;
```

> **Warning:** This step changes the system.
**Observe:** Did the plan hash value change?

<details><summary>Answer</summary>

Yes, if the optimizer chose the index.

</details>

### TUNE-04: Stale statistics

*30 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Make a table stale and refresh it.

**You need:** MALLIK.STUDENT1

**Step 1: Change data** (as `sysdba`, SQL*Plus)

```bash
insert into mallik.student1 select * from mallik.student1;
commit;
exec dbms_stats.flush_database_monitoring_info;
```

> **Warning:** This step changes the system.
**Step 2: Check** (as `sysdba`, SQL*Plus)

```sql
select table_name, stale_stats from dba_tab_statistics where owner='MALLIK' and table_name='STUDENT1';
```

**Step 3: Gather** (as `sysdba`, SQL*Plus)

```bash
exec dbms_stats.gather_table_stats('MALLIK','STUDENT1');
```

> **Warning:** This step changes the system.
**Your turn:** Repeat the insert until STALE_STATS shows YES. How many repeats?

<details><summary>Answer</summary>

Staleness appears after about 10% of rows change.

</details>

### TUNE-05: SQL Tuning Advisor task

*40 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Create, run and read a task.

**You need:** Tuning Pack licence; TUNE-04

**Step 1: Create and run** (as `sysdba`, SQL*Plus)

```bash
declare t varchar2(100); begin t := dbms_sqltune.create_tuning_task(sql_id=>'<sql_id>', scope=>dbms_sqltune.scope_comprehensive, time_limit=>500, task_name=>'my_tuning_task_1'); end;
/
exec dbms_sqltune.execute_tuning_task(task_name=>'my_tuning_task_1');
```

> **Warning:** This step changes the system.
**Step 2: Report** (as `sysdba`, SQL*Plus)

```sql
set long 65536 longchunksize 65536 linesize 100
select dbms_sqltune.report_tuning_task('my_tuning_task_1') from dual;
```

Sample output (your names and numbers will differ):

```text
Statistics Finding: optimizer statistics are stale
```

**Step 3: Clean up** (as `sysdba`, SQL*Plus)

```bash
exec dbms_sqltune.drop_tuning_task('my_tuning_task_1');
```

> **Warning:** This step changes the system.
**Observe:** What did the advisor recommend?

<details><summary>Answer</summary>

Gather statistics on the table.

</details>

### TUNE-06: Rebuild and coalesce an index

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Check state before and after.

**You need:** HR schema

**Step 1: Rebuild** (as `oracle`, SQL*Plus)

```sql
select index_name, status from dba_indexes where owner='HR' and table_name='EMPLOYEES';
alter index hr.emp_emp_id_pk rebuild online;
select index_name, status, last_analyzed from dba_indexes where index_name='EMP_EMP_ID_PK';
```

> **Warning:** This step changes the system.
**Challenge:** Did LAST_ANALYZED change after the rebuild?

<details><summary>Answer</summary>

Yes: a rebuild gathers index statistics.

</details>

### TUNE-07: Table move, unusable indexes and shrink

*45 minutes, Advanced. Run as `oracle`.*

**Goal:** See the side effect of MOVE.

**You need:** A scratch table with an index

**Step 1: Setup** (as `oracle`, SQL*Plus)

```sql
create table tune_t as select * from all_objects;
create index tune_ix on tune_t(object_id);
```

> **Warning:** This step changes the system.
**Step 2: Move** (as `oracle`, SQL*Plus)

```sql
alter table tune_t move;
select index_name, status from user_indexes where table_name='TUNE_T';
alter index tune_ix rebuild;
```

Sample output (your names and numbers will differ):

```text
TUNE_IX UNUSABLE
```

> **Warning:** This step changes the system.
**Step 3: Online and shrink** (as `oracle`, SQL*Plus)

```sql
alter table tune_t move online;
alter table tune_t enable row movement;
alter table tune_t shrink space cascade;
drop table tune_t purge;
```

> **Warning:** This step changes the system.
**Predict:** What status will the index have after the plain MOVE?

<details><summary>Answer</summary>

UNUSABLE.

</details>

### TUNE-08: Invalid objects

*25 minutes, Beginner. Run as `sysdba`.*

**Goal:** Find and recompile.

**You need:** Practice database

**Step 1: Check** (as `sysdba`, SQL*Plus)

```sql
select owner, count(*) from dba_objects where status='INVALID' group by owner;
@?/rdbms/admin/utlrp.sql
```

**Knowledge check:** When do you run utlrp?

<details><summary>Answer</summary>

First and third.

</details>

### TUNE-09: Plan history across snapshots

*40 minutes, Advanced. Run as `sysdba`.*

**Goal:** Spot a plan change.

**You need:** AWR snapshots

**Step 1: History** (as `sysdba`, SQL*Plus)

```sql
select snap_id, plan_hash_value, executions_delta, round(elapsed_time_delta/1e6,2) secs from dba_hist_sqlstat where sql_id='&sql_id' order by snap_id;
select * from table(dbms_xplan.display_awr('&sql_id'));
```

**Observe:** How do you know a plan changed?

<details><summary>Answer</summary>

plan_hash_value differs between snapshots for the same sql_id.

</details>

### TUNE-10: SQL plan baseline

*45 minutes, Advanced. Run as `sysdba`.*

**Goal:** Load and inspect a baseline.

**You need:** A cached cursor

**Step 1: Load** (as `sysdba`, SQL*Plus)

```sql
var n number
exec :n := dbms_spm.load_plans_from_cursor_cache(sql_id=>'&sql_id');
select sql_handle, plan_name, enabled, accepted from dba_sql_plan_baselines;
```

> **Warning:** This step changes the system.
**Step 2: Remove** (as `sysdba`, SQL*Plus)

```bash
exec :n := dbms_spm.drop_sql_plan_baseline(sql_handle=>'&handle');
```

> **Warning:** This step changes the system.
**Challenge:** Why is a baseline safer than a hint in the application?

<details><summary>Answer</summary>

No code change and it can evolve after verification.

</details>

### TUNE-11: Session trace and tkprof

*45 minutes, Advanced. Run as `oracle`.*

**Goal:** Trace one session.

**You need:** Two terminals

**Step 1: Enable** (as `sysdba`, SQL*Plus)

```sql
select sid, serial# from v$session where username='HR';
exec dbms_monitor.session_trace_enable(<sid>, <serial#>, true, false);
```

> **Warning:** This step changes the system.
**Step 2: Run and format** (as `oracle`, Terminals)

```sql
-- in the HR session: select * from employees;
select value from v$diag_info where name='Default Trace File';
tkprof <file>.trc out.txt sys=no
```

**Step 3: Disable** (as `sysdba`, SQL*Plus)

```bash
exec dbms_monitor.session_trace_disable(<sid>, <serial#>);
```

> **Warning:** This step changes the system.
**Observe:** Which column shows rows fetched?

<details><summary>Answer</summary>

The rows column of the fetch line in tkprof.

</details>

### TUNE-12: Tuning case study

*60 minutes, Advanced. Run as `oracle`.*

**Goal:** Produce a before and after report.

**You need:** Lab partner

**Step 1: Partner injects** (as `oracle`, Lab)

```bash
# drop an index, make statistics stale, or lock a row
```

> **Warning:** This step changes the system.
**Step 2: Diagnose** (as `oracle`, SQL*Plus)

```bash
# sql_id, plan, statistics, advisor, fix, re-test
```

**Knowledge check:** Tick what the report states.

<details><summary>Answer</summary>

The first three.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| sql_id | `select sql_id, plan_hash_value from v$sql where sql_text like '...%';` |
| Plan | `explain plan for ...; select * from table(dbms_xplan.display);` |
| Last plan | `dbms_xplan.display_cursor(null,null,'basic')` |
| History | `dbms_xplan.display_awr('sql_id')` |
| Stale stats | `dba_tab_statistics.stale_stats` |
| Gather | `dbms_stats.gather_table_stats('O','T')` |
| Advisor | `dbms_sqltune.create/execute/report_tuning_task` |
| Baseline | `dbms_spm.load_plans_from_cursor_cache` |
| Trace | `dbms_monitor.session_trace_enable; tkprof` |
| Move | `alter table t move online; rebuild indexes if plain move` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-00942 | Table or view missing or no privilege; check the owner |
| ORA-00923 | FROM keyword not found; typo |
| ORA-00905 on EXPLAIN PLAN FOR 'sql' | Do not quote the statement |
| ORA-01502 | Index unusable after MOVE; rebuild |
| ORA-10636 | Row movement is not enabled; enable it before SHRINK SPACE |
| Advisor call fails | Check the ADVISOR privilege and the Tuning Pack licence |

## Check your understanding

**SQL tuning**

1. Which view lists SQL by sql_id?
   <details><summary>Answer</summary>

   v$sql

   </details>
2. Which call shows the last executed plan?
   <details><summary>Answer</summary>

   dbms_xplan.display_cursor(null,null,'basic')

   </details>
3. What did the advisor recommend in the lab?
   <details><summary>Answer</summary>

   Gather statistics on MALLIK.STUDENT1

   </details>
4. What happens to indexes after ALTER TABLE MOVE?
   <details><summary>Answer</summary>

   They become UNUSABLE

   </details>
5. Which package should enable tracing?
   <details><summary>Answer</summary>

   DBMS_MONITOR

   </details>
6. Which tool pins an accepted plan?
   <details><summary>Answer</summary>

   SQL plan baseline (SPM)

   </details>
7. Which licence does the advisor need?
   <details><summary>Answer</summary>

   Tuning Pack

   </details>

### Key takeaways

- Find the sql_id and its plans
- Check statistics before anything else
- Read the plan and predicates
- Use the advisor, then profile or baseline last
- Move and rebuild have side effects
- Measure and document each change

## References

**Oracle documentation**

- SQL Tuning Guide 19c
- PL/SQL Packages: DBMS_XPLAN, DBMS_SQLTUNE, DBMS_SPM, DBMS_MONITOR, DBMS_STATS
- Licensing Information User Manual

**material**

- recommendations
- runs

**Related modules**

- 18 Performance Basics
- 19 AWR and ASH
