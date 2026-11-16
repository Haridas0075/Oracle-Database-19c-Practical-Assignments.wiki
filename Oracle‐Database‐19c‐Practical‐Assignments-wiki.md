Welcome to the Oracle-Database-19c-Practical-Assignments wiki!

1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'..

<img width="518" height="158" alt="image" src="https://github.com/user-attachments/assets/02d518e6-3619-4730-ae2f-ffc4d0535802" />

2. Create a password file with the sys password set to oracle1.

<img width="326" height="95" alt="image" src="https://github.com/user-attachments/assets/943a2c02-a207-4abd-b834-f2bc4b52119a" />

3. Create a parameter file in a different location /u01 & start the DB to bring it up and running.


<img width="610" height="417" alt="image" src="https://github.com/user-attachments/assets/9dafd599-88de-4df5-ade3-32ac832c36f6" />

4.How to check all parameters associated with database?

<img width="1002" height="280" alt="image" src="https://github.com/user-attachments/assets/509015c4-9ab2-45a3-81c6-efd441e1f6c7" />

5.How to change specific parameters with Scope=both/spfile/memory?

<img width="1086" height="490" alt="image" src="https://github.com/user-attachments/assets/24a71894-1e9c-449f-90bb-ee4bad2e88fa" />

6.How to check which parameter files required DB bounce for the changes to get reflected?

<img width="436" height="316" alt="image" src="https://github.com/user-attachments/assets/776ad27c-dd8f-4131-99e8-d8d34da447de" />

7. How to check total/active/inactive session?

<img width="993" height="210" alt="image" src="https://github.com/user-attachments/assets/967af9d5-a27e-4524-b11c-abe6331c713e" />

8. How to increase process parameters?

<img width="1020" height="394" alt="image" src="https://github.com/user-attachments/assets/3c920cf7-ede1-4e51-ba7f-c3593877b78d" />

9.How to set recovery file destination to '/u01/app/oracle/FRA'

<img width="1123" height="651" alt="image" src="https://github.com/user-attachments/assets/d4020ace-eb5d-4243-bbe5-bfe58ce47e7f" />

10. How to set recovery file destination Size to 8900MB.

<img width="595" height="260" alt="image" src="https://github.com/user-attachments/assets/f2c81049-dff4-46f8-b989-00e9c2ab68bc" />

11.How to enable archivelog?

sqlplus / as sysdba

ARCHIVE LOG LIST;

SHUTDOWN IMMEDIATE;

STARTUP MOUNT;

ALTER DATABASE ARCHIVELOG;

ALTER DATABASE OPEN;

ARCHIVE LOG LIST;

12.How to Check size of archive generation per day ?

<img width="561" height="180" alt="image" src="https://github.com/user-attachments/assets/95cc683a-304d-4c55-9b42-0743028c527f" />

13.How to check FRA Usage?

SHOW PARAMETER DB_RECOVERY_FILE_DEST_SIZE;

14.How to resize relogfile (say from 50MB to 100MB)






