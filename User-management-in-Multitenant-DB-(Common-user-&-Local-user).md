# Introduction

### In Oracle Multitenant architecture (CDB/PDB model), user management is divided into two categories:

### Common Users
### Local Users
### This model ensures centralized control at the Container Database (CDB) level and isolation at the Pluggable Database (PDB) level.

### Multitenant architecture was introduced in Oracle Database 12c.

# Understanding Containers

### A Multitenant database consists of:

### CDB$ROOT (Root container)
### PDB$SEED (Template database)
### One or more user-created PDBs
### User creation depends on the container in which the session is currently connected.

### Check current container:
<img width="518" height="184" alt="image" src="https://github.com/user-attachments/assets/d0c0d3d4-be88-4dff-b56c-d9184bb306f9" />

### Switch container:
<img width="889" height="309" alt="image" src="https://github.com/user-attachments/assets/77821aa2-b3a7-4463-8b0a-8805334d9188" />
OR
<img width="612" height="156" alt="image" src="https://github.com/user-attachments/assets/dc3a172a-17ce-4aee-8e9e-6d039c25208d" />

# Common Users

## What is a Common User?

### A Common User:

Is created in CDB$ROOT
Exists in all PDBs
Has prefix C## (mandatory)
Can have common privileges across containers
Common users are typically administrative users.

## Creating a Common User
Must be created in root container.

<img width="905" height="150" alt="image" src="https://github.com/user-attachments/assets/efe0a081-4173-4554-8129-12579a1fb379" />

Key points:

C## prefix is mandatory.
CONTAINER=ALL makes the user available in all PDBs.

# Granting Privileges to Common User
Grant common privilege:
<img width="813" height="178" alt="image" src="https://github.com/user-attachments/assets/e03d887d-626e-47e1-b162-80f1701169eb" />

Grant DBA role across all containers:
<img width="670" height="166" alt="image" src="https://github.com/user-attachments/assets/9847ec7d-9036-4d91-a0b6-c364885d6d14" />

### Grant only in root:
<img width="823" height="140" alt="image" src="https://github.com/user-attachments/assets/2090ee7c-8781-43d4-8d43-31e26fc2f5de" />

Viewing Common Users
<img width="392" height="476" alt="image" src="https://github.com/user-attachments/assets/3ed1b047-fd83-47bc-9b64-f2724ee0894b" />
<img width="405" height="499" alt="image" src="https://github.com/user-attachments/assets/cd9a9d13-b020-430e-b665-6bed9530cffd" />

COMMON column:

YES → Common user
NO → Local user

# Local Users

## What is a Local User?
### A Local User:

### Is created inside a specific PDB
### Exists only in that PDB
### Does not require C## prefix
### Cannot access other PDBs
### Local users are typically application users.

### Creating a Local User
### Switch to PDB:

<img width="520" height="137" alt="image" src="https://github.com/user-attachments/assets/ac4cb480-bb16-4a07-8c61-e0e13000a450" />
Create user:
<img width="959" height="512" alt="image" src="https://github.com/user-attachments/assets/b730a12d-117b-4592-ac78-8bd500d78ee4" />
<img width="677" height="136" alt="image" src="https://github.com/user-attachments/assets/fa496b96-d729-43a1-b7e9-0caaa4396209" />

### Grant privilege:
<img width="556" height="127" alt="image" src="https://github.com/user-attachments/assets/1fbed35d-2a63-4713-bea1-ca5483d7a632" />

### Assign default tablespace:
<img width="1304" height="122" alt="image" src="https://github.com/user-attachments/assets/31adc0b0-3caf-4ecd-9928-3bfc1d1c60fd" />

## Viewing Local Users
### Inside PDB:
<img width="378" height="499" alt="image" src="https://github.com/user-attachments/assets/e45b5fda-055a-4b4c-8be0-0d1479b373e4" />
<img width="243" height="539" alt="image" src="https://github.com/user-attachments/assets/1d2c01b9-f669-4a2b-8baa-91d53369a28b" />

### From root (view all users):
<img width="530" height="407" alt="image" src="https://github.com/user-attachments/assets/e1cb2ff8-f457-4203-8818-6279c2d5daa7" />
<img width="426" height="544" alt="image" src="https://github.com/user-attachments/assets/63db1dfb-0dd0-49db-aceb-dd1c0745f342" />
# 







