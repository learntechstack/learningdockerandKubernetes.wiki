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


#### Repository is actually the same as Image.

### Pulling and Sharing shared images:
docker image prune -a : To prune all images from the docker.
docker pull imagename : download the image.


## Key Docker Commands summarised
For a full list of all commands, add --help after a command - e.g. docker --help , docker run
--help etc.
Also view the official docs for a full, detailed documentation of ALL commands and features: https:
//docs.docker.com/engine/reference/run/
Important: This can be overwhelming! You'll only need a fraction of those features and
commands in reality!
docker build . : Build a Dockerfile and create your own Image based on the file
-t NAME:TAG : Assign a NAME and a TAG to an image
docker run IMAGE_NAME : Create and start a new container based on image IMAGENAME (or
use the image id)
--name NAME : Assign a NAME to the container. The name can be used for stopping and
removing etc.
-d : Run the container in detached mode - i.e. output printed by the container is not
visible, the command prompt / terminal does NOT wait for the container to stop
-it : Run the container in "interactive" mode - the container / application is then
prepared to receive input via the command prompt / terminal. You can stop the
container with CTRL + C when using the -it flag
--rm : Automatically remove the container when it's stopped
docker ps : List all running containers
-a : List all containers - including stopped ones
docker images : List all locally stored images
docker rm CONTAINER : Remove a container with name CONTAINER (you can also use the
container id)
docker rmi IMAGE : Remove an image by name / id
docker container prune : Remove all stopped containers
docker image prune : Remove all dangling images (untagged images)
-a : Remove all locally stored images
docker push IMAGE : Push an image to DockerHub (or another registry) - the image name/
tag must include the repository name/ url
docker pull IMAGE : Pull (download) an image from DockerHub (or another registry) - this
is done automatically if you just docker run IMAGE and the image wasn't pulled before













