# Installing Docker on EC2

The instructions provided are based on [https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html#install_docker](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html#install_docker)

1. Connect to ec2 server.

2. _Update the installed packages and package cache on your instance._

`sudo yum update -y`

3. Install the most recent Docker Community Edition package.

`sudo yum install -y docker`

4. Start the Docker service.

`sudo service docker start`

5. Add the ec2-user to the docker group so you can execute Docker commands without using sudo.

`sudo usermod -a -G docker ec2-user`

6. Log out and log back in again to pick up the new docker group permissions. You can accomplish this by closing your current SSH terminal window and reconnecting to your instance in a new one. Your new SSH session will have the appropriate docker group permissions.

7. Verify that the ec2-user can run Docker commands without sudo.

`docker info`

8. Verify Docker version by 

`docker --version` 

It should display output similar to following.

`Docker version 17.09.1-ce, build 3dfb8343b139d6342acfd9975d7f1068b5b1c3d3`

9. Run hell-world image to verify if everything is setup correctly or not

`docker run hello-world`

# Installing Docker Compose

1. Get latest version of docker-comose

`sudo curl -L https://github.com/docker/compose/releases/download/1.19.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose`

2. Apply executable permissions to the binary:

`sudo chmod +x /usr/local/bin/docker-compose`

3. Verify installation

`$ docker-compose --version`
