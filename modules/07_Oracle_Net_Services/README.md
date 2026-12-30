# Module 07: Oracle Net Services

> Listener, tnsnames.ora, sqlnet.ora, service registration and connection troubleshooting

## What you will learn

**Understand the path**

- Client, listener, server process
- Dedicated and shared server
- Session versus connection

**Configure**

- listener.ora on the server
- tnsnames.ora on the client
- sqlnet.ora on both

**Diagnose**

- lsnrctl, tnsping, telnet, netstat
- Dynamic versus static registration
- ORA-12541, 12514, 12543, 01017

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c. LREG replaced PMON for registration in 12c. SERVICE_NAMES is deprecated in 19c. The default allowed logon version differs by release. In multitenant each PDB has its own service registered through LREG.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Session, connection and the user process

- A connection is the path between user process and server process. A session is the user's logged-in state inside the instance.
- One connection can carry several sessions, for example when a tool logs in more than once.
- Lists what a client needs: user and password, host, service, port and protocol.

### Oracle Net: where it sits

- **Application:** SQL*Plus, SQL Developer, Toad, JDBC, ODBC, OEM
- **Oracle Net (client side):** Resolves the name, builds the connect descriptor
- **TCP/IP network:** Host, port and firewall rules
- **Listener (server side):** Hands the request to a server process
- **Database instance:** Service, server process, PGA, SGA

**Definition**

- Listener: server side, listener.ora
- tnsnames.ora: client side
- Both come with any Oracle software home

### The three network files

| File | Lives on | Purpose |
|---|---|---|
| listener.ora | Database server | Protocol, host and port the listener listens on; optional static service list |
| tnsnames.ora | Client (and server for db links) | Maps an alias to host, port and service name |
| sqlnet.ora | Both | Naming order, timeouts, logon version rules, wallet and LDAP settings, tracing |

> **Note:** Location: $ORACLE_HOME/network/admin, or the directory in the TNS_ADMIN variable.

### Where Oracle looks for the files

| Order | Location |
|---|---|
| 1 | TNS_ADMIN environment variable, if set |
| 2 | $ORACLE_HOME/network/admin (read-only home layouts use the read-write base or home instead) |
| Grid or Oracle Restart | <Grid_home>/network/admin for the listener |

> **Warning:** Setting TNS_ADMIN in one shell and not another is a common cause of 'works for me' tnsnames problems.

### Establishing a connection (dedicated server)

1. **1 Client request:** User process sends the connect descriptor
2. **2 Listener:** Finds the service, starts or spawns a server process
3. **3 Server process:** Created with its PGA
4. **4 Direct session:** Client talks to the server process; listener steps aside

> **Note:** After the hand-off the listener is not in the data path.

### Dedicated server connection

- Request, listener creates a dedicated server, client connects to it.
- The word 'fork' is Linux shorthand. exe.
- Dedicated is the default method (module 01 correction): one server process per session.

### Shared server connection

- Dispatchers are started with the instance from the DISPATCHERS parameter, not forked per request. The listener redirects the client to an existing dispatcher.
- Dispatcher ports are random unless set. Shared server needs DISPATCHERS and SHARED_SERVERS to be set.
- Most OLTP systems use dedicated servers. Shared server helps only with very many idle sessions.

### Dedicated versus shared server

| Dedicated (default) | Shared server |
|---|---|
| One server process for each session | Dispatchers queue requests to a pool of shared servers |
| PGA holds the session memory | Session data (UGA) moves to the large pool |
| Simple and predictable | Fewer processes for many idle users |
| CONNECT_DATA (SERVER=DEDICATED) forces it | Long batch jobs and DBA work should use dedicated |

> **Deep dive:** Shared server is configured with DISPATCHERS, MAX_DISPATCHERS and SHARED_SERVERS.

### Tools to configure and manage Oracle Net

| Tool | Use |
|---|---|
| vi / any editor | Edit listener.ora, tnsnames.ora, sqlnet.ora directly (used in the lab) |
| netca | Net Configuration Assistant (GUI); creates a listener and naming files |
| netmgr | Net Manager (GUI) for local naming, listeners and profiles |
| Enterprise Manager | Net Services administration page |
| lsnrctl | Control the listener: start, stop, status, services, reload |
| tnsping | Test that a name resolves and the listener answers |

### listener.ora

*/u01/app/oracle/product/19.0.0.0/dbhome_1/network/admin/listener.ora*

```bash
LISTENER_DEVDB =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = oraclelab1.localdomain.com)(PORT = 1521))
 )

ADR_BASE_LISTENER = /u01/app/oracle
```

> **Lab result:** Example on oraclelab1. A listener can have any name; here it is LISTENER_DEVDB.

