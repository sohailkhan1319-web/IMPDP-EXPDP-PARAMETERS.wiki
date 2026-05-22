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

