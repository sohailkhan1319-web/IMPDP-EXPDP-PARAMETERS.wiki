                                                         Welcome to the IMPDP-EXPDP-PARAMETERS (sohail_again)


                                         FIRST WE HAVE TO CREATE PHYSICAL DIRECTORY TO STORE DUMP FILE OF BACKUP


[root@localhost u03]# mkdir expdp
[root@localhost u03]# cd expdp
[root@localhost expdp]# pwd
/u03/expdp



                                                         CREATE LOGICAL DIRECTORY FOR EXPDP

SQL> create directory cup as '/u03/expdp';

Directory created.



                                            GIVE PRIVILEDGE READ, WRITE ON LOGICAL DIRECTORY TO SYSTEM

SQL> grant read,write on directory cup to system;

Grant succeeded.

                                        CREATE A TABLE IN POCO USER (TABLE ALREADY EXISTS, SO IT WAS RENAMED)

SQL> conn poco/poco
Connected.
SQL> select * from tab;

TNAME																 TABTYPE	CLUSTERID
-------------------------------------------------------------------------------------------------------------------------------- ------------- ----------
T1																 TABLE
T2			

SQL> select * from t1; 

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000


SQL> rename t1 to drum;

Table renamed.

SQL> select * from drum;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000


                                                                NOW TAKE BACKUP/EXPORT (SCHEMA)

[oracle@localhost ~]$ expdp system/system directory=cup dumpfile=orcl_schema.dmp logfile=orcl_schema.log schemas=poco;


                                     NOW CHECK WHETHER THE BACKUP FILES HAVE BEEN GENERATED IN THE GIVEN LOCATION OR NOT

[root@localhost u03]# cd /u03/expdp/
[root@localhost expdp]# ll
total 356
-rw-r-----. 1 oracle oinstall 360448 May 22 20:44 orcl_schema.dmp
-rw-r--r--. 1 oracle oinstall   1381 May 22 20:44 orcl_schema.log



                                                        COPY THE BACKUP FILES TO THE SHARED FOLDER

[root@localhost expdp_bkp]# cp orcl_schema.dmp /media/sf_Shared_Folder/expdp/
[root@localhost expdp_bkp]# cd /media/sf_Shared_Folder/expdp/
[root@localhost expdp]# ll
total 7656
-rwxrwx---. 1 root vboxsf  364544 May 21 21:43 orcl_schema.dmp
-rwxrwx---. 1 root vboxsf 7475200 May 20 20:49 orcl_tablespace.dmp


                                                  NOW TAKE A BACKUP OF THE TABLE FROM THE POCO bcz table in poco

[oracle@localhost ~]$ expdp poco/poco directory=cup dumpfile=orcl_table.dmp logfile=orcl_table.log tables=drum;


                                                            NOW TAKE A BACKUP OF THE TABLESPACE


[oracle@localhost ~]$ expdp system/oracle directory=cup dumpfile=orcl_tablespace.dmp logfile=orcl_tablespace.log tablespaces=accenture;




                                                     COPY THE BACKUP FILES TO THE SHARED FOLDER


[root@localhost expdp]# cd /u03/expdp/
[root@localhost expdp]# cp orcl_schema.dmp orcl_table.dmp orcl_tablespace.dmp /media/sf_Shared_Folder/expdp/
[root@localhost expdp]# cd /media/sf_Shared_Folder/expdp
[root@localhost expdp]# ll
total 704
-rwxrwx---. 1 root vboxsf 360448 May 22 21:01 orcl_schema.dmp
-rwxrwx---. 1 root vboxsf 180224 May 22 21:01 orcl_table.dmp
-rwxrwx---. 1 root vboxsf 180224 May 22 21:01 orcl_tablespace.dmp


                                                        NOW OPEN NEW MACHINE TO IMPORT DATA


                                          FIRST WE HAVE TO CREATE PHYSICAL DIRECTORY TO STORE DUMP FILE OF BACKUP