> **Tip:** Without a name argument lsnrctl uses LISTENER. Always pass the name when you use another one.

> **Note:** ADR_BASE_LISTENER tells the listener where to write its diagnostic data (alert and trace).

### Control the listener with lsnrctl

*oracle user on the database server*

```bash
$ . oraenv
$ lsnrctl start LISTENER_DEVDB
$ lsnrctl status LISTENER_DEVDB
$ lsnrctl services LISTENER_DEVDB
$ lsnrctl reload LISTENER_DEVDB
$ lsnrctl stop LISTENER_DEVDB
$ ps -ef | grep tnslsnr
```

> **Warning:** In the lab 'lsnrctl: command not found' appeared as root: the Oracle environment was not set. Run . oraenv as oracle first.

> **Tip:** Status shows endpoints and services; services also shows handlers and connection counts.

> **Note:** Ora without dropping connections; stop does not end existing sessions.

### Status right after start (observed)

*lsnrctl status LISTENER_DEVDB*

```bash
Alias           LISTENER_DEVDB
Version          TNSLSNR for Linux: Version 19.0.0.0.0
Listening Endpoints Summary...
 (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=oraclelab1.localdomain.com)(PORT=1521)))
The listener supports no services
```

> **Note:** With the database up but the listener just started, services appeared only after about 40 seconds to 3 minutes.

> **Note:** No services means no dynamic registration yet, not a broken listener.

### Services after registration (observed)

*lsnrctl status LISTENER_DEVDB*

```bash
Services Summary...
Service "DEVDB" has 1 instance(s).
 Instance "DEVDB", status READY, has 1 handler(s) for this service...
Service "DEVDBXDB" has 1 instance(s).
 Instance "DEVDB", status READY, has 1 handler(s) for this service...
```

> **Note:** DEVDBXDB is the XML DB dispatcher service, registered by default.

> **Note:** READY means the instance registered dynamically and accepts connections.

### Dynamic service registration

1. **Instance starts:** LREG background process starts with the instance
2. **LREG finds a listener:** Default local address is TCP, port 1521; otherwise LOCAL_LISTENER
3. **Services are sent:** Service names, instance name, load and handler information
4. **Repeat:** Registration is refreshed about every 60 seconds; ALTER SYSTEM REGISTER does it now

> **Warning:** That was true before 12c. From 12c LREG does it.

### Dynamic versus static registration

|   | Dynamic | Static |
|---|---|---|
| Configured in | Database parameters (LOCAL_LISTENER, REMOTE_LISTENER) | SID_LIST_<listener> in listener.ora |
| Status shown | READY | UNKNOWN |
| Works with database down | No (service disappears) | Yes (listener still advertises it) |
| Needs listener.ora entry | No | Yes |
| Load balancing and failover | Yes | No |
| Typical use | Everyday connections | Starting a database remotely, Data Guard, RMAN duplicate to an idle instance, OEM and some tools |

> **Note:** READY is dynamic, UNKNOWN is static.

### Static registration entry

*listener.ora*

```bash
SID_LIST_LISTENER_DEVDB =
 (SID_LIST =
  (SID_DESC =
   (ORACLE_HOME = /u01/app/oracle/product/19.0.0.0/dbhome_1)
   (SID_NAME = DEVDB)
   (SERVICE_NAME = DEVDB)
  )
 )
```

> **Lab result:** Example: the listener showed the service with status UNKNOWN while the instance was down.

> **Note:** SID_LIST_<listener_name> must match the listener name exactly.

> **Warning:** Add GLOBAL_DBNAME only when a tool needs it (for example some Data Guard broker setups); see the docs.

### Why LOCAL_LISTENER exists

- **Default behaviour:** LREG registers with a listener on this host, TCP, port 1521
- **Listener on another port:** LREG does not look there, so services do not appear
- **Fix:** ALTER SYSTEM SET LOCAL_LISTENER to the listener address
- **Or avoid it:** Static registration needs no parameter

**Demos**

- Port 1522 without local_listener: no services
- Port 1521: services appear on their own
- Port 1522 with local_listener: services appear
- Static on 1522: UNKNOWN status, no parameter needed

### Set LOCAL_LISTENER (observed)

*SQL*Plus as sysdba*

```sql
SQL> show parameter local_listener
local_listener  string  (empty)
SQL> alter system set local_listener='(ADDRESS = (PROTOCOL = TCP)(HOST = oraclelab1.localdomain.com)(PORT = 1522))';
System altered.
SQL> alter system register;
```

> **Note:** Before the change the listener supported no services; afterwards DEVDB and DEVDBXDB showed READY.

> **Tip:** ALTER SYSTEM REGISTER forces immediate registration instead of waiting for the next cycle.

