###Glances
terminal: `glances`<br/>
shows system information
***
###Apache Processes
Restart Apache: `sudo apache2ctl restart`<br/>
Stop Apache: `sudo apache2ctl stop`<br/>
Start Apache: `sudo apache2ctl start`<br/>
***
###MySql Processes
Restart MySql: `sudo restart mysql`<br/>
Stop MySql: `sudo stop mysql`<br/>
Start MySql: `sudo start mysql`<br/>
***
###Enabling and disabling Apache and MySQL at Startup
Reference: http://askubuntu.com/questions/138487/how-to-keep-apache-and-mysql-from-starting-automatically<br/>

####MySQL
    sudo nano /etc/init/mysql.conf
Comment out (using a hash sign) the "start on" section - and this section only! If it spans multiple lines, add a hash sign to each line.

####Apache
`sudo update-rc.d -f apache2 disable`<br/>
or<br/>
`sudo update-rc.d -f apache2 remove`

To restore it to running on startup:<br/>
`sudo update-rc.d apache2 defaults`