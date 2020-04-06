# How to

This script will generate a docker-compose file on your local pi and it will launch it.

## To stop all the containers, run **docker-compose stop** in the folder that contains te docker-compose.yml file

`pi@raspberrypi:~/RaspbianOctopiConfig & docker-compose stop`  
`Stopping raspbianoctopiconfig_enderprint_1 ... done`  
`Stopping raspbianoctopiconfig_dagoprint_1  ... done`  
`Stopping raspbianoctopiconfig_cadvisor_1   ... done`  
`
## To start all the containers, run **docker-compose up -d** in the folder that contains te docker-compose.yml file

`pi@raspberrypi:~/RaspbianOctopiConfig & docker-compose up -d`  
`Starting raspbianoctopiconfig_enderprint_1 ... done`  
`Starting raspbianoctopiconfig_dagoprint_1  ... done`  
`Starting raspbianoctopiconfig_cadvisor_1   ... done`

