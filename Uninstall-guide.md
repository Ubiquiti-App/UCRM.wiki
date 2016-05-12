This command will uninstall UCRM Billing docker image and containers.

Run this command as user with enabled `sudo`, in the location of `docker-compose.yml` file (probably `/home/ucrm`).

    curl -fsSL https://raw.githubusercontent.com/U-CRM/billing/master/uninstall.sh | sudo sh

Note: This command will not remove the database data nor the app data (such as pdf of invoices). If you want to remove this data too, go to /home/ucrm and delete it manually.