> **Note:** Setting it to the empty string returns to the default TCP port 1521 (19c Net Services guide).

### Prove the port with OS tools (observed)

| Check | Result in the lab |
|---|---|
| telnet host 1521 | Connection refused (listener moved to 1522) |
| telnet host 1522 | Connected |
| telnet host 1523 | Connection refused |
| netstat -anp \| grep 1522 | tnslsnr LISTEN plus an ESTABLISHED link to ora_lreg_DEVDB |

> **Note:** The established connection between tnslsnr and ora_lreg_DEVDB is the registration. telnet was installed with yum as root.

### Related registration parameters

| Parameter | Meaning | Note |
|---|---|---|
| LOCAL_LISTENER | Listener on this host that LREG registers with | Dynamic; comma list; empty means default |
| REMOTE_LISTENER | Listeners on other nodes, mainly RAC (SCAN) | Dynamic |
| LISTENER_NETWORKS | Limits which local and remote listeners pair up | Multiple networks in RAC |
| SERVICE_NAMES | Service names the instance offers | Deprecated for use in 19c; use srvctl, DBMS_SERVICE or GDSCTL |
| DB_DOMAIN | Added to DB_NAME to form the global name | Affects the default service name |

### tnsnames.ora

*Client side, tnsnames.ora*

```bash
DEVDB =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = oraclelab1.localdomain.com)(PORT = 1521))
  (CONNECT_DATA =
   (SERVICE_NAME = DEVDB)
  )
 )
```

> **Note:** Alias, protocol, host, port and service name are the five facts every client needs.

> **Tip:** Use SERVICE_NAME, not SID, unless a tool forces it. List services with lsnrctl status.

> **Warning:** The alias (left) can be anything. The service name (right) must match a registered service.

### Naming methods

| Method | How it resolves | Needs | Advanced options |
|---|---|---|---|
| Easy Connect | host:port/service typed in the connect string | Nothing on the client | No failover or load balancing in the basic form |
| Local naming | tnsnames.ora alias | tnsnames.ora | Failover, load balancing, source routing |
| Directory naming | LDAP (OID or Active Directory) | LDAP and ldap.ora | Same as local |
| External naming | NIS or other non-Oracle service | Third-party service | Depends on the service |

> **Note:** Ora.

### Easy Connect and tnsping

*Client or server shell*

```bash
$ sqlplus hr@oraclelab1.localdomain.com:1521/DEVDB
$ sqlplus hr@//oraclelab1.localdomain.com:1521/DEVDB
$ tnsping oraclelab1.localdomain.com:1521/DEVDB
$ tnsping DEVDB
tnsping checks the listener, not the service or the database login
```

> **Note:** Easy Connect is on by default. In 19c the Easy Connect Plus syntax adds protocol, timeouts and more.

> **Warning:** Tnsping success only proves the listener answered. It does not prove the service exists.

### sqlnet.ora: naming and timeouts

*sqlnet.ora*

```bash
NAMES.DIRECTORY_PATH = (TNSNAMES, EZCONNECT)
SQLNET.EXPIRE_TIME = 10
SQLNET.INBOUND_CONNECT_TIMEOUT = 60
SQLNET.ALLOWED_LOGON_VERSION_SERVER = 12
SQLNET.ALLOWED_LOGON_VERSION_CLIENT = 12
```

> **Note:** Ora uses: lower client version, wallet location, AD or LDAP, timeouts.

> **Deep dive:** Illustrative values. In 19c the server default allowed logon version is 11; raise it to reject old clients.

> **Tip:** EXPIRE_TIME (minutes) sends probes that clear dead connections.

### sqlnet.ora: common parameters

| Parameter | Side | Purpose |
|---|---|---|
| NAMES.DIRECTORY_PATH | Client | Order of naming methods |
| SQLNET.EXPIRE_TIME | Server | Dead connection detection interval |
| SQLNET.INBOUND_CONNECT_TIMEOUT | Server | Time allowed to complete a login |
| SQLNET.ALLOWED_LOGON_VERSION_SERVER | Server | Lowest client password version accepted |
| WALLET_LOCATION | Both | Wallet for auto-login and TLS |
| TCP.INVITED_NODES / EXCLUDED_NODES | Server | IP allow and deny list |
| TRACE_LEVEL_CLIENT, DIAG_ADR_ENABLED | Both | Tracing and diagnostics |

### Troubleshoot a failed connection

1. **Read the error:** ORA-125xx tells you which layer failed
2. **Is the listener up?:** lsnrctl status; ps -ef | grep tnslsnr
3. **Is the service registered?:** Look for it in the Services Summary
4. **Is the network open?:** tnsping, telnet host port, firewall
5. **Is the login valid?:** User, password, lock status, logon version

