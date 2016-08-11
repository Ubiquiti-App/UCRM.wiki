For data backup, you must first pause the running containers. Go to directory, where your docker-compose.yml is located (probably `/home/ucrm`). Then archive the data and save it somewhere safe and finally unpause the containers.


    # go to your UCRM home directory
    cd /home/ucrm

    #pause running containers
    docker-compose pause

    # pack the data directory
    sudo tar -cvjSf ucrm-data.tar.bz2 data

    # optionally, pack the postgres directory
    sudo tar -cvjSf ucrm-postgres.tar.bz2 postgres

    # unpause running containers
    docker-compose unpause

This set of commands will create separate archives for UCRM data (e.g. invoice PDFs) and database.