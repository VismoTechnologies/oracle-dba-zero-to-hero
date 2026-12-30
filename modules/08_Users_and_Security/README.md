# Module 08: Users and Security

> Users, schemas, privileges, roles, profiles, quotas and administrative accounts

## What you will learn

**Accounts**

- Create, alter, lock, unlock, drop
- Default and temporary tablespace
- SYS and SYSTEM

**Access control**

- System versus object privileges
- ADMIN OPTION and GRANT OPTION
- Roles for group privileges

**Limits**

- Profiles: password and resource limits
- Quotas on tablespaces
- Audit privileges with data dictionary views

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. CONNECT role holds only CREATE SESSION from 12.2. SYSBACKUP, SYSDG and SYSKM arrived in 12c; SYSRAC in 12.2. Password rollover is 19c. Common users and profiles apply to a CDB.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### What a database user has

| Property | Meaning |
|---|---|
| Username | Unique within the database (or PDB) |
| Authentication method | Password, OS, external, global; or none for schema-only accounts |
| Default tablespace | Where the user's objects go when none is named |
| Temporary tablespace | Used for sorts and temporary tables |
| Profile | Password and resource limits |
| Account status | OPEN, LOCKED, EXPIRED, EXPIRED(GRACE), EXPIRED & LOCKED |
| Schema | All objects owned by the user; same name as the user |

> **Note:** Username equals schema.

### Users, schemas and objects

- **User HR:** Account with a password and privileges
- **Schema HR:** Everything HR owns: tables, views, indexes, procedures
- **Tablespace USERS:** Storage for the segments, limited by quota
- **Other users:** See HR objects only if granted

**Definition**

- User: username and password
- Schema: collection of the user's objects
- In 19c about 38 accounts exist on a new database (observed in the lab)
- Most are Oracle-maintained and locked

### List accounts (observed)

*SQL*Plus as SYSTEM*

```sql
SQL> set pages 1000 lines 200
SQL> col username for a25
SQL> select username, account_status, default_tablespace, temporary_tablespace from dba_users;
SYS   OPEN   SYSTEM  TEMP
SYSTEM  OPEN   SYSTEM  TEMP
XS$NULL EXPIRED & LOCKED SYSTEM TEMP
DBSNMP  LOCKED  SYSAUX  TEMP
38 rows selected.
```

> **Note:** 38 rows before user1 was created, then 39.

> **Tip:** Add ORACLE_MAINTAINED = 'N' to list only your own accounts.

### Predefined administrative accounts

| Account | Role |
|---|---|
| SYS | Owns the data dictionary and AWR; has the DBA role and SYSDBA; needed for startup, shutdown and some maintenance |
| SYSTEM | Has the DBA role; for administration, not for owning application objects |
| SYSBACKUP, SYSDG, SYSKM, SYSRAC | Separation-of-duty accounts for backup, Data Guard, key management and RAC; locked by default (seen in the lab list) |
| DBSNMP, OUTLN, XDB and others | Component schemas; keep locked unless the feature needs them |

> **Warning:** Do not use profiles that expire SYS, SYSMAN or DBSNMP or lock them. Keep application objects out of SYS and SYSTEM.

### SYS versus SYSTEM

| SYS | SYSTEM |
|---|---|
| Owns the dictionary tables and views | DBA role only; cannot do startup or shutdown |
| Connects AS SYSDBA | Connects as a normal user |
| Has all privileges with ADMIN OPTION | Used for some tools and repository tables |
| Never create user objects here | Prefer named DBA accounts for daily work |

> **Note:** SYS is the super master user (DBA plus SYSDBA), SYSTEM is a master user (DBA).

### Authentication for administrators

*Example*

```sql
$ sqlplus / as sysdba
SQL> show user
USER is "SYS"
$ sqlplus sys/<password> as sysdba
$ sqlplus system/<password>
SQL> show user
USER is "SYSTEM"
```

> **Note:** '/ as sysdba' is OS authentication: the OS user must be in the dba group, no password is checked.

> **Note:** Sys/password@alias as sysdba is password file authentication, also used remotely.

> **Warning:** This course uses example passwords on screen. Never reuse them; use your own strong passwords.

### Create a user (observed)

*SQL*Plus as sysdba*

```sql
SQL> create user user1 identified by <password>;
User created.
SQL> grant create session to user1;
SQL> grant create table to user1;
SQL> alter user user1 quota unlimited on users;
SQL> select username, account_status, default_tablespace from dba_users where username='USER1';
USER1 OPEN USERS
```

> **Note:** A new user without a DEFAULT TABLESPACE clause got USERS and TEMP, the database defaults.

> **Warning:** Without CREATE SESSION the login fails with ORA-01045.

> **Tip:** Set the defaults once with ALTER DATABASE DEFAULT TABLESPACE and DEFAULT TEMPORARY TABLESPACE.

