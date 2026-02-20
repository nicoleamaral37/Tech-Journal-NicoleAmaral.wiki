## Docs
[How To Install and Use Docker on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

## How to create a super user Ubuntu 24.04 LTS
````
sudo adduser <name> 
sudo usermod -aG sudo <name>
````
## Setting IP address Via Netplan

[Tutorial](https://linuxconfig.org/setting-a-static-ip-address-in-ubuntu-24-04-via-the-command-line)

## Docker Commands

    docker run -d -P docker/getting-started
Run command in a new container, pulls image if not local, runs in detached mode and maps to a random port

    docker ps -a
To view all containers, -a flag shows stopped ones

    docker images
shows all local docker images

    docker-compose --version
shows docker compose version

    docker run --rm  archlinux:latest /bin/echo "blah"
Runs container based on the archlinux image, prints "blah", then terminates. 


### Docker Flags

[Reference](https://docs.docker.com/reference/cli/docker/container/run/)

-P : Publish All, publishes all exposed ports to random ports

-p <port>:<port> : Publish, specify the port mappings for a specific container 

-d : Detached, runs the container in the background like any other process

-a : Attached, Default, attaches the container to the current terminal session essentially taking it over.

-h : Hostname, set the hostname of container