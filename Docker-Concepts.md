# Key Concepts
* What problem does Docker solve ?
* Container vs VM
* Docker Concepts - 
* Repositories ,Images, Containers , Ports , Constraints, Volumes... 
* Running your first Docker Container 
* Understanding Docker Networks 
* Running multi tier solutions with Docker Containers 
* Cloud and Docker 
* Role of Containers in cloud computing 

## Consequences of using Docker 
**Scaling** - matter of spawning new Docker containers (not spawning new VM in VM world) 

**Updating new/old release** - matter of publishing new images or taking appropriate version

**No system dependencies** - all dependencies including code, runtime and libraries are part of image

**Reduce time required to setup and run application** - 

**Reduces/Eliminates the inconsistencies across the environments**
**Increases the resource density**  - Multiple docker containers running on same instance

## Getting Started with Docker 
Once installation is done we will review the Docker way of development using 
[https://docs.docker.com/get-started/part2/#your-new-development-environment](https://docs.docker.com/get-started/part2/#your-new-development-environment)

### Containers
* Images - Creating image, running image, pushing image , pulling image , Tagging image
* Dockerfile - Purpose , EXPOSE
* Tagging docker image
* Connecting to docker hub
* Publishing image,Pulling image, running container
* Container Commands - running container , running container in background , listing containers, stopping container

# Lab - Getting started with Docker 
For detailed instructions refer to 
[https://docs.docker.com/get-started/](https://docs.docker.com/get-started/)

We will setup the lab on AWS - EC2 and we will go through Part 1 to Part 5. Part 6 is for deployment on various platforms and we are already setting this up on EC2.


**For Setting up SWARM cluster for Part 4** of [https://docs.docker.com/get-started/part2/#your-new-development-environment](https://docs.docker.com/get-started/part2/#your-new-development-environment) refer this wiki as the instructions have been specifically edited to work with EC2 directly.

1. Launch another EC2 instance and ensure docker and docker-compose is installed. (We will create AMI and use it) 
2. On primary node execute 

`docker swarm init`

3. On WORKER node execute following.

`docker swarm join --token SWMTKN-1-1qz2w46i6juh1pkzdh4x8k77w4z2uda3l6vn90plj4sa1kns9c-5e3mce4509jwlrg1j3jzt46aa 172.30.24.48:2377`

If it works then we should get message like `This node joined a swarm as a worker`

4. Execute following command to get list of nodes

 `docker node ls`
5. Now deploy the application from SWARM Manager

`docker stack deploy -c docker-compose.yml getstartedlab`

This should deploy containers on two nodes 

6. Now you can access application from any of the node's public ip.

This is possible as the network you created is shared between them and load-balancing.

The reason both IP addresses work is that nodes in a swarm participate in an ingress routing mesh. This ensures that a service deployed at a certain port within your swarm always has that port reserved to itself, no matter what node is actually running the container.

![Routing Mesh of Docker SWARM](https://docs.docker.com/engine/swarm/images/ingress-routing-mesh.png)

7. Iterate the application and deploy

a) Modify the app.py html content and build the new image 
b) Publish the image as 

`docker build -t get-started:part3 .`

`docker tag get-started:part3  amodkadamcm/get-started:part3`

c) push the image to repository

docker push amodkadamcm/get-started:part3

8. Now run the new version as 

`docker stack deploy -c docker-compose.yml getstartedlab`

9. Verify if new service is deployed correctly or not by visiting the IP addresses of each one.

to get the list of services 

`docker service ls`

to get the containers which are running as part of the service


`docker service ps _<service id/name>_`

**For Part 5**

Ensure that the `/home/docker/data` folder is created before deploying stack.

# Lab - Managing Data in Docker 
1) Discuss the way data persists with Docker

Let us launch a docker container 

`docker run -it ubuntu  /bin/bash` 

you should connect it to the running container. 

Now create a folder `mkdir amod` and a file inside the folder `touch 1.txt` 
Now type `exit` from container.

Now connect to the running container using command

`docker exec -it <container_id> bash` 

and verify if the folder and file exists or not. It should exist.

Step 2 - Stopping and Starting Container

Stop the container 

`docker stop f45d075d7d38`

Start the container as 

