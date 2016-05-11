Welcome to the U CRM Billing Installation guide. New U CRM Billing can be deployed as a docker image on your own server. Please, choose your system and follow the instructions.

## Ubuntu 16.04 (LTS)

Run this command to install docker, pull the U CRM Billing image and start it.

    curl -fsSL https://raw.githubusercontent.com/U-CRM/billing/master/ucrm_install_ubuntu.sh | sudo sh

_Note: By default, the installation script ensures that the application data (database, pictures, invoices, etc.) will be stored outside the docker container (/home/ucrm/postgres and /home/ucrm/data). This will enable you to backup that data and also to upgrade to newer version with a single command. _

When done the U CRM Billing can be found at http://localhost:8080

## Debian 8.4

Run these commands to download and run the installation script which will install docker, pulls the U CRM Billing image and starts it.

    su root
    apt-get update
    apt-get install curl -y
    curl -fsSL https://raw.githubusercontent.com/U-CRM/billing/master/ucrm_install_debian.sh | sh

_Note: By default, the installation script ensures that the application data (database, pictures, invoices, etc.) will be stored outside the docker container (/home/ucrm/postgres and /home/ucrm/data). This will enable you to backup that data and also to upgrade to newer version with a single command._

When done the U CRM Billing can be found at http://localhost:8080

## Windows, OS X

Unfortunately, Docker does not provide full support for these systems. Thus we can't ensure smooth backups and upgrades. At this moment we recommend to install VirtualBox with latest version of Ubuntu and then follow the Ubuntu instructions above.