## In this section we will learn the basics of Dockers, commands and everything that will get you started with docker.

**Basic commands**

docker --help : gives you the basic commands, it's like the linux man page.
#### docker ps -a : list all the containers in the system, running and stopped.
docker run -p 8000:80 container_name : It's the command to run docker with the internal port of the docker exposed to the host machine with the port on the left. So the format is localhostport:containerport.

### Attached and detached containers:

docker run -p 80:8080 imageName : In run the docker by default runs in attached mode.
docker start containerId : Docker by default runs in detached mode.
docker run -p -d imageName: This will run the containers in detached mode even with the run command.
docker attach containerName: This will attach a running detached container again.

### Entering Interactive mode:

docker start -i containerName:
docker run -i imageName

#### Entering inside a running docker container.
docker exec -it containerName bash


#### Repository is actually the same as Image.

### Pulling and Sharing shared images:
docker image prune -a : To prune all images from the docker.
docker pull imagename : download the image.

### To check the logs of the container :
docker logs container name

## Docker Compose:
So create a Docker compose file, then from the same directory if we run
**docker-compose up**. : It will pick the docker-compose.yml file and will generate the infrastructure for us.

If the name of the docker compose file is different, then the docker compose command will be like this:
**docker-compose -f file_name up**.