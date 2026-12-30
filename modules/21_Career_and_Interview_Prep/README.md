# Module 21: Career, Resume, Certification and Interview Preparation

> Present your skills honestly, choose a certification path and answer DBA interview questions correctly

## What you will learn

**Documents**

- One-page cover letter
- Two to three page resume
- Professional profile links

**Credentials**

- Oracle 19c certification path
- Experience-based roadmap
- Check current exam status

**Interview**

- Mock interview routine
- Scenario answer structure
- Corrected sample answers

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Certification names and exam codes change; always confirm on Oracle University before booking. Interview answers refer to Oracle 19c.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### agenda

| # | Topic |
|---|---|
| 1 | Resume (CV) and cover letter |
| 2 | Oracle certification |
| 3 | Mock interview |
| 4 | Interview questions and answers |

### Cover letter and resume length

| Document | Length | Purpose |
|---|---|---|
| Cover letter | 1 page | Who you are, the role, two or three matching strengths |
| Resume (CV) | 2 or 3 pages | Skills, experience, certifications, evidence |

> **Tip:** Tailor the first third of the resume to each job description.

### Resume sections

| Section | Guidance |
|---|---|
| 1. Heading | Name in bold; city, e-mail, phone |
| 2. Certifications | Certificate name, code and year |
| 3. Photo | lists a photo copy; many regions and employers do not want one, so follow local practice |
| 4. Social media links | LinkedIn and blog |
| 5. Mode of communication | Reliable e-mail and phone |
| 6. About you | Three-line professional summary |

> **Warning:** A photo is not required for technical resumes in many countries and can invite bias. Check the norm for the target employer.

### Professional presence

| Channel | Use |
|---|---|
| LinkedIn | Post your own content or share with hashtags; collect kudos and recommendations |
| Blog | Shows professional and personal growth; write up labs you actually ran |
| YouTube or GitHub | Short demos and scripts |

> **Tip:** Publish lab write-ups without customer data, hostnames or passwords.

### What a DBA resume bullet looks like

| Weak | Strong |
|---|---|
| Worked on backups | Built RMAN weekly full and daily incremental backups for 12 databases; restore tested monthly |
| Handled performance issues | Cut report time from 60 to 6 minutes by fixing stale statistics and a plan change (AWR and SQL Tuning Advisor) |
| Did patching | Applied Release Updates to 8 Oracle 19c databases with a rollback plan and zero data loss |

> **Warning:** Only write numbers you can defend in an interview. The examples are templates, not claims.

### Career gaps

| Topic | Guidance |
|---|---|
| Mention the gap | State it briefly with what you did: study, labs, certification, family or health |
| Show activity | Lab write-ups, certification, volunteer work |
| Do not invent experience | mentioned 'fake experience' as something people do; do not do this: background checks and technical interviews expose it, and it can end a career |

> **Warning:** This course advises against it.

### Oracle 19c certification

| Exam | Name | fee note |
|---|---|---|
| 1Z0-082 | Oracle Database Administration I | About 20K INR |
| 1Z0-083 | Oracle Database Administration II | About 20K INR |
| Both | Oracle Database Administration 2019 Certified Professional (OCP 19c) | Check fees on Oracle University |

> **Warning:** Fees, delivery and exam status change. A December 2026 check found both exams still in the Oracle University catalog and a newer exam, 1Z0-183, for the current Oracle AI Database; confirm on Oracle MyLearn before booking.

### Certification dumps

| Question | Answer |
|---|---|
| Should I use dumps? | No: they violate the Oracle certification agreement, can invalidate the credential, and do not build skill |
| What instead? | Official course material, the Oracle docs, practice labs from this course and legitimate practice tests |

> **Note:** ' as a question. Answer added here.

### Role path by experience

| Experience | Focus |
|---|---|
| 1 to 4 years | Junior DBA: Administration I and II (1Z0-082, 1Z0-083) |
| 4 to 7 years | Senior DBA: RAC, Grid Infrastructure and ASM, GoldenGate, OEM, Exadata, OCI |
| 7 to 10 years | SME: cloud and other technologies |
| 10+ years | Database or solution architect: multiple databases, cloud, DevOps |

