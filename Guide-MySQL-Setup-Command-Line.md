### MySQL Setup - Command line

To set up MySQL Workbench, open a new terminal window and use the following commands.

`sudo mysql -u root`

`show databases;`

`use swgemu;`

`show tables;`

`select * from galaxy;`

`update galaxysetname= 'Mod the Galaxy Testcenter' wheregalaxy.galaxy_id = '2';`

`update galaxy set address = '192.168.1.226' where galaxy.galaxy_id = '2';`

`select * from galaxy;`

`exit;`

Once an account has been created you can set the admin level by issuing these commands.

`sudo mysql -u root`

`show databases;`

`use swgemu;`

`show tables;`

`select * from accounts;`

`update accountssetadmin_level= '15' whereaccounts.username = 'yourAccountNameHere';`

`exit;`