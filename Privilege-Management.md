# Privilege management has been classified into 2 sub divisions. They are:
1) Grants
2) Roles 

# Grants
1) Common grants
2) Local grants

<img width="642" height="145" alt="image" src="https://github.com/user-attachments/assets/aacf0362-ffb7-42aa-b9a3-02ea7722a3c1" />

# show user in PDB01

'ALTER PLUGGABLE DATABASE PDB01 OPEN;'

# show number of user in pdb01

'SELECT username FROM dba_users;'

'CREATE USER USERTEST IDENTIFIED BY USERTEST;'

# go back to cdb#root

'ALTER SESSION SET CONTAINER = CDB$ROOT;'

# common user create in CDB$ROOT

'CREATE USER C##USERTEST IDENTIFIED BY usertest;'

'grant create session to c##USERTEST;'

CDB level grant:

'select GRANTEE,PRIVILEGE from cdb_sys_privs where GRANTEE like 'C##USERTEST';'

<img width="1344" height="175" alt="image" src="https://github.com/user-attachments/assets/3faaecd8-87d2-463a-8b52-204c55dd425b" />

# Common grants will be only applicable for particular user present in both CDB & PDB as well.