### CREATE USER with all options

*progression*

```sql
create user user1 identified by <password>
 profile DUMMY
 default tablespace TEST1
 temporary tablespace TEMP
 quota 1G on USERS
 password expire;
alter user user1 account lock;
alter user user1 account unlock;
drop user user1 cascade;
```

> **Note:** Built the statement step by step: profile, quota, default tablespace, temporary tablespace.

> **Tip:** PASSWORD EXPIRE forces a new password at first login.

> **Warning:** DROP USER ... CASCADE removes the schema and all its objects. Export first.

### Account status values

| Status | Meaning | How it happens |
|---|---|---|
| OPEN | Normal | Default |
| LOCKED | Login blocked (ORA-28000) | ALTER USER ... ACCOUNT LOCK or too many failed logins |
| EXPIRED | Password must change (ORA-28001) | PASSWORD_LIFE_TIME reached or PASSWORD EXPIRE |
| EXPIRED(GRACE) | Login allowed with warning | Within PASSWORD_GRACE_TIME |
| EXPIRED & LOCKED | Both | Many Oracle-maintained accounts (XS$NULL, ANONYMOUS, CTXSYS) |
| IN ROLLOVER | Old and new password both work | 19c gradual password rollover |

### Two kinds of privilege

1. **System privilege:** Right to perform an action, for example CREATE SESSION, CREATE TABLE
2. **Object privilege:** Right on one object, for example SELECT on HR.EMPLOYEES
3. **Role:** A named bundle of both kinds
4. **User:** Receives privileges directly or through roles

### GRANT with ADMIN OPTION and GRANT OPTION

|   | System privilege | Object privilege |
|---|---|---|
| Grant | grant create session to user1; | grant select on user2.t2 to user1; |
| Allow re-granting | WITH ADMIN OPTION | WITH GRANT OPTION |
| Revoke effect | Not cascaded: others keep what user1 granted | Cascaded: grants made by user1 are revoked too |
| Dictionary view | DBA_SYS_PRIVS | DBA_TAB_PRIVS |

> **Deep dive:** Revoke behaviour.

### Object privileges between users (observed)

*user2 owns T2; user1 needs to read it*

```sql
SQL> conn user2/<password>
SQL> create table t2 (slno number(10));
SQL> insert into t2 values (1);
SQL> grant select on user2.t2 to user1;
SQL> conn user1/<password>
SQL> select * from user2.t2;
ORA-00942: table or view does not exist  (before the grant)
```

> **Note:** Before the grant ORA-00942, afterwards the row is returned.

> **Warning:** ORA-00942 also appears when the schema prefix is missing, not only when no privilege exists.

> **Tip:** Oracle hides objects you cannot access; the error does not say whether the table exists.

### Common errors seen in the lab

| Error | Cause | Fix |
|---|---|---|
| ORA-01045 | User lacks CREATE SESSION | grant create session to user |
| ORA-01031 | Insufficient privileges (for example create table or create role without the privilege) | Grant the system privilege |
| ORA-01950 | No quota on tablespace USERS | alter user ... quota ... on users |
| ORA-00942 | Object not visible | Grant SELECT; use owner.table |
| ORA-00990 | Misspelt privilege (create serssion) | Correct the name |
| ORA-01017 / ORA-28000 | Wrong password / account locked | Check password; alter user account unlock |

> **Note:** All six were observed on DEVDB.

### Audit what a user has

| Question | Query |
|---|---|
| System privileges | select * from dba_sys_privs where grantee = 'USER1'; |
| Object privileges | select * from dba_tab_privs where grantee = 'USER1'; |
| Roles | select * from dba_role_privs where grantee = 'USER1'; |
| Column privileges | select * from dba_col_privs where grantee = 'USER1'; |
| Privileges inside a role | dba_sys_privs / dba_tab_privs / role_role_privs where grantee = '<ROLE>' |

> **Note:** Exercises: list user1's privileges, copy them to user2, create user3 and user4 with the same set. Use the three views above.

### Duplicate a user's privileges

*exercise*

```sql
1. system privileges of user1
select 'grant '||privilege||' to user4;' from dba_sys_privs where grantee='USER1';
2. object privileges
select 'grant '||privilege||' on '||owner||'.'||table_name||' to user4;' from dba_tab_privs where grantee='USER1';
3. roles
select 'grant '||granted_role||' to user4;' from dba_role_privs where grantee='USER1';
```

> **Tip:** Spool the generated lines to a file, review, then run it.

> **Note:** Get_granted_ddl('SYSTEM_GRANT','USER1') produces the same DDL.

> **Warning:** Check quotas and profile too; they are not privileges.

### Why roles

