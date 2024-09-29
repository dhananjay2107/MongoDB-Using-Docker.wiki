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

`version: '3.8'
services:
  mongo:
    image: mongo
    container_name: mongo-demo
    environment:
      MONGO_INITDB_ROOT_USERNAME: mongoadmin
      MONGO_INITDB_ROOT_PASSWORD: mongodemo
    ports:
      - "27017:27017"

  python-app:
    build: .
    depends_on:
      - mongo
    environment:
      MONGO_URI: mongodb://mongoadmin:mongodemo@mongo-demo:27017/employeedb?authSource=admin
    command: python /app/mongo.py`

![Dockercompose](https://github.com/dhananjay2107/MongoDB-Using-Docker/blob/main/images/docker-compose.png)