`docker start f45d075d7d38` and connect to container as earlier and you will still see the earlier files.

Step 3 - Remove the container

`docker rm f45d075d7d38` and execute  `docker run -it ubuntu  /bin/bash` so as to launch new container. Check if earlier files exists or not ? It should not exist.

## Lab - Using volume mount

* Crate Volume , List volumes, mount volume , share volume across container, local driver 

Unlike a bind mount, you can create and manage volumes outside the scope of any container.

Create a volume: 
`$ docker volume create my-vol`

List volumes:
`$ docker volume ls`

`local               my-vol`

Inspect a volume:
`$ docker volume inspect my-vol`

`[`
    `{`
        `"Driver": "local",`
        `"Labels": {},`
        `"Mountpoint": "/var/lib/docker/volumes/my-vol/_data",`
        `"Name": "my-vol",`
        `"Options": {},`
        `"Scope": "local"`
    `}`
`]`

Remove a volume:

`$ docker volume rm my-vol`

**Sharing volume with Container**

The following example mounts the volume myvol2 into /app/ in the container

`$ docker run -d \`
  `--name devtest \`
  `--mount source=myvol2,target=/app \`
  `nginx:latest`

**Start a service with volumes**

The following example starts a nginx service with four replicas, each of which uses a local volume called myvol2

`$ docker service create -d \`
  `--replicas=4 \`
  `--name devtest-service \`
  `--mount source=myvol2,target=/app \`
  `nginx:latest`


If you start a container which creates a new volume, as above, and the container has files or directories in the directory to be mounted (such as /app/ above), the directory’s contents are copied into the volume. The container then mounts and uses the volume, and other containers which use the volume also have access to the pre-populated content.

To illustrate this, this example starts an nginx container and populates the new volume nginx-vol with the contents of the container’s /usr/share/nginx/html directory, which is where Nginx stores its default HTML content.

`$ docker run -d \`
  `--name=nginxtest \`
  `--mount source=nginx-vol,destination=/usr/share/nginx/html \`
  `nginx:latest`

Connect to this container and create a file in the /usr/share/nginx/html folder.

and if you create one more container and mount it you should see the newly created file as well as the content from `/usr/share/nginx/html `

`$ docker run -d \`
  `--name=nginxtesro \`
  `--mount source=nginx-vol,destination=/usr/share/nginx/html,readonly \`
  `nginx:latest`

if you go inside /usr/share/nginx/html folder and try to create a file it will show an error such as 

`touch: cannot touch 'inext.html': Read-only file system`

# Lab - Using _bind_ mount

**Start a container with a bind mount**

`$ docker run -d `

  `-it `

  `--name devtest `

  `--mount type=bind,source="$(pwd)"/target,target=/app `

  `nginx:latest`


**Use a read-only bind mount**

`$ docker run -d \`
  `-it \`
  `--name devtest \`
  `--mount type=bind,source="$(pwd)"/target,target=/app,readonly \`
  `nginx:latest`

**Configure bind propagation**

`$ docker run -d `
  `-it `
  `--name devtest `
  `--mount type=bind,source="$(pwd)"/target,target=/app `
  `--mount type=bind,source="$(pwd)"/target,target=/app2,readonly,bind-propagation=rslave `
  `nginx:latest`

In this example if you create /app/foo1 it will be copied to /app2/foo. Does it work ?

Using **tmpfs** mount

`$ docker run -d `
  `-it `
  `--name tmptest `
  `--mount type=tmpfs,destination=/app `
  `nginx:latest`

# Lab - Docker Networks

## Lab - Using bridge network

[https://docs.docker.com/network/network-tutorial-standalone/#use-user-defined-bridge-networks](https://docs.docker.com/network/network-tutorial-standalone/#use-user-defined-bridge-networks)

## Lab - Using Host Network

[https://docs.docker.com/network/network-tutorial-host/](https://docs.docker.com/network/network-tutorial-host/)

## Lab - Using Overlay Network

[https://docs.docker.com/network/network-tutorial-overlay/](https://docs.docker.com/network/network-tutorial-overlay/)

# Lab - Dockerize the application.

In this lab we are going to use the existing application. The application is setup on DEVELOPMENT environment.

We are going to refer the documentation provided at. Refer Part II. [https://docs.google.com/document/d/1c_p-F-gUXCBPVzvAESsdLD8XNKTherGJ8XgiCwB4UOI/edit?usp=sharing](https://docs.google.com/document/d/1c_p-F-gUXCBPVzvAESsdLD8XNKTherGJ8XgiCwB4UOI/edit?usp=sharing)

## Lab - Moving to AWS as a first step 
1) Launch EC2 server using `httpd-tomcat9-java8-codedeployagen281017 (ami-15e6456f)` which will work as a web server
This server should have Tomcat and Java preinsalled.

2) Launch EC2 server using `amod-mysqldb-codedeployagent - ami-4c3f1e5a` which will work as a DB server. This AMI have 

MySQL pre-installed.

Now connect to web server. Start web server

`/home/ec2-user/apache-tomcat-9.0.0.M9/bin/sh startup.sh`

Go to `http://<public-ip-of-ec2-instance>:8080/com.cloudmanthan.jersey.auth/loginjsp.html`

