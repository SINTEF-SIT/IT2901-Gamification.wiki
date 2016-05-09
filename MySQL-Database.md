# MySQL Database
This page will show you how to set up the MySQL database and detail how the database looks.
## How to set up the MySQL Database
1. First set up the server (instructions can be found on [this page](https://github.com/vegather/IT2901-Gamification/wiki/Setting-up-the-Server)).
2. Then there are two ways you can set the server up either through MySQL Workbench or through importing the SQL script.

### Setting up through MySQL Workbench
1. Open the CoSSMunity.mwb file in MySQL Workbench.
2. Open the **Database** menu in the top of MySQL Workbench.
3. Click **Forward Engineer** (**Ctrl+G** also opens it).
4. Input connection information for the server/database and click next.
5. No changes required on this page unless you want to make advanced changes. So just leave it at default settings and click next.
6. Make sure **Export MySQL Table Objects** is checked. Nothing else needs to be checked unless you want to make advanced changes. Click next to advance.
7. Click next unless you want to make advanced changes to the generation script.
8. MySQL Workbench should now have connected to the server and set the database up.

### Setting up through MySQL CREATE Script through phpMyAdmin
1. Open phpMyAdmin through the IP or URL, depending on which you are using.
2. Login with your user information.
3. Click the **Import** button at the top of the page.
4. Browse to the **CoSSMunity.sql** and leave the settings as default unless you want to make advanced changes. Then press the **Go** button.
5. The database should now be set up in phpMyAdmin.