1. **Without roles:** grant select on hr.jobs to user1 ... user100
2. **Create a role:** create role role1;
3. **Grant to the role:** grant select on hr.employees to role1;
4. **Grant the role:** grant role1 to user1, user2, user3;

> **Note:** Benefits: easier management, dynamic changes, selective availability. EMPLOYEES, REGIONS and LOCATIONS.

### Create and use a role (observed)

*SQL*Plus as sysdba*

```sql
SQL> conn user1/<password>
SQL> create role role1;
ORA-01031: insufficient privileges
SQL> conn / as sysdba
SQL> create role role1;
Role created.
SQL> grant select on hr.employees to role1;
SQL> grant role1 to user1;
```

> **Warning:** The correct statement is CREATE ROLE.

> **Note:** A user without CREATE ROLE gets ORA-01031.

> **Tip:** A grant to the role reaches every user who has it, immediately for new sessions.

### Role behaviour to know

| Topic | Rule |
|---|---|
| Roles do not work in definer's rights PL/SQL | Stored procedures use privileges granted directly to the owner |
| Default role | ALTER USER u DEFAULT ROLE ... controls which roles are active at login |
| SET ROLE | Enables or disables roles in a session; password-protected roles are possible |
| Role views | DBA_ROLES, DBA_ROLE_PRIVS, ROLE_SYS_PRIVS, ROLE_TAB_PRIVS, SESSION_ROLES |
| Predefined roles | CONNECT (CREATE SESSION only since 12.2), RESOURCE, DBA, plus many component roles |

### Sysdba and related privileges

| Privilege | Use |
|---|---|
| SYSDBA | Full control including startup, shutdown, create database; connects as SYS |
| SYSOPER | Startup, shutdown, backup; no data access |
| SYSBACKUP | RMAN backup and recovery tasks (12c) |
| SYSDG | Data Guard administration (12c) |
| SYSKM | Transparent Data Encryption key management (12c) |
| SYSRAC | RAC internal operations (12c) |

> **Note:** Grant sysdba to mallik; grant dba to mallik. They are different: SYSDBA is administrative, DBA is a role.

### DBA role versus SYSDBA

| DBA role | SYSDBA privilege |
|---|---|
| A role with many system privileges | Administrative privilege |
| Connect as normal user | Connects AS SYSDBA into schema SYS |
| Cannot start or stop the instance | Can startup, shutdown, create database, recover |
| Appears in dba_role_privs | Appears in v$pwfile_users and the password file |

> **Note:** Queries DBA_SYS_PRIVS, DBA_TAB_PRIVS and DBA_ROLE_PRIVS for grantee DBA to show what the role contains.

### Profile: what it controls

- **Password limits:** Lock after failed logins, life time, reuse, complexity function
- **Resource limits:** Sessions, CPU, logical reads, connect and idle time
- **One profile per user:** DEFAULT applies when none is named
- **Enforcement:** Password limits are always on; resource limits need RESOURCE_LIMIT

**Profile limits**

- Profile assigned with CREATE or ALTER USER
- DBA_PROFILES lists all limits
- DROP PROFILE ... CASCADE reassigns users to DEFAULT

### DEFAULT profile in 19c (observed)

| Limit | Value |
|---|---|
| FAILED_LOGIN_ATTEMPTS | 10 |
| PASSWORD_LIFE_TIME | 180 days |
| PASSWORD_LOCK_TIME | 1 day |
| PASSWORD_GRACE_TIME | 7 days |
| PASSWORD_REUSE_TIME / MAX | UNLIMITED |
| PASSWORD_VERIFY_FUNCTION | NULL |
| INACTIVE_ACCOUNT_TIME | UNLIMITED |
| Resource limits (SESSIONS_PER_USER, CPU, IDLE_TIME ...) | UNLIMITED |

> **Lab result:** Example from dba_profiles on DEVDB; matches the 19c CREATE PROFILE defaults.

### Create a profile (example)

*SQL*Plus as sysdba*

```sql
CREATE PROFILE DUMMY LIMIT
 PASSWORD_LIFE_TIME 45
 PASSWORD_GRACE_TIME 12
 PASSWORD_REUSE_TIME 3
 PASSWORD_REUSE_MAX 5
 FAILED_LOGIN_ATTEMPTS 4
 PASSWORD_LOCK_TIME 2
 CPU_PER_CALL 5000
 PRIVATE_SGA 250K
 LOGICAL_READS_PER_CALL 2000;
```

> **Note:** Time values are in days. CPU_PER_CALL is in hundredths of a second, so 5000 is 50 seconds.

> **Warning:** PRIVATE_SGA applies only with shared server (19c docs).

> **Tip:** PASSWORD_REUSE_TIME and PASSWORD_REUSE_MAX only work together.

### Assign, change and drop a profile

*SQL*Plus as sysdba*