### Skill map from this course

- **Foundations:** Architecture, install, memory, storage, startup (01 to 05)
- **Availability:** ASM, RMAN, Data Guard (06, 10, 11, 14)
- **Operations:** Net, security, patching, upgrade, scripting, Data Pump (07 to 09, 12, 13, 15, 16)
- **Performance:** Locks, AWR, ASH, SQL tuning (18 to 20)

**Use it**

- Tick what you have practised
- Prepare one story per area
- Put the lab list in your resume

### Mock interview routine

1. **1. Pick a topic:** From the skill map
2. **2. Answer aloud:** Two minutes, structured
3. **3. Get feedback:** Peer or trainer
4. **4. Repeat:** Fix the weakest area

> **Note:** Pointed to the blog and a mock interview form. Use your own schedule.

### Answer structure for a scenario question

| Step | Say |
|---|---|
| 1. Clarify | Which database, version, one user or all users, since when? |
| 2. Check evidence | Alert log, OS tools, v$ views, AWR |
| 3. Isolate | Lock, host, SQL, storage or network |
| 4. Act safely | Smallest reversible change, with approval |
| 5. Verify and record | Before and after, and what you will prevent |

> **Tip:** Matches the lab triage flow.

### Interview: 'The database is slow'

- **Report:** The database is slow. What do you do?
- **DBA:** Is it one user or everyone, and since when?
- **Report:** Everyone, since this morning.
- **DBA:** I check the host first with top, vmstat and iostat, then blockers and top waits in v$session, then AWR and ASH for the window.
- **Report:** You find a long log file sync.
- **DBA:** I look at storage latency and the commit rate before touching SQL.

### Q and A: backup and recovery

| Question | Answer |
|---|---|
| Temp file lost? | Not a recovery: recreate or add a tempfile; Oracle can recreate missing temp files at open |
| Undo datafile lost with active transactions? | Mount, restore and recover the datafile from backup (preferred). If no backup, offline drop and create a new undo tablespace; uncommitted data in lost undo cannot be rolled back, so data is at risk |
| User deleted rows by mistake? | FLASHBACK TABLE or a flashback query (needs undo and row movement for flashback table); else restore with RMAN table recovery |
| Dropped table? | Recycle bin (FLASHBACK TABLE ... TO BEFORE DROP) unless PURGE was used |

> **Warning:** File answer for the undo case says SMON handles everything after an offline drop; that omits the data-loss risk. Corrected here.

### Q and A: patching and upgrade

| Question | Answer |
|---|---|
| Upgrade running for hours? | Check the pre-upgrade results, invalid objects, resource limits and the upgrade logs (catupgrd and the upgrade log); a 19c upgrade of a small lab database took 1 hour 38 minutes in the lab |
| Component invalid after upgrade? | Check dba_registry, run utlrp, follow the MOS note for that component |
| Which patches are in the home? | opatch lsinventory (best); the XML inventory files are also readable |
| CPU instead of the next quarterly update? | 19c uses Release Updates that include the security fixes; apply the current RU rather than skipping |

> **Note:** Upgrade timing from module 13. 'CPU' is the older name for the security patch; RUs are the model in 19c.

### Q and A: administration

| Question | Answer |
|---|---|
| Scheduler job does not run, no alert log error? | Check job_queue_processes, dba_scheduler_jobs state and enabled flag, the job window and resource plan, and dba_scheduler_job_run_details |
| Are statistics current? | dba_tab_statistics.stale_stats and last_analyzed |
| Export only DB links? | expdp full=y include=db_link (a network link imports from a remote source; it does not select DB links) |
| Resize a bigfile tablespace datafile? | Check free space and file system limits, whether it autoextends, and avoid shrinking below used blocks |

> **Warning:** File answer says to use NETWORK_LINK to export DB links; that is incorrect.

### Q and A: RAC and Grid (from the interview file)

