                                                         Welcome to the IMPDP-EXPDP-PARAMETERS (REFRESH MACHINE)


                                         FIRST WE HAVE TO CREATE PHYSICAL DIRECTORY TO STORE DUMP FILE OF BACKUP


[oracle@localhost u02]$ mkdir expdp_bkp
[oracle@localhost u02]$ ll
total 0
drwxrwxr-x. 4 oracle oinstall 41 May 16 15:12 backup
drwxr-xr-x. 2 oracle oinstall  6 May 16 23:12 expdp_bkp
drwxr-x---. 5 oracle oinstall 59 May 16 15:58 ORCL


                                                         CREATE LOGICAL DIRECTORY FOR EXPDP

SQL> create directory cup as '/u02/expdp_bkp';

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
T2																 TABLE

SQL> rename t2 to drum;

Table renamed.

SQL> select * from tab;

TNAME																 TABTYPE	CLUSTERID
-------------------------------------------------------------------------------------------------------------------------------- ------------- ----------
DRUM																 TABLE
T1																 TABLE

SQL> select * from drum;

     EMPNO NAME
---------- --------------------
	 1 raj
	 2 sohail
	 3 sanju
	 4 salman

                                                                NOW TAKE BACKUP/EXPORT (SCHEMA)

[oracle@localhost ~]$ expdp system/system directory=cup dumpfile=orcl_schema.dmp logfile=orcl_schema.log schemas=poco;


                                     NOW CHECK WHETHER THE BACKUP FILES HAVE BEEN GENERATED IN THE GIVEN LOCATION OR NOT

[root@localhost expdp]# cd /u02/expdp_bkp/
[root@localhost expdp_bkp]# ll
total 360
-rw-r-----. 1 oracle oinstall 364544 May 21 21:30 orcl_schema.dmp
-rw-r--r--. 1 oracle oinstall   1433 May 21 21:30 orcl_schema.log


                                                        COPY THE BACKUP FILES TO THE SHARED FOLDER

[root@localhost expdp_bkp]# cp orcl_schema.dmp /media/sf_Shared_Folder/expdp/
[root@localhost expdp_bkp]# cd /media/sf_Shared_Folder/expdp/
[root@localhost expdp]# ll
total 7656
-rwxrwx---. 1 root vboxsf  364544 May 21 21:43 orcl_schema.dmp
-rwxrwx---. 1 root vboxsf 7475200 May 20 20:49 orcl_tablespace.dmp


                                                  NOW TAKE A BACKUP OF THE TABLE FROM THE POCO USER SCHEMA

[oracle@localhost ~]$ expdp poco/poco directory=cup dumpfile=orcl_table.dmp logfile=orcl_table.log tables=drum;


                                                  NOW TAKE A BACKUP OF THE TABLESPACE FROM THE POCO USER SCHEMA


[oracle@localhost ~]$ expdp poco/poco directory=cup dumpfile=orcl_tablespace.dmp logfile=orcl_tablespace.log tablespaces=accenture;



                                                     COPY THE BACKUP FILES TO THE SHARED FOLDER


[root@localhost expdp_bkp]# cd /media/sf_Shared_Folder/expdp/
[root@localhost expdp]# ll
total 704
-rwxrwx---. 1 root vboxsf 364544 May 21 21:43 orcl_schema.dmp
-rwxrwx---. 1 root vboxsf 176128 May 21 22:14 orcl_table.dmp
-rwxrwx---. 1 root vboxsf 180224 May 21 22:15 orcl_tablespace.dmp


                                                        NOW OPEN NEW MACHINE TO IMPORT DATA