> **Note:** Order follows the seven issues demonstrated.

### issue 1: ORA-12541 no listener

| Item | Detail |
|---|---|
| Error | ORA-12541: TNS:no listener |
| Cause | Listener is down or nothing listens on that port (DBA side mistake) |
| Check | lsnrctl status; netstat -anp \| grep <port>; tnsping |
| Fix | Start the listener, or correct the port in tnsnames.ora |
| Related | TNS-12541, TNS-12560, TNS-00511, Linux error 111 (connection refused) from lsnrctl |

> **Note:** Client alias pointed to port 1521 while the listener was on 1522.

### issue 2: ORA-12514 service not known

| Item | Detail |
|---|---|
| Error | ORA-12514: TNS:listener does not currently know of service requested in connect descriptor |
| Cause | Wrong SERVICE_NAME (This lab uses the DEVDB1), or the instance is down or not yet registered |
| Check | lsnrctl services; show parameter service_names; show parameter local_listener |
| Fix | Correct the alias, wait for or force registration, or start the database |
| Tip | ORA-12514 with the right name often means registration has not happened yet (wrong port, LOCAL_LISTENER, or just started). |

> **Lab result:** Example with SERVICE_NAME = DEVDB1 on a database whose service is DEVDB.

### issues 3, 4, 6 and 7

| Issue | Typical error | Cause and fix |
|---|---|---|
| 3 Wrong protocol | ORA-12560 TNS:protocol adapter error / ORA-12541 | Protocol in tnsnames.ora not TCP or typed wrongly; fix the ADDRESS |
| 4 Wrong host name | ORA-12154 or ORA-12545 (host does not exist) | Fix HOST; check DNS or /etc/hosts |
| 6 Credentials | ORA-01017 invalid username/password | Wrong password or case; ORA-28000 if locked; connect as another user to unlock |
| 7 Firewall or network | ORA-12543 TNS:destination host unreachable (observed); also ORA-12170 timeout | Check routing and firewalld or security groups for the listener port |

> **Note:** Issues 3 and 4 were commonly listed; the matching ORA codes.

### ORA-12154 versus ORA-12514

*Which side failed?*

```bash
ORA-12154: TNS:could not resolve the connect identifier specified
 the client could not turn the alias into an address (tnsnames.ora, TNS_ADMIN, NAMES.DIRECTORY_PATH)
ORA-12514: listener does not currently know of service
 name resolved and the listener answered, but the service is not registered
$ echo $TNS_ADMIN
$ tnsping DEVDB
```

> **Tip:** If tnsping resolves the alias but sqlplus gives 12514, fix the service name or registration.

### Scenario: 12514 after a restart

- **Report:** After the maintenance restart the app gets ORA-12514.
- **DBA:** Is the database up and is the listener up?
- **Report:** Both. lsnrctl status shows no services.
- **DBA:** Then registration has not happened. Check LOCAL_LISTENER and run alter system register.
- **Report:** That fixed it. Why did it take so long?
- **DBA:** Without a manual register LREG waits for its cycle. Start the listener before the database to shorten the gap.

### Instance down: ORA-01034 and ORA-27101

*sqlplus mallik/mallik with the instance down*

```bash
ERROR:
ORA-01034: ORACLE not available
ORA-27101: shared memory realm does not exist
Linux-x86_64 Error: 2: No such file or directory
$ ps -ef | grep smon
no smon: the instance is down; startup as sysdba
```

> **Note:** On the server with the database shut down and a static listener: OS login by sqlplus gave 01034, not a network error.

> **Note:** A local login without @alias uses the bequeath protocol, not the listener.

### Bequeath versus network login

| sqlplus user/password (bequeath) | sqlplus user/password@alias |
|---|---|
| No listener involved | Resolved through naming then the listener |
| Uses ORACLE_HOME and ORACLE_SID | Needs the listener and a registered service |
| Works with the listener stopped | Works from any client |
| Only on the database server | What applications use |

> **Note:** Example: with the listener stopped, hr/hr still logged in locally.

### Client software: what a client needs

1. **Oracle client or full home:** Software installs include the client tools
2. **tnsnames.ora or Easy Connect:** Alias to host, port, service
3. **Network path:** Port open from client to server
4. **A valid account:** User, password, privileges (CREATE SESSION)

> **Note:** Any Linux, Windows, SQL Developer, Toad, OEM, JDBC or ODBC client works the same way. oraclelab2 used the 19c home's client tools against oraclelab1.

### Database links use the same naming