| Question | Answer |
|---|---|
| Cluster start sequence? | init starts ohasd, which starts the lower-stack and upper-stack resources (GPNPD, CSSD, CRSD and others) in dependency order |
| Cluster service will not come up? | crsctl stat res -t -init and -t, find the first resource not ONLINE, read its log |
| Patch level mismatch between nodes? | Compare crsctl query crs releasepatch, kfod op=patchlvl, opatch lsinventory; fix with the documented root script prepatch and postpatch or clscfg -patch only as the MOS note directs |

> **Deep dive:** Interview files from the YouTube folder; RAC is outside this course, see the RAC material.

### Q and A: performance

| Question | Answer |
|---|---|
| What do you check in vmstat? | r and b queues, swap si and so, free memory, cpu us sy id wa |
| What do you check in iostat? | tps, throughput, await and %util, %iowait |
| AWR or ASH? | AWR for the interval trends; ASH for short or past events |
| How do you find the blocker? | v$session blocking_session and final_blocking_session |
| Query suddenly slow? | Compare plan_hash_value over time, statistics, indexes, then profile or baseline |

> **Note:** Modules 18 to 20.

### Q and A: Data Guard and ASM

| Question | Answer |
|---|---|
| Protection modes? | Maximum Performance, Availability and Protection (module 14) |
| Switchover versus failover? | Switchover is planned with no data loss; failover is for a lost primary |
| ASM disk group redundancy? | External, normal, high (module 06) |
| Add a disk online? | ALTER DISKGROUP ... ADD DISK; rebalance runs automatically |

> **Note:** See modules 06 and 14.

### Behavioural questions

| Question | Approach |
|---|---|
| Why have you changed jobs often? | Give a truthful reason, show what you learned and what you want next |
| Tell me about a production incident | Situation, action, result, what you changed afterwards |
| How do you handle a request you disagree with? | Explain risk, offer an alternative, follow the change process |
| Where are you in five years? | Link to skills you are building (cloud, automation) |

> **Tip:** ' as a question to prepare.

### Salary and offers

| Topic | Guidance |
|---|---|
| rule of thumb | gave a simple formula linking pay to years of experience |
| Reality | Pay depends on location, employer, skills and market; research current ranges from several sources |
| Negotiation | Know your minimum, ask for the range, compare the whole package |

### Hands-on interview tasks

| Task | What you should be able to do |
|---|---|
| Export a table from PROD and import to DEV | Directory, expdp tables=, impdp (module 16); no password on the command line |
| Take and restore a backup | RMAN backup, restore and recover (modules 10, 11) |
| Find and clear a blocker | v$session, alter system kill session (module 18) |
| Generate and read an AWR report | Module 19 |
| Add a datafile or resize | Module 04 |

> **Note:** Repeated the Data Pump export demo: STUDENT1 table, directory TEST_DIR, 2 rows, 176 KB dump, 17 seconds.

### Best practices

**Honesty**

- Only claim what you have done
- Say 'I have practised this in a lab'
- Never fabricate experience

**Preparation**

- Revise one module a day
- Practise aloud
- Keep a lab log

**Professional**

- Clean public profiles
- No confidential data in posts
- Follow up politely

### Resume layout

| Section | What to write |
|---|---|
| Header | Name, city, e-mail, phone, LinkedIn and blog links |
| Career objective | Two lines on the role you want |
| Professional summary | 6 to 8 bullet points: years of experience, certifications, platforms, strongest skills |
| Education | Degree, college, year |
| Technical skills | Table: RDBMS versions, operating systems, tools (RMAN, Data Pump, AWR, OEM), scripting |
| Experience | Employer, role, dates, project, 4 to 8 responsibility bullets, achievements |
| Awards and certifications | OCP and other credentials with years |

> **Note:** Structure follows the resume template in the course folder; personal details are left out here.

### Resume tips for DBAs

| Tip | Reason |
|---|---|
| Lead with the Oracle versions and workloads you ran | Recruiters filter on 12c, 19c, RAC, Data Guard, Exadata |
| One project block per employer | Shows scale and your part |
| Measured results | Backup times, upgrade counts, downtime saved |
| Personal details | Date of birth, marital status and photo are optional and often discouraged; follow local practice |
| Keep it to 2 or 3 pages | Matches common guidance |