```sql
alter user user1 profile DUMMY;
alter profile DUMMY limit failed_login_attempts 3;
select * from dba_profiles where profile = 'DUMMY';
select username, profile, account_status from dba_users where username = 'USER1';
drop profile DUMMY cascade;
```

> **Note:** ALTER PROFILE changes apply to the next login or password check.

> **Warning:** DROP PROFILE ... CASCADE moves all its users back to DEFAULT.

> **Tip:** A profile name is global to the database (or PDB); common profiles start with C## in a CDB.

### Resource limits are separate from password limits

| Setting | Needs RESOURCE_LIMIT = TRUE? |
|---|---|
| FAILED_LOGIN_ATTEMPTS, PASSWORD_* limits | No. Password resources are always enabled |
| SESSIONS_PER_USER, CPU_PER_SESSION, CPU_PER_CALL | Yes |
| LOGICAL_READS_PER_SESSION / CALL, PRIVATE_SGA | Yes |
| CONNECT_TIME, IDLE_TIME | Yes |
| COMPOSITE_LIMIT | Yes |

> **Warning:** That is true for resource limits only. Oracle recommends Database Resource Manager for resource control.

### Password security options

| Feature | Use |
|---|---|
| PASSWORD_VERIFY_FUNCTION | Complexity check, for example ora12c_verify_function; the function lives in SYS |
| INACTIVE_ACCOUNT_TIME | Lock accounts unused for N days (minimum 15) |
| PASSWORD_ROLLOVER_TIME | Gradual rollover: old and new password both valid (19c) |
| utlpwdmg.sql | Creates the verification functions and sets the DEFAULT profile |
| Case-sensitive passwords | On by default since 11g |
| Password versions | DBA_USERS.PASSWORD_VERSIONS shows 10G, 11G, 12C |

### Failed logins and unlock (observed)

*Profile limit reached*

```sql
SQL> conn user1/wrongpass
ORA-01017: invalid username/password; logon denied
SQL> conn user1/wrongpass
ORA-28000: the account is locked
SQL> conn / as sysdba
SQL> alter user user1 account unlock;
SQL> select username, account_status, lock_date from dba_users where username='USER1';
```

> **Note:** ORA-28000 appeared after the account was locked; ALTER USER ... ACCOUNT UNLOCK reopened it.

> **Note:** PASSWORD_LOCK_TIME unlocks automatically after that many days; DBAs can unlock sooner.

> **Tip:** A locked account stays locked across restarts.

### Quotas

- **Quota is per tablespace:** Each user has a separate quota on each tablespace
- **Values:** Size in K, M, G or UNLIMITED
- **Exceptions:** UNLIMITED TABLESPACE privilege bypasses quotas; avoid granting it
- **Temp and undo:** Not subject to quota

**Quota rules**

- No quota gives ORA-01950
- Check with dba_ts_quotas
- ALTER USER u QUOTA 2G ON USERS

### Set and check quotas

```sql
alter user user1 quota 1G on users;
alter user user1 quota unlimited on users;
alter user user1 quota 0 on users;
select tablespace_name, bytes/1024/1024 used_mb,
    decode(max_bytes,-1,'UNLIMITED',max_bytes/1024/1024) quota_mb
from dba_ts_quotas where username = 'USER1';
```

> **Note:** Insert failed with ORA-01950 until a quota was set.

> **Note:** MAX_BYTES = -1 means UNLIMITED.

> **Warning:** Setting quota to 0 does not remove existing segments; it only blocks new extents.

### Find users and sessions

*Daily DBA queries*

```sql
select username, account_status, profile, created, last_login
 from dba_users where oracle_maintained = 'N';
select username, osuser, machine, program from v$session where type = 'USER';
select grantee, privilege from dba_sys_privs where privilege like '%ANY%';
```

> **Tip:** Review ANY privileges regularly; they are powerful.

> **Note:** To end a user's sessions: alter system kill session 'sid,serial#' immediate.

### Scenario: the new analyst cannot log in

- **Report:** The new analyst gets ORA-01045 when connecting.
- **DBA:** Check dba_sys_privs and dba_role_privs. Is CREATE SESSION there?
- **Report:** No, only SELECT on two tables.
- **DBA:** Grant CREATE SESSION, or better, a role that contains it. Then check the account status and quota.
- **Report:** It works now. Should I also give her a quota?
- **DBA:** Only if she creates objects. Read-only analysts need no quota.

### Security best practices

**Accounts**

- One named account per person
- Lock unused Oracle-maintained accounts
- Change default passwords
- Never create objects in SYS or SYSTEM

**Privileges**

- Least privilege
- Grant to roles, roles to users
- Avoid ANY and PUBLIC grants
- Review with the dictionary views regularly

**Passwords**

