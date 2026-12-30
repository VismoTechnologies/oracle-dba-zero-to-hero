# Module 15: Shell Scripting and Monitoring Automation

> Bash basics, cron, database, listener and space monitoring, alert log checks and backup scheduling

## What you will learn

**Script**

- File names, permissions and how to run
- Variables, arithmetic, strings, arrays
- if, for and while

**Schedule**

- crontab syntax and examples
- Environment for cron jobs
- Logging and email

**Monitor**

- Database, listener, space, locks, long queries
- Alert log via ADRCI
- A daily health check report

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Shell commands apply to Oracle Linux and Red Hat style systems. ADRCI syntax is from 11g onward. dba_tablespace_usage_metrics exists from 11g. mailx must be configured on the server. cron syntax is standard across Linux.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Why DBAs script

| Reason | Example |
|---|---|
| Repeatable checks | Is the instance up? Is the listener answering? |
| Early warning | Mail when space, locks or errors cross a limit |
| Scheduled maintenance | RMAN level 0 on Sunday, level 1 on weekdays |
| Evidence | Daily check list kept as a report |

### Script files and permissions

| Topic | Rule |
|---|---|
| File extension | Does not matter to Linux; .sh is the best practice so everyone knows it is a shell script |
| First line | #!/bin/bash (the shebang) picks the interpreter |
| Permission string | - file, d directory; then owner, group, others as rwx |
| Values | r = 4, w = 2, x = 1. 744 = rwx for owner, r for group and others; 777 is rarely correct |
| Make executable | chmod 744 test1.sh (or chmod u+x test1.sh) |

> **Note:** Sh worked without execute permission.

### Four ways to run a script

| Command | Notes |
|---|---|
| cd /u01/patches/scripts; sh test1.sh | Interpreter named; no execute bit needed; relative path |
| sh /u01/patches/scripts/test1.sh | Same with full path; works from any directory |
| cd /u01/patches/scripts; ./test1.sh | Needs the execute bit and a shebang |
| /u01/patches/scripts/test1.sh | Full path; recommended for cron |

> **Tip:** Always use full paths in cron entries.

### Variables and arithmetic

*test2.sh and test3.sh*

```bash
stringVar="Hello World"
intVar="123"
echo stringVar    #o prints the word stringVar
echo $stringVar    #o Hello World
a=8
b=4
val1=`expr $a + $b`
echo "Total value: $val1"   #o Total value: 12
```

> **Note:** Echo stringVar prints the name; $stringVar prints the value.

> **Tip:** No spaces around = in an assignment. Modern form: val1=$((a + b)).

> **Warning:** Quote variables in tests: [ "$a" = "$b" ].

### if and string handling

*test4.sh and test5.sh*

```bash
a=8; b=4
if [ $a == $b ]
then
  echo "a is equal to b"
else
  echo "a is not equal to b, $a is greater than $b"
fi
string1="Harry"; string2="Potter"
string3=$string1" "$string2
echo ${#string3}    #o 12
echo ${string3:2:5}   #o rry P
```

> **Lab result:** Output: 'Harry Potter', 12 and 'rry P' (length and slice).

> **Warning:** In plain sh the equality test is a single =. /bin/bash and run with bash.

> **Note:** = for strings.

### Arrays and loops

*test6, test7, test8*

```bash
array1=(x y z m n)
echo ${array1[2]}      #o z
echo ${#array1[*]}     #o 5
for i in {1..5}; do echo $i; done
count=0
while [ $count -lt 5 ]
do
  count=`expr $count + 1`
  echo $count
done
```

> **Note:** Index starts at 0, so [2] is the third item; length 5.

> **Warning:** 5} works in bash, not in every sh.

> **Tip:** Loop over databases from /etc/oratab the same way.

### Exit codes and tests

