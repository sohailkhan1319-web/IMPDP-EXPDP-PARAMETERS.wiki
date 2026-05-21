                                                         Welcome to the IMPDP-EXPDP-PARAMETERS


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