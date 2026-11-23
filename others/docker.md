# commands
# 1. docker pull [image_name]
get images
# 2. docker push
upload an image to image repository for sharing
# 3. docker images
show downloaded images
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
## 10.1 docker rm -f
force to remove, will stop service first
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
## 15.4 docker network rm [network_name]
delete network
# 16. docker inspect [container_name]
configuration of container, including network settings.
# 17. container has a writable layer
use docker exec -it as an os.
somehow stored somewhere in host.
suitable for temporary data.
# 18. Docker Volume
stored in a host folder. volume will exist after rm container and can be used again.
suitable for database
```
docker volume create [volume_name]
docker volume ls
docker run -v [volume_name]:[path_in_container]
```
## 18.1 Bind Mount
bind a folder in host to a folder in container
suitable for developing and configuration
```
docker run -v [host_folder]:[container_folder]
```
## 18.2 docker volume rm [volume_name]
delete volume
# 19. Dockerfile
```
# base image
FROM python:3.13-slim
# current operating directory
WORKDIR /app
# copy and install dependencies
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
# copy all code files in current folder to working directory in container
COPY . .
# expose port to other containers
EXPOSE 8000
# start service after container started
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```
## 19.1 .dockerignore
ignore the files or folders when run docker command
```
.env
*.pyc
__pycache__/
```
## 19.2 CMD in dockerfile
command will run when use 'docker run', only the last CMD will run. ENTRYPOINT is a similar command.
```
# create a file
CMD sleep 60; touch /tmp/33.txt; sleep 30
```
## 19.3 ENV
can be used to define a variable
```
ENV v='variable'
```
and be used with
```
docker run -it -e [env_name]=[env_value] image
```
### 19.3.1 docker env inspect [image_name]
show image environment variables
## 19.4 ARG
can be used with 
```
docker build --build-arg [arg_name]=[arg_value]
```
## 19.5 RUN
use RUN to execute commands when build an image
```
RUN whoami
RUN groupadd -r -g 1000 redis && useradd -r -u 1000 -g redis redis
RUN whoami
```
# 20. docker build
```
docker build -t my-backend:1.0 .
```
-t [image_name]:[version]
.: use current directory as context
# 21. docker compose
configuration file compose.yml(v2)/compose.yaml/docker-compose.yml(v1). Docker Compose V2 support V1 configuration file.
## 21.1 docker compose up -d
start command
```
# rebuild all containers
docker compose up -d --build
```
## 21.2 compose.yml
```
# project name
name: docker-demo
services:
  # service name, container name will be [projectname]-[servicename]
  postgres:
    image: postgres:17
```
will create a default network with name [projectname]_default
## 21.3 docker compose restart
restart all containers
## 21.4 docker compose down
stop containers and delete containers
```
# also delete volumes
docker compose down -v
```
## 21.5 docker compose config
check file compose.yml
# 22. private image, use 'docker save' to get a .tar package, then use 'docker load' to install on your target server.