| Item | Meaning |
|---|---|
| $? | Exit code of the last command; 0 means success |
| if command; then ... | Runs the then block when the command returns 0 |
| && and \|\| | Run the next command only if the previous succeeded or failed |
| set -e, set -u | Stop on error; error on unset variables |
| exit 1 | Return failure so cron or the caller can see it |

> **Deep dive:** This lab uses the $? in the instance check script.

### What to monitor

- **Database:** Instance up, open mode, errors in the alert log
- **Listener:** Process, tnsping, services registered
- **Space:** File systems, ASM disk groups, FRA, tablespaces
- **Activity:** Locks, long running queries, load, memory
- **Recovery:** Backup status, archive shipping to DR

**Checklist of 8 checks**

- Database, listener, file system
- ASM disk group, locks
- Long running query
- Server memory and load

### Daily command set

*Linux and Oracle*

```sql
ps -ef | grep smon
ps -ef | grep tns
lsnrctl status
df -h
df -k | grep oraarch
export ORACLE_SID=<sid>; sqlplus / as sysdba
select instance_name, status from v$instance;
select name, open_mode from v$database;
vmstat 100
top
free -g
watch -n 2 "ps -ef|grep smon"
```

> **Note:** Also useful: nmap and telnet port tests, netstat, mount -a and rpm -q.

> **Tip:** Learn these by hand before scripting them.

> **Note:** CPU information from /proc/cpuinfo.

### Listener monitor script

*/u01/patches/scripts/listener_monitor.sh*

```bash
if tnsping DEVDB > /dev/null
then
  echo "Listener DEVDB is running"
else
  echo "Listener DEVDB is not running" | mailx -s "DEVDB listener is down" dba@example.com
fi
```

> **Note:** With the listener stopped, tnsping fails and the else branch runs.

> **Warning:** Tnsping only proves the listener answers, not that the service is registered (module 07).

> **Tip:** Use a placeholder address in lab notes; keep real addresses out of shared files.

### Instance check by process name

*Adapted from a daily check list*

```bash
#!/bin/bash
for db in $(grep -E ':[YN]' /etc/oratab | grep -v '^#' | cut -d: -f1); do
  if ps -ef | grep -v grep | grep -q "ora_pmon_${db}$"; then
    echo "Oracle instance ${db}: Up"
  else
    echo "Please start ${db} and do a health check" | mailx -s "Oracle instance ${db}: Down" dba@example.com
  fi
done
```

> **Note:** Script read ORATAB, listed names and tested for ora_pmon (or smon) in ps.

> **Warning:** Versions used 'if (( $? ))' which is bash only and used the loop variable outside the loop; rewritten here.

> **Tip:** Skip entries commented with # and ASM (+ASM) if not wanted.

### Alert log checking via ADRCI

| Step | Command |
|---|---|
| List homes | adrci exec="show homes" |
| Set the home and search | adrci exec="set home diag/rdbms/devdb/DEVDB; show alert -p \"message_text like '%ORA-%' and originating_timestamp > systimestamp-1\"" -term |
| Count errors | grep -c 'ORA-' $LOG |
| Mail if any | mailx -s "ORA- errors on $(hostname)" dba@example.com < $LOG |

> **Note:** This lab uses the quoting above; test the quoting on your shell.

### Alert log script (adapted)

*alert_log_check_daily.sh*

```bash
#!/bin/bash
export ORACLE_SID=DEVDB
export ORACLE_HOME=/u01/app/oracle/product/19.0.0.0/dbhome_1
export PATH=$ORACLE_HOME/bin:/usr/sbin:$PATH
LOG=/home/oracle/bin/alert_log_check_$(date +%Y%m%d).log
adrci exec="set home diag/rdbms/devdb/DEVDB; show alert -p \"message_text like '%ORA-%' and originating_timestamp > systimestamp-1\"" -term > $LOG
n=$(grep -c 'ORA-' $LOG)
if [ "$n" -ne 0 ]; then
  mailx -s "ORA- errors on $(hostname): $ORACLE_SID" dba@example.com < $LOG
fi
```

