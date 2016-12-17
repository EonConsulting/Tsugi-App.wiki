###   Installaton of Tsugi 
First of all clone the repo and put it locally or where your web server can read it.

```
git clone https://github.com/csev/tsugi.git
```
###   You have to create a database make sure your webserver and your database are all well configured.
Go to your DBMS( MYSQL, SQLServer, PostgreSQL, MonGoDb) 
Create  Tsugi database named "tsugi" as following::

```
CREATE DATABASE tsugi DEFAULT CHARACTER SET utf8;
GRANT ALL ON tsugi.* TO 'ltiuser'@'localhost' IDENTIFIED BY 'ltipassword';
GRANT ALL ON tsugi.* TO 'ltiuser'@'127.0.0.1' IDENTIFIED BY 'ltipassword';

```
### File configuration 

Go to the file config-dist, then replace this with a proper file config. php, Make sure to change all the secrets. If you are just getting started turn on DEVELOPER mode so you can launch the tools easily. Each of the fields is documented in the config-dist.php file - here is some additional documentation on the configuration values

### Once all this is set up and the index showed. 
Go to the main page, nd click on "Admin" to make all the database tables - you will need the Admin password you just put into config.php If all goes well, lots of tables should be created. You can run upgrade.php more than once - it will automatically detect that it has been run.

Well done!!!, your database is updated and ready. 


