## The concept of volumes.

This is an important concept because using volumes you can persist the data that will exist even after the container is removed.

## How to add the volume:

This is a VOLUME label in the docker file.

VOLUME["inside the container"]

## Names volume:

While mapping the volumes, if the name is not given, that is called an anonymous volume, the docker will map an anon volume to the host machine, to check the volumes present in the host you can run the below command.
docker volume ls.

We cannot create a named volume using the docker file, so this can be done only while running the container.

docker run -v hostfolder:folderInDocker.

So mostly if you will observe in the command, the docker is written in such a way that the host mapping is done on the left side the and the container mappings are done on the right side, this is also true while mapping the ports like 

docker run -p 3000:80 : her the 3000 port of the host machine is mapped to 80 port of the docker container.



## Removing Anonymous Volumes
 anonymous volumes are removed automatically, when a container is removed.

This happens when you start / run a container with the --rm option.

If you start a container without that option, the anonymous volume would NOT be removed, even if you remove the container (with docker rm ...).

Still, if you then re-create and re-run the container (i.e. you run docker run ... again), a new anonymous volume will be created. So even though the anonymous volume wasn't removed automatically, it'll also not be helpful because a different anonymous volume is attached the next time the container starts (i.e. you removed the old container and run a new one).

Now you just start piling up a bunch of unused anonymous volumes - you can clear them via docker volume rm VOL_NAME or docker volume prune.



### Bind Mounts:

Again like volumes, Bind Mounts are specific to the containers and not to the images, so we can not put them in the docker image file.
We have to create the bind mount during the container creation and what ever is present in the bind mount remains there.

## Difference between Bind mount and Volume:

Though they both might look like similar solutions. However there is a difference between bind mount and volume.
The volume named or Anon both will be managed by docker somewhere in your host machine.
However the bind mount is a physical location of the folder that you can give while starting the container.

### the bind mount command:
docker run -v /folder/location:location in the docker container.
as compared to volume
docker run -v namedvolume:location in the docker container.

Observe that for both the option used in the command is -v.

#### docker volume ls 
Gives us all the volume of the docker.

docker volume prune : removes all the un used volumes.

### the use of .dockerignore file.
in the docker file, if you are using the COPY command, then what files and folders to ignore while copying things into docker container can be controlled using the dockerignore file. Similar to .gitignore file concept.
In general you would aim at ignoring anything that your application doesn't need for executing correctly. docker file will be in the host machine and the content of the docker file will be used to create the container. Things like dockerfile and .git can be added to the .dockerignore file.

### Working with Environment variables and .env files.
Docker supports build time ARGuments and runtime ENVironment variables.

By this we mean the ARG and ENV, while running the containers we give the argument options, we can have the same options in the docker file as well.
in the docker file you can say
ENV PORT 800, so here now the environment variable PORT can be set from outside.
In the docker file, the variable PORT can be referred anywhere using the $PORT.

So now while running the command we can use: docker run -p 3000:8000 -env PORT=8000. 
host:target while mapping the ports.

The other way to do it is 
docker run --env-file file location. 
We can create a file with the name .env and give all the environment variables there.

So if the file is kept at the root location we can have:
docker run --env-file ./.env and now the env file has got all the variables that are needed by the application.

### Environment Variables and Security:

If the environment variables are some secure data like keys etc then don't put them in the docker file, rather put them in a separate .env file. 
running the ### docker history <image> command, people can know the value of the env variables if the image is baked using the variables present in the docker file, hence avoid that and put the variables in the .env file.
If the variables are part of a different file, you will point to that file while doing the docker run --env-file <location>, so the values will not be baked in the image. So security can be maintained.

###Using Arguments:
Like environment variables, there are arguments also.
Build time arguments.

in the docker file now:
ARG DEFAULT_PORT=80
within the docker file now, we can refer to this variable using $DAFULT_PORT.

We can build the image using 
docker build -t feedback:dev (for tag) --build-arg DEFAULT_PORT=8000

Docker is based on the layered approach, so if any of the things change in the dockerfile, everything after that again executes. so we should be mindful of where are the specific instructions kept in the docker file.















 