> **Tip:** Run every morning from cron; keep logs for a week.

> **Warning:** The adrci path must match 'show homes' on your server.

### Space monitoring

| Target | Check |
|---|---|
| File systems | df -h \| awk '{ if ($5+0 > 85) print }' |
| Archive destination | df -h /u01/archive; FRA: select * from v$recovery_file_dest; |
| ASM disk groups | select name, total_mb, free_mb, round(free_mb/total_mb*100) pct_free from v$asm_diskgroup; |
| Tablespaces | dba_tablespace_usage_metrics (percent used) |
| Temp and undo | v$sort_usage, undo stats |

> **Deep dive:** Named file system and ASM disk group monitoring; the queries are added.

### File system threshold check

*fs_monitor.sh*

```bash
#!/bin/bash
THRESHOLD=85
df -hP | awk 'NR>1 {gsub("%","",$5); if ($5+0 >= '$THRESHOLD') print $6, $5"%"}' > /tmp/fs_alert.$$
if [ -s /tmp/fs_alert.$$ ]; then
  mailx -s "Space alert on $(hostname)" dba@example.com < /tmp/fs_alert.$$
fi
rm -f /tmp/fs_alert.$$
```

> **Tip:** -P keeps each file system on one line.

> **Warning:** Test the threshold with a low value first so you see an email.

### Locks and long-running queries

| Check | Query |
|---|---|
| Blockers and waiters | select blocking_session, sid, serial#, event, seconds_in_wait from v$session where blocking_session is not null; |
| Long running SQL | select sid, serial#, sql_id, elapsed_time/1e6 secs from v$sql s join v$session using (sql_id) where status='ACTIVE' ... (or v$session_longops) |
| Long operations | select sid, opname, sofar, totalwork, time_remaining from v$session_longops where totalwork > sofar; |

> **Deep dive:** Named locks and long running queries as items 5 and 6; module 18 covers the performance side in detail.

### Server load checks

| Tool | Reads |
|---|---|
| free -g | Memory and swap |
| vmstat 5 5 | Run queue, memory, swap, IO, CPU |
| top / uptime | Load average and top processes |
| /proc/cpuinfo | CPUs, cores, model |
| cat /proc/sys/fs/file-max; lsof \| wc -l | Open file limit and usage |
| sar, iostat | History and disk IO (module 18) |

### The master daily check list

1. **Master script:** DailyCheckList.sh runs everything and builds the report
2. **SQL part:** DailyCheck_html.sql: about 30 database checks spooled as HTML
3. **OS part:** Memory, CPU, load, file systems
4. **Report:** One HTML file, e-mailed to the team

> **Note:** Described this design; the real scripts were not shown. Build your own version in the labs.

### SQL*Plus HTML report (pattern)

*DailyCheck_html.sql (illustrative)*

```sql
set markup html on spool on entmap off
set pages 1000 lines 200 feedback off
spool /home/oracle/reports/daily_check.html
prompt <h3>Instance</h3>
select instance_name, status, startup_time from v$instance;
prompt <h3>Tablespaces over 85 percent</h3>
select tablespace_name, round(used_percent,1) used_pct from dba_tablespace_usage_metrics where used_percent > 85;
spool off
set markup html off
```

> **Deep dive:** Illustrative; the course folder's real script is not included in the notes.

> **Tip:** Mailx -a attaches the file; or mail the HTML as the body with the right Content-Type header.

> **Note:** Add backup status, invalid objects, archive lag, tablespaces and locks.

### cron syntax

| Field | Range |
|---|---|
| 1 minute | 0 to 59 |
| 2 hour | 0 to 23 |
| 3 day of month | 1 to 31 |
| 4 month | 1 to 12 or JAN to DEC |
| 5 day of week | 0 to 6 (0 = Sunday) or SUN to SAT |
| command | Always a full path to the script |

> **Note:** Crontab -l lists, crontab -e edits.

### cron examples, corrected

