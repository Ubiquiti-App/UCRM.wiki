This script updates U CRM Billing docker containers to the latest version.

If you have PostgreSQL data in container, this script will try to extract it out and create a new container with `volume` option in `docker-compose.yml`.

## Ubuntu 16.04 (LTS)

Run this command as user with enabled `sudo`, in the location of `docker-compose.yml` file (probably `/home/ucrm`).

    cd /home/ucrm
    curl -fsSL https://raw.githubusercontent.com/U-CRM/billing/master/update.sh | sudo sh

## Debian 8.4

Run this command as root, in the location of `docker-compose.yml` file (probably `/home/ucrm`).

    /home/ucrm
    curl -fsSL https://raw.githubusercontent.com/U-CRM/billing/master/update.sh | sh