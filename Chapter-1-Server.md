# Chapter 1 - Server
This guide describes how to setup the CoSSMic gamification server. It is assumed that the reader has prior knowledge with Linux, as well as basic server management. 
## How to set the server up
<ol>
  <li>First of all the hosting linux server should be running a LAMP stack (apache is not strickly needed and can be replaced by LightTPD or something similar). A guide [such as this](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu) could be used to set this up</li>
  <li>The next step is to add the files from our [php folder](https://github.com/vegather/IT2901-Gamification/tree/master/php) from the gamification repository to the /var/www folder on the linux server. This can be done through software like Filezilla, sftp, git, or any other means of transferring files.</li>
  <li>The MySQL database can be managed through phpmyadmin (\<server-ip\>/phpmyadmin) or directly on the server by logging in through ssh, and using the `mysql` command line interface (CLI).</li>
  <li>There are three different scripts to set up the database:</li>
  <ul>
    <li>Empty: aoeu</li>
    <li>Empty: aoeu</li>
    <li>Empty: aoeu</li>
  </ul>
</ol>

<ul>
      <li>myItem 1</li>
      <li>myItem 2</li>
      <li style="list-style-type:none">
         <ul>
           <li>myItem 2a</li>
        </ul>
     </li>
     <li>myItem 3</li>
     <li>myItem 4</li>
</ul>

1. First of all the hosting linux server should be running a LAMP stack (apache is not strickly needed and can be replaced by LightTPD or something similar). A guide [such as this](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu) could be used to set this up
2. The next step is to add the files from our [php folder](https://github.com/vegather/IT2901-Gamification/tree/master/php) from the gamification repository to the /var/www folder on the linux server. This can be done through software like Filezilla, sftp, git, or any other means of transferring files. 
3. The MySQL database can be managed through phpmyadmin (\<server-ip\>/phpmyadmin) or directly on the server by logging in through ssh, and using the `mysql` command line interface (CLI).
4. There are three different scripts to set up the database:
..1. Empty: aoeu
..* Bare Bones: aoeu
..- Dummy Data: aoeu


1. First ordered list item
2. Another item
⋅⋅* Unordered sub-list. 
1. Actual numbers don't matter, just that it's a number
⋅⋅1. Ordered sub-list
4. And another item.

To set up the database, run the [MySQL script](https://github.com/vegather/IT2901-Gamification/blob/master/MySQL%20Database/CoSSMunity.sql) from the MySQL Database folder of the gamification repository on the linux server. `CoSSMunity.sql`.