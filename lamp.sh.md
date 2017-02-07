`#! /bin/bash/`

`#Credit to rbgeek.wordpress.com for Automated installation of LAMP stack on Ubuntu Server accessed: Dec 21, 2016`
`#Adapted using digitalocean.com "how-to-install-linux-apache-mysql-php-lamp-stack-on-bunutu-16-04" accessed: Dec 2`
`1, 2016`    

`#Instructions to use this script`     
`#`    
`#source lamp.sh`    
`#`    

`echo "###################################################################################"`    
`echo "Please be Patient: Installation will start now.......and it will take some time :) Some portions of the inst`
`allation are interactive"`    
`echo "###################################################################################"`    

`#Update the repositories`    

`sudo apt-get update`    

`#Apache, Php, MySQL and required packages installation`    

`#Install apache2`    

`sudo apt-get -y install apache2`    

`#Install mysql and run secure installation`    
`sudo apt-get install mysql-server`    
`sudo mysql_secure_installation`    

`#Install PHP`    
`sudo apt-get install php libapache2-mod-php php-mcrypt php-mysql`    

`#Restart all the installed services to verify that everything is installed properly`    

`sudo systemctl restart apache2`    
`sudo systemctl restart mysql`    

`if [ $? -ne 0 ]; then`    
   `echo "Please Check the Install Services, There is some $(tput bold)$(tput setaf 1)Problem$(tput sgr0)"`    
`else`    
`echo "Installed Services run $(tput bold)$(tput setaf 2)Sucessfully$(tput sgr0)"`    
`fi`    

`echo -e "\n"`    