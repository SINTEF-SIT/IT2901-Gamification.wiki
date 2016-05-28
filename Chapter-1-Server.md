# Chapter 1 - Server
This guide describes how to setup the CoSSMic gamification server. It is assumed that the reader has prior knowledge with Linux, as well as basic server management. 
## How to set the server up
<ol>
  <li>First of all the hosting linux server should be running a LAMP stack (apache is not strickly needed and can be replaced by LightTPD or something similar). A guide [such as this](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu) could be used to set this up</li>
  <li>The next step is to add the files from our [php folder](https://github.com/vegather/IT2901-Gamification/tree/master/php) from the gamification repository to the /var/www folder on the linux server. This can be done through software like Filezilla, sftp, git, or any other means of transferring files.</li>
  <li>The MySQL database can be managed through phpmyadmin (\<server-ip\>/phpmyadmin) or directly on the server by logging in through ssh, and using the `mysql` command line interface (CLI).</li>
  <li>
    There are three different scripts to set up the database:
    <ul>
      <li>`CoSSMunity Empty.sql`: aoeu</li>
      <li>`CoSSMunity Bare Bones.sql`: aoeu</li>
      <li>`CoSSMunity Dummy Data.sql`: aoeu</li>
    </ul>
    These are all located in the [MySQL Database folder](https://github.com/vegather/IT2901-Gamification/tree/master/MySQL%20Database) of the gamification repository. The easiest way to set up the database with these scripts is through phpmyadmin. Go to \<server-ip\>/phpmyadmin. Log in with username `root` and password you used to set up mysql on the server. Click on the `Import` tab, and select the file you want to import. Finally, click `Go`.
  </li>
</ol>
