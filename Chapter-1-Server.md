# Chapter 1 - Server
This guide describes how to setup the CoSSMic gamification server. It is assumed that the reader has prior knowledge with Linux, as well as basic server management. 
## How to set the server up
<ol>
  <li>First of all the hosting linux server should be running a LAMP stack (apache is not strickly needed and can be replaced by LightTPD or something similar). A guide [such as this](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu) could be used to set this up</li>
  <li>The next step is to add the files from our [php folder](https://github.com/vegather/IT2901-Gamification/tree/master/php) from the gamification repository to the /var/www folder on the linux server. This can be done through software like Filezilla, sftp, git, or any other means of transferring files.</li>
  <li>The MySQL database can be managed through phpmyadmin (\<server-ip\>/phpmyadmin) or directly on the server by logging in through ssh, and using the `mysql` command line interface (CLI).</li>
  <li>There are three different scripts to set up the database:
    <ul>
      <li>Empty: aoeu</li>
      <li>Bare Bones: aoeu</li>
      <li>Dummy Data: aoeu</li>
    </ul>
  </li>
</ol>

To set up the database, run the [MySQL script](https://github.com/vegather/IT2901-Gamification/blob/master/MySQL%20Database/CoSSMunity.sql) from the MySQL Database folder of the gamification repository on the linux server. `CoSSMunity.sql`.