# commands
# 1. docker pull [image_name]
get images
# 2. docker push
upload an image to image repository for sharing
# 3. docker images
show images
# 4. docker rmi
remove images
# 5. docker build
follow dockerfile to build an container
# 6. docker run [image_name]
pull image first, build own container and then run the container
create a new container each time
## 6.1 docker run -d [image_name]
-d detached, run a container in background
## 6.2 docker run [image_name]
contains 
```
docker create [image_name]
docker start [container_id]
```
name a container, easy to operate later
```
docker run -d --name [container_name] [image_name]
```
# 7. docker stop [container_name]/[container_id]
stop programs in container
# 8. docker start [container_name]/[container_id]
start programs in container
# 9. docker ps -a
list containers
# 10. docker rm [container_name]/[container_id]...
delete container
# 11. docker logs
show container logs
# 12. docker exec -it [container_name] bash
start a shell terminal for the container
-it two parameter
-i interactive mode
-t tty terminal, represent the return result
# 13. docker stats
show resources using
# 14. docker -p ip:host_port:container_port
port binding
# 15. docker network
used for the network between containers
## 15.1 docker network ls
show existed network
default network bridge
## 15.2 docker network create [network_name]
create a network
## 15.3 docker network connect [network_name] [container_name]
add container to a network, can access container ip by container_name
# 16. docker inspect [container_name]
configuration of container, including network settings.
