# Chapter 1 - Server
This guide describes how to setup the CoSSMic gamification server. It is assumed that the reader has prior knowledge with Linux, as well as basic server management. 
## How to set the server up
1. First of all the hosting linux server should be running a LAMP stack (apache is not strickly needed and can be replaced by LightTPD or something similar). A guide such as the following could be used to set this up: https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu
2. The next step is to add the files in the php folder of the gamification repository to the /var/www folder on the linux server. This can be done through Filezilla, sftp, git, or any other means of transferring files. The location of the gamification repository as of this writing is: https://github.com/vegather/IT2901-Gamification/tree/master/php
3. Run the MySQL script in the MySQL Database folder of the gamification repository on the server to set up the database.
4. The MySQL database can be managed through phpmyadmin (<server-ip>/phpmyadmin) or directly on the server through ssh.