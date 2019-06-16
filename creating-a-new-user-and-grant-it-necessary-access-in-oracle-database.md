# pre requisites
* oracle 11g express must be installed
* sqlplus/sql command line must be installed
# steps to create user and grant access
* open command prompt as adminstrator
* run this command sqlplus/ as sysdba (this will start sql plus as sysdba)
## now in sql plus run the following commands
* CREATE USER user_name IDENTIFIED BY password;
* GRANT CONNECT TO user_name;
* GRANT CREATE SESSION TO user_name;
* GRANT CREATE TABLE TO user_name;
* GRANT UNLIMITED TABLESPACE TO user_name;
### now you can check this user by connecting to it using the following command
* conn
Enter user-name: user_name/password

***
* you would be connected to the database
now you can create tables in this user

***
*user_name and password should be replaced according to your need