```sql
CREATE DATABASE LINK remote
 CONNECT TO hr IDENTIFIED BY <password>
 USING 'REMOTE_ORCL';
SELECT * FROM employees@remote;
REMOTE_ORCL =
 (DESCRIPTION =
  (ADDRESS = (PROTOCOL = TCP)(HOST = host02.example.com)(PORT = 1521))
  (CONNECT_DATA = (SERVER = DEDICATED)(SERVICE_NAME = orcl.example.com)))
```

> **Warning:** Ora must exist there.

> **Tip:** Do not store real passwords in scripts; use a wallet or prompt.

> **Note:** The link needs a remote user with CREATE SESSION and privileges on the objects.

### Security notes for the listener

**Local OS authentication**

- lsnrctl status shows 'Security ON: Local OS Authentication'
- Only the oracle owner can stop it from the server
- Remote administration is off by default

**Restrict access**

- TCP.INVITED_NODES in sqlnet.ora
- Firewall only the listener port
- Separate ports for admin tools

**Keep current**

- Apply the quarterly Release Update
- Remove unused services
- Review the listener log

### Listener logs and diagnostics

**Log locations**

- $ORACLE_BASE/diag/tnslsnr/<host>/<listener>/trace/<listener>.log
- alert/log.xml (XML form)
- Set by ADR_BASE_LISTENER

**What to read**

- Connect requests with CID and HOST
- Return code 0 is success
- 12514 and 12505 entries show service problems

**Housekeeping**

- The text log grows; rotate it
- LOGGING_LISTENER = OFF only if told
- Archive before cleanup

> **Deep dive:** Xml'; trace file layout from the Net Services guide.

### Common listener errors

| Error | Meaning | First action |
|---|---|---|
| ORA-12541 / TNS-12541 | No listener on that host and port | lsnrctl status; start it |
| ORA-12514 | Service not registered | lsnrctl services; LOCAL_LISTENER |
| ORA-12505 | SID not registered (SID used instead of service) | Use SERVICE_NAME |
| ORA-12154 | Cannot resolve alias | TNS_ADMIN; tnsnames.ora |
| ORA-12543 / 12170 | Host unreachable or timeout | Network and firewall |
| ORA-12560 | Protocol adapter error (also local bequeath with wrong environment) | ORACLE_HOME, ORACLE_SID, listener |
| ORA-01017 | Bad credentials | Reset password; check logon version |

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### NET-01: Read the network files

*15 minutes, Beginner. Run as `oracle`.*

**Goal:** Find the Oracle Net files and the environment that controls them.

**You need:** Practice server

**Step 1: Set the environment** (as `oracle`, OS)

```bash
su - oracle
. oraenv
env | grep -E 'ORACLE|TNS'
```

**Step 2: Go to the network directory** (as `oracle`, OS)

```bash
cd $ORACLE_HOME/network/admin
ls -l
cat listener.ora
```

Illustrative output (your names and numbers will differ):

```text
samples shrept.lst listener.ora (after you create it)
```

**Observe:** Which of the three files exist on a fresh home?

<details><summary>Answer</summary>

Only the samples directory and shrept.lst in the lab; listener.ora, tnsnames.ora and sqlnet.ora are created by you or netca.

</details>

**Knowledge check:** Tick the variables that change where Oracle reads network files.

<details><summary>Answer</summary>

TNS_ADMIN and ORACLE_HOME.

</details>

### NET-02: Create and start a listener

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Create a named listener on port 1521 and start it.

**You need:** oraclelab1 with a running database

**Step 1: Write listener.ora** (as `oracle`, OS)

```bash
vi $ORACLE_HOME/network/admin/listener.ora
# LISTENER_DEVDB with TCP, your host name, port 1521 and ADR_BASE_LISTENER
```

> **Warning:** This step changes the system.
**Step 2: Start and read the status** (as `oracle`, OS)

```bash
lsnrctl start LISTENER_DEVDB
lsnrctl status LISTENER_DEVDB
ps -ef | grep tnslsnr
```

Sample output (your names and numbers will differ):

```text
Listening Endpoints Summary...
The listener supports no services
```

> **Warning:** This step changes the system.
**Predict:** Will the services list be filled the moment the listener starts? Why?

<details><summary>Answer</summary>

No. The instance must register through LREG; it can take up to about a minute or more.

</details>

**Try it yourself:** Run lsnrctl status every 20 seconds and note when services appear.

<details><summary>Answer</summary>

In the lab it took between 40 seconds and 3 minutes. Run alter system register to speed it up.

</details>

### NET-03: Watch dynamic registration

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** Prove READY services come from LREG.

**You need:** Lab database; Listener from NET-02

**Step 1: Find LREG** (as `oracle`, OS)

```bash
ps -ef | grep -i lreg
```

Sample output (your names and numbers will differ):

```text
oracle 3131 1 0 08:28 ? 00:00:00 ora_lreg_DEVDB
```

