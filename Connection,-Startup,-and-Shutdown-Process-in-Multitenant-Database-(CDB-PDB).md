# Introduction to Multitenant Architecture

Oracle introduced the Multitenant Architecture in Oracle 12c to simplify database consolidation and management.

* In this architecture:
* A Container Database (CDB) contains:
* Root container (CDB$ROOT)
* Seed database (PDB$SEED)
* One or more Pluggable Databases (PDBs)

Multitenant architecture improves:

# Resource utilization
# Manageability
# Consolidation
# Fast provisioning

# Container Database (CDB)

What is CDB?
A Container Database (CDB) is the main database that contains:

* System metadata
* Oracle background processes
* Shared memory structures (SGA)
* Data dictionary at root level
* All PDBs
## The CDB acts as the primary database instance.

## CDB$ROOT
CDB$ROOT is the root container of the CDB.
It stores:

# Oracle system metadata
# Common users
# Shared data dictionary information
# System-level configurations

DBA operations such as patching, user creation (common users), and parameter changes are usually performed at the root level.

# Pluggable Database (PDB)
## What is PDB?
A Pluggable Database (PDB) is a portable database that contains:

* User data
* Application objects
* Local users
* Local tablespaces
Each PDB behaves like a separate database but shares:

* Memory (SGA)
* Background processes
* Oracle binaries
PDBs reduce resource usage compared to multiple standalone databases.

## PDB$SEED
PDB$SEED is a template database.

It is:

* Read-only
* Used to create new PDBs
* Automatically created during CDB creation

It cannot be modified directly.

# Connection Process in Multitenant Database
## Connecting to CDB
When connecting to the CDB:

* 1. User connects to CDB$ROOT container.
* 1. Common users (like SYS, SYSTEM) exist here.
* 1. System-level administration is performed here.
Connection can be:

* Local (OS authentication)
* Remote (using service name)
After connecting, DBA can check current container using:
<img width="407" height="161" alt="image" src="https://github.com/user-attachments/assets/5ad77295-50a3-4bf6-adb0-1bfaee5e6cf8" />
## Connecting to PDB
To connect to a specific PDB:

* Either use ALTER SESSION to switch container
* Or connect directly using PDB service name
* Each PDB has its own service.
Example conceptually:

* CDB service → connects to root
* PDB service → connects directly to specific PDB
To switch container:
<img width="875" height="148" alt="image" src="https://github.com/user-attachments/assets/a6cf345b-7d62-45fa-a7b8-267c28fbc3b2" />
<img width="542" height="142" alt="image" src="https://github.com/user-attachments/assets/1d52725d-138c-4257-8a73-d8b02b3f99f8" />
Check container ID:
<img width="704" height="197" alt="image" src="https://github.com/user-attachments/assets/574c5a0e-477b-41ec-989f-76a24a528f23" />

## Common Users vs Local Users
In Multitenant architecture:

## Common Users
* Created in CDB$ROOT
* Prefix: C##
* Available in all PDBs
## Local Users
* 1. Created inside specific PDB
* 1. Visible only within that PDB
This separation enhances security and isolation.

Startup Process in Multitenant Database

# CDB Startup Process

## When a CDB starts:
## Instance starts (SGA allocated, background processes started)
## Control files are opened
## Datafiles of root container are opened
## CDB$ROOT is opened
## Startup modes:
* NOMOUNT
* MOUNT
* OPEN
Command:
<img width="959" height="395" alt="image" src="https://github.com/user-attachments/assets/290f31fc-d12f-4610-95f6-ff63dfb2e251" />
This starts:
* CDB$ROOT
* PDB$SEED (in read-only mode)
* But PDBs may not automatically open
<img width="841" height="193" alt="image" src="https://github.com/user-attachments/assets/9d5711bf-811b-4da2-b015-073c6b720f23" />

## PDB Startup Behavior
After CDB startup:

* PDBs may remain in MOUNTED state.
* They must be opened manually unless saved state is enabled.
Check PDB status:
<img width="1080" height="173" alt="image" src="https://github.com/user-attachments/assets/a4e9c42e-8511-4420-a558-eec384a0016f" />
To open all PDBs:
<img width="548" height="147" alt="image" src="https://github.com/user-attachments/assets/abaafa5c-3360-4178-9173-b6f02a617691" />

* Saving PDB Open State
To ensure PDB automatically opens after restart:
<img width="600" height="128" alt="image" src="https://github.com/user-attachments/assets/01ca31e1-6b22-43b5-a45c-2f6a0e099882" />

# Shutdown Process in Multitenant Database
## Shutdown of CDB
When shutting down CDB:

* All PDBs are closed automatically.
* Instance stops.
* SGA is released.
* Background processes terminate.
Command:
<img width="385" height="132" alt="image" src="https://github.com/user-attachments/assets/337baf92-2a17-4a44-97ce-a9833f851e16" />

Shutdown modes:

* NORMAL
* IMMEDIATE
* TRANSACTIONAL
* ABORT

## Closing Individual PDB
Instead of shutting down entire CDB, DBA can close specific PDB:
<img width="538" height="130" alt="image" src="https://github.com/user-attachments/assets/5c8f6154-3a5e-4d7e-9e2c-62e71e9e98e7" />
This allows maintenance on one PDB without affecting others.

## Restricting PDB Access
PDB can be opened in restricted mode:
<img width="843" height="270" alt="image" src="https://github.com/user-attachments/assets/b3f154ae-658a-445b-887d-5ca377f2910f" />










