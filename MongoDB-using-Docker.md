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


### (Optional) Combining the image addition and conversion to container along with setting the mongoDB configurations

> Command -> `docker run -d --name mongo-demo -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongodemo -p 27017:27017 mongo`

![Combining image & creating container & mongo configurations](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/Screenshot%202024-09-28%20141824.png)

### Verify the MongoDB connection and try connecting to mongo from the terminal

> Command -> `docker exec -it mongo-demo mongosh -u mongoadmin -p mongodemo --authenticationDatabase admin`

![Verifying Mongo Connection](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/Screenshot%202024-09-28%20152421.png)

### Verify through python code

> Command -> `python connect_mongo.py`

# Creating a Docker image to execute python scripts

### 1. Create a Dockerfile without any extension

`FROM python:3.8
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY connect_mongo.py .
CMD ["python", "connect_mongo.py"]`

![Dockerfile](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/dockerfile.png)

### 2. Create a requirements.txt file that includes all the python libraries to be used.

> Code -> `pymongo`

### 3. Create the image with the dockerfile

> Command -> `docker build -t my-python-app .` where my-python-app is the image name

### 4. Run the image in a new container

> Command -> `docker run --name my-running-app my-python-app` where "my-running-app" is the container name and "my-python-app" is the image name

### 5. (Optional) If there is no communication between the two containers then add the both containers to a network.

> Command -> `docker network create mongo-network`

> Command -> `docker run -d --name mongo-demo --network mongo-network -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=mongodemo -p 27017:27017 mongo`

> Command -> `docker run --name my-running-app --network mongo-network my-python-app`

In python script update
> Code -> `HOST = "localhost"` to `HOST = "mongo-demo"`


# Using Docker-compose for managing multiple containers

### 1. Create a file named docker-compose.yml with the container configuration

![Dockercompose](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/docker-compose.png)

### 2. Execute the docker-compose yml file with the command

> Command -> `docker-compose up --build`

# Creating Public and private Registry

## Use Docker Hub (Public Registry)

* Docker Hub is easy to use and works out of the box for public or private repositories (though private repositories have limited space on the free tier).
* You can push images and later you can pull them from any environment

### Steps to push images to Docker hub

* Login to Docker Hub:

> Command -> `docker login`

* Tag the Docker image

> Command -> `docker tag <image_name> <your_dockerhub_username>/<repo_name>:<tag>`

> Command -> `docker tag my-python-app myusername/my-python-app:latest`

* Push the image:

> Command -> `docker push <your_dockerhub_username>/<repo_name>:<tag>`

> Command -> `docker push myusername/my-python-app:latest`

* Pulling image:

> Command -> `docker pull <your_dockerhub_username>/<repo_name>:<tag>`

## Set up a Private Docker Registry

### Steps to push images to private Registry

* Create a docker-compose.yml file with the below contents:
> code -> `version: '3'
services:
  registry:
    image: registry:2
    ports:
      - "5000:5000"`

![Dockercompose](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/compose.png)

* Run the docker-compose file.

> Command -> `docker-compose up -d`

* Your private Docker registry will be running locally on port 5000. You can push and pull images to and from this registry.

* Tag the image and then push to private Registry

> Command -> `docker tag my-python-app localhost:5000/my-python-app:latest`

> Command -> `docker push localhost:5000/my-python-app:latest`

* Pulling image:

> Command -> `docker pull localhost:5000/my-python-app:latest`


# Quick Overview

* Introduction to Docker
* Docker Setup
* Adding image to Docker
* Creating containers
* Creating docker images
* Using docker-compose for managing multiple containers
* Creating public and private Registry