- Profile with lock, reuse and complexity rules
- INACTIVE_ACCOUNT_TIME for dormant users
- Do not put passwords in scripts or slides
- Use wallets for batch jobs

### Beyond this module (added)

| Topic | Where it fits |
|---|---|
| Unified auditing | Default in 19c; AUDIT POLICY and UNIFIED_AUDIT_TRAIL |
| Transparent Data Encryption | Wallet and TDE for tablespaces; SYSKM |
| Data Redaction, Database Vault | Optional security options |
| Common and local users | Multitenant: C## users in the root (module 09) |
| Proxy users and external authentication | Kerberos, LDAP and OS authentication |

### Transparent Data Encryption (TDE)

| Item | Detail |
|---|---|
| Purpose | Encrypts data at rest in datafiles, backups and Data Pump dumps; transparent to applications |
| Keys | Table key (per table or tablespace) protected by a master key held in the keystore (wallet) |
| Levels | Column encryption or tablespace encryption (tablespace is preferred) |
| Licence | Oracle Advanced Security option (Enterprise Edition); confirm before use |
| Version | Column TDE from 10g R2, tablespace TDE from 11g; keystore SQL syntax from 12c |

### Create and open the keystore

*TDE setup*

```sql
SQL> ADMINISTER KEY MANAGEMENT CREATE KEYSTORE '/u01/app/oracle/admin/DEVDB/wallet' IDENTIFIED BY <keystore_password>;
SQL> ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN IDENTIFIED BY <keystore_password>;
SQL> ADMINISTER KEY MANAGEMENT SET KEY IDENTIFIED BY <keystore_password> WITH BACKUP;
SQL> ADMINISTER KEY MANAGEMENT CREATE AUTO_LOGIN KEYSTORE FROM KEYSTORE '/u01/app/oracle/admin/DEVDB/wallet' IDENTIFIED BY <keystore_password>;
SQL> select wrl_type, wrl_parameter, status, wallet_type from v$encryption_wallet;
```

> **Note:** Ora ENCRYPTION_WALLET_LOCATION method is deprecated.

> **Tip:** Back up the keystore before and after every key change; without it encrypted data cannot be read.

### Encrypt a tablespace and a column

*TDE objects*

```sql
SQL> CREATE TABLESPACE enc_ts DATAFILE SIZE 100M ENCRYPTION USING 'AES256' DEFAULT STORAGE (ENCRYPT);
SQL> CREATE TABLE emp_sec (id NUMBER, name VARCHAR2(30), salary NUMBER ENCRYPT USING 'AES256');
SQL> ALTER TABLE emp_sec MODIFY (name ENCRYPT);
SQL> select tablespace_name, encrypted from dba_tablespaces;
SQL> ADMINISTER KEY MANAGEMENT SET KEYSTORE CLOSE;
```

> **Note:** Closing the keystore makes encrypted data unreadable until it is opened again (auto-login keystores open on their own).

> **Tip:** Encrypt an existing tablespace online with ALTER TABLESPACE ... 2 and later).

> **Warning:** Test restore and Data Guard with the keystore before production.

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### SEC-01: Explore accounts and defaults

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** List accounts and defaults on a new database.

**You need:** Practice database

**Step 1: List users** (as `oracle`, SQL*Plus)

```sql
sqlplus system
set pages 1000 lines 200
col username for a25
select username, account_status, default_tablespace, temporary_tablespace from dba_users order by 1;
```

Sample output (your names and numbers will differ):

```text
SYS  OPEN SYSTEM TEMP
XS$NULL EXPIRED & LOCKED
```

**Step 2: Only your accounts** (as `oracle`, SQL*Plus)

```sql
select username from dba_users where oracle_maintained='N';
```

**Observe:** Which accounts are OPEN on a fresh database?

<details><summary>Answer</summary>

SYS and SYSTEM (plus any you created such as HR).

</details>

**Predict:** Why are most Oracle accounts LOCKED?

<details><summary>Answer</summary>

They own component schemas and nobody should log in as them.

</details>

### SEC-02: Create a user and see what fails

*30 minutes, Beginner. Run as `oracle`.*

**Goal:** Meet ORA-01045, ORA-01031 and ORA-01950 in order.

**You need:** Practice database

**Step 1: Create without privileges** (as `oracle`, SQL*Plus)

```sql
create user user1 identified by <password>;
conn user1/<password>
```

Sample output (your names and numbers will differ):

```text
ORA-01045: user USER1 lacks CREATE SESSION privilege; logon denied
```

> **Warning:** This step changes the system.
**Step 2: Add privileges one at a time** (as `oracle`, SQL*Plus)

```sql
conn / as sysdba
grant create session to user1;
conn user1/<password>
create table t1 (slno number(10));
```

Sample output (your names and numbers will differ):

```text
ORA-01031: insufficient privileges
```

