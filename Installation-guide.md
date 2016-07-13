Welcome to the UCRM Installation guide. New UCRM can be deployed as a docker image on your own server. Please, choose your system and follow the instructions.

## Ubuntu 16.04 (LTS)

Run this command to install docker, pull the UCRM image and start it.

    curl -fsSL https://raw.githubusercontent.com/U-CRM/billing/master/install.sh > /tmp/ucrm_install.sh && sudo bash /tmp/ucrm_install.sh


_Note: By default, the installation script ensures that the application data (database, pictures, invoices, encryption key, etc.) will be stored outside the docker container (/home/ucrm/postgres and /home/ucrm/data). This will enable you to backup that data and more importantly, this will enable you to perform any future UCRM upgrades without any data loss._

When done the UCRM can be found at [http://localhost/](http://localhost/) or [http://localhost:8080/](http://localhost:8080/).

## Debian 8.4

Run these commands to download and run the installation script which will install docker, pull the UCRM image and start it.

    su root
    apt-get update
    apt-get install curl -y
    curl -fsSL https://raw.githubusercontent.com/U-CRM/billing/master/install.sh > /tmp/ucrm_install.sh && bash /tmp/ucrm_install.sh

_Note: By default, the installation script ensures that the application data (database, pictures, invoices, encryption key, etc.) will be stored outside the docker container (/home/ucrm/postgres and /home/ucrm/data). This will enable you to backup that data and more importantly, this will enable you to perform any future UCRM upgrades without any data loss._

When done the UCRM can be found at [http://localhost/](http://localhost/) or [http://localhost:8080/](http://localhost:8080/).

## Windows, OS X

Unfortunately, Docker does not provide full support for these systems. Thus we can't ensure smooth backups and upgrades. At this moment we recommend to install VirtualBox with latest version of Ubuntu and then follow the Ubuntu instructions above.