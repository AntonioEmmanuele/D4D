1. First Register in DockerHub https://hub.docker.com/

2. Login to the docker HUB (FROM BROWSER)

3. Login (FROM THE TERMINAL):
        docker login
    The command will display a code and a link. 
    By opening the link from the browser, on which the account is accessed, it will be only 
    necessary to copy the code to complete the login. 

4. Build the image that you want to upload, in our case the one in the current directory.
    PseudoCommand:
        docker build -t your_dockerhub_username/ubuntu-x11-gedit:latest .
    Actual Command:
        docker build -t antonioemmanuele/bash_test .

5- After building the image, you can push it online: 
        docker push antonioemmanuele/bash_test

6- To test if the push was successfull:
    6.1- Remove the current image:
        docker rmi antonioemmanuele/bash_test
    6.2- Pull the image 
        docker pull antonioemmanuele/bash_test
    6.3- Now, by running docker images, you should be able to see  "antonioemmanuele/bash_test"
    6.4- Execute it : 
        docker run -it --rm antonioemmanuele/bash_test