**Step 2: Register now** (as `oracle`, SQL*Plus)

```sql
sqlplus / as sysdba
alter system register;
exit
lsnrctl services LISTENER_DEVDB
```

Illustrative output (your names and numbers will differ):

```text
Service "DEVDB" has 1 instance(s).
 Instance "DEVDB", status READY
```

> **Warning:** This step changes the system.
**Observe:** Which background process registered the services, and which one did older releases use?

<details><summary>Answer</summary>

LREG in 12c and later; PMON before 12c.

</details>

**Knowledge check:** Tick the facts true for READY.

<details><summary>Answer</summary>

Dynamic and accepts connections.

</details>

### NET-04: Listener on 1522 and LOCAL_LISTENER

*35 minutes, Intermediate. Run as `oracle`.*

**Goal:** Reproduce the demo: a non-default port needs LOCAL_LISTENER.

**You need:** Lab database; Stopped listener

**Step 1: Move the listener to 1522** (as `oracle`, OS)

```bash
lsnrctl stop LISTENER_DEVDB
vi $ORACLE_HOME/network/admin/listener.ora  # PORT = 1522
lsnrctl start LISTENER_DEVDB
lsnrctl status LISTENER_DEVDB
```

Sample output (your names and numbers will differ):

```text
The listener supports no services
```

> **Warning:** This step changes the system.
**Step 2: Set LOCAL_LISTENER** (as `oracle`, SQL*Plus)

```sql
sqlplus / as sysdba
show parameter local_listener
alter system set local_listener='(ADDRESS = (PROTOCOL = TCP)(HOST = oraclelab1.localdomain.com)(PORT = 1522))';
alter system register;
exit
lsnrctl status LISTENER_DEVDB
```

Sample output (your names and numbers will differ):

```text
System altered.
Service "DEVDB" has 1 instance(s).
```

> **Warning:** This step changes the system.
**Predict:** Why were no services listed on 1522 before the parameter change?

<details><summary>Answer</summary>

LREG registers with port 1521 by default and nothing listened there.

</details>

**Your turn:** Change local_listener back to '' and describe what happens at the next registration.

<details><summary>Answer</summary>

The default (1521) is assumed; services disappear from the 1522 listener after the next cycle.

</details>

### NET-05: Prove the port with telnet and netstat

*20 minutes, Intermediate. Run as `root`.*

**Goal:** Use OS tools to test listener ports.

**You need:** Listener on 1522 from NET-04

**Step 1: Install and test telnet** (as `root`, OS)

```bash
yum install telnet
telnet oraclelab1.localdomain.com 1521
telnet oraclelab1.localdomain.com 1522
```

Sample output (your names and numbers will differ):

```text
Connection refused
Connected to oraclelab1.localdomain.com.
```

> **Warning:** This step changes the system.
**Step 2: See the sockets** (as `root`, OS)

```bash
netstat -anp | grep 1522
```

Sample output (your names and numbers will differ):

```text
tcp6 0 0 :::1522 :::* LISTEN 3897/tnslsnr
ESTABLISHED 3131/ora_lreg_DEVDB
```

**Observe:** What does the established connection to ora_lreg show?

<details><summary>Answer</summary>

The registration channel between LREG and the listener.

</details>

### NET-06: Static registration with SID_LIST

*30 minutes, Intermediate. Run as `oracle`.*

**Goal:** See UNKNOWN status and the benefit of static entries.

**You need:** Lab database; Listener on 1522

**Step 1: Add the static entry** (as `oracle`, OS)

```bash
lsnrctl stop LISTENER_DEVDB
vi $ORACLE_HOME/network/admin/listener.ora  # add SID_LIST_LISTENER_DEVDB
```

> **Warning:** This step changes the system.
**Step 2: Start with the database down** (as `oracle`, SQL*Plus and OS)

```sql
sqlplus / as sysdba
shutdown immediate
exit
lsnrctl start LISTENER_DEVDB
lsnrctl services LISTENER_DEVDB
```

Illustrative output (your names and numbers will differ):

```text
Service "DEVDB" has 1 instance(s).
 Instance "DEVDB", status UNKNOWN
```

> **Warning:** This step changes the system.
**Step 3: Start the database** (as `oracle`, SQL*Plus)

```sql
sqlplus / as sysdba
startup
exit
lsnrctl services LISTENER_DEVDB
```

> **Warning:** This step changes the system.
**Predict:** Why does UNKNOWN appear even when the database is down?

<details><summary>Answer</summary>

The listener trusts the listener.ora entry and cannot check the instance.

</details>

**Challenge:** Give two cases where a static entry is needed.

<details><summary>Answer</summary>

Starting a database remotely, RMAN duplicate or Data Guard to an idle instance, tools that connect before the database is open.

</details>

### NET-07: Client tnsnames.ora and Easy Connect

*25 minutes, Beginner. Run as `oracle`.*

**Goal:** Connect from oraclelab2 to oraclelab1 by alias and by Easy Connect.

**You need:** Two servers; Listener up on oraclelab1

**Step 1: Write the alias** (as `oracle`, oraclelab2)

```bash
vi $ORACLE_HOME/network/admin/tnsnames.ora
# DEVDB: HOST=oraclelab1.localdomain.com PORT=1521 SERVICE_NAME=DEVDB
```

> **Warning:** This step changes the system.
**Step 2: Test** (as `oracle`, oraclelab2)

```bash
tnsping DEVDB
sqlplus hr/<password>@DEVDB
sqlplus hr/<password>@oraclelab1.localdomain.com:1521/DEVDB
```

Illustrative output (your names and numbers will differ):

```text
OK (10 msec)
Connected to: Oracle Database 19c Enterprise Edition
```

**Knowledge check:** Which fields must match the server for a login to work?

<details><summary>Answer</summary>

Host, port and service name. The alias is only a local label.

</details>

### NET-08: Break and fix: ORA-12541

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Recognise a down or misdirected listener.

**You need:** Two servers

**Step 1: Stop the listener** (as `oracle`, oraclelab1)

```bash
lsnrctl stop LISTENER_DEVDB
```

> **Warning:** This step changes the system.
**Step 2: Connect from the client** (as `oracle`, oraclelab2)

```bash
sqlplus hr/<password>@DEVDB
```

Sample output (your names and numbers will differ):

```text
ORA-12541: TNS:no listener
```

**Step 3: Fix** (as `oracle`, oraclelab1)

```bash
lsnrctl start LISTENER_DEVDB
lsnrctl status LISTENER_DEVDB
```

> **Warning:** This step changes the system.
**Troubleshooting:** The listener is up on 1522 but the alias says 1521. Which error and what fix?

<details><summary>Answer</summary>

ORA-12541. Change the alias to 1522 (or move the listener).

</details>

### NET-09: Break and fix: ORA-12514

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Recognise a service name that the listener does not know.

**You need:** Two servers

**Step 1: Use a wrong service name** (as `oracle`, oraclelab2)

```bash
vi $ORACLE_HOME/network/admin/tnsnames.ora  # SERVICE_NAME = DEVDB1
sqlplus hr/<password>@DEVDB
```

Sample output (your names and numbers will differ):

```text
ORA-12514: TNS:listener does not currently know of service requested in connect descriptor
```

> **Warning:** This step changes the system.
**Step 2: Find the real name** (as `oracle`, oraclelab1)

```bash
lsnrctl services LISTENER_DEVDB
```

**Step 3: Correct it** (as `oracle`, oraclelab2)

```bash
vi $ORACLE_HOME/network/admin/tnsnames.ora  # SERVICE_NAME = DEVDB
sqlplus hr/<password>@DEVDB
```

> **Warning:** This step changes the system.
**Troubleshooting:** The name is right but the error remains right after a restart. What next?

<details><summary>Answer</summary>

Check LOCAL_LISTENER and run alter system register; services may not have registered yet.

</details>

### NET-10: Break and fix: ORA-01017 and unreachable host

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Separate credential errors from network errors.

**You need:** Two servers; firewalld on oraclelab1

**Step 1: Wrong password** (as `oracle`, oraclelab2)

```bash
sqlplus hr/wrongpass@DEVDB
```

Sample output (your names and numbers will differ):

```text
ORA-01017: invalid username/password; logon denied
```

**Step 2: Check the firewall** (as `root`, oraclelab1)

```bash
systemctl status firewalld
firewall-cmd --list-ports
```

**Step 3: Open the listener port (practice server)** (as `root`, oraclelab1)

```bash
firewall-cmd --permanent --add-port=1521/tcp
firewall-cmd --reload
```

Illustrative output (your names and numbers will differ):

```text
success
```

> **Warning:** This step changes the system.
**Observe:** Which error did you see when the host was unreachable?

<details><summary>Answer</summary>

ORA-12543: TNS:destination host unreachable.

</details>

**Troubleshooting:** tnsping times out but ping works. What do you suspect?

<details><summary>Answer</summary>

A firewall blocking the listener port; test with telnet host port.

</details>

### NET-11: Bequeath versus network login

*20 minutes, Beginner. Run as `oracle`.*

**Goal:** Show that a local login does not need the listener.

**You need:** Lab database

**Step 1: Stop the listener and log in locally** (as `oracle`, OS)