[root@localhost u02]# mkdir expdp_bkp
[root@localhost u02]# cd expdp
[root@localhost expdp_bkp]# pwd
/u02/expdp_bkp


                                                         CREATE LOGICAL DIRECTORY FOR EXPDP

SQL> create directory cup as '/u02/expdp_bkp';

Directory created.

                                             
                                               CREATE POCO USER ON NEW MACHINE TO IMPORT POCO SCHEMA

SQL> create user poco identified by poco;

User created.

SQL> alter user poco quota 1G on users;

User altered.

SQL> grant create session , create table to poco;

Grant succeeded.

SQL> GRANT IMP_FULL_DATABASE TO poco;

Grant succeeded.

SQL> grant read,write on directory cup to poco;

Grant succeeded.

                                                 COPY THE BACKUP FILES TO ROOT DIRECTORY FROM SHARED FOLDER

[root@localhost /]# cd /media/sf_Shared_Folder/expdp/
[root@localhost expdp]# ll
total 704
-rwxrwx---. 1 root vboxsf 360448 May 22 21:01 orcl_schema.dmp
-rwxrwx---. 1 root vboxsf 180224 May 22 21:01 orcl_table.dmp
-rwxrwx---. 1 root vboxsf 180224 May 22 21:01 orcl_tablespace.dmp
[root@localhost expdp]# cp orcl_schema.dmp orcl_table.dmp orcl_tablespace.dmp /u02/expdp_bkp
[root@localhost expdp]# chown -R oracle:oinstall /u02
[root@localhost expdp]# chmod -R 775 /u02
[root@localhost expdp]# cd /u02/expdp_bkp/
[root@localhost expdp_bkp]# ll

-rwxrwxr-x. 1 oracle oinstall 360448 May 24 18:03 orcl_schema.dmp
-rwxrwxr-x. 1 oracle oinstall 180224 May 24 18:03 orcl_table.dmp
-rwxrwxr-x. 1 oracle oinstall 180224 May 24 18:03 orcl_tablespace.dmp



                                                                NOW START IMPORTING BACKUP

[oracle@localhost ~]$ impdp poco/poco directory=cup dumpfile=orcl_schema.dmp logfile=orcl_schema.log sqlfile=orcl_ddl.log schemas=poco;