> **Warning:** This step changes the system.
**Step 3: Table, then quota** (as `oracle`, SQL*Plus)

```sql
conn / as sysdba
grant create table to user1;
conn user1/<password>
create table t1 (slno number(10));
insert into t1 values (1);
```

Sample output (your names and numbers will differ):

```text
ORA-01950: no privileges on tablespace 'USERS'
```

> **Warning:** This step changes the system.
**Step 4: Give a quota** (as `oracle`, SQL*Plus)

```sql
conn / as sysdba
alter user user1 quota 1G on users;
conn user1/<password>
insert into t1 values (1);
commit;
```

> **Warning:** This step changes the system.
**Predict:** Table creation succeeded, so why did the insert fail?

<details><summary>Answer</summary>

CREATE TABLE makes the segment definition; the first extent needs quota (deferred segment creation).

</details>

**Knowledge check:** Tick the three things a user needs to create and fill a table.

<details><summary>Answer</summary>

CREATE SESSION, CREATE TABLE, quota.

</details>

### SEC-03: Object privileges between users

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Let one user read another user's table.

**You need:** user1 and user2

**Step 1: Create user2 and its table** (as `oracle`, SQL*Plus)

```sql
create user user2 identified by <password>;
grant create session, create table to user2;
alter user user2 quota unlimited on users;
conn user2/<password>
create table t2 (slno number(10));
insert into t2 values (1);
commit;
```

> **Warning:** This step changes the system.
**Step 2: Read before and after the grant** (as `oracle`, SQL*Plus)

```sql
conn user1/<password>
select * from user2.t2;
conn user2/<password>
grant select on user2.t2 to user1;
conn user1/<password>
select * from user2.t2;
```

Sample output (your names and numbers will differ):

```text
ORA-00942: table or view does not exist
SLNO
1
```

> **Warning:** This step changes the system.
**Observe:** Which view now lists the grant?

<details><summary>Answer</summary>

DBA_TAB_PRIVS (grantee USER1).

</details>

**Your turn:** Add a synonym so user1 can query t2 without the prefix.

<details><summary>Answer</summary>

create synonym t2 for user2.t2; (as user1).

</details>

### SEC-04: ADMIN OPTION and GRANT OPTION

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** See how revoke cascades differently.

**You need:** user1, user2, user3

**Step 1: Grant with options** (as `oracle`, SQL*Plus)

```bash
grant create session to user1 with admin option;
grant select on user2.t2 to user1 with grant option;
```

> **Warning:** This step changes the system.
**Step 2: User1 passes them on** (as `oracle`, SQL*Plus)

```bash
conn user1/<password>
grant create session to user3;
grant select on user2.t2 to user3;
```

> **Warning:** This step changes the system.
**Step 3: Revoke and compare** (as `oracle`, SQL*Plus)

```sql
conn / as sysdba
revoke create session from user1;
select * from dba_sys_privs where grantee='USER3';
conn user2/<password>
revoke select on user2.t2 from user1;
select * from dba_tab_privs where grantee='USER3';
```

Illustrative output (your names and numbers will differ):

```text
USER3 still has CREATE SESSION
no rows: the object grant cascaded
```

> **Warning:** This step changes the system.
**Predict:** After both revokes, what does user3 keep?

<details><summary>Answer</summary>

CREATE SESSION (system privilege revokes do not cascade). The SELECT on t2 is gone.

</details>

### SEC-05: Roles

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Group privileges in a role and grant it to several users.

**You need:** HR schema; users user1 to user3

**Step 1: Create and fill the role** (as `oracle`, SQL*Plus)

```sql
create role role1;
grant select on hr.employees to role1;
grant select on hr.regions to role1;
grant select on hr.locations to role1;
```

> **Warning:** This step changes the system.
**Step 2: Grant to users and test** (as `oracle`, SQL*Plus)

```sql
grant role1 to user1, user2, user3;
conn user1/<password>
select count(*) from hr.employees;
conn / as sysdba
grant select on hr.jobs to role1;
conn user1/<password>
select count(*) from hr.jobs;
```

> **Warning:** This step changes the system.
**Observe:** Did user1 need a new grant for HR.JOBS?

<details><summary>Answer</summary>

No; the new grant reached everyone through the role.

</details>

**Troubleshooting:** A user runs create role and gets ORA-01031. What is missing?

<details><summary>Answer</summary>

The CREATE ROLE system privilege.

</details>

### SEC-06: Who has what: audit queries

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Answer the questions with dictionary views.

**You need:** user1 with grants

**Step 1: List the three kinds** (as `oracle`, SQL*Plus)

```sql
select * from dba_sys_privs where grantee='USER1';
select * from dba_tab_privs where grantee='USER1';
select * from dba_role_privs where grantee='USER1';
```

