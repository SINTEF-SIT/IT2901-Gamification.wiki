# Chapter 1 - Server Setup

This guide describes how to setup the CoSSMic gamification server. It is assumed that the reader has prior knowledge with Linux, as well as basic server management. 
## How to set up the server
<ol>
  <li>First of all the hosting linux server should be running a LAMP stack (apache is not strickly needed and can be replaced by LightTPD or something similar). A guide [such as this](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu) could be used to set this up</li>
  <li>The next step is to add the files from our [php folder](https://github.com/vegather/IT2901-Gamification/tree/master/php) from the gamification repository to the /var/www folder on the linux server. This can be done through software like Filezilla, sftp, git, or any other means of transferring files.</li>
  <li>The MySQL database can be managed through phpmyadmin (\<server-ip\>/phpmyadmin) or directly on the server by logging in through ssh, and using the `mysql` command line interface (CLI).</li>
  <li>
    Set up the database through phpmyadmin. Instructions for how to do this is described in [**Chapter 2 - MySQL Database**](https://github.com/vegather/IT2901-Gamification/wiki/Chapter-2-MySQL-Database)).


- First of all the hosting linux server should be running a LAMP stack (apache is not strickly needed and can be replaced by LightTPD or something similar). A guide [such as this](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu) could be used to set this up
- The next step is to add the files from our [php folder](https://github.com/vegather/IT2901-Gamification/tree/master/php) from the gamification repository to the /var/www folder on the linux server. This can be done through software like Filezilla, sftp, git, or any other means of transferring files.</li>
- The MySQL database can be managed through phpmyadmin (\<server-ip\>/phpmyadmin) or directly on the server by logging in through ssh, and using the `mysql` command line interface (CLI).
- Although the database can be set up by running the `mysql` command line interface (CLI) on the server, the easiest way to do it is through phpmyadmin. We have three different scripts you can import to phpmyadmin that imports different data based on your needs. Instructions for how to do this is described in [**Chapter 2 - MySQL Database**](https://github.com/vegather/IT2901-Gamification/wiki/Chapter-2-MySQL-Database)).