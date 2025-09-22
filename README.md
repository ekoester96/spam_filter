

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

## Python

run the model trainer

	python3 spam_classifier_trainer.py

move the model to the same directory as index.php

	mv model /var/www/html/<project directory>

move spam_predictor.py to the same directory as index.php

	mv spam_predictor.py /var/www/html/<project directory>

Apache Permissions

	sudo chown www-data:www-data /var/www/html/index.php

	sudo chmod 775 /var/www/html/index.php

 	sudo chown www-data:www-data /var/www/html/model

	sudo chmod 775 /var/www/html/model

 	sudo chown www-data:www-data /var/www/html/spam_predictor.py

	sudo chmod 775 /var/www/html/spam_predictor.py

 
