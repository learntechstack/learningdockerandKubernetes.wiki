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










 






