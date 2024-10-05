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

```
docker pull mongo
```

![Add mongo image output](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/Screenshot%202024-09-28%20133832.png)

# Creating your own Docker image to execute python scripts

### 1. Create a Dockerfile without any extension

```
FROM python:3.8
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY connect_mongo.py .
CMD ["python", "connect_mongo.py"]
```

![Dockerfile](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/dockerfile.png)

### 2. Create a requirements.txt file that includes all the python libraries to be used.

```
pymongo
```

### 3. Create the image with the dockerfile

```
docker build -t my-python-app .
``` 
where my-python-app is the image name

# Creating private Registry

### Set up a Private Docker Registry along with Registry UI

* Create a docker-compose.yml file in the machine where we need to store the images. Include registry configuration and a registry UI configuration
```
version: '3'

services:
  docker-registry:
    image: registry:2
    container_name: docker-registry
    ports:
      - 5000:5000
    restart: always
    volumes:
      - ./volume:/var/lib/registry
  
  docker-registry-ui:
    image: konradkleine/docker-registry-frontend:v2
    container_name: docker-registry-ui
    ports:
      - 8080:80
    environment:
      ENV_DOCKER_REGISTRY_HOST: docker-registry
      ENV_DOCKER_REGISTRY_PORT: 5000
    restart: always
```

* In the main folder create a folder named 'volume' where the docker registry will get mounted for accessing

```
mkdir volume
```

* Run the docker-compose file.
 
```
docker-compose -f docker-compose.yml up
```

* Your private Docker registry will be running locally on port 5000. You can view all images from the ui.

![Registry UI](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/registryui.png)

### Push both mongo and my-python-app image to local registry

Steps to push images to private Registry

* Tag both the image

```
docker tag mongo:latest localhost:5000/mongodb:v1
```

```
docker tag my-python-app localhost:5000/my-python-app:v1
```

* Push the image
```
docker push localhost:5000/mongodb:v1
```
```
docker push localhost:5000/my-python-app:v1
```
Once pushing is completed you can view the images list in the local registry from the registry UI

![Registry UI after pushing](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/local-registry-push.png)

* Pulling image:
```
docker pull localhost:5000/mongodb:v1
```
```
docker pull localhost:5000/my-python-app:v1
```

Now the images will be pulled from the local registry


# Use Docker-compose to run both images

### 1. Create a file named docker-compose.yml with the container configuration
```
version: '3.8'
services:
  mongo:
    image: localhost:5000/mongodb:v1
    container_name: mongodb
    environment:
      MONGO_INITDB_ROOT_USERNAME: mongoadmin
      MONGO_INITDB_ROOT_PASSWORD: mongodemo
    ports:
      - "27017:27017"
    volumes:
      - ./mongo-data:/data/db

  python-app:
    build: .
    depends_on:
      - mongo
    environment:
      MONGO_URI: mongodb://mongoadmin:mongodemo@mongodb:27017/employeedb?authSource=admin
    command: python /app/connect_mongo.py

volumes:
  mongo-data:
```

### 2. Execute the docker-compose yml file with the command

```
docker-compose up --build
```

# Quick Overview

* Introduction to Docker
* Docker Setup
* Pulling images from docker hub
* Creating your own docker image
* Creating local Registry
* Pushing images to local registry
* Use Docker-compose to run both images