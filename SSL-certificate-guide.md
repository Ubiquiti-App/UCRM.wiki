To use HTTPS protocol, you must provide UCRM app container with SSL certificate. This guide will help you to set it up.

1. First, make sure your Server domain name is set up. Go to Settings | General | System | Application
2. After that, go to upload CRT and KEY files using the form in Settings | Tools | SSL certificate 
3. Certificate files are validated. If the validation passes, the last step you need to do is to restart docker container which will restart the web server.
4. To do that, open terminal and go to the location of your docker-compose.yml file  
`cd /home/ucrm`
5. Afterwards, run `docker-compose restart` (as root), docker containers will then be restarted and HTTPS protocol enabled

Note that the default https port is set automatically according to the other ports used by UCRM.
If you are using ports 80/81 as _UCRM web port_ / _UCRM suspend port_, the https port will be set to 443
If you are using ports 8080/8081 as _UCRM web port_ / _UCRM suspend port_, the https port will be set to 8443.

If you need to change this default port for https you can do it manually:

1. Open your docker-compose.yml file. (Located at /home/ucrm)
2. Edit the port to desired value
3. Restart docker using `docker-compose restart` (as root)
