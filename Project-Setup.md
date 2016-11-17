To get the Project running, you need to do several things

1. Clone the Project (if you haven't done it already)
2. Setup the Database
3. Creating Learning Layers Account
4. Setup config file

## Setup Database

There are multiple options, to setup the database. The following will show you 2 different Options.

### 1.Option: Command line

To create the Projects database enter your project folder and start the mysql command line via terminal (mysql --user="yourusername" --password="yourpassword"). After that, just type in the commands in the given order:

```sql
CREATE USER v3c; (or any other name)
CREATE DATABASE v3c_database; (or any other name)
grant select, insert, delete, update on v3c_database.* to 'v3c'@'localhost' identified by 'v3c';
USE v3c_database; (your above created database name) 
SOURCE database.sql (this will run the script named 'database.sql' inside the Project folder)
```

After the script is finshed, just you can exit the mysql command line.