Enter username as 'amod.kadam' and password as 'password'. This does not work as it is trying to connect to DB which is not configured yet.

Now connect to DB server. 

Check if mysql is running or not on the server. 

`mysqladmin -u root -p status`

Password is `cloudmanthan`.

If it is running correctly then it should show us an output such as 

`Uptime: 794  Threads: 1  Questions: 4  Slow queries: 0  Opens: 33  Flush tables: 1  Open tables: 26  Queries per second avg: 0.005`

Alternatively you can execute following command 
`sudo  service mysqld status` 
which should show an output like the following

`mysqld (pid  2952) is running...`

Connect to mysql as `mysql -u root -pcloudmanthan` and run `show databases`.

This should show `cmtraining`as one of the database.

Select the above database as `use cmtraining`. This database have 'employee' as a table.

Now update the environment variable on WEB SERVER as.

`export DB_HOST=172.30.52.190` and stop and start the webserver.

`apache-tomcat-9.0.0.M9/bin/shutdown.sh`

`apache-tomcat-9.0.0.M9/bin/startup.sh`

Now if you go back to starting page you should be able to login to application.

# Lab - Dockerize the application

Ensure that Docker is installed on the node where you want to dockerize the application.

1. Copy WAR file to  `cp com.cloudmanthan.jersey.auth.war ~/dockertest/`
2. Create a Dockerfile  `vim Dockerfile`

Put following content in the Dokcerfile

`# Pull base image
From tomcat:8-jre8

# Maintainer
MAINTAINER "Amod Kadam <amod.kadam@gmail.com">

# Copy to image’s tomcat path
ADD com.cloudmanthan.jersey.auth.war /usr/local/tomcat/webapps`

3. Build Docker image
`docker build -t amod.kadam/tomcatwebserver10018 .` (note the . which indicates the current folder)

Run the container.

`#--rm = automatically remove container after it exits`
`docker run -it --rm -p 8081:8080 --name com.cloudmanthan.jersey.auth amod.kadam/tomcatwebserver10018/`

Now try to login to http://34.200.217.93:8081/com.cloudmanthan.jersey.auth/loginjsp.html

This is not working !

Also docker should have access to environment variables or values while it is running but that is not the case. So we will create a file `env.list` and will list all the variables.

DB_HOST=172.30.52.190
DB_PORT=3306
DB_NAME=cmtraining
DB_USER=amodkadam
DB_PASSWORD=cloudmanthan

and run the following command. 
`docker run --env-file env.list -it --rm -p 8081:8080 --name com.cloudmanthan.jersey.auth amod.kadam/tomcatwebserver10018`

Now if you go the URL on 8081 i.e. http://34.200.217.93:8081/com.cloudmanthan.jersey.auth/loginjsp.html you should be able to login.

This way we have two auth services running . One as on VM and another as a docker container.

We can run one more and many more following this approach achieving significant scale. 

`docker run --env-file env.list -it --rm -p 8082:8080 --name com.cloudmanthan.jersey.auth2 amod.kadam/tomcatwebserver10018`

Now if you go the URL on 8081 i.e. `http://34.200.217.93:8082/com.cloudmanthan.jersey.auth/loginjsp.html` you should be able to login.



# FAQ


## Is it possible to move a running container from one node to another ?