### Cover letter layout

| Paragraph | Content |
|---|---|
| 1 | Who you are and the role you apply for |
| 2 | Core expertise: Oracle DBA, RAC, Data Guard, performance, patching, cloud |
| 3 | Hands-on strengths and one project result |
| 4 | Current role and the value you bring; polite close |

> **Tip:** Keep it to one page and tailor it to each posting.

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### CAR-01: Resume rewrite

*60 minutes, Beginner. Run as `student`.*

**Goal:** Turn five weak lines into measured bullets.

**You need:** Your current resume

**Step 1: Rewrite** (as `student`, Document)

```bash
# for each line: action, scale, tool, result
```

**Challenge:** Rewrite 'worked on RMAN backups'.

<details><summary>Answer</summary>

Configured and tested RMAN backups for N databases with a restore test each month.

</details>

### CAR-02: Cover letter

*45 minutes, Beginner. Run as `student`.*

**Goal:** Write a one-page letter for a real posting.

**You need:** A job description

**Step 1: Draft** (as `student`, Document)

```bash
# three paragraphs: role, matching skills, closing
```

**Knowledge check:** Tick what belongs in the letter.

<details><summary>Answer</summary>

First, second and fourth.

</details>

### CAR-03: Profile audit

*30 minutes, Beginner. Run as `student`.*

**Goal:** Check LinkedIn and blog for confidential data.

**You need:** Your profiles

**Step 1: Review** (as `student`, Browser)

```bash
# remove hostnames, passwords, customer names
```

**Observe:** What did you remove?

<details><summary>Answer</summary>

Any customer, host or credential details.

</details>

### CAR-04: Certification plan

*40 minutes, Beginner. Run as `student`.*

**Goal:** Choose the next exam and a study plan.

**You need:** Oracle University site

**Step 1: Research** (as `student`, Browser)

```bash
# exam code, objectives, fee, delivery, retake policy
```

**Challenge:** Map each exam objective to a course module.

<details><summary>Answer</summary>

Example: Data Pump to 16, RMAN to 10 and 11, Net to 07.

</details>

### CAR-05: Mock interview: backup and recovery

*45 minutes, Intermediate. Run as `student`.*

**Goal:** Answer five recovery scenarios aloud.

**You need:** A partner

**Step 1: Ask** (as `student`, Partner)

```bash
# temp file lost, undo lost, deleted rows, dropped table, lost control file
```

**Your turn:** Which answer was weakest and why?

<details><summary>Answer</summary>

Name it and revise the matching module.

</details>

### CAR-06: Mock interview: performance

*45 minutes, Intermediate. Run as `student`.*

**Goal:** Walk through the triage flow.

**You need:** A partner

**Step 1: Role play** (as `student`, Partner)

```bash
# 'the database is slow' using the five-step structure
```

**Knowledge check:** Tick what you asked first.

<details><summary>Answer</summary>

Scope, timing, evidence.

</details>

### CAR-07: Correct a flawed answer

*40 minutes, Intermediate. Run as `student`.*

**Goal:** Fix three incorrect sample answers.

**You need:** Slides on Q and A

**Step 1: Review** (as `student`, Paper)

```bash
# NETWORK_LINK for DB links; undo loss handled by SMON; CPU instead of RU
```

**Challenge:** Give the correct answer for exporting DB links.

<details><summary>Answer</summary>

expdp full=y include=db_link.

</details>

### CAR-08: Hands-on task: table export and import

*45 minutes, Intermediate. Run as `oracle`.*

**Goal:** Move one table between two schemas in a timed task.

**You need:** Module 16 setup

**Step 1: Export and import** (as `oracle`, OS)

```bash
expdp system tables=MALLIK.STUDENT1 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=exp.log
impdp system remap_table=MALLIK.STUDENT1:STUDENT3 directory=TEST_DIR dumpfile=STUDENT.dmp logfile=imp.log
```

