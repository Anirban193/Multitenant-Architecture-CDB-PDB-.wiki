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

<img width="573" height="128" alt="image" src="https://github.com/user-attachments/assets/1ea999a1-d7cc-4430-8d8a-bc4ad3391566" />

Revoke privilege:

<img width="618" height="135" alt="image" src="https://github.com/user-attachments/assets/7120d704-30a3-420c-b5a0-ca6479242116" />

# Roles in Multitenant Database
Roles are collections of privileges.

There are two types:

## Common Roles

Local Roles
Common Roles
Created in CDB$ROOT
Available in all PDBs
Must use CONTAINER=ALL
Create common role:

<img width="498" height="168" alt="image" src="https://github.com/user-attachments/assets/0ddcbdd7-b1de-43c6-9992-b638605e2af3" />

Grant privilege to role:

<img width="614" height="145" alt="image" src="https://github.com/user-attachments/assets/7e5df05d-8b41-489d-b472-9620d8a4f14e" />

Grant role to user:

<img width="598" height="134" alt="image" src="https://github.com/user-attachments/assets/0a71c49c-8710-4e53-aeba-44b1ba0303b9" />

## Local Roles

* Created inside PDB
* Available only in that PDB

Switch to PDB:

<img width="444" height="124" alt="image" src="https://github.com/user-attachments/assets/b7f88138-f56b-48c9-813a-67445dcb772d" />
Create local role:
<img width="370" height="137" alt="image" src="https://github.com/user-attachments/assets/373c2759-baf5-4a1a-82f1-d8c72eff1356" />
Grant privilege to role:

<img width="427" height="133" alt="image" src="https://github.com/user-attachments/assets/fa90a89d-b1fd-4687-b22d-8d52ca8fb362" />

Grant role to user:
<img width="381" height="127" alt="image" src="https://github.com/user-attachments/assets/02869e63-3d5d-465b-b574-f8f03be64732" />

# Container Clause in Privilege Management
The CONTAINER clause controls scope of privileges.

Options:

* CONTAINER=ALL → Applies to all containers
* CONTAINER=CURRENT → Applies only to current container
Example:
<img width="682" height="131" alt="image" src="https://github.com/user-attachments/assets/8e6ac943-ea11-4360-a1da-c1e19c4c1608" />

# Viewing Roles and Privileges
## Check User Privileges

<img width="699" height="264" alt="image" src="https://github.com/user-attachments/assets/e7b780e9-def5-4387-8d35-1676fc50c8c9" />
<img width="1320" height="224" alt="image" src="https://github.com/user-attachments/assets/4ee431e0-42fd-4a6a-ada8-497d41812814" />

Check Roles Granted
<img width="1318" height="236" alt="image" src="https://github.com/user-attachments/assets/a204929e-7219-4897-a29b-78653dba11f0" />
<img width="474" height="41" alt="image" src="https://github.com/user-attachments/assets/cd627656-839a-4ac3-8800-eda6dff27161" />
<img width="275" height="467" alt="image" src="https://github.com/user-attachments/assets/0690414c-d954-4572-8eb2-819a227b1984" />
COMMON column:

* YES → Common user
* NO → Local user

# Revoking Roles and Privileges
## Revoke system privilege:

<img width="460" height="126" alt="image" src="https://github.com/user-attachments/assets/454e4ee7-6184-43e5-a6d6-0a37d5471b98" />
Revoke role:
<img width="426" height="116" alt="image" src="https://github.com/user-attachments/assets/af5b2d42-e6ba-49b9-8a51-b200ba8d9a79" />
Revoke common privilege:
<img width="496" height="112" alt="image" src="https://github.com/user-attachments/assets/0b0f1456-376c-4659-9eb8-b68c78eccb13" />
<img width="520" height="121" alt="image" src="https://github.com/user-attachments/assets/a93a3008-250e-4c03-9bb7-2bde379c3952" />

# Granting DBA Privileges in Multitenant
Grant DBA role locally (inside PDB):

<img width="457" height="142" alt="image" src="https://github.com/user-attachments/assets/9017a312-4a80-4e74-8a75-66398d78cbcd" />
<img width="331" height="131" alt="image" src="https://github.com/user-attachments/assets/feb77dd5-2686-42a2-9162-9f1de4448735" />

Grant common DBA:

<img width="496" height="139" alt="image" src="https://github.com/user-attachments/assets/b713a278-88bf-44a3-ba61-8434b170b791" />
<img width="509" height="139" alt="image" src="https://github.com/user-attachments/assets/c60ee56a-7d69-4865-858c-68a407a65338" />
Note: Common DBA has privileges across all PDBs.

# Switching Containers During Role Management

<img width="468" height="161" alt="image" src="https://github.com/user-attachments/assets/10a8c0ed-e90c-4d6c-ab0f-30ceb7606ec2" />
Switch container:
<img width="517" height="130" alt="image" src="https://github.com/user-attachments/assets/9aaa0926-941a-4e2a-9fa4-edc3cd219d72" />
Role and privilege operations depend on the active container.