**Step 2: Clone to user4** (as `oracle`, SQL*Plus)

```sql
create user user4 identified by <password>;
select 'grant '||privilege||' to user4;' from dba_sys_privs where grantee='USER1';
# run the generated lines
```

> **Warning:** This step changes the system.
**Step 3: Peek into the DBA role** (as `oracle`, SQL*Plus)

```sql
select count(*) from dba_sys_privs where grantee='DBA';
select granted_role from dba_role_privs where grantee='DBA';
```

**Challenge:** Write a query that lists all users who hold the DBA role.

<details><summary>Answer</summary>

select grantee from dba_role_privs where granted_role='DBA';

</details>

### SEC-07: Profiles: password limits

*35 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create the lab profile and trigger a lock.

**You need:** user1

**Step 1: Create and assign** (as `oracle`, SQL*Plus)

```sql
create profile DUMMY limit password_life_time 45 password_grace_time 12 password_reuse_time 3 password_reuse_max 5 failed_login_attempts 4 password_lock_time 2;
alter user user1 profile DUMMY;
```

> **Warning:** This step changes the system.
**Step 2: Fail four times** (as `oracle`, SQL*Plus)

```bash
conn user1/wrong1
conn user1/wrong2
conn user1/wrong3
conn user1/wrong4
conn user1/<password>
```

Sample output (your names and numbers will differ):

```text
ORA-01017: invalid username/password; logon denied
ORA-28000: the account is locked
```

> **Warning:** This step changes the system.
**Step 3: Unlock** (as `oracle`, SQL*Plus)

```sql
conn / as sysdba
select username, account_status, lock_date from dba_users where username='USER1';
alter user user1 account unlock;
```

> **Warning:** This step changes the system.
**Predict:** If you do nothing, when does the account unlock on its own?

<details><summary>Answer</summary>

After PASSWORD_LOCK_TIME, here 2 days.

</details>

**Your turn:** Change the limit to 3 attempts and describe the effect.

<details><summary>Answer</summary>

alter profile DUMMY limit failed_login_attempts 3; it applies to the next failed attempts.

</details>

### SEC-08: Profiles: resource limits

*30 minutes, Advanced. Run as `oracle`.*

**Goal:** Enforce a session limit and see the RESOURCE_LIMIT dependency.

**You need:** Practice database

**Step 1: Check the parameter** (as `oracle`, SQL*Plus)

```sql
show parameter resource_limit
```

**Step 2: Limit sessions** (as `oracle`, SQL*Plus)

```sql
alter system set resource_limit=true;
create profile LIMITED limit sessions_per_user 1;
alter user user1 profile LIMITED;
# open two sqlplus sessions as user1
```

Illustrative output (your names and numbers will differ):

```text
ORA-02391: exceeded simultaneous SESSIONS_PER_USER limit
```

> **Warning:** This step changes the system.
**Step 3: Clean up** (as `oracle`, SQL*Plus)

```sql
alter user user1 profile default;
drop profile LIMITED;
```

> **Warning:** This step changes the system.
**Observe:** Is RESOURCE_LIMIT needed for FAILED_LOGIN_ATTEMPTS?

<details><summary>Answer</summary>

No; password limits are always enforced.

</details>

### SEC-09: Quotas

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Set, raise and read quotas.

**You need:** user1; USERS tablespace

**Step 1: Set and read** (as `oracle`, SQL*Plus)

```sql
alter user user1 quota 100M on users;
select tablespace_name, bytes/1024/1024 used_mb, max_bytes/1024/1024 quota_mb from dba_ts_quotas where username='USER1';
```

> **Warning:** This step changes the system.
**Step 2: Raise and unlimit** (as `oracle`, SQL*Plus)

```sql
alter user user1 quota 2G on users;
alter user user1 quota unlimited on users;
select max_bytes from dba_ts_quotas where username='USER1';
```

Illustrative output (your names and numbers will differ):

```text
-1
```

> **Warning:** This step changes the system.
**Predict:** What does MAX_BYTES = -1 mean?

<details><summary>Answer</summary>

Unlimited quota.

</details>

**Try it yourself:** Fill the quota with a test table and note the error.

<details><summary>Answer</summary>

ORA-01536: space quota exceeded for tablespace 'USERS'.

</details>

### SEC-10: SYSDBA, DBA role and OS authentication

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Tell the three login methods apart.

**You need:** Practice database

**Step 1: Three logins** (as `oracle`, OS)

```sql
sqlplus / as sysdba
show user
exit
sqlplus sys/<password>@DEVDB as sysdba
show user
exit
sqlplus system/<password>
show user
```

Sample output (your names and numbers will differ):

```text
USER is "SYS"
USER is "SYSTEM"
```

**Step 2: Check the password file users** (as `oracle`, SQL*Plus)