| Goal | Correct entry |   |
|---|---|---|
| Every hour | 0 * * * * /u01/patches/scripts/listener_monitor.sh | As in the lab |
| Every hour, weekdays only | 0 * * * 1-5 /u01/patches/scripts/listener_monitor.sh | wrote '0 * * * * MON-FRI' which is not valid |
| Every 30 minutes | */30 * * * * /u01/patches/scripts/listener_monitor.sh | wrote 6 fields and 'hours' |
| Every 10 minutes | */10 * * * * /u01/patches/scripts/listener_monitor.sh | Same correction |
| RMAN level 0, Sunday 10 PM | 0 22 * * SUN /u01/patches/scripts/RMAN_level_0.sh | As in the lab |
| RMAN level 1, Monday to Saturday 10 PM | 0 22 * * MON-SAT /u01/patches/scripts/RMAN_level_1.sh | As in the lab |

> **Warning:** Corrections: cron has five time fields. The day-of-week field takes MON-FRI or 1-5; there is no separate sixth field. Also '*/30' means every 30 minutes, not hours.

### Make cron jobs reliable

**Environment**

- cron has a minimal PATH and no profile
- Set ORACLE_HOME, ORACLE_SID, PATH inside the script
- Source oraenv or use full paths

**Output**

- Redirect stdout and stderr to a dated log
- Mail on failure only
- Keep and rotate logs

**Safety**

- Do not overlap runs (lock file)
- Use the oracle user's crontab
- Test by hand with env -i

> **Deep dive:** Log 2>&1 (percent signs must be escaped in crontab).

### RMAN backup scripts for cron

*DEVDB_SUN_L0.sh*

```bash
#!/bin/bash
. /home/oracle/.bash_profile   # or export ORACLE_HOME/ORACLE_SID/PATH
export ORACLE_SID=DEVDB
rman target / log=/u01/backup/logs/DEVDB_L0_$(date +%Y%m%d).log <<EOF
run {
 backup incremental level 0 database plus archivelog delete input;
 delete noprompt obsolete;
}
EOF
```

> **Note:** Sh created by the instructor.

> **Warning:** 'delete input' removes archived logs after backup: do not use it where a standby must still receive them (module 14).

> **Note:** Level 1 is the same with 'incremental level 1' (module 10).

### Other automation topics

| Task | Command |
|---|---|
| Max log sequence | select max(sequence#) from v$log; (compare primary and DR) |
| Extract DDL | set long 1000000; select dbms_metadata.get_ddl('TABLE','EMP','SCOTT') from dual; |
| DB links | select owner, db_link, host from dba_db_links; |
| Rebuild index online | alter index <owner>.<index> rebuild online; |
| Find unusable indexes | select owner, index_name, status from dba_indexes where status = 'UNUSABLE'; |
| Metadata for tablespaces | spool a get_ddl loop over dba_tablespaces |

> **Warning:** Never put a visible password in a CREATE DATABASE LINK script; use a wallet or prompt.

### Disaster recovery layouts

| Primary | DR |
|---|---|
| File system | ASM |
| ASM | File system |
| RAC on ASM | Standalone on file system |
| Standalone on file system | RAC on ASM |
| File system | File system |
| Standalone ASM | Standalone ASM |
| RAC ASM | RAC ASM |

> **Note:** Monitoring scripts must adapt to each layout (ASM versus file system). Details in module 14.

### Monitoring DR (log shipping)

| Check | Query |
|---|---|
| Latest log on primary | select max(sequence#) from v$log; |
| Latest applied on standby | select max(sequence#) from v$archived_log where applied='YES'; |
| Lag | select name, value from v$dataguard_stats where name like '%lag'; |
| Archive destination status | select dest_id, status, error from v$archive_dest where status != 'INACTIVE'; |

### Scenario: the cron job never ran

- **Report:** The nightly RMAN level 1 did not run.
- **DBA:** Does the script run by hand as oracle? Did cron find it?
- **Report:** By hand yes. Cron log shows it started but produced no backup.
- **DBA:** Then it is the environment. cron has no ORACLE_HOME or PATH. Add them inside the script and log the output.
- **Report:** Added. It works.
- **DBA:** Also add a check that mails you when the log has RMAN- errors.

### Safe scripting rules

**Do**

- Use #!/bin/bash and full paths
- Quote variables
- Check exit codes
- Keep scripts in version control

**Avoid**

- Passwords in scripts or command lines
- kill -9 on database processes
- Deleting files without a test run
- Running as root without need

**Test**

- Dry run with echo
- Run as the cron user
- Failure test: stop the listener and see the alert

> **Warning:** Killed the TEST and UAT smon processes with kill -9 to simulate failure. Do this only on a practice server.

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### SHELL-01: First script and permissions

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Create, run and secure a script.

**You need:** Practice server

**Step 1: Create** (as `oracle`, OS)

```bash
mkdir -p /u01/patches/scripts
cd /u01/patches/scripts
vi test1.sh  # echo "Hello Mallik"
```

> **Warning:** This step changes the system.
**Step 2: Run four ways** (as `oracle`, OS)

```bash
sh test1.sh
sh /u01/patches/scripts/test1.sh
./test1.sh
/u01/patches/scripts/test1.sh
```

Sample output (your names and numbers will differ):

```text
Hello Mallik
-bash: ./test1.sh: Permission denied
```

**Step 3: Fix the permission** (as `oracle`, OS)

```bash
chmod 744 test1.sh
ls -l test1.sh
./test1.sh
```

> **Warning:** This step changes the system.
**Predict:** Why does sh test1.sh work without execute permission?

<details><summary>Answer</summary>

The shell reads the file as input; only direct execution needs the x bit.

</details>

**Knowledge check:** Tick what 744 means.

<details><summary>Answer</summary>

The first three.

</details>

### SHELL-02: Variables, if and strings

*30 minutes, Beginner. Run as `oracle`.*

**Goal:** Reproduce the test2 to test5 scripts.

**You need:** Lab 1 done

**Step 1: Write the scripts** (as `oracle`, OS)

```bash
vi test2.sh test3.sh test4.sh test5.sh
bash test2.sh; bash test3.sh; bash test4.sh; bash test5.sh
```

Sample output (your names and numbers will differ):

```text
stringVar
Hello World
Total value: 12
Harry Potter
12
rry P
```

> **Warning:** This step changes the system.
**Observe:** What did 'echo stringVar' print and why?

<details><summary>Answer</summary>

The word stringVar; without $ it is plain text.

</details>

**Challenge:** Rewrite test3.sh using $(( )) instead of expr.

<details><summary>Answer</summary>

val1=$((a + b)); echo "Total value: $val1"

</details>

### SHELL-03: Arrays and loops

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Use for and while loops.

**You need:** Lab 1 done

**Step 1: Write and run** (as `oracle`, OS)

```bash
vi test6.sh test7.sh test8.sh
bash test6.sh; bash test7.sh; bash test8.sh
```

Sample output (your names and numbers will differ):

```text
z
joseph
5
1 2 3 4 5
```

> **Warning:** This step changes the system.
**Challenge:** Loop over the SIDs in /etc/oratab and print each.

<details><summary>Answer</summary>

for db in $(grep -E ':[YN]' /etc/oratab | grep -v '^#' | cut -d: -f1); do echo $db; done

</details>

### SHELL-04: Listener monitor script

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Alert when tnsping fails.

**You need:** Listener on DEVDB

**Step 1: Write it** (as `oracle`, OS)

```bash
vi /u01/patches/scripts/listener_monitor.sh  # if tnsping DEVDB > /dev/null; then echo up; else echo down; fi
chmod 744 /u01/patches/scripts/listener_monitor.sh
```

> **Warning:** This step changes the system.
**Step 2: Test both branches** (as `oracle`, OS)

```bash
/u01/patches/scripts/listener_monitor.sh
lsnrctl stop
/u01/patches/scripts/listener_monitor.sh
lsnrctl start
```

Sample output (your names and numbers will differ):

```text
Listener DEVDB is running
Listener DEVDB is not running
```

> **Warning:** This step changes the system.
**Troubleshooting:** The listener is up but ORA-12514 hits users and the script says OK. Why?

<details><summary>Answer</summary>

tnsping tests only the listener; check services with lsnrctl services or a real sqlplus connection.

</details>

### SHELL-05: Instance and process check

*35 minutes, Intermediate. Run as `oracle`.*

**Goal:** Check every instance in oratab.

**You need:** One or more instances

**Step 1: Write the script** (as `oracle`, OS)

```bash
vi /u01/patches/scripts/db_check.sh  # loop over /etc/oratab, test ora_pmon_<sid> in ps
chmod 744 /u01/patches/scripts/db_check.sh
/u01/patches/scripts/db_check.sh
```

> **Warning:** This step changes the system.
**Step 2: Create a failure** (as `oracle`, SQL*Plus)

```sql
sqlplus / as sysdba
shutdown immediate
exit
/u01/patches/scripts/db_check.sh
sqlplus / as sysdba
startup
```

> **Warning:** This step changes the system.
**Observe:** What does the script print for a down instance?

<details><summary>Answer</summary>

The 'please start the database' message and the mail alert for that SID.

</details>

### SHELL-06: cron basics

*30 minutes, Beginner. Run as `oracle`.*

**Goal:** Schedule a job every minute and read the log.

**You need:** Practice server

**Step 1: Add a job** (as `oracle`, crontab)

```bash
crontab -e
# */1 * * * * /u01/patches/scripts/test1.sh >> /tmp/test1_cron.log 2>&1
crontab -l
```

> **Warning:** This step changes the system.
**Step 2: Watch it** (as `oracle`, OS)

```bash
tail -f /tmp/test1_cron.log
```

**Step 3: Remove it** (as `oracle`, crontab)

```bash
crontab -e  # delete the test line
```

> **Warning:** This step changes the system.
**Predict:** Write the entry for 'weekdays at 06:30'.

<details><summary>Answer</summary>

30 6 * * 1-5 <script>

</details>

**Troubleshooting:** '0 * * * * MON-FRI script' is rejected. Why?

<details><summary>Answer</summary>

Five time fields only; MON-FRI belongs in the fifth field: 0 * * * MON-FRI script.

</details>

### SHELL-07: Environment for cron

*35 minutes, Intermediate. Run as `oracle`.*

**Goal:** Prove that cron needs its own environment.

**You need:** Lab 6 done

**Step 1: A script that fails in cron** (as `oracle`, OS)

```bash
vi /u01/patches/scripts/env_test.sh  # sqlplus -v >> /tmp/env_test.log 2>&1
# add to crontab: */1 * * * * /u01/patches/scripts/env_test.sh
tail /tmp/env_test.log
```

Illustrative output (your names and numbers will differ):

```text
sqlplus: command not found
```

> **Warning:** This step changes the system.
**Step 2: Fix** (as `oracle`, OS)

```bash
# add: export ORACLE_HOME=...; export PATH=$ORACLE_HOME/bin:$PATH
tail /tmp/env_test.log
```

> **Warning:** This step changes the system.
**Observe:** Which variables did you need?

<details><summary>Answer</summary>

ORACLE_HOME, ORACLE_SID, PATH (and LD_LIBRARY_PATH if required).

</details>

### SHELL-08: Alert log check with ADRCI

*40 minutes, Intermediate. Run as `oracle`.*

**Goal:** Mail yourself the ORA- errors of the last day.

**You need:** Database with alert log; mailx configured (or print to screen)

**Step 1: Find the ADR home** (as `oracle`, OS)

```bash
adrci exec="show homes"
```

**Step 2: Build the script** (as `oracle`, OS)

```bash
vi /u01/patches/scripts/alert_check.sh  # set home, show alert -p, grep -c ORA-
chmod 744 /u01/patches/scripts/alert_check.sh
/u01/patches/scripts/alert_check.sh
```

> **Warning:** This step changes the system.
**Step 3: Test the counting and mail logic without touching the database** (as `oracle`, OS)

```bash
echo 'ORA-00001: test line' > /tmp/test_alert.log
grep -c 'ORA-' /tmp/test_alert.log
mailx -s 'alert test' dba@example.com < /tmp/test_alert.log
```

> **Warning:** This step changes the system.
**Knowledge check:** Tick what the script needs set first.

<details><summary>Answer</summary>

The first three.

</details>

### SHELL-09: Space monitoring

*35 minutes, Intermediate. Run as `oracle`.*

**Goal:** Alert on file system, FRA and ASM free space.

**You need:** Practice server

**Step 1: File system script** (as `oracle`, OS)

```bash
vi /u01/patches/scripts/fs_monitor.sh  # threshold 85
THRESHOLD=1 /u01/patches/scripts/fs_monitor.sh  # low value to see an alert
```

> **Warning:** This step changes the system.
**Step 2: Database space queries** (as `oracle`, SQL*Plus)

```sql
select * from v$recovery_file_dest;
select name, total_mb, free_mb from v$asm_diskgroup;
select tablespace_name, round(used_percent,1) from dba_tablespace_usage_metrics order by 2 desc;
```

**Predict:** Why test with a threshold of 1?

<details><summary>Answer</summary>

To force an alert and prove the mail and logic work.

</details>

### SHELL-10: Locks and long queries report

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Report blockers and long operations.

**You need:** Two sessions

**Step 1: Create a lock** (as `oracle`, session 1 and 2)

```bash
# session 1: update hr.employees set salary=salary where employee_id=100; (no commit)
# session 2: update hr.employees set salary=salary where employee_id=100; (waits)
```

> **Warning:** This step changes the system.
**Step 2: Report it** (as `oracle`, SQL*Plus)

```sql
select sid, serial#, blocking_session, event, seconds_in_wait from v$session where blocking_session is not null;
select sid, opname, sofar, totalwork from v$session_longops where totalwork > sofar;
```

**Challenge:** Wrap the blocker query in a script that mails when any session waits more than 300 seconds.

<details><summary>Answer</summary>

Run sqlplus -s with the query and a seconds_in_wait > 300 filter; mail when the output is not empty.

</details>

### SHELL-11: Daily health check report

*70 minutes, Advanced. Run as `oracle`.*

**Goal:** Build a master script and an HTML report.

**You need:** Labs 4 to 10

**Step 1: SQL part** (as `oracle`, OS)

```bash
vi /u01/patches/scripts/DailyCheck_html.sql  # set markup html on; spool; instance, tablespaces, invalid objects, locks, backup status
```

> **Warning:** This step changes the system.
**Step 2: Master script** (as `oracle`, OS)

```bash
vi /u01/patches/scripts/DailyCheckList.sh  # run the SQL, add df, free, uptime, listener, mail the file
chmod 744 /u01/patches/scripts/DailyCheckList.sh
/u01/patches/scripts/DailyCheckList.sh
```

> **Warning:** This step changes the system.
**Step 3: Schedule** (as `oracle`, crontab)

```bash
0 7 * * MON-FRI /u01/patches/scripts/DailyCheckList.sh > /u01/patches/logs/daily_$(date +\%Y\%m\%d).log 2>&1
```

> **Warning:** This step changes the system.
**Observe:** Which checks do you consider mandatory for your site?

<details><summary>Answer</summary>

Typical: instance and listener up, backups, space, alert log errors, DR lag, locks.

</details>

### SHELL-12: Scheduled backups and failure drill

*50 minutes, Advanced. Run as `oracle`.*

**Goal:** Schedule the RMAN level 0 and level 1 and test a failure.

**You need:** RMAN scripts; Practice database

**Step 1: Create the scripts** (as `oracle`, OS)

```bash
vi /u01/patches/scripts/RMAN_level_0.sh /u01/patches/scripts/RMAN_level_1.sh
chmod 744 /u01/patches/scripts/RMAN_level_*.sh
```

> **Warning:** This step changes the system.
**Step 2: Schedule** (as `oracle`, crontab)

```bash
0 22 * * SUN /u01/patches/scripts/RMAN_level_0.sh
0 22 * * MON-SAT /u01/patches/scripts/RMAN_level_1.sh
```

> **Warning:** This step changes the system.
**Step 3: Test failure alert** (as `oracle`, OS)

```bash
# stop the listener or break the script on purpose and confirm a mail or log entry appears
```

**Troubleshooting:** The Sunday level 0 ran but there is no backup piece. First action?

<details><summary>Answer</summary>

Read the RMAN log; check environment and disk space; test the script by hand as oracle.

</details>

**Troubleshooting:** The cron mail never arrives. First action?

<details><summary>Answer</summary>

Check mailx or the MTA (mail queue, /var/log/maillog) and test mailx by hand.

</details>

**Knowledge check:** Tick the best first step.

<details><summary>Answer</summary>

Run the script by hand.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Permissions | `chmod 744 f.sh ; ls -l` |
| Run | `/full/path/f.sh or bash f.sh` |
| Variable | `x=5; echo $x; y=$((x+1))` |
| if | `if [ "$a" = "$b" ]; then ...; fi` |
| Loop | `for i in 1 2 3; do ...; done` |
| cron | `m h dom mon dow command (5 fields)` |
| List/edit | `crontab -l ; crontab -e` |
| Alert log | `adrci exec="set home <home>; show alert -p \"...\"" -term` |
| Space | `df -h ; v$recovery_file_dest ; v$asm_diskgroup` |
| Mail | `echo msg \| mailx -s subject user@host` |

## Errors you may meet

| Error | First action |
|---|---|
| Permission denied | No execute bit: chmod u+x |
| command not found in cron | Environment: set PATH, ORACLE_HOME |
| bad minute / bad day-of-week in crontab | Wrong field count or order |
| syntax error near unexpected token | Missing fi, done or quotes; check the shebang |
| No mail received | mailx or MTA problem; check the mail log |
| ORA-01034 in a script | ORACLE_SID or ORACLE_HOME not set |

## Check your understanding

**scripting and monitoring**

1. What does chmod 744 give?
   <details><summary>Answer</summary>

   Owner rwx; group and others read only

   </details>
2. Which cron field is the hour?
   <details><summary>Answer</summary>

   The second

   </details>
3. Write 'every day at 10 PM'.
   <details><summary>Answer</summary>

   0 22 * * *

   </details>
4. Why does a script work by hand but not in cron?
   <details><summary>Answer</summary>

   cron has a minimal environment

   </details>
5. What does $? hold?
   <details><summary>Answer</summary>

   Exit code of the last command

   </details>
6. Which tool reads the alert log from a script?
   <details><summary>Answer</summary>

   adrci

   </details>
7. Which file lists the database homes and SIDs?
   <details><summary>Answer</summary>

   /etc/oratab

   </details>

### Key takeaways

- Scripts need a shebang, permission and a full path
- Variables, if, loops cover most DBA scripts
- cron: five fields, set the environment
- Monitor database, listener, space, locks and DR lag
- Mail only when something is wrong
- Never put passwords in scripts

## References

**Documentation**

- Oracle Database Utilities 19c: ADRCI
- Linux man pages: bash, crontab, df, vmstat
- SQL*Plus User's Guide: SET MARKUP

**material**

- 

**Related modules**

- 07 Oracle Net (tnsping)
- 10 RMAN backup (scripts)
- 14 Data Guard (lag)
- 18 Performance (locks)
