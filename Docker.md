Dockerfile are the instructions for generating a docker image. Docker runs docker images to programs in the exact dependency environment specified by the dockerfile. 

## Basic Dockerfile
```
# Use the basic Python 3 image as our launching point
From python:3

# Add script to
ADD ./Hello.py ./

# Execute script
CMD [ "python", "./Hello.py" ]
```

## View Images