```sql
select username, sysdba, sysoper, sysbackup from v$pwfile_users;
```

**Observe:** Which login needs no password and why?

<details><summary>Answer</summary>

'/ as sysdba': OS authentication through the dba group.

</details>

**Challenge:** Grant SYSDBA to a named admin and list it.

<details><summary>Answer</summary>

grant sysdba to <user>; select * from v$pwfile_users;

</details>

### SEC-11: Drop and clean up

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Remove practice users safely.

**You need:** Practice users

**Step 1: Review then drop** (as `oracle`, SQL*Plus)

```sql
select owner, count(*) from dba_objects where owner in ('USER1','USER2','USER3','USER4') group by owner;
drop user user1 cascade;
drop user user2 cascade;
drop role role1;
drop profile DUMMY cascade;
```

> **Warning:** This step changes the system.
**Predict:** What does DROP USER fail with when the user owns tables and CASCADE is missing?

<details><summary>Answer</summary>

ORA-01922: CASCADE must be specified to drop 'USER1'.

</details>

### SEC-12: Access troubleshooting drill

*35 minutes, Advanced. Run as `oracle`.*

**Goal:** Fix five access faults using only error text.

**You need:** Lab; Partner to inject faults

**Step 1: Partner injects faults** (as `oracle`, SQL*Plus)

```bash
# examples: revoke create session, set quota 0, lock the account, drop a grant, expire the password
```

> **Warning:** This step changes the system.
**Step 2: Diagnose** (as `oracle`, SQL*Plus)

```sql
select username, account_status from dba_users where username='USER1';
select * from dba_sys_privs where grantee='USER1';
select * from dba_ts_quotas where username='USER1';
```

**Troubleshooting:** ORA-28001: the password has expired. First action?

<details><summary>Answer</summary>

Reset the password with alter user ... identified by ...; check PASSWORD_LIFE_TIME in the profile.

</details>

**Troubleshooting:** ORA-01536 for a batch user. First action?

<details><summary>Answer</summary>

Raise the quota or clean the user's data; check dba_ts_quotas.

</details>

**Troubleshooting:** ORA-01031 on a table the user should read. First action?

<details><summary>Answer</summary>

Check object grants and roles; remember roles are inactive inside definer's rights procedures.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Create | `create user u identified by pw default tablespace x quota 1G on x profile p;` |
| Lock | `alter user u account lock\|unlock;` |
| Privileges | `grant create session to u [with admin option]; grant select on o.t to u [with grant option];` |
| Role | `create role r; grant ... to r; grant r to u;` |
| Audit | `dba_sys_privs, dba_tab_privs, dba_role_privs` |
| Profile | `create profile p limit failed_login_attempts 4 password_life_time 45;` |
| Quota | `alter user u quota 2G on users; dba_ts_quotas` |
| Drop | `drop user u cascade;` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-01045 | Missing CREATE SESSION |
| ORA-01031 | Insufficient privileges |
| ORA-01950 / ORA-01536 | No quota / quota exceeded |
| ORA-00942 | Object not visible or missing |
| ORA-28000 / ORA-28001 | Account locked / password expired |
| ORA-01017 | Wrong credentials |
| ORA-01922 | DROP USER needs CASCADE |

## Check your understanding

**users and security**

1. What is a schema?
   <details><summary>Answer</summary>

   All the objects a user owns; the schema has the user's name

   </details>
2. Which privilege lets a user log in?
   <details><summary>Answer</summary>

   CREATE SESSION

   </details>
3. Does revoking a system privilege WITH ADMIN OPTION cascade?
   <details><summary>Answer</summary>

   No. Object privileges with GRANT OPTION do cascade

   </details>
4. What error appears with no quota?
   <details><summary>Answer</summary>

   ORA-01950

   </details>
5. How many profiles can a user have?
   <details><summary>Answer</summary>

   One

   </details>
6. Which profile applies if none is named?
   <details><summary>Answer</summary>

   DEFAULT

   </details>
7. SYS or SYSTEM may start the instance?
   <details><summary>Answer</summary>

   SYS (as SYSDBA)

   </details>

### Key takeaways

- User equals schema
- System privileges allow actions; object privileges allow one object
- Roles bundle privileges
- Profiles hold password and resource limits
- Quota limits space on a tablespace
- SYSDBA and DBA are different things

## References

**Oracle documentation**

- Security Guide 19c: Configuring Authentication, Managing Privileges and Roles
- SQL Language Reference 19c: CREATE USER, CREATE PROFILE, GRANT, REVOKE
- Database Reference: DBA_USERS, DBA_PROFILES, DBA_TS_QUOTAS

**material**

- 

**Related modules**

- 04 Tablespaces and storage (quotas)
- 09 Multitenant (common users)
- 07 Oracle Net (login errors)