Import: Release 19.0.0.0.0 - Production on Sun May 24 18:15:02 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Master table "POCO"."SYS_SQL_FILE_SCHEMA_01" successfully loaded/unloaded
Starting "POCO"."SYS_SQL_FILE_SCHEMA_01":  poco/******** directory=cup dumpfile=orcl_schema.dmp logfile=orcl_schema.log sqlfile=orcl_ddl.log schemas=poco 
Processing object type SCHEMA_EXPORT/USER
Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/TABLESPACE_QUOTA
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Job "POCO"."SYS_SQL_FILE_SCHEMA_01" successfully completed at Sun May 24 18:15:09 2026 elapsed 0 00:00:04

[oracle@localhost ~]$ conn poco/poco
bash: conn: command not found...
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun May 24 18:15:28 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> conn poco/poco
Connected.
SQL> select * from tab;

no rows selected

                                                  NOW START IMPORTING WITHOUT SQL FILE TO ACTUALL IMPORTING

[oracle@localhost ~]$ impdp poco/poco directory=cup dumpfile=orcl_schema.dmp logfile=orcl_schema.log schemas=poco;

Import: Release 19.0.0.0.0 - Production on Sun May 24 18:16:36 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Master table "POCO"."SYS_IMPORT_SCHEMA_01" successfully loaded/unloaded
Starting "POCO"."SYS_IMPORT_SCHEMA_01":  poco/******** directory=cup dumpfile=orcl_schema.dmp logfile=orcl_schema.log schemas=poco 
Processing object type SCHEMA_EXPORT/USER
ORA-31684: Object type USER:"POCO" already exists

Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/TABLESPACE_QUOTA
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
. . imported "POCO"."DRUM"                               6.039 KB       4 rows
. . imported "POCO"."T2"                                     0 KB       0 rows
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Job "POCO"."SYS_IMPORT_SCHEMA_01" completed with 1 error(s) at Sun May 24 18:17:18 2026 elapsed 0 00:00:41


                                                     NOW CHECK ALL THE DATA IMPORTED CORRECTLY OR NOT

[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun May 24 18:17:31 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> conn poco/poco
Connected.
SQL> select * from tab;

TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
DRUM
TABLE

T2
TABLE


SQL> select * from drum;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000


                                      TABLE IMPORT ON A DATABASE WHERE THE TABLE(DRUM) ALREADY EXISTS FROM A PREVIOUS SCHEMA IMPORT


                                               WILL DELETE ONLY THE DATA FROM THE TABLE (KEEP TABLE STRUCTURE)

SQL> select * from drum;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000

SQL> show user
\USER is "POCO"
SQL>     
SQL> select * FROM tab;

TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
DRUM
TABLE

T2
TABLE


SQL> truncate table drum;

Table truncated.

SQL> select * from drum;

no rows selected

SQL> commit;

Commit complete.

                                                      USING TABLE_EXISTS_ACTION PARAMETER TO IMPORT TABLE

SQL> !
[oracle@localhost ~]$ impdp poco/poco directory=cup dumpfile=orcl_schema.dmp logfile=orcl_table.log tables=drum table_exists_action=append;

Import: Release 19.0.0.0.0 - Production on Sat May 30 20:56:50 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Master table "POCO"."SYS_IMPORT_TABLE_01" successfully loaded/unloaded
Starting "POCO"."SYS_IMPORT_TABLE_01":  poco/******** directory=cup dumpfile=orcl_schema.dmp logfile=orcl_table.log tables=drum table_exists_action=append 
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Table "POCO"."DRUM" exists. Data will be appended to existing table but all dependent metadata will be skipped due to table_exists_action of append
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
. . imported "POCO"."DRUM"                               6.039 KB       4 rows
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Job "POCO"."SYS_IMPORT_TABLE_01" successfully completed at Sat May 30 20:57:10 2026 elapsed 0 00:00:15


                                                     CHECK WHETHER THE TABLE HAS DATA AFTER IMPORT OR NOT

[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sat May 30 20:58:31 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> conn poco/poco
Connected.
SQL> select * from drum;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000


                                                      UPDATED SALARY IN TABLE TO CHECK REPLACE PARAMETER

SQL> select * from drum;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000

SQL> update drum set sal=2000;

4 rows updated.

SQL> select * from drum;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 sam			      2000
	 2 gun			      2000
	 3 man			      2000
	 4 women		      2000

SQL> commit;

Commit complete.

                                                         USING TABLE_EXISTS_ACTION PARAMETER TO IMPORT TABLE

SQL> !
[oracle@localhost ~]$ impdp poco/poco directory=cup dumpfile=orcl_schema.dmp logfile=orcl_truncate.log tables=drum table_exists_action=replace;

Import: Release 19.0.0.0.0 - Production on Sat May 30 21:06:10 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Master table "POCO"."SYS_IMPORT_TABLE_01" successfully loaded/unloaded
Starting "POCO"."SYS_IMPORT_TABLE_01":  poco/******** directory=cup dumpfile=orcl_schema.dmp logfile=orcl_truncate.log tables=drum table_exists_action=replace 
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
. . imported "POCO"."DRUM"                               6.039 KB       4 rows
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Job "POCO"."SYS_IMPORT_TABLE_01" successfully completed at Sat May 30 21:06:52 2026 elapsed 0 00:00:39

                                                        
                                                           CHECK WHETHER THE TABLE HAS DATA AFTER IMPORT OR NOT


SQL> conn poco/poco
Connected.
SQL> select * from drum
  2  ;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000


                                               UPDATED SALARY AND NAME IN TABLE TO CHECK APPEND PARAMETER


SQL> conn poco/poco
Connected.
SQL> select * from drum
  2  ;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000

SQL> update set sal=2000;
update set sal=2000
       *
ERROR at line 1:
ORA-00903: invalid table name


SQL> update drum set sal=2000;

4 rows updated.

SQL> update drum set name='AYUB';

4 rows updated.

SQL> commit;

Commit complete.

SQL> select * from drum;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 AYUB 		      2000
	 2 AYUB 		      2000
	 3 AYUB 		      2000
	 4 AYUB 		      2000

                                                    USING TABLE_EXISTS_ACTION PARAMETER TO IMPORT TABLE

SQL> !
[oracle@localhost ~]$ impdp poco/poco directory=cup dumpfile=orcl_schema.dmp logfile=orcl_updatetable.log tables=drum table_exists_action=append;

Import: Release 19.0.0.0.0 - Production on Sat May 30 21:14:56 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Master table "POCO"."SYS_IMPORT_TABLE_01" successfully loaded/unloaded
Starting "POCO"."SYS_IMPORT_TABLE_01":  poco/******** directory=cup dumpfile=orcl_schema.dmp logfile=orcl_updatetable.log tables=drum table_exists_action=append 
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Table "POCO"."DRUM" exists. Data will be appended to existing table but all dependent metadata will be skipped due to table_exists_action of append
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
. . imported "POCO"."DRUM"                               6.039 KB       4 rows
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Job "POCO"."SYS_IMPORT_TABLE_01" successfully completed at Sat May 30 21:15:09 2026 elapsed 0 00:00:11

                                             CHECK WHETHER THE TABLE HAS OLD AND UPDATED DATA AFTER IMPORT OR NOT

SQL> conn poco/poco
Connected.
SQL> select * from drum;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 AYUB 		      2000
	 2 AYUB 		      2000
	 3 AYUB 		      2000
	 4 AYUB 		      2000
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000

                                              IF WE USE SKIP PARAMETER THEN THERE WILL BE NO CHANGES IN TABLE

SQL> !
[oracle@localhost ~]$ impdp poco/poco directory=cup dumpfile=orcl_schema.dmp logfile=orcl_skiptable.log tables=drum table_exists_action=skip;

Import: Release 19.0.0.0.0 - Production on Sat May 30 21:19:39 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Master table "POCO"."SYS_IMPORT_TABLE_01" successfully loaded/unloaded
Starting "POCO"."SYS_IMPORT_TABLE_01":  poco/******** directory=cup dumpfile=orcl_schema.dmp logfile=orcl_skiptable.log tables=drum table_exists_action=skip 
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Table "POCO"."DRUM" exists. All dependent metadata and data will be skipped due to table_exists_action of skip
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Job "POCO"."SYS_IMPORT_TABLE_01" successfully completed at Sat May 30 21:19:48 2026 elapsed 0 00:00:07


                                         CHECK WHAT IMPACTS ON TABLE DUE TO SKIP PARAMETER (TABLE_EXISTS_ACTION=SKIP)

SQL> conn poco/poco
Connected.
SQL> select * from drum;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 AYUB 		      2000
	 2 AYUB 		      2000
	 3 AYUB 		      2000
	 4 AYUB 		      2000                                (NO CHANGES IN TABLE DUE TO SKIP PARAMETER)
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000


                                                           CREATE TABLE STRUCTURE ONLY FOR REMAPPING DATA                                         


SQL> rename t2 to frog;

Table renamed.

SQL> select * from frog;

no rows selected

SQL> commit;

Commit complete.


                                          USING REMAP_TABLE PARAMETER TO IMPORT TABLE DATA INTO NEW TABLE NAME

SQL> !
[oracle@localhost ~]$ impdp poco/poco directory=cup dumpfile=orcl_schema.dmp logfile=orcl_remaptable.log remap_table=drum:frog table_exists_action=append;

Import: Release 19.0.0.0.0 - Production on Sat May 30 21:32:27 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Master table "POCO"."SYS_IMPORT_FULL_01" successfully loaded/unloaded
Starting "POCO"."SYS_IMPORT_FULL_01":  poco/******** directory=cup dumpfile=orcl_schema.dmp logfile=orcl_remaptable.log remap_table=drum:frog table_exists_action=append 
Processing object type SCHEMA_EXPORT/USER
ORA-31684: Object type USER:"POCO" already exists

Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/TABLESPACE_QUOTA
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Table "POCO"."FROG" exists. Data will be appended to existing table but all dependent metadata will be skipped due to table_exists_action of append
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
. . imported "POCO"."FROG"                               6.039 KB       4 rows
. . imported "POCO"."T2"                                     0 KB       0 rows
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Job "POCO"."SYS_IMPORT_FULL_01" completed with 1 error(s) at Sat May 30 21:33:16 2026 elapsed 0 00:00:47


                                                CHECK WHETHER DATA IS IMPORTED FROM DRUM TO FROG TABLE OR NOT

SQL> conn poco/poco
Connected.
SQL> select * from frog;

     EMPNO NAME
---------- --------------------
	 1 sam
	 2 gun
	 3 man
	 4 women

                                                       DROP SCHEMA POCO AND IMPORT FROM BACKUP

SQL> drop user poco cascade;

User dropped.

SQL> grant read,write on directory cup to system;

Grant succeeded.

SQL> alter user system identified by oracle;

User altered.

SQL> !
[oracle@localhost ~]$ impdp system/oracle directory=cup dumpfile=orcl_schema.dmp logfile=orcl_dropschema.log schemas=poco;

Import: Release 19.0.0.0.0 - Production on Sun May 31 12:53:04 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Master table "SYSTEM"."SYS_IMPORT_SCHEMA_01" successfully loaded/unloaded
Starting "SYSTEM"."SYS_IMPORT_SCHEMA_01":  system/******** directory=cup dumpfile=orcl_schema.dmp logfile=orcl_dropschema.log schemas=poco 
Processing object type SCHEMA_EXPORT/USER
Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/TABLESPACE_QUOTA
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
. . imported "POCO"."DRUM"                               6.039 KB       4 rows
. . imported "POCO"."T2"                                     0 KB       0 rows
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Job "SYSTEM"."SYS_IMPORT_SCHEMA_01" successfully completed at Sun May 31 12:54:02 2026 elapsed 0 00:00:51


SQL> conn poco/poco
Connected.
SQL> select * from tab;

TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
DRUM
TABLE

T2
TABLE


SQL> select * from drum;

     EMPNO NAME 		       SAL
---------- -------------------- ----------
	 1 sam			      2000
	 2 gun			      3000
	 3 man			      4000
	 4 women		      5000


                                      IMPORT ALL OBJECTS FROM SCHEMA BACKUP WITHOUT IMPORTING EXISTING TABLES/VIEWS

[oracle@localhost ~]$ impdp system/oracle directory=cup dumpfile=orcl_schema.dmp logfile=orcl_skiptable.log schemas=poco table_exists_action=skip;

Import: Release 19.0.0.0.0 - Production on Sun May 31 13:04:19 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Master table "SYSTEM"."SYS_IMPORT_SCHEMA_01" successfully loaded/unloaded
Starting "SYSTEM"."SYS_IMPORT_SCHEMA_01":  system/******** directory=cup dumpfile=orcl_schema.dmp logfile=orcl_skiptable.log schemas=poco table_exists_action=skip 
Processing object type SCHEMA_EXPORT/USER
ORA-31684: Object type USER:"POCO" already exists

Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/TABLESPACE_QUOTA
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Table "POCO"."DRUM" exists. All dependent metadata and data will be skipped due to table_exists_action of skip
Table "POCO"."T2" exists. All dependent metadata and data will be skipped due to table_exists_action of skip
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Job "SYSTEM"."SYS_IMPORT_SCHEMA_01" completed with 1 error(s) at Sun May 31 13:04:29 2026 elapsed 0 00:00:08

