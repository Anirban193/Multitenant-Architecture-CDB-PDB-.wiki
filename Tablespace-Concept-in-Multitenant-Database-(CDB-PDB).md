# Introduction
In Oracle Multitenant Architecture (CDB/PDB model), tablespaces are logical storage structures used to organize database objects within:

* 1. CDB$ROOT (Root Container)
* 1. PDB$SEED (Seed Database)
User-created PDBs
Each container maintains its own tablespaces, ensuring logical separation of metadata and user data while sharing the same Oracle instance.

Multitenant architecture was introduced in Oracle Database 12c.

# Tablespaces in CDB (Root Container)
The root container (CDB$ROOT) contains system-level tablespaces such as:

SYSTEM
SYSAUX
UNDO
TEMP
To check current container:
<img width="449" height="156" alt="image" src="https://github.com/user-attachments/assets/b4b651f6-269b-42ac-869a-1a42f78f585d" />
To switch to root:
<img width="524" height="123" alt="image" src="https://github.com/user-attachments/assets/9b8bffd0-4f15-4e8a-b339-c24622d2dc1f" />
To view tablespaces in root:
<img width="628" height="272" alt="image" src="https://github.com/user-attachments/assets/167fc9b5-d71a-47c8-b291-d3794e445655" />
To view tablespaces across all containers:
<img width="924" height="462" alt="image" src="https://github.com/user-attachments/assets/e77477d4-1f3e-47aa-a0ca-0a26abcff151" />

Tablespaces in PDB
Each PDB has its own independent tablespaces:

* SYSTEM
* SYSAUX
* UNDO (if local undo enabled)
* TEMP
* User-defined tablespaces
To switch to a PDB:

<img width="502" height="137" alt="image" src="https://github.com/user-attachments/assets/1ec25bb2-a085-4e7f-8616-cb39a959a1c8" />
To view tablespaces inside a PDB:
<img width="693" height="350" alt="image" src="https://github.com/user-attachments/assets/c7cb22ef-92a0-4aec-9723-3963b1999a63" />
To identify container ID:
<img width="362" height="226" alt="image" src="https://github.com/user-attachments/assets/d6856caf-845d-45e5-afb0-52cdc547c93a" />
# Creating Tablespace in Multitenant
Tablespace creation depends on the current container.
## Create Tablespace in Root

<img width="571" height="131" alt="image" src="https://github.com/user-attachments/assets/f6a9653f-76f6-4727-8e5a-25462d9e1246" />
<img width="1286" height="140" alt="image" src="https://github.com/user-attachments/assets/943cc0f2-559e-43b1-b685-92e7394e7349" />
This tablespace belongs only to CDB$ROOT.
## Create Tablespace in PDB
<img width="497" height="134" alt="image" src="https://github.com/user-attachments/assets/db4cfb0c-1d14-49c5-9a3e-d3e4e1dc0863" />
<img width="1312" height="117" alt="image" src="https://github.com/user-attachments/assets/9e57b3d0-3703-47ef-9422-4de23abfd9e8" />
This tablespace belongs only to that PDB.

# SYSTEM and SYSAUX Tablespaces
Every container (CDB and each PDB) has its own SYSTEM and SYSAUX tablespaces.

To check SYSTEM tablespace files:
<img width="931" height="426" alt="image" src="https://github.com/user-attachments/assets/7d0fd8fc-15df-4444-8499-786d2df964b7" />
To check SYSAUX:
<img width="860" height="210" alt="image" src="https://github.com/user-attachments/assets/6e55a5e2-b3b9-48b3-869a-8a8a474369c3" />

# UNDO Tablespace in Multitenant
Two undo modes exist:

Shared Undo (Older Model)
Single UNDO at CDB level.

To check undo tablespace:
<img width="921" height="218" alt="image" src="https://github.com/user-attachments/assets/edc97a1f-7e81-494f-8ae1-4c293cdd323e" />
## Local Undo (Recommended)
Each PDB has its own UNDO tablespace.

To verify undo mode:
<img width="455" height="116" alt="image" src="https://github.com/user-attachments/assets/c47ca365-b431-466d-bc9f-547fffd9fffc" />
To create undo tablespace inside PDB:
<img width="1180" height="121" alt="image" src="https://github.com/user-attachments/assets/db489b2a-953a-4e71-aca9-9f22788db8bb" />

# TEMP Tablespace in Multitenant
Each container can have separate TEMP tablespace.

To check temp tablespace:
<img width="942" height="156" alt="image" src="https://github.com/user-attachments/assets/9a8aab1c-2d10-4808-a943-9b1bdc80c322" />
To create temp tablespace in PDB:
<img width="932" height="246" alt="image" src="https://github.com/user-attachments/assets/1db9ddc5-3aaa-432e-bb90-78ddd2d88940" />
To set default temp tablespace:
<img width="1295" height="446" alt="image" src="https://github.com/user-attachments/assets/7702ade1-dc27-4de7-9a3e-5499b09e99bb" />

# Default Tablespace in PDB
To check default tablespace:
<img width="1240" height="299" alt="image" src="https://github.com/user-attachments/assets/408226a8-8f6e-4335-a8d5-388aa0ae4ba0" />
To set default tablespace for user:
<img width="529" height="136" alt="image" src="https://github.com/user-attachments/assets/f11cd2da-ca26-4e62-90f6-ac8fd104024b" />
<img width="408" height="170" alt="image" src="https://github.com/user-attachments/assets/3bd66de7-f29b-4bdd-91d2-108e8cf71e4d" />
<img width="1255" height="128" alt="image" src="https://github.com/user-attachments/assets/84a23e7d-6287-4a08-9df2-6267cc087fd5" />

Viewing Tablespace Usage in Multitenant
To check space usage in PDB:
<img width="1284" height="386" alt="image" src="https://github.com/user-attachments/assets/e22fa7f4-0c67-4d65-9a7e-213a5b269c0a" />
To check free space:
<img width="1288" height="379" alt="image" src="https://github.com/user-attachments/assets/b5068fe0-ab13-4ec8-9312-08fe4442ba8b" />
To check across all containers (from root):
<img width="582" height="494" alt="image" src="https://github.com/user-attachments/assets/72665aa5-689f-4d2c-b050-b778fda9a7df" />

# Dropping Tablespace in PDB

<img width="894" height="308" alt="image" src="https://github.com/user-attachments/assets/6d341e00-ad8d-4084-bfd1-33008e40d9ee" />













