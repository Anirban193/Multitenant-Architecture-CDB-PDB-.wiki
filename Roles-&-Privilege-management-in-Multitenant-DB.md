# # Introduction
In Oracle Multitenant architecture (CDB/PDB model), role and privilege management is divided into two levels:

Container Database (CDB$ROOT)
Pluggable Database (PDB)
This separation ensures proper security isolation between containers while allowing centralized administration.

Multitenant architecture was introduced in Oracle Database 12c.

# # Types of Users in Multitenant

There are two types of users:

Common Users
Created in CDB$ROOT Prefix must be C## Exist in all PDBs Can have common privileges

Create common user (from root):
<img width="763" height="93" alt="image" src="https://github.com/user-attachments/assets/e2cb5be7-3783-41dd-98ad-2ee4dcb94da5" />

Grant privilege commonly:
<img width="677" height="92" alt="image" src="https://github.com/user-attachments/assets/c393a7e9-91ec-40f1-bf3b-909a5981ff29" />

Local Users
* * Created inside specific PDB
* * Exist only in that PDB
* * Do not require C## prefix
Switch to PDB:

<img width="462" height="85" alt="image" src="https://github.com/user-attachments/assets/acc42a57-bfd0-4e6d-ab35-cf659b398bfd" />

Create local user:
<img width="577" height="89" alt="image" src="https://github.com/user-attachments/assets/1c78f369-f555-452b-89ef-e80d4b846a8f" />

Grant privilege:
<img width="469" height="88" alt="image" src="https://github.com/user-attachments/assets/24d12950-c690-4f8f-8162-bf624a3923b9" />

# # Privileges in Multitenant Databases
Privileges are divided into:

System Privileges
Object Privileges
System Privileges
Allow users to perform administrative actions.

Examples:

CREATE TABLE
CREATE USER
ALTER SYSTEM
Grant system privilege:

<img width="456" height="133" alt="image" src="https://github.com/user-attachments/assets/e48e0023-f3cb-4447-9f60-c0fac91a336c" />

Grant commonly (from root):
<img width="559" height="94" alt="image" src="https://github.com/user-attachments/assets/67cec8da-aca5-4506-88fc-8f5fcb2b31c0" />

<img width="776" height="186" alt="image" src="https://github.com/user-attachments/assets/b6a39f08-8743-4a4b-bfd3-cdccc225b861" />

## ## Object Privileges
### ### Allow users to access specific objects.

Examples:

* * SELECT
* * INSERT
* * UPDATE
* * DELETE

Grant object privilege:










