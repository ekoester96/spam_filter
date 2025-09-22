

# OS: Ubuntu-25.04.live-server-amd64

## LAMP Install:

Update Repositories and install

	sudo apt update 
	sudo apt upgrade -y

 Install Apache
 
	sudo apt install apache2

 install MYSQL
 
	sudo apt install mysql-server

 Install PHP
 
	sudo apt install php libapache2-mod-php php-mysql

 ## Python Dependencies

  	sudo apt update && sudo apt install python3-pandas python3-sklearn python3-joblib