Sample output (your names and numbers will differ):

```text
successfully completed
```

> **Warning:** This step changes the system.
**Observe:** How long did you take?

<details><summary>Answer</summary>

Aim for under ten minutes.

</details>

### CAR-09: Hands-on task: blocker

*30 minutes, Intermediate. Run as `sysdba`.*

**Goal:** Find and clear a blocker in a timed task.

**You need:** Module 18

**Step 1: Run** (as `sysdba`, SQL*Plus)

```sql
select sid, serial#, username from v$session where sid in (select blocking_session from v$session);
```

**Challenge:** State what you do before killing.

<details><summary>Answer</summary>

Ask the owner to commit or roll back.

</details>

### CAR-10: Story bank

*50 minutes, Intermediate. Run as `student`.*

**Goal:** Write four incident stories.

**You need:** Lab log

**Step 1: Write** (as `student`, Document)

```bash
# situation, action, result, prevention
```

**Knowledge check:** Tick what each story includes.

<details><summary>Answer</summary>

All four.

</details>

### CAR-11: Question bank by module

*60 minutes, Advanced. Run as `student`.*

**Goal:** Write two questions and answers per module.

**You need:** Course modules

**Step 1: Write and swap** (as `student`, Document)

```bash
# swap with a partner and correct each other
```

**Observe:** How many answers did your partner correct?

<details><summary>Answer</summary>

Use the number to choose revision topics.

</details>

### CAR-12: Full mock interview

*90 minutes, Advanced. Run as `student`.*

**Goal:** Complete a 90-minute mixed interview.

**You need:** A panel of two

**Step 1: Run** (as `student`, Video call)

```bash
# 20 min introduction, 40 min technical, 20 min scenario, 10 min feedback
```

**Your turn:** List three actions from the feedback.

<details><summary>Answer</summary>

Specific, dated and tied to a module.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Resume | `2 to 3 pages; measured bullets` |
| Cover letter | `1 page; role plus matching strengths` |
| OCP 19c | `1Z0-082 and 1Z0-083 (confirm status)` |
| Scenario steps | `Clarify, evidence, isolate, act safely, verify` |
| Deleted rows | `Flashback query or flashback table` |
| Dropped table | `Recycle bin, else RMAN table recovery` |
| DB links export | `expdp include=db_link` |
| Blockers | `v$session blocking_session` |
| Slow DB | `Host, locks, waits, AWR, ASH` |

## Errors you may meet

| Error | First action |
|---|---|
| Claiming unpractised skills | Say what you did in a lab and what you have only read |
| Memorised answers | Explain the reason; interviewers probe |
| Dumps | Do not use; use official materials |
| Password or host names in samples | Remove before sharing |
| Outdated exam codes | Confirm on Oracle University |

## Check your understanding

**interview readiness**

1. How long should a cover letter be?
   <details><summary>Answer</summary>

   One page

   </details>
2. Which exams make the OCP 19c?
   <details><summary>Answer</summary>

   1Z0-082 and 1Z0-083

   </details>
3. First step for a performance scenario?
   <details><summary>Answer</summary>

   Clarify scope and timing

   </details>
4. How do you recover deleted rows quickly?
   <details><summary>Answer</summary>

   Flashback query or flashback table

   </details>
5. Which tool shows blockers?
   <details><summary>Answer</summary>

   v$session

   </details>
6. Should you use dumps?
   <details><summary>Answer</summary>

   No

   </details>
7. Which bullet style is stronger?
   <details><summary>Answer</summary>

   One with a measured result

   </details>

### Key takeaways

- Short, tailored, honest documents
- Pick a certification path and check the exam status
- Practise scenarios with a fixed structure
- Use corrected answers, not memorised ones
- Never fabricate experience or use dumps
- Keep a lab log as evidence

## References

**Oracle resources**

- Oracle University certification catalog
- Oracle MyLearn exam pages
- Oracle documentation for each module

**material**

- 
- Interview Questions folder
- Resume and cover letter templates

**Related modules**

- 01 to 20 for technical answers
