To use HTTPS protocol, you must provide UCRM app container with SSL certificate.

1. first make sure your Server domain name is set up (Settings -> General -> System -> Application)
1. after that, go to Settings -> Tools -> SSL certificate and upload CRT and KEY files using provided form
1. certificate files are validated and if ok, you need to restart docker container
1. to do that, you must go to terminal and to location of your docker-compose.yml file (`cd /home/ucrm`)
1. afterwards run `docker-compose restart` (as root), docker containers will then be restarted and HTTPS protocol enabled
