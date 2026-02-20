contains command to creata [[Image]]

commands 
FROM *imagename*   
WORDIR dir -- it's default directory on container. relative paths will be started here
COPY *from to*
RUN *commands* -- commands that should be run inside a container, like a part of image configuration, creating a layer
CMD default command that is  started after container is loaded



to ignore files during copying use [[dockerignore]]