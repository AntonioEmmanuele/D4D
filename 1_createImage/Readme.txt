1. How to build this image (enter the 1_createImage from terminal)? 

Command:
    docker build -t bash_test:latest .

Explanation: 

Build an image, named bash_test with tag latest, using the current context ".". 

2. How to run ?

Command: 
    docker run -it --rm bash_test:latest

Explanation: 

Run a container executing the image bash_test:latest, keeping the stdin (-i) and a pseudo TTY (-t), open,
--rm, removes the container after the exit.

Some useful commands:

1- docker ps -a : Show all the executing containers in any possible state.
2- docker images: Show the list of all images in the system.
3- docker rm <containerId>: Removes a current running container.
4- docker rmi <imageId>:    Removes an image of the            
