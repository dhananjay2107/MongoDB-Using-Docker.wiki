# What is Docker?
Docker is an open-source containerization platform by which you can pack your application and all its dependencies into a standardized unit called a container.
Containers are light in weight which makes them portable, and they are isolated from the underlying infrastructure and from each other container.
## Why Docker?
* Portability
* Reproducibility
* Efficiency
* Scalability
# Setup and References
[Download & install latest version of Docker Desktop](https://www.docker.com/products/docker-desktop/)

![Docker](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/Screenshot%202024-09-28%20130840.png)


[Browse for Docker images](https://hub.docker.com/)

[MongoDB image](https://hub.docker.com/_/mongo)
# Configuration
### Adding mongo image to Docker
1. Go to Docker and search for mongo and click on the pull button

![Add mongo image](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/add-mongo-image-from-docker.png)
![Add mongo image output](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/add-output.png)


2. Using docker pull command from the terminal

> Command -> `docker pull mongo`

![Add mongo image output](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/Screenshot%202024-09-28%20133832.png)


### Convert the image to a container

> Command -> `docker run --name mongo-demo -d mongo`

![Convert to container](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/convert-container.png)

![Convert to container](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/Screenshot%202024-09-28%20135411.png)

