# Introduction to Lockdown Profile
In Oracle Multitenant Architecture (CDB/PDB), security and control over Pluggable Databases (PDBs) is extremely important.

A Lockdown Profile is a security mechanism introduced in Oracle 12c (especially enhanced in 12.2 and later versions like 19c) that allows administrators to restrict certain operations within a PDB.

It is mainly used in:

* Cloud environments
* Database-as-a-Service (DBaaS)
* Multi-tenant hosting environments

Lockdown Profiles help control what a PDB can or cannot do inside a shared Container Database (CDB).

# Creating a Lockdown Profile
A Lockdown Profile must be created in the CDB$ROOT container by a common user (typically SYS).

First, switch to root container:
<img width="891" height="305" alt="image" src="https://github.com/user-attachments/assets/75dd44d7-0e2b-41a4-a8fa-e8a28aae74e6" />

## Create Lockdown Profile
<img width="611" height="157" alt="image" src="https://github.com/user-attachments/assets/8b440102-f9c4-4905-9bd2-9e5ac63c1627" />
This creates an empty lockdown profile named secure_profile.

# Adding Restrictions to Lockdown Profile
After creating the profile, restrictions must be defined.
## Restricting SQL Statements
To disable specific statements such as ALTER SYSTEM:
<img width="1102" height="154" alt="image" src="https://github.com/user-attachments/assets/3267b420-8e36-4aa2-938e-aa5f7419dfe4" />
To disable multiple statements:
<img width="1267" height="139" alt="image" src="https://github.com/user-attachments/assets/b5b592a3-861f-4784-8463-6fb34db9816f" />

## Restricting Features
To disable external procedures:
<img width="1064" height="129" alt="image" src="https://github.com/user-attachments/assets/035de505-6e13-4c95-af6c-14dba725565b" />
To disable Java usage:
<img width="881" height="82" alt="image" src="https://github.com/user-attachments/assets/d5e1a691-0fc0-443a-b315-5dc40f99e12e" />

# Viewing Lockdown Profiles
To check existing lockdown profiles:

<img width="1056" height="381" alt="image" src="https://github.com/user-attachments/assets/d6b7bafa-17d7-42c4-abea-d38ec1bd3613" />
# Applying Lockdown Profile to a PDB
After defining restrictions, apply the profile to a specific PDB.

Switch to the target PDB:
<img width="524" height="144" alt="image" src="https://github.com/user-attachments/assets/702db4bd-605d-45da-a228-5ea0e2983805" />
Apply the lockdown profile:
<img width="657" height="125" alt="image" src="https://github.com/user-attachments/assets/0b1be358-7e63-4cfc-9443-14addd11b1a9" />
This activates the lockdown profile for that PDB.

# Removing or Modifying Restrictions

To remove a restriction:
<img width="562" height="134" alt="image" src="https://github.com/user-attachments/assets/10dd5e7a-26f1-45a9-a1e6-d408435d0a9f" />
<img width="1057" height="138" alt="image" src="https://github.com/user-attachments/assets/fac831d0-8c6c-4f7b-98c4-30755751d0f5" />

# To drop a lockdown profile:

First ensure it is not applied to any PDB, then:
<img width="568" height="135" alt="image" src="https://github.com/user-attachments/assets/d6b6f0ed-f87c-4f8c-aabe-0b21c4f90e8a" />

# Verifying Lockdown Profile is Active
To check if profile is active in a PDB:
<img width="990" height="237" alt="image" src="https://github.com/user-attachments/assets/246052b7-4b8f-42ee-8ee3-5facc6ef56df" />
<img width="1041" height="373" alt="image" src="https://github.com/user-attachments/assets/ac64fac1-9397-4c72-b1fc-eb7523336136" />
<img width="1054" height="253" alt="image" src="https://github.com/user-attachments/assets/d1e4eb34-1a71-421b-87e0-a17c6b632a6d" />













