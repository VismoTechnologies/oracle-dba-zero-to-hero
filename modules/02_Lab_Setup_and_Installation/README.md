# Module 02: Lab Setup and Installation

> Linux, virtual lab, Oracle home, grid home, database creation and silent installs

## What you will learn

**Build**

- Two practice servers: oraclelab1 and oraclelab2
- Network, host names, shared folder
- Extra disks for ASM

**Install**

- Oracle Home with runInstaller
- Grid and ASM home with gridSetup.sh
- Database with DBCA, GUI and silent

**Verify**

- oraInventory, oratab, running databases
- Connect to database, ASM instance and ASM storage
- Know which tool does which job

**Primary version:** Oracle 19c, with 11g and 12c differences flagged.

> **Version notes:** Primary version is Oracle 19c on Oracle Linux 7.9. Screenshots for the grid and database installers come from 12c; 19c screens differ slightly. In 19c the database home is image-based: unzip into the final home, then run runInstaller. ASMLib is shown because the This lab uses the it; Oracle also supports ASM Filter Driver and udev for disk presentation.

## Contents

1. [Concepts](#concepts)
2. [Hands-on labs](#hands-on-labs)
3. [Cheat sheet](#cheat-sheet)
4. [Errors you may meet](#errors-you-may-meet)
5. [Check your understanding](#check-your-understanding)
6. [References](#references)

## Concepts

### Module roadmap

| Part | Topic | Result |
|---|---|---|
| 1 | Linux and the file system | Know the directory layout, disks, mounts and packages |
| 2 | Network and DNS | Host names, static IPs and name resolution |
| 3 | Lab VM setup (LAB1 and LAB2) | Two VMs with network, shared folder and software |
| 4 | LAB1: Oracle software and database | Install the software and create a database on a file system |
| 5 | LAB2: shared disks, Grid and database | Shared disks, Grid Infrastructure, ASM and a database on ASM |
| 6 | Verify and troubleshoot | Environment checks, common problems, best practices |

### The two lab servers

|   | oraclelab1 | oraclelab2 |
|---|---|---|
| Storage | Standalone on OS file system | Standalone with ASM (Oracle Restart) |
| Software installed | Database home | Grid home (ASM), then database home |
| Database | DEVDB | TESTDB |
| OS | Oracle Linux 7.9 in VirtualBox | Oracle Linux 7.9 in VirtualBox |
| Lab IP | 192.168.1.101 | 192.168.1.102 (adapt to your own network) |
| Host entry | oraclelab1.localdomain.com | oraclelab2.localdomain.com |

> **Note:** IP addresses are the lab network; use addresses valid on your own network.

### Linux basics a DBA needs

**File systems**

- FAT, NTFS, ext2, ext3, ext4, JFS, XFS
- Oracle Linux 7 uses XFS by default
- Journaling protects against crashes

**Layout**

- / root, /u01 for Oracle
- /boot, /home, /tmp, /var, /opt
- Keep /u01 on its own file system

**Tools**

- WinSCP: file copy
- PuTTY and MobaXterm: SSH
- yum and rpm: packages

### Linux file systems and what they are used for

- Oracle on Linux normally uses XFS or ext4 for software and datafiles.
- Check with df -hT before sizing /u01.

### Linux directory layout

- /u01 is a site convention for Oracle software, not a Linux standard.
- /tmp is cleared at boot; never place backups or installers there.

### Add a disk, partition, format and mount

*As root; sdb is the new disk in the example*

```bash
# fdisk -l
# ls -ltr /dev/sd*
# fdisk /dev/sdb   (n, p, 1, enter, enter, w)
# mkfs.ext4 /dev/sdb1
# mkdir /u02
# mount /dev/sdb1 /u02
# echo '/dev/sdb1 /u02 ext4 defaults 0 0' >> /etc/fstab
# df -h
```

> **Note:** The ASM disks later use fdisk partitions but no file system.

> **Warning:** Check the device name first. fdisk and mkfs on the wrong disk destroy data.

### Yum repository and rpm packages

*As root*

```bash
# yum repolist
# yum install telnet
# rpm -ivh telnet-*.rpm
# rpm -Uvh telnet-*.rpm
# rpm -qa | grep telnet
# rpm -e telnet
```

> **Note:** Install, upgrade, query and remove packages.

> **Tip:** A local yum repo from the Oracle Linux ISO works without internet.

### Network and name resolution on the VM

*As root; example values shown, replace with your own*

```bash
# ifconfig
# ip addr show
# vi /etc/hosts
192.168.1.101  oraclelab1.localdomain.com  oraclelab1
# hostnamectl set-hostname oraclelab1.localdomain.com
# ping -c 2 oraclelab1
# nslookup oraclelab1
```

> **Note:** 0.

> **Tip:** A stable host name matters for the Grid installer and the listener.

### DNS, DHCP and name resolution

| Term | Meaning |
|---|---|
| DNS | Maps names to IP addresses (forward) and back (reverse) |
| BIND | The Berkeley Internet Name Domain daemon; yum install bind* |
| DHCP | Hands out IP addresses automatically |
| Nameserver | A server that answers lookups for a domain |
| /etc/hosts | Static local lookup; enough for a small lab |

> **Note:** A cluster (RAC) installation needs real DNS for SCAN; a standalone lab can use /etc/hosts.

### DNS and name resolution

- Database hosts should resolve by name as well as by IP.
- Test with nslookup and ping before the grid or database install.

### What you need to download

| Item | Source | Licence |
|---|---|---|
| Linux ISO (Oracle Linux) | Oracle e-delivery; RHEL needs Red Hat access | Free for OL |
| Oracle Database and Grid software | edelivery.oracle.com (19.3.0.0.0 zip files) | Oracle licence terms |
| Oracle patches | My Oracle Support | Support contract |
| VMware Workstation | vmware.com | Licensed |
| Oracle VirtualBox | virtualbox.org | Free for personal use |
| PuTTY, MobaXterm, WinSCP, WinRAR | Vendor sites | Free or free tier |

> **Note:** Lab VM images oraclelab1 and oraclelab2 were shared as ready-made archives.

### Build the lab VM

1. **Install VirtualBox:** Import the oraclelab VM or install Linux from ISO
2. **Set the network:** Same subnet as the laptop; static IP; DNS from the laptop
3. **Connect with an SSH client:** PuTTY or MobaXterm on port 22
4. **Add the host entry:** /etc/hosts: IP, FQDN, short name
5. **Share the software folder:** VirtualBox shared folder (preferred) or WinSCP

> **Note:** 101. Treat them as examples.

### Build and install: overview

**Lab setup**

- VirtualBox network and shared folder
- Static IP and virtual disks

**Installers**

- Grid and database installers
- Root scripts and finish pages

**DBCA**

- Welcome, management options, file locations, parameters
- Templates and delete

> **Note:** The next slides show the installer screens step by step.

### VirtualBox: network adapter of the lab VM

- Lab used a bridged adapter so the VM gets an address from the home or office LAN.

### Static IP address on the VM

- 1 (lab-specific values).
- Use addresses valid for your own network.

### Shared folder between laptop and VM

- The shared folder is the preferred way to move Oracle software into the VM.
- Tick Auto-mount and Make Permanent.

### Shared folder visible inside Linux

- The folder appears under /media as sf_<name>; the software, grid and database zips are listed.
- Copy to /u01/software before unzipping.

### LAB1: Oracle software and database on a file system

**Prepare**

- OS checklist and preinstall RPM
- Oracle Home directory and unzip
- Software downloaded to the VM

**Install**

- runInstaller screens: software only
- Run root.sh as root
- Silent install as an alternative

**Create**

- DBCA creates DEVDB
- Listener and tnsnames
- Silent DBCA and templates

### Installation tools: who does what

| Job | Tool | Location |
|---|---|---|
| Install the database home | runInstaller | $ORACLE_HOME (unzipped software) |
| Create a database | dbca | $ORACLE_HOME/bin |
| Create the listener | netca | $ORACLE_HOME/bin |
| Install the grid / ASM home | gridSetup.sh | Grid home |
| Create ASM disk groups | asmca | Grid home bin |
| Label disks for ASM (ASMLib) | oracleasm | OS command |

> **Note:** Which tool installs Oracle Home, creates database, installs grid home, creates disk groups, creates ASM disks.

### What changed from 11g to 19c

| Release | Grid home | Database home | Grid installer |
|---|---|---|---|
| 11.2.0.4 | /u01/app/11.2.0.4/grid | /u01/app/11.2.0.4/dbhome_1 | runInstaller from /u01/patches |
| 12.2 | /u01/app/12.2.0/grid | /u01/app/12.2.0/dbhome_1 | gridSetup.sh in the grid home |
| 19c | /u01/app/19.3.0/grid | /u01/app/19.3.0/dbhome_1 | gridSetup.sh in the grid home |

> **Important:** Sh; the database home is still installed with runInstaller.

### Before you install: OS checklist

**System**

- Run level 3 or 5
- Enough RAM, swap and disk for your release
- Supported OS version

**Users and groups**

- oinstall and dba groups
- oracle user in oinstall and dba
- Separate grid user is optional for standalone

**Settings**

- Kernel parameters and shell limits
- Packages (ksh, libaio-devel and others)
- Host name and /etc/hosts

### Prepare Linux with the preinstall RPM

*As root on Oracle Linux; the Oracle guide uses the same package*

```bash
# yum -y install oracle-database-preinstall-19c
Do not use: yum install oracle* --skip-broken
manual alternative if you skip the RPM:
# groupadd oinstall
# groupadd dba
# useradd -g oinstall -G dba oracle
# passwd oracle
# mkdir -p /u01/app/oracle/product/19.0.0.0/dbhome_1
# chown -R oracle:oinstall /u01
```

> **Important:** Oracle documents the preinstall RPM for 19c. It creates the oracle user and groups and sets kernel parameters and limits.

> **Warning:** 'yum install oracle*' pulled in many unrelated packages (18c, 21c, release RPMs) in the lab log. Install only the 19c preinstall package.

### What the preinstall RPM does for you

| Area | Effect |
|---|---|
| Packages | Installs required libraries such as ksh and libaio-devel |
| User and groups | Creates the oracle user and oinstall, dba, oper, backupdba, dgdba and kmdba groups |
| Kernel parameters | Writes /etc/sysctl.d settings for shared memory, semaphores, file handles, network |
| Shell limits | Sets nofile, nproc, stack and memlock for oracle |
| Does not do | Create directories, set passwords or install software |

> **Deep dive:** Review the generated files rather than assuming they match your sizing.

### Create the Oracle Home directory and unzip

*As oracle (or root then chown); 19c is image-based, unzip into the home*

```bash
$ mkdir -p /u01/app/oracle/product/19.0.0.0/dbhome_1
$ unzip -q /media/sf_Software/DB_19c_Software/V982063-01.zip -d /u01/app/oracle/product/19.0.0.0/dbhome_1
$ cd /u01/app/oracle/product/19.0.0.0/dbhome_1
$ ./runInstaller
```

> **Note:** Zip is the grid software.

> **Warning:** Unzip into the final home. In 19c you cannot move the home afterwards.

### Oracle Universal Installer screens (database)

| Screen | Choice used here |
|---|---|
| Configuration option | Set up software only (create the database later with DBCA) |
| Installation type | Single instance database installation |
| Edition | Enterprise Edition |
| Install location | Oracle base /u01/app/oracle, software /u01/app/oracle/product/19.0.0.0/dbhome_1 |
| Operating system groups | dba for OSDBA and the optional groups |
| Prerequisite checks | Fix failures; do not tick Ignore All |
| Summary and Install | Save the response file for silent installs |
| Execute configuration scripts | Run orainstRoot.sh (first install) and root.sh as root |

> **Note:** The screenshot slides later in this module come from the 12c installer in this course; the flow is the same in 19c.

### Database installer: edition

- Enterprise Edition has the most features; some need extra licences.
- Choose the edition that matches your licence.

### Database installer: operating system groups

- OSDBA group dba gives SYSDBA; OSOPER gives SYSOPER.
- 12c adds separate groups for backup (SYSBACKUP), Data Guard (SYSDG) and key management (SYSKM).

### Database installer: prerequisite checks

- Every package shows Succeeded when ready.
- Fix failed checks before installing; Ignore All is not a fix.

### Run the root scripts

*As root in a second terminal when the installer asks*

```bash
# /u01/app/oraInventory/orainstRoot.sh
# /u01/app/oracle/product/19.0.0.0/dbhome_1/root.sh
Enter the full pathname of the local bin directory: [/usr/local/bin]:
Creating /etc/oratab file...
```

> **Note:** Sh creates /etc/oratab if missing.

> **Tip:** Press Enter to accept /usr/local/bin.

### Database installer: run root.sh

- Open a root terminal and run the script shown, then click OK.
- 0/db_1.

### Database installer: finish

- Keep the response file option for silent installs.
- Next step: create a database with DBCA.

### Silent installation

**Response file**

- Start from a template in the software
- Or record one: Save Response File on the summary page

**Run it**

- ./runInstaller -silent -responseFile <file>
- Then netca and dbca silently if needed

**Clone an Oracle home**

- Tar the home, copy, untar on the target
- Run clone.pl
- Verify the inventory

> **Note:** A response file is a text file you can edit (quiz answer, slide 84).

### Silent install commands

*As oracle; response file keys from the 19c template db_install.rsp*

```bash
$ cd $ORACLE_HOME
$ ./runInstaller -silent -responseFile $ORACLE_HOME/install/response/db_install.rsp \
  oracle.install.option=INSTALL_DB_SWONLY \
  UNIX_GROUP_NAME=oinstall INVENTORY_LOCATION=/u01/app/oraInventory \
  ORACLE_BASE=/u01/app/oracle oracle.install.db.InstallEdition=EE \
  oracle.install.db.OSDBA_GROUP=dba SECURITY_UPDATES_VIA_MYORACLESUPPORT=false DECLINE_SECURITY_UPDATES=true
# /u01/app/oracle/product/19.0.0.0/dbhome_1/root.sh
```

> **Deep dive:** Verify the keys against your own template.

> **Tip:** Add -ignorePrereqFailure only on a lab; never on production.

### Create the database with DBCA (GUI)

*As oracle with DISPLAY set*

```bash
$ export DISPLAY=<workstation>:0.0
$ cd /u01/app/oracle/product/19.0.0.0/dbhome_1/bin
$ ./dbca
```

> **Note:** This lab uses the GUI and created DEVDB on oraclelab1 and TESTDB on oraclelab2.

> **Note:** See the screenshot walkthrough for the DBCA pages.

### DBCA pages in order

| Page | What you decide |
|---|---|
| Operation | Create a database, configure options, delete, manage templates |
| Creation mode | Typical or advanced; global name, storage type, FRA, character set, password, container database |
| Storage | File system or ASM; OMF or specific locations |
| Fast recovery area | Location and size; archiving |
| Network | Listener to register with |
| Management options | Enterprise Manager and automatic maintenance tasks |
| Initialization parameters | Memory (SGA and PGA), sizing, character sets, connection mode |
| Summary | Review; save a response file or generate scripts |
| Password management | Unlock accounts and set passwords after creation |

### DBCA: welcome page

- DBCA creates, configures and deletes databases and manages templates.
- Start it as oracle with the DB home environment set.

### DBCA: 19c creation mode

- Global name DEVDB, file system storage, FRA {ORACLE_BASE}/fast_recovery_area, character set AL32UTF8.
- Create as container database ticked, with PDB name DEVPDB.
- Use a strong password; never reuse the lab password.

### DBCA: management options

- Enterprise Manager needs a listener.
- Skip EM in a lab to save memory.

### DBCA: database file locations

- Oracle-Managed Files uses a database area such as +DATA or a file system path.
- OMF removes the need to name every file.

### DBCA: initialization parameters

- Typical or custom memory; custom lets you set SGA and PGA.
- SGA 504 MB, PGA 150 MB.

### DBCA: additional tasks

- The same wizard changes an existing database or removes it.

### Create a database silently

*As oracle; documented DBCA options, not run in the lab*

```bash
$ dbca -silent -createDatabase \
  -templateName General_Purpose.dbc \
  -gdbName DEVDB -sid DEVDB \
  -createAsContainerDatabase true -numberOfPDBs 1 -pdbName DEVPDB \
  -characterSet AL32UTF8 -storageType FS \
  -datafileDestination /u01/app/oracle/oradata \
  -emConfiguration NONE -totalMemory 2048 \
  -sysPassword <password> -systemPassword <password> -pdbAdminPassword <password>
```

> **Warning:** Do not place passwords on a shared command line. Use a response file or prompt.

### DBCA beyond creating a database

**Templates**

- Create a template from an existing database (structure only or with data)
- Reuse it to build identical databases

**Configure and delete**

- Configure database options
- Delete a database and its files

**Manage PDBs**

- Create, plug, unplug and delete pluggable databases

> **Warning:** DROP DATABASE needs the database mounted exclusively in RESTRICT mode.

### DBCA: create a design template

- A structure-only template keeps the layout but no data.
- Templates speed up repeatable builds.

### DBCA: delete a database

- This deletes all database files. Use only on practice systems.

### Create the listener

*As oracle*

```sql
$ netca
$ lsnrctl status
$ lsnrctl start
SQL> alter system register;
SQL> show parameter local_listener
```

> **Note:** Ora; DBCA registers the database when the listener exists.

> **Tip:** Lsnrctl status should list the service as READY.

### LAB2: shared disks, Grid Infrastructure and database

**Disks**

- Create shared virtual disks
- Attach them to the VM
- Partition and label for ASM

**Grid Infrastructure**

- gridSetup.sh installer
- Create the CRS, DATA and FRA disk groups
- Run root scripts, check ASM

**Database**

- Install the database software
- DBCA with ASM storage creates TESTDB
- Verify the instance and disk groups

### Add a virtual disk for ASM or data

- VDI format, fixed size (pre-allocate) is typical for shared disks.
- Use fixed size for performance; dynamic is faster to create.

### Disk size and location

- Choose the folder and size; the example used small disks.
- Check free space on the host drive first.

### Grid Infrastructure and ASM install order

- **1. Prepare disks:** Partition with fdisk; label with oracleasm (ASMLib) or use udev or ASM Filter Driver
- **2. Install the grid home:** Unzip into /u01/app/19.0.0.0/grid and run ./gridSetup.sh
- **3. Run root scripts:** orainstRoot.sh and root.sh as root
- **4. Create disk groups:** asmca: +DATA and +RECO
- **5. Install the database home, create the database on ASM:** runInstaller, then dbca with ASM storage

**oraclelab2 disks**

- sdb 3 GB for the ASM instance disk group
- sdc 20 GB for DATA
- sdd 10 GB for RECO

### Prepare ASM disks with ASMLib

*As root on oraclelab2; sdb, sdc, sdd are the example*

```bash
# fdisk /dev/sdb   (n, p, 1, enter, enter, w)
# fdisk /dev/sdc
# fdisk /dev/sdd
# oracleasm init
# oracleasm configure -i
# oracleasm createdisk ASMDISK1 /dev/sdb1
# oracleasm createdisk ASMDISK2 /dev/sdc1
# oracleasm createdisk ASMDISK3 /dev/sdd1
# oracleasm listdisks
# ls -l /dev/oracleasm/disks
```

> **Note:** ASMDISK1 to 3 listed, owned by oracle:oinstall, block devices 8,17 / 8,33 / 8,49.

> **Warning:** Show 'dd if=/dev/zero of=/dev/sdb1 bs=1024 count=1024' to clear a disk header. It destroys data on that partition; run it only on a practice disk.

### Install the grid home

*As oracle, GUI session*

```bash
$ mkdir -p /u01/app/19.0.0.0/grid
$ unzip -q /media/sf_Software/Grid_19c_Software/V982068-01.zip -d /u01/app/19.0.0.0/grid
$ cd /u01/app/19.0.0.0/grid
$ ./gridSetup.sh
# /u01/app/oraInventory/orainstRoot.sh
# /u01/app/19.0.0.0/grid/root.sh
```

> **Note:** Configure Oracle Grid Infrastructure for a Standalone Server (Oracle Restart).

> **Note:** Sh created OCR keys with user oracle and group oinstall in the lab log.

### Grid Infrastructure installer: install option

- Choose Configure Oracle Grid Infrastructure for a Standalone Server.
- Second option, no RAC database.

### Grid installer: create the ASM disk group

- This lab uses the an EXTERNAL redundancy group and disks ORCL:CRSVOL1 style names.
- Assumes highly available storage (HAST).

### Grid installer: installation location

- 0/grid.
- A home outside the Oracle base triggers an INS-32018 warning.

### Grid installer: inventory and root scripts

- Inventory /u01/app/oraInventory with the install group (oinstall).
- Sh as root when prompted.

### Create disk groups and check ASM

*As oracle, grid environment*

```bash
$ . oraenv    (enter +ASM)
$ /u01/app/19.0.0.0/grid/bin/asmca
$ asmcmd -p
ASMCMD> lsdg
MOUNTED EXTERN N ... 4194304 20476 17920 ... DATA/
MOUNTED EXTERN N ... 4194304  3068  2968 ... OCR/
MOUNTED EXTERN N ... 4194304 10236  9500 ... RECO/
ASMCMD> lsdsk
```

> **Note:** 3.

> **Note:** Disk group creation and management are covered in module 06 (ASM).

### LAB2: database software and DBCA on ASM

**Install the software**

- Same installer screens as LAB1
- Software only, then run root.sh
- Use the oracle user and a separate home

**DBCA with ASM**

- Storage type: Automatic Storage Management
- Database files in +DATA
- Fast recovery area in +FRA (or +RECO)

**Check**

- asmcmd lsdg shows the disk groups
- srvctl or ps shows the instances
- oratab lists +ASM and TESTDB

### Which instance am I connecting to?

| Goal | Environment | Command |
|---|---|---|
| Database instance | . oraenv with the database SID | sqlplus / as sysdba |
| ASM instance | . oraenv with +ASM | sqlplus / as sysasm |
| ASM storage (files) | . oraenv with +ASM | asmcmd -p |

> **Note:** Ps -ef | grep smon; su - oracle; . oraenv; env | grep ORA; then connect.

### Where am I? Inventory, oratab and processes

| Question | Command |
|---|---|
| How many Oracle homes are installed? | cat /u01/app/oraInventory/ContentsXML/inventory.xml |
| Where is the central inventory? | cat /etc/oraInst.loc |
| Which databases exist on this server? | cat /etc/oratab |
| Which instances are running? | ps -ef \| grep smon |
| Which Oracle environment is set? | env \| grep ORA |

> **Note:** Oratab shows what was registered, not what is running.

### Set the Oracle environment

*As oracle; edit ~/.bash_profile*

```bash
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/19.0.0.0/dbhome_1
export ORACLE_SID=DEVDB
export PATH=$ORACLE_HOME/bin:$PATH
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:$LD_LIBRARY_PATH
$ . ~/.bash_profile
$ . oraenv    (reads /etc/oratab)
```

> **Note:** Oraenv sets ORACLE_HOME and PATH from /etc/oratab; it prompts for the SID.

> **Tip:** Show the SID in the shell prompt to avoid running commands on the wrong database.

### Multiple homes on one server

**Side by side**

- dbhome_1, dbhome_2 for 19c
- Other versions in 12.0.0.0 and 11.0.0.0 trees
- Each home has its own inventory entry

**Different SIDs**

- DEVDB, TESTDB, SITDB, PRODDB on one host
- Each listed in /etc/oratab

**Rule**

- Only patch and upgrade the home you mean to
- Use the right ORACLE_HOME for each SID

> **Note:** How many Oracle software installations are on a server? xml.

### DEVDB versus TESTDB

| DEVDB on oraclelab1 | TESTDB on oraclelab2 |
|---|---|
| OS file system storage | ASM storage: +DATA and +RECO |
| Datafiles under /u01/app/oracle/oradata/DEVDB | Grid home /u01/app/19.0.0.0/grid |
| No grid home | ASM instance +ASM plus the database instance |

> **Note:** Both use the same 19c database home path.

### Checks after installation

| Check | Command | Good result |
|---|---|---|
| Inventory | cat /etc/oraInst.loc | inventory_loc and inst_group set |
| Registered homes | grep HOME_NAME /u01/app/oraInventory/ContentsXML/inventory.xml | Your homes listed |
| Listener | lsnrctl status | Service READY |
| Database | select name, open_mode from v$database; | READ WRITE |
| Version | select banner_full from v$version; | 19.3.0.0.0 or your patch level |

> **Note:** Run these before you hand a lab server to students.

### Scenario: runInstaller fails the prerequisite check

- **Report:** The installer shows failed checks for packages and kernel values.
- **DBA:** Did you run the preinstall RPM and log in again?
- **Report:** I used a new session but one package is missing.
- **DBA:** Install it with yum, then Check Again. Do not use Ignore All.

### Scenario: the installer window will not open

- **Report:** ./runInstaller prints no display.
- **DBA:** Are you in PuTTY without X forwarding or DISPLAY set?
- **Report:** Yes, plain SSH.
- **DBA:** Use MobaXterm X11, or export DISPLAY, or use a silent install.

### Common install problems

| Symptom | Likely cause | Action |
|---|---|---|
| INS-32018 warning | Home outside the Oracle base | Move the home under the Oracle base or accept if intended |
| Prerequisite check fails | Missing package or kernel parameter | Run preinstall RPM, re-login, fix item |
| Cannot find disks in grid installer | Disk string or ASMLib setup | Check ls -l /dev/oracleasm/disks and ownership |
| root.sh fails | Host name or network issue | Check /etc/hosts and the log under crsdata |
| DBCA cannot register with listener | Listener not running | Start it with lsnrctl start |
| No space during unzip | /u01 too small | Extend the disk; free at least the documented size |

> **Note:** INS-32018 appears in the grid screenshot walkthrough.

### Best practices

**Prepare**

- Use the preinstall RPM
- Put /u01 on its own disk
- Document paths and groups

**Install**

- Save the response file
- Keep software zips for patching
- Run root scripts when asked, not before

**Protect**

- Snapshot the VM before major steps
- Never use Ignore All on production
- Record DBID and passwords in a vault

## Hands-on labs

Run these on your own practice environment. Commands marked "as root" or that change the system should never be run on production.

### INST-01: Prepare the lab network and host entry

*30 minutes, Beginner. Run as `root`.*

**Goal:** Give the VM a reachable address and a name.

**You need:** VirtualBox with the Linux VM

**Step 1: Check the address** (as `root`, VM console)

```bash
ip addr show
ping -c 2 <gateway>
```

**Step 2: Add the host entry** (as `root`, VM console)

```bash
vi /etc/hosts
<ip>  oraclelab1.localdomain.com  oraclelab1
ping -c 2 oraclelab1
```

> **Warning:** This step changes the system.
**Troubleshooting:** You can ping the VM by IP from your laptop but not by name. Why?

<details><summary>Answer</summary>

The laptop has no entry for the name. Add it to the laptop hosts file or DNS.

</details>

### INST-02: Share the software folder

*25 minutes, Beginner. Run as `root`.*

**Goal:** Make the software zips visible inside the VM.

**You need:** Software zips on the laptop

**Step 1: Create the shared folder in VirtualBox** (as `oracle`, VirtualBox settings)

```bash
Settings, Shared Folders, Add, tick Auto-mount and Make Permanent
```

**Step 2: Check inside Linux** (as `root`, VM console)

```bash
df -h
ls /media/sf_Software
```

Illustrative output (your names and numbers will differ):

```text
/media/sf_Software mounted
```

**Observe:** Which user group can read /media/sf_* by default?

<details><summary>Answer</summary>

The vboxsf group. Add the oracle user to it or copy the files to /u01 as root.

</details>

### INST-03: Add a disk and mount a file system

*30 minutes, Intermediate. Run as `root`.*

**Goal:** Partition, format and mount a new disk.

**You need:** A spare virtual disk

> **Warning:** Check the device name first. Practice disk only.
**Step 1: Find the disk** (as `root`, VM console)

```bash
fdisk -l
ls -ltr /dev/sd*
```

**Step 2: Partition and format** (as `root`, VM console)

```bash
fdisk /dev/sdb
mkfs.ext4 /dev/sdb1
mkdir /u02
mount /dev/sdb1 /u02
echo '/dev/sdb1 /u02 ext4 defaults 0 0' >> /etc/fstab
df -h
```

> **Warning:** This step changes the system.
**Predict:** What happens at reboot if you skip the fstab line?

<details><summary>Answer</summary>

The file system is not mounted and /u02 is an empty directory on the root disk.

</details>

### INST-04: Preinstall RPM, users and directories

*25 minutes, Beginner. Run as `root`.*

**Goal:** Prepare the OS for the 19c installation.

**You need:** Yum repository

**Step 1: Install and check** (as `root`, VM console)

```bash
yum -y install oracle-database-preinstall-19c
id oracle
cat /etc/sysctl.d/*oracle*.conf | head
```

> **Warning:** This step changes the system.
**Step 2: Directories** (as `root`, VM console)

```bash
mkdir -p /u01/app/oracle/product/19.0.0.0/dbhome_1
chown -R oracle:oinstall /u01
chmod -R 775 /u01
```

> **Warning:** This step changes the system.
**Knowledge check:** Tick the things the preinstall RPM does.

<details><summary>Answer</summary>

True: 1 and 3.

</details>

### INST-05: Install the Oracle Home (GUI)

*45 minutes, Intermediate. Run as `oracle`.*

**Goal:** Install the 19c database software only.

**You need:** INST-04 done; DB software zip; X display

**Step 1: Unzip** (as `oracle`, OS shell)

```bash
unzip -q /media/sf_Software/DB_19c_Software/V982063-01.zip -d /u01/app/oracle/product/19.0.0.0/dbhome_1
```

> **Warning:** This step changes the system.
**Step 2: Run the installer** (as `oracle`, GUI)

```bash
cd /u01/app/oracle/product/19.0.0.0/dbhome_1
./runInstaller
```

> **Warning:** This step changes the system.
**Step 3: Root scripts** (as `root`, second terminal)

```bash
/u01/app/oraInventory/orainstRoot.sh
/u01/app/oracle/product/19.0.0.0/dbhome_1/root.sh
```

> **Warning:** This step changes the system.
**Observe:** Which file did orainstRoot.sh create or change?

<details><summary>Answer</summary>

It set the inventory group and permissions under /u01/app/oraInventory and wrote /etc/oraInst.loc.

</details>

### INST-06: Create DEVDB with DBCA

*45 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create a container database on the file system.

**You need:** INST-05 done

**Step 1: Run DBCA** (as `oracle`, GUI)

```bash
cd /u01/app/oracle/product/19.0.0.0/dbhome_1/bin
./dbca
```

> **Warning:** This step changes the system.
**Step 2: Verify** (as `oracle`, SQL*Plus)

```sql
select name, open_mode, cdb from v$database;
select name, open_mode from v$pdbs;
```

**Your turn:** Write the silent dbca command for the same database (options only).

<details><summary>Answer</summary>

dbca -silent -createDatabase -templateName General_Purpose.dbc -gdbName DEVDB -sid DEVDB -createAsContainerDatabase true -numberOfPDBs 1 -pdbName DEVPDB -storageType FS -datafileDestination <dir> -emConfiguration NONE

</details>

### INST-07: Where am I? Inventory and oratab

*15 minutes, Beginner. Run as `oracle`.*

**Goal:** Answer the discovery questions on your server.

**You need:** INST-06 done

**Step 1: Commands** (as `oracle`, OS shell)

```bash
cat /etc/oraInst.loc
cat /u01/app/oraInventory/ContentsXML/inventory.xml
cat /etc/oratab
ps -ef | grep smon
```

**Observe:** A database is in oratab but not in ps. What does that mean?

<details><summary>Answer</summary>

It exists but the instance is not running.

</details>

### INST-08: Silent software install with a response file

*40 minutes, Advanced. Run as `oracle`.*

**Goal:** Install a second Oracle home without the GUI.

**You need:** Second home directory; DB zip

**Step 1: Unzip and run** (as `oracle`, OS shell)

```bash
mkdir -p /u01/app/oracle/product/19.0.0.0/dbhome_2
unzip -q <zip> -d /u01/app/oracle/product/19.0.0.0/dbhome_2
cd /u01/app/oracle/product/19.0.0.0/dbhome_2
./runInstaller -silent -responseFile ./install/response/db_install.rsp oracle.install.option=INSTALL_DB_SWONLY UNIX_GROUP_NAME=oinstall INVENTORY_LOCATION=/u01/app/oraInventory ORACLE_BASE=/u01/app/oracle oracle.install.db.InstallEdition=EE oracle.install.db.OSDBA_GROUP=dba DECLINE_SECURITY_UPDATES=true
```

> **Warning:** This step changes the system.
**Challenge:** How would you record a response file during a GUI install?

<details><summary>Answer</summary>

Click Save Response File on the summary page.

</details>

### INST-09: Prepare and label ASM disks

*30 minutes, Advanced. Run as `root`.*

**Goal:** Make three partitions available to ASM.

**You need:** Three spare virtual disks on oraclelab2

> **Warning:** Labels destroy existing data on those partitions. Practice disks only.
**Step 1: Partition and label** (as `root`, VM console)

```bash
fdisk /dev/sdb
fdisk /dev/sdc
fdisk /dev/sdd
oracleasm init
oracleasm createdisk ASMDISK1 /dev/sdb1
oracleasm createdisk ASMDISK2 /dev/sdc1
oracleasm createdisk ASMDISK3 /dev/sdd1
oracleasm listdisks
```

Sample output (your names and numbers will differ):

```text
ASMDISK1
ASMDISK2
ASMDISK3
```

> **Warning:** This step changes the system.
**Troubleshooting:** oracleasm createdisk says the device is already in use. What do you check?

<details><summary>Answer</summary>

That the partition is not mounted or used, and that a leftover header is wiped (practice disks only).

</details>

### INST-10: Install the grid home and create disk groups

*60 minutes, Advanced. Run as `oracle`.*

**Goal:** Install Oracle Restart and create +DATA and +RECO.

**You need:** INST-09 done; Grid zip

**Step 1: Install** (as `oracle`, GUI)

```bash
mkdir -p /u01/app/19.0.0.0/grid
unzip -q <grid zip> -d /u01/app/19.0.0.0/grid
cd /u01/app/19.0.0.0/grid
./gridSetup.sh
```

> **Warning:** This step changes the system.
**Step 2: Root scripts** (as `root`, second terminal)

```bash
/u01/app/oraInventory/orainstRoot.sh
/u01/app/19.0.0.0/grid/root.sh
```

> **Warning:** This step changes the system.
**Step 3: Check** (as `oracle`, asmcmd)

```bash
. oraenv  (+ASM)
asmcmd -p
lsdg
lsdsk
```

Sample output (your names and numbers will differ):

```text
MOUNTED EXTERN N ... DATA/
MOUNTED EXTERN N ... RECO/
```

**Predict:** Which privilege connects you to the ASM instance?

<details><summary>Answer</summary>

SYSASM (sqlplus / as sysasm).

</details>

### INST-11: Create TESTDB on ASM

*45 minutes, Advanced. Run as `oracle`.*

**Goal:** Create a database whose files live in +DATA.

**You need:** INST-10 done; Database home installed on oraclelab2

**Step 1: DBCA with ASM** (as `oracle`, GUI)

```bash
cd /u01/app/oracle/product/19.0.0.0/dbhome_1/bin
./dbca
# choose ASM storage, +DATA, FRA +RECO
```

> **Warning:** This step changes the system.
**Step 2: Verify** (as `oracle`, SQL*Plus)

```sql
select name from v$datafile;
```

Illustrative output (your names and numbers will differ):

```text
+DATA/TESTDB/DATAFILE/system.256.xxxxxxxxx
```

**Observe:** How do the datafile names differ from DEVDB?

<details><summary>Answer</summary>

They start with +DATA and use Oracle-generated names instead of file system paths.

</details>

### INST-12: Connect to the database, ASM instance and ASM storage

*20 minutes, Intermediate. Run as `oracle`.*

**Goal:** Use the right environment and tool for each target.

**You need:** INST-11 done

**Step 1: Database** (as `oracle`, OS and SQL*Plus)

```bash
. oraenv  (TESTDB)
sqlplus / as sysdba
```

**Step 2: ASM instance** (as `oracle`, OS and SQL*Plus)

```bash
. oraenv  (+ASM)
sqlplus / as sysasm
```

**Step 3: ASM storage** (as `oracle`, OS)

```bash
. oraenv  (+ASM)
asmcmd -p
```

**Knowledge check:** Tick the true statements.

<details><summary>Answer</summary>

True: 1 and 3. The ASM instance is +ASM by default.

</details>

### INST-13: DBCA templates and delete

*25 minutes, Intermediate. Run as `oracle`.*

**Goal:** Create a template and remove a test database.

**You need:** A disposable database

> **Warning:** Deleting a database removes its files. Practice database only.
**Step 1: Create a template** (as `oracle`, GUI)

```bash
./dbca
# Manage Templates, From an existing database (structure only)
```

> **Warning:** This step changes the system.
**Step 2: Delete a database** (as `oracle`, GUI or silent)

```bash
dbca -silent -deleteDatabase -sourceDB TESTDB2 -sysDBAUserName sys -sysDBAPassword <password>
```

> **Warning:** This step changes the system.
**Observe:** What is the difference between a template with and without data?

<details><summary>Answer</summary>

Structure only keeps the layout and parameters; with data also carries the data.

</details>

### INST-14: Installation troubleshooting clinic

*25 minutes, Advanced. Run as `oracle`.*

**Goal:** Choose the first action for install problems.

**You need:** The slides

**Troubleshooting:** Case 1: installer cannot open a window. First action?

<details><summary>Answer</summary>

Check DISPLAY and X11 forwarding, run as oracle, or switch to silent mode.

</details>

**Troubleshooting:** Case 2: prerequisite checks fail for packages. First action?

<details><summary>Answer</summary>

Install the preinstall RPM or the missing packages, log in again, Check Again.

</details>

**Troubleshooting:** Case 3: grid installer sees no ASM disks. First action?

<details><summary>Answer</summary>

Check ls -l /dev/oracleasm/disks ownership (oracle:oinstall) and the disk discovery string.

</details>

**Knowledge check:** Tick the best habit.

<details><summary>Answer</summary>

Read the installer log.

</details>

## Cheat sheet

| Task | Command |
|---|---|
| Preinstall | `yum -y install oracle-database-preinstall-19c` |
| Install home | `./runInstaller` |
| Silent home | `./runInstaller -silent -responseFile <rsp>` |
| Install grid | `./gridSetup.sh` |
| Create DB | `dbca` |
| Silent DB | `dbca -silent -createDatabase ...` |
| Disk groups | `asmca` |
| Label disk | `oracleasm createdisk NAME /dev/sdb1` |
| Inventory | `cat /etc/oraInst.loc` |
| Databases | `cat /etc/oratab` |
| Instances | `ps -ef \| grep smon` |
| Connect DB / ASM | `sqlplus / as sysdba \| sysasm; asmcmd -p` |
| Environment | `. oraenv` |

## Errors you may meet

| Error | First action |
|---|---|
| INS-32018 | Home outside Oracle base: confirm or move |
| INS-13001 | Environment does not meet minimum requirements: fix and retry |
| PRVF checks failed | Missing package or setting: use the preinstall RPM |
| CRS-4124 / CRS-4000 | Grid stack not started: check root.sh log |
| ORA-12162 / ORA-12547 | Wrong ORACLE_SID or home or listener binary: check environment |

## Check your understanding

**Knowledge check: tools**

1. Which tool installs the database home?
   <details><summary>Answer</summary>

   runInstaller

   </details>
2. Which tool installs the grid / ASM home?
   <details><summary>Answer</summary>

   gridSetup.sh

   </details>
3. Which tool creates databases?
   <details><summary>Answer</summary>

   dbca

   </details>
4. Which tool creates ASM disk groups?
   <details><summary>Answer</summary>

   asmca

   </details>
5. Which command labels ASMLib disks?
   <details><summary>Answer</summary>

   oracleasm createdisk

   </details>

**Knowledge check: environment**

1. How do you find the inventory location?
   <details><summary>Answer</summary>

   cat /etc/oraInst.loc

   </details>
2. How do you see databases registered on a server?
   <details><summary>Answer</summary>

   cat /etc/oratab

   </details>
3. How do you see running instances?
   <details><summary>Answer</summary>

   ps -ef | grep smon

   </details>
4. Connect to the ASM instance as which privilege?
   <details><summary>Answer</summary>

   sysasm

   </details>
5. A response file is what?
   <details><summary>Answer</summary>

   A text file you can edit

   </details>

### Key takeaways

- oraclelab1 = no ASM, oraclelab2 = ASM
- runInstaller for databases, gridSetup.sh for grid
- Preinstall RPM prepares the OS
- root.sh runs as root
- dbca creates databases; asmca creates disk groups
- Check inventory, oratab and smon

## References

**Oracle documentation**

- Database Installation Guide for Linux 19c
- Grid Infrastructure Installation and Upgrade Guide for Linux 19c
- Database Administrator's Guide: creating a database

**material**

- 

**Tools**

- VirtualBox, PuTTY, MobaXterm, WinSCP
- Oracle e-delivery
- My Oracle Support
