This script update U CRM docker containers to the latest version. If you have PostgreSQL data in container, this script will try to extract it out and create a new container with `volume` option in `docker-compose.yml`.

## Ubuntu

Run this command as user with sudo, where is located `docker-compose.yml`.

    curl -fsSL https://raw.githubusercontent.com/U-CRM/billing/master/update.sh | sudo sh

## Debian

Run this command as root, where is located `docker-compose.yml`.

    curl -fsSL https://raw.githubusercontent.com/U-CRM/billing/master/update.sh | sh