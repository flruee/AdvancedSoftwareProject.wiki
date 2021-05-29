# Containerisaiton

# REST API
The REST API contains two Dockerfiles, one in "rest_api/" for the api and one in "rest_api/db" for the database. To ensure the two containers work with each other we also wrote a docker-compose file.  

# FairBNB
The implementation for the FairBNB containerisation proved difficult because of OS specific X-Server forwarding. While it works with linux (and probably macOS), we couldn't find an user friendly way for Windows and therefore omitted it for this OS.  
For linux the command to run the container is `sudo docker run -it --expose PORT -e DISPLAY=$DISPLAY --user 1000 --network="host"`, where PORT is the port the REST API is running (only if it runs on the same computer). 


