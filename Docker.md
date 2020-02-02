Show Running Containers

`docker container ls`
***
Show All Containers

`docker container ls -a`
***
Force-remove a running container

`docker rm --force container_name`
***
Remove all stopped containers

`docker rm $(docker ps -a -q)`
***
Show  Intermediate Images

`docker images`
***
Show  All Images

`docker images -a`
***
Remove unused images

`docker image prune` -f to force
***
Remove All Images Forced

`docker rmi $(docker images -q) -f`