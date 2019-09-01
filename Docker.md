# What is Docker
Dockerfile are the instructions for generating a docker image. A container is a runtime image. The dockerfile specifies the exact dependencies and environment which the container will run in. Docker is a container engine. A container engine allows a container to access the host's read-only libraries and kernel. 

## Basic Dockerfile
```
# Use the basic Python 3 image as our launching point
From python:3

# Add script to
COPY ./Hello.py ./

# Execute script
CMD [ "python", "./Hello.py" ]
```

## Basic Commands
Build image named [image] from Dockerfile in [path]. -t is the option for tag/name of the image.
```
docker build -t [image-name] [path]
```
Run image with tagged [tag]
```
docker run [tag]
```