```bash
lsnrctl stop LISTENER_DEVDB
sqlplus hr/<password>
exit
sqlplus hr/<password>@DEVDB
```

Illustrative output (your names and numbers will differ):

```text
Connected.
ORA-12541: TNS:no listener
```

> **Warning:** This step changes the system.
**Step 2: Stop the instance** (as `oracle`, SQL*Plus)

```sql
sqlplus / as sysdba
shutdown immediate
exit
sqlplus hr/<password>
```

Sample output (your names and numbers will differ):

```text
ORA-01034: ORACLE not available
ORA-27101: shared memory realm does not exist
```

> **Warning:** This step changes the system.
**Predict:** Which login works with the listener down and why?

<details><summary>Answer</summary>

The local one without @alias; it uses bequeath, not the listener.

</details>

### NET-12: Troubleshooting drill

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Diagnose five faults using only the error text.

**You need:** Lab; Partner to break the setup

**Step 1: Partner injects a fault** (as `oracle`, oraclelab1 and 2)

```bash
# examples: stop listener, wrong port in tnsnames, wrong service name, wrong password, close port 1521
```

> **Warning:** This step changes the system.
**Step 2: Diagnose in order** (as `oracle`, both servers)

```bash
lsnrctl status LISTENER_DEVDB
lsnrctl services LISTENER_DEVDB
tnsping DEVDB
telnet host 1521
sqlplus hr/<password>@DEVDB
```

**Troubleshooting:** ORA-12154 after you copied a tnsnames.ora. First action?

<details><summary>Answer</summary>

Check TNS_ADMIN and the file location, the alias spelling, and NAMES.DIRECTORY_PATH.

</details>

**Troubleshooting:** ORA-12505 for a SID entry. First action?

<details><summary>Answer</summary>

Use SERVICE_NAME, or register the SID statically.

</details>

**Knowledge check:** Tick the best first step.

<details><summary>Answer</summary>

Read the error code.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Env | `. oraenv ; echo $TNS_ADMIN` |
| Listener | `lsnrctl start\|stop\|status\|services\|reload <name>` |
| Registration | `alter system register; show parameter local_listener` |
| Set port | `alter system set local_listener='(ADDRESS=(PROTOCOL=TCP)(HOST=h)(PORT=p))';` |
| Test | `tnsping alias ; telnet host port ; netstat -anp \| grep port` |
| Easy Connect | `sqlplus u@host:1521/service` |
| Processes | `ps -ef \| grep -E 'tnslsnr\|lreg'` |
| Status words | `READY = dynamic, UNKNOWN = static` |

## Errors you may meet

| Error | First action |
|---|---|
| ORA-12541 | No listener on host and port: start it or fix the port |
| ORA-12514 | Service not registered: check service name, LOCAL_LISTENER, register |
| ORA-12154 | Alias not resolved: tnsnames.ora, TNS_ADMIN |
| ORA-12543 / 12170 | Host unreachable or timeout: network and firewall |
| ORA-01017 | Invalid username or password |
| ORA-01034 / 27101 | Instance down or wrong ORACLE_SID on a local login |

## Check your understanding

**Oracle Net**

1. Which file is the server side listener file?
   <details><summary>Answer</summary>

   listener.ora

   </details>
2. Which status means dynamic registration?
   <details><summary>Answer</summary>

   READY (UNKNOWN is static)

   </details>
3. What registers services in 19c?
   <details><summary>Answer</summary>

   LREG

   </details>
4. Why set LOCAL_LISTENER?
   <details><summary>Answer</summary>

   The listener is not on TCP port 1521 on this host

   </details>
5. Does tnsping prove the service exists?
   <details><summary>Answer</summary>

   No, only that the listener answers

   </details>
6. Which error means the alias could not be resolved?
   <details><summary>Answer</summary>

   ORA-12154

   </details>
7. Can you have more than one listener for a database?
   <details><summary>Answer</summary>

   Yes; and several tnsnames entries too

   </details>

### Key takeaways

- Listener on the server, tnsnames on the client
- LREG registers services; READY is dynamic, UNKNOWN is static
- LOCAL_LISTENER for non-default ports
- tnsping tests the listener only
- ORA-12541 is no listener, 12514 is no service, 12154 is no resolution
- Always set the Oracle environment before lsnrctl

## References

**Oracle documentation**

- Net Services Administrator's Guide 19c: Configuring and Administering the Listener
- Net Services Reference 19c: sqlnet.ora, listener.ora, tnsnames.ora
- Database Error Messages 19c: ORA-12xxx

**material**

- 
- Listener Dynamic Registration and Static

**Related modules**

- 03 Instance, memory and files (LREG)
- 05 Startup and shutdown
- 09 Multitenant (PDB services)
- 14 Data Guard (static entries)
