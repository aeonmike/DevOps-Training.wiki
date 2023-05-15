# Docker Commands


`docker –version`

This command is used to get the currently installed version of docker

```
docker version
```

 
# Docker pull

Usage: docker pull <image name>
This command is used to pull images from the docker repository(hub.docker.com)

```
docker pull ubuntu
```

## How Pull Command works in Docker?

When we run the pull command from the command line, it first checks locally or on the host for the images and if the image does not exist locally then the Docker daemon connects to the public registry ‘hub.docker.com’ if there is no private registry mentioned in the ‘daemon.json’ file and pulls the Docker image mentioned in the command and if it finds the image locally then it checks for the updates and downloads newer version of the image. It actually matches the digest of the image behind the scene. Also, if we don’t mention the tag then it pulls the image with the ‘latest’ tag by default.


## Scenario: – Different ways to pull Docker images from Docker Hub.

1. Pull the ‘alpine’ image without any tag as shown below:

```
docker pull alpine
```

In the above example, we can see that if we don’t provide any tag, the Docker daemon pulls the image with the ‘latest’ tag by default and pull the image only if there is an image that exists with the latest tag.

Pull image with a specific tag, for example, we will pull the same ‘alpine’ image with a different tag i.e. ‘edge’ as shown below: 

```
docker pull alpine:edge
```

In the above example, we can see that we have specified the tag after ‘:’ so we can specify any tag that you want to download, it might be a version like 3, 3.12, 3.12.0, etc. We can browse the public repository for available tags of any image.

We can even pull images by digest. We can see that there is a key called digest when we pull the images in the above examples, so we can use that digest to pull the image as shown below: 

```
docker pull alpine@sha256:3e92a8388546f6b15943678d323afdbbf1d950368264e0317b45e469dfa81d53
```

In the above example, we have pulled the ‘alpine:edge’ image but using the digest and we have to use ‘@’ after image name instead of ‘:’. Pulling the image using digest is very helpful if the application is supported to any specific Docker image because there is a newer version of the same image and with the same tag is getting updated so the application might break.

Let’s pull another image named ‘ubuntu’ using tag and digest as shown below: –

```
docker pull ubuntu:20.04
docker pull ubuntu@sha256:bc2f7250f69267c9c6b66d7b6a81a54d3878bb85f1ebb5f951c896d13e6ba537
```

In the above example, we have first used the tag to download the image and then used the digest of the same image to pull the image and we can see the status that says ‘Image is up to date …..’ because we are pulling the same image.

## Scenario #1: Pull the Image from a Different Registry or Private Registry

As we know, the pull command downloads images from Docker hub by default, however, we can pull images from our private registry or any different registry, just we have to specify the path of that registry while pulling the image from that registry, for example, if we already have a registry running as a container on the same server, we can use below command to pull Docker images from that local registry.

```
docker pull localhost:5000/alpine
```
In the above snapshot, we can see that we have first mentioned the path of the registry followed by repository name and then tag and the path is nothing but the URL of that server without a protocol specifier (https://).

The important thing is the image must be available on the private registry. For purpose of this example, first tagged an existing alpine image with the name ‘localhost:5000/alpine’ and pushed it to the local registry.

## Scenario #2: Pull a Repository with all Available Tags

We can use the ‘–all-tags’ or ‘-a’ option to pull all images with different tags at once as the ‘docker pull’ command pulls only one image at a time by default and the command is shown as below: –

```
docker pull --all-tags alpine
```

In the above example, we can see that it has started downloading all the images with different tags from the ‘alpine’ repository. We can use the ‘ctrl+c’ keyboard shortcut to interrupt the pull. We can use the ‘docker image ls’ command to verify the same as shown in the below snapshot: –

```
docker image ls
```

## Scenario #3: Pull the Docker Images which is not signed and content-trust is enabled

We can use the ‘–disable-content-trust’ option to download unverified images as shown below: –

```
docker pull localhost:5000/alpine
docker pull --disable-content-trust localhost:5000/alpine
```

In the above snapshot, we can see that the first command thrown an error while pulling the image as the image is not verified and the ‘DOCKER_CONTENT_TRUST’ is enabled, however, when we use the ‘—disable-content-trust’ option, we can pull the image without any error. By default, it is disabled so to test this scenario we can use the ‘export DOCKER_CONTENT_TRUST=1’ command to enable it.

## Scenario #4: Pull the Image without any verbose output

We can use the ‘–quiet’ or ‘-q’ option to suppress the verbose output as shown below: –

```
docker pull -q nginx:alpine
```
In the above snapshot, we can see that output does not show the different layers that are downloaded or digest or status as we can see those if we pull the image without ‘-q’ option as shown in the below snapshot: –

```
docker pull nginx:alpine
```




# Docker run

Usage: docker run -it -d <image name>

This command is used to create a container from an image

```
docker run -it -d ubuntu
```

## Run the Container in the Foreground 

By default, when no option is provided to the docker run command, the root process is started in the foreground. This means that the standard input, output, and error from the root process are attached to the terminal session.

```
docker container run nginx
```

The output of the nginx process will be displayed on your terminal. Since there are no connections to the webserver, the terminal is empty.


To stop the container, terminate the running Nginx process by pressing CTRL+C.

## Run the Container in Detached Mode

To keep the container running when you exit the terminal session, start it in a detached mode. This is similar to running a Linux process in the background .

Use the -d option to start a detached container:

```
docker container run -d nginx
```
050e72d8567a3ec1e66370350b0069ab5219614f9701f63fcf02e8c8689f04fa


The detached container will stop when the root process is terminated.
You can list the running containers using the docker container ls command.
To attach your terminal to the detached container root process, use the docker container attach command.

## Remove the Container After Exit
By default, when the container exits, its file system persists on the host system.
The --rm options tells docker run command to remove the container when it exits automatically:

```
docker container run --rm nginx
```

The Nginx image may not be the best example to clean up the container’s file system after the container exits. This option is usually used on foreground containers that perform short-term tasks such as tests or database backups.


## Set the Container Name

In Docker, each container is identified by its UUID and name. By default, if not explicitly set, the container’s name is automatically generated by the Docker daemon.

Use the --name option to assign a custom name to the container:

```
docker container run -d --name my_nginx nginx
```

The container name must be unique. If you try to start another container with the same name, you’ll get an error similar to this:

docker: Error response from daemon: Conflict. The container name "/my_nginx" is already in use by container "9...c". You have to remove (or rename) that container to be able to reuse that name.

Run docker container ls -a to list all containers, and see their names:

```
docker container ls
Copy
CONTAINER ID  IMAGE  COMMAND                 CREATED         STATUS         PORTS   NAMES
9d695c1f5ef4  nginx  "nginx -g 'daemon of…"  36 seconds ago  Up 35 seconds  80/tcp  my_nginx
```
The meaningful names are useful to reference the container within a Docker network or when running docker CLI commands.


## Publishing Container Ports

By default, if no ports are published, the process running in the container is accessible only from inside the container.
Publishing ports means mapping container ports to the host machine ports so that the ports are available to services outside of Docker.

To publish a port use the -p options as follows:

```
-p host_ip:host_port:container_port/protocol
```

If no host_ip is specified, it defaults to 0.0.0.0.
If no protocol is specified, it defaults to TCP.
To publish multiple ports, use multiple -p options.
To map the TCP port 80 (nginx) in the container to port 8080 on the host localhost interface, you would run:

```
docker container run --name web_server -d -p 8080:80 nginx
```

You can verify that the port is published by opening http://localhost:8080 in your browser or running the following curl command on the Docker host:

```
curl -I http://localhost:8080
```

The output will look something like this:

```
HTTP/1.1 200 OK
Server: nginx/1.17.6
Date: Tue, 26 Nov 2019 22:55:59 GMT
Content-Type: text/html
Content-Length: 612
Last-Modified: Tue, 19 Nov 2019 12:50:08 GMT
Connection: keep-alive
ETag: "5dd3e500-264"
Accept-Ranges: bytes
```

## Sharing Data (Mounting Volumes)

When a container is stopped, all data generated by the container is removed. Docker Volumes are the preferred way to make the data persist and share it across multiple containers.

To create and manage volumes, use the -p options as follows:

```
-v host_src:container_dest:options
```

The host_src can be an absolute path to a file or directory on the host or a named volume.
The container_dest is an absolute path to a file or directory on the container.
Options can be rw (read-write) and ro (read-only). If no option is specified, it defaults to rw.
To explain how this works, let’s create a directory on the host and put an index.html file in it:

```
mkdir public_html
echo "Testing Docker Volumes" > public_html/index.html
```

Next, mount the public_html directory into /usr/share/nginx/html in the container:

```
docker run --name web_server -d -p 8080:80 -v $(pwd)/public_html:/usr/share/nginx/html nginx
```

Instead of specifying the absolute path to the public_html directory, we’re using the $(pwd) command, which prints the current working directory .

Now, if you type http://localhost:8080 in your browser, you should see the contents of the index.html file. You can also use curl:

```
curl http://localhost:8080
```

## Testing Docker Volumes

Run the Container Interactively
When dealing with the interactive processes like bash, use the -i and -t options to start the container.

The -it options tells Docker to keep the standard input attached to the terminal and allocate a pseudo-tty:

```
docker container run -it nginx /bin/bash
```

The container’s Bash shell will be attached to the terminal, and the command prompt will change:

```
root@1da70f1937f5:/#
```

Now, you can interact with the container’s shell and run any command inside of it.

In this example, we provided a command (/bin/bash) as an argument to the docker run command that was executed instead of the one specified in the Dockerfile.




# Docker ps

This command is used to list the running containers

## List all containers whether it is running or not.

Solution: We have to use the ‘-a’ or ‘–all’ option with the ‘docker ps’ command as below: –

```
docker ps -a
docker ps –all
```

Explanation: In the above snapshot, we can see that there are 5 containers because if you see the first snapshot where containers were created, I have run the same command twice.


## Docker ps filter

Use the ‘-f’ or ‘–filter’ option to filter out the specific container.

Let’s filter out the container based on its container ID as below: –

```
docker ps -a -f "id=355b1893e282"
docker ps -a -f "id=35"
```

Note: – In the above snapshot, we have used the ‘-a’ flag as well to list the container even if it is not running. It is recommended to use the ‘-a’ flag with a filter. We can also use the short ID, but it must be unique.

We can also filter the containers based on their name as below: –

```
docker container ls -a -f "name=test-con1"
docker container ls -a -f "name=test"
```

Note: – we can use a few keywords of the container name, and it will output the containers if the Docker daemon finds any container having those keywords in the name.

```
docker container ls -a -f "name=t"
docker container ls -a -f "name=con"
```

We can use labels to filter the containers if containers have labels on them, so let’s create two more containers having labels on them.

```
docker run -d --label type=web nginx
docker run -d --label env=prod ubuntu sleep 3600
```


```
docker ps -f "label=env"
docker ps -f “label=type”
docker ps -f “label=type=web”
```

Explanation: In the above snapshot, we can see that we can list the containers which have a specific label; for ex., the first and the second commands show all the containers which have label “env” and “type” respectively on it regardless of the value and the third command shows all the container which has label “type” and the value of the label “type” must be “web”.

We can also filter the containers based on their image name, image ID, tags, and layers.

```
docker ps -a -f ancestor=alpine
docker ps -a -f ancestor=3fd9065eaf02
```

## Docker ps formatting display

Format the output of the ‘docker ps’ command using the GO template with the format option.

Let’s display only the container ID as below: –

```
docker ps --format {{.ID}}
docker ps -a --format {{.ID}}
```

We can output more than one field; just we need to add that field as below: –

```
docker ps -a  --format "{{.ID}} {{.Names}}"
```

We can use the ‘\t’ to make some space and also provide any symbol in between to make the output pretty as below: –
docker ps -a --format "{{.ID}} -> \t {{.Names}}”


We can output the fields that are not visible by default as well and use the ‘table’ directives to show the headers in the output as shown below: –

```
docker ps -a --format "table {{.ID}} \t {{.Names}} \t {{.Labels}} \t {{.Size}}"
```

In the above snapshot, we can now see the field headers as well.


If we have a situation where we want to display the last n number of containers that are created, we can use the ‘-n’ option as below: –

```
docker ps -n 2
```

Note: – It includes stopped containers as well, so there is no need to specify the ‘-a’ flag.


## List the latest created container.

Solution: We can use the ‘-l’ option to list the lastest created container as below: –

```
docker ps -l
```
Sometimes data of few columns get truncated because of screen size. List the containers without truncating the columns’ data.

Solution: We can use the ‘–no-trunc’ option to show all columns’ data as below: –

```
docker ps -n 2 --no-trunc
```
Note:- We can use this option with other options as well, like format, filter, etc.


## Show only the container ID of the containers.

Solution:  We can use the ‘–quiet’ or ‘-q’ option to list only container ID as below: –

```
docker ps --quiet
docker ps -a --quiet
```

Show the size of the container without using the ‘format’ option.

Solution: We have separate options ‘–size’ or ‘-s’ to list the size of the container.

```
docker ps -a -s
```

This command is very useful while doing troubleshooting, mostly useful with the ‘filter’ option.
It helps to output the list of containers as per our need using the ‘format’ option that we can use for reporting purposes.
It has multiple options that can be used together to filter and format the list of containers.


# Docker exec

Usage: docker exec -it <container id> bash
This command is used to access the running container

It will be very difficult to run the external command on top of the running docker container. If the container is already in a running state (in the background). To run the command on the running docker container, we need to use the special keyword, i.e. exec. It is also known as the executable command option. To run the command, we need to define the running command in a specific order or follow the specific syntax.

In the same, we need to define the multiple keywords or the options like exec, different options, container id, commands (that need to be executing on top of the running docker container), different types of arguments, etc. Then, as per the provided inputs, the docker exec command will consider the different options and the arguments. Then, it will take the command which is available in the docker exec command and run on the specific running container (the container ID that we have maintained the exec command).

## Exec into docker container: List the files on running docker container.

In the docker environment, we are able to list the file contents on the running docker container.

```
docker exec 7e20c58dcd17 ls /
```

Explanation :

As per the above command, we are running the “ls” command on the running docker container, i.e. “7e20c58dcd17”.
Exec into docker container: Create the file on the running docker container.
In the docker environment, we are able to create the new file on the running docker container.

```
docker exec 7e20c58dcd17 touch /test_file
```

Explanation:

As per the above command, we are creating the “test_file” on the running docker container, i.e. “7e20c58dcd17”.
Exec into docker container: List the number of process on the running docker.
In docker, we are able to list out the number of the running processes. Here, we need to use the exec command utility.

```
docker exec 7e20c58dcd17 ps
```

As per the above command, we are using the exec command. With the help of the exec command, we are running the “ps” command on top of the running docker container, i.e. “7e20c58dcd17”.

# Docker Backup

Creating the backup of the docker container.
In the docker environment, we are creating the docker container backup.

```
docker commit 8bc5ff47b4db centos:ver1
```

Explanation:
As per the above command, we are doing the docker container “8bc5ff47b4db” backup.

## list backup images

```
docker images
```

## Remove one or more containers.

Step 1: Create three containers; one should be in the exited state, and the other two must be in running state as below:

```
docker run -d ubuntu
docker run -d nginx
docker run -d nginx
```

each run of container will create / generate its name


Step 2: Let’s try to delete all the containers at once as below:

sample if the container generate this name for each

```
docker rm gallant_volhard brave_borg reverent_bell
```


In the above snapshot, we can see that the only exited container got deleted. However, the other two running containers did not get deleted. Therefore, we can see that those containers are still running in the below snapshot.


```
docker ps -a
```

We have now two ways to get rid of these containers, either we stop the container first and then delete it or use the ‘-f’ flag to remove the container forcefully.

## Step 3: Let’s stop the ‘gallant_volhard’ container and delete it as below:

```
docker stop gallant_volhard && docker rm gallant_volhard
```

We got the container name two times because we have used two commands at the same, the one is to stop the container and the second one is to remove it.

## Step 4: Let’s forcefully remove the container using the ‘-f’ flag as below:


```
docker rm -f brave_borg
```

## Remove linked containers and links.

Step 1: Let’s create a linked container using below the commands:

```
docker run -d --name my-db mysql sleep 3600
docker run -d -P --name my-web --link my-db:db nginx
```

Step 2: Delete the containers running under link /my-web and /my-db as shown below:

```
docker rm -f /my-web
docker rm -f /my-db
```

## Delete the containers

In the above snapshot, we can see that we have to the ‘-f’ flag as it is going to remove the container, and if we don’t use that flag, then it will throw an error that the running container cannot be removed.

Step 3: We can only delete the link between the containers as well using the below command:

```
docker rm -l /my-web/db
```

only delete the link between the containers as well

Explanation:
In the above snapshot, we recreate the linked containers and checked that link using the ‘inspect’ command. After that, we removed the link using the ‘-l’ flag, and we can that there is no link available now; however, containers created earlier are still running.

## Delete the attached anonymous volume while deleting the container.

Step 1: First, we need to create a container with an anonymous volume attached to it to accomplish this scenario. Here is the command to create a container with anonymous volume:

```
docker run -d -v /root --name test-cont alpine
```

Step 2: Now, we can use the ‘-v’ option to delete the container as well as associated anonymous volume to the container as shown below:

```
docker rm -v test-cont
```

Output:
we can use the ‘-v’ option

In the above example, we can see that there was no volume before creating the container, and there is a volume created after container creation.

That volume is anonymous volume, so we have used the ‘-v’ flag to remove the anonymous volume along with the container.


## Delete all containers that are in exited state.

We can use the ‘docker ps’ command to query the exited containers first, and then we can pass it to the ‘docker rm’ command as below:


```
docker ps -a
```

Delete all containers
Code:

```
docker rm $(docker ps -a -q)
```

Explanation:

In the above snapshot, we have a few stopped containers and one running container, and when we ran the command, it deleted all the stopped containers but not the running one; however, if we use the ‘-f’ option, then it will delete all the containers exits on the host.

It is an easy and quick way to remove containers as compared to the ‘docker container rm’ command.
We do not have to clean up the anonymous volumes as it removes those volumes along with the container; if we use the ‘-v’ option, that is cool.


# Dockerfile

Dockerfile is used to build Docker Images. It is a simple text file that consists of a set of instructions or commands that is executed by an automated build process in steps from top to bottom. It is used to create our own Docker image and mostly we use aparent Docker image to build our own Docker image however, we can create a base image as well. The name of the Dockerfile must be ‘Dockerfile’ else Docker daemon will throw an error and it is case sensitive. We use the ‘docker build’ command to create a Docker image from a Dockerfile.

## How Dockerfile works in Docker?

Given below shows how Dockerfile works in Docker with an example.

```
FROM ubuntu
ENV APP nginx
RUN apt-get update && apt-get install -y APP
WORKDIR /var/www/html/
ADD index.html ./
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Let’s see each instruction of Dockerfile mentioned in the above sample Dockerfile:

```
1. FROM
```

Most of the time we use an official image on which we are going to build our Docker image so that it is the base of our Docker image. If we want to create a base image, we use ‘FROM scratch’ in the Dockerfile. In the above Dockerfile, ‘ubuntu’ is used as a base image, which is called parent image. Other instruction mentioned in the Dockerfile is going to modify this Docker image.

```
2. ENV
```
It is used to set the environment variable while creating a Docker image. It has key-value pairs and we can set multiple variables using “<key>=<value>”. If we do not use equal (=) sign then it allows a single variable as shown in the above Dockerfile.

```
ENV key1=”value1” key2=”value2” \
key3=”value3”

ENV key1 value1
ENV key2 value2
ENV key3 value3
```

```
3. RUN
```
RUN instruction is used to execute shell command in the new layer and commit the result in a new Docker image. We can run separate long or complex RUN instruction in multiple lines using a backslash as below:


```
RUN apt-get update && apt-get install –y \
package1 \
package2 \
package3
```

```
4. WORKDIR
```

It changes the current working directory in the Docker image and that can be utilized by further instruction. In the above example, working directory has been changed to “/var/www/html” and then in the next instruction we use ‘.’ to specify that add the file ‘index.html’ to the working directory that is “/var/www/html”.

```
5. ADD
```

It is used to add files from local host to the Docker image. COPY instruction has similar functionality however, ADD has some other features as well like tar extraction and remote URL support. In the above Dockerfile, index.html file from localhost has been added to the current working directory of Docker image.

Note: index.html file must present in our current working directory locally else build will fail.


```
6. EXPOSE
```
EXPOSE instruction tells about the port on which a container listens for connections. It does not expose the port while building the image. It provides a general information about the port if we run a container using this image. In the above example, the container will listen on port 80 if it is created using the image that is built by above Dockerfile and that must be exposed while creating a container to access it externally.

```
7. CMD
```
It defines what would get executed when a container gets created using the Docker image or simply it provides default for an executing container. We should define only one CMD in a Dockerfile, however if we define multiple CMD instructions in a Dockerfile, then only last CMD will get executed. Also if we specify any command while running the container, the specified command will take precedence and CMD instruction will not get executed.

We can use ENTRYPOINT instruction that allows creating an executable container. It has two forms, one is ‘exec’ and another one is ‘shell’ form. If we pass command line argument while running the container using ‘docker run <image>’ command, specified command gets appended after all elements in an exec form ENTRYPOINT. We use the flag ‘–entrypoint’ to override the ENTRYPOINT instruction while running the container using ‘docker run <image>’ command.

Let’s build the Docker image using above sample Dockerfile using below command:

Syntax:


```
docker build -t <image_name>:<image_tag><path_of_Dockerfile>
```

Example:

```
docker build -t my_nginx .
```

Note: If we do not provide any tag, docker daemon adds the ‘latest’ tag to the image and use ‘.’, if Dockerfile is located in working directory else provide full path of the Dockerfile.

Explanation:

In the above snapshot, it is cleared that build has total 7 steps and it is equal to the number of instructions specified in Dockerfile which means each instruction is getting executed one by one.

Step 1: Docker daemon searches for the image mentioned in the FROM instruction i.e. ubuntu, if the image is not available locally it downloads from the hub, in above case ubuntu already exists locally.

Step 2: Set environment variable APP to nginx.

Step 3: Updates the OS and install nginx.

Step 4: Changes the working directory to ‘/var/www/html’.

Step 5: Copy local ‘index.html’ file to Docker image to ‘/var/www/html’.

Step 6: It shows PORT 80 needs to be exposed to access it externally.

Step 7: This is the last step that sets the default command that runs the nginx daemon as a background job when any container gets created using this Docker image.

Note: In each step, there is one intermediate container and an image is getting created. It uses cache as well to make build faster as seen in step 2. If we run the build again after making changes to any instruction or adding a new instruction to the Dockerfile, then docker daemon only creates a new container and image for the instruction which is altered or for newly added instruction.

## Advantages of Dockerfile

Given below are the advantages :

It saves our time by automating all the steps with sets of instructions that gets executed during the build so we do not have to manually make the changes to the container and commit it.

We can keep Dockerfiles on any source control management tools like git, svn, etc. and take advantage offered by those tools like version control, branching, etc.

We can share Dockerfile easily with other teammates or groups even if we do not have a central registry for images.
Each instruction in Dockerfile creates a layer in the Docker image that is useful to understand what image is doing behind the scene by checking the history of the image. It also helps in faster image building by using cache.


# Docker Network

Docker network host is a default network driver used in Docker when we don’t want to isolate the container’s network from the host, which means the container will share the host’s networking namespace. There is no IP-address assignment is made to the container in this network mode. In this mode, port-mapping options such as ‘-p’, ‘-publish’, ‘-P’ and ‘–publish-all’ is ignored, which means we cannot publish any port for the container or in other words, published ports are discarded by the Docker daemon when using host network mode.

```
docker run -d --network host --name my_con nginx:alpine
```

## How to work with network host in docker?

We have to use the ‘–network’ option and specify ‘host’ as an argument to use the host network driver while running a container. As we know now, the container does not get any IP address assigned when using the host network driver that means if we bind to port 80 to a running container and the container is using the host network, then the application running inside the container is available on port 80 on the host’s IP address, it also means we cannot bind the same port to two different containers. Host network mode is used to optimize performance as it does not require network address translation. This driver only works on Linux hosts, and it is not supported on Docker Desktop for Mac, Docker Desktop for Windows, or Docker EE for Windows Server.

We can use this network mode for a swarm service as well; however, it includes some extra limitations; for example, if we bind a service container to port 80, then Docker daemon only runs one service container on a given swarm mode.


Let’s understand it with a few examples: 

## Example #1
To list the host network in Docker, we can use the below command: –

```
docker network ls --filter driver=host
```

Docker network host output 
Explanation: In the above snapshot, we can see that we have a host network named ‘host’.

## Example #2
We have to use the below command to connect the host network to a container while running: –

```
docker run -d --network host --name my_con nginx:alpine
```
Explanation: In the above example, we have created a container named ‘my_con’ with the ‘nginx:alpine’ Docker image and used the host network.

## Example #3
Let’s try to create a new host network using the below command and see what happens.

```
docker network create host2 --driver=host
```

Explanation: In the above example, we have tried to create a host network named ‘host2’; however, it did not work as we can only create one host network locally.


## Scenario: Create an nginx container and try to access it externally without exposing the port.

Step 1: First thing first, let’s create a container using the Docker image named ‘nginx:alpine’ as shown below:

```
docker run -d --network host --name my_nginx nginx:alpine
```

Explanation: In the above example, we have created a container ‘my_nginx’ and attached the host network.

Step 2: Let’s try to access nginx on port 80 from the localhost.

```
curl http://localhost:80
```

Explanation: In the above snapshot, we can see that the nginx server is easily accessible locally on port 80 without exposing any port from the host to the container. It is because the host network is directly shared with the container.

Step 3: Now, let’s create another nginx container and see if it is possible or not.

```
docker run -d --network host --name my_nginx2 nginx:alpine
```
Explanation: In the above snapshot, we have tried to create another container named ‘my_nginx2’; however, if we check the container status, it is in exited status as shown in the below snapshot: –

Let’s check the logs to understand the reason. So, in the below snapshot, it says, ‘Address in use’ because port 80 is used by an already running container.

Note: We cannot run more than one container which is listening on the same port while using host network mode; however, we can run a container that is listening on a different port.

## Advantages

It is useful to improve the performance of the container as it bypasses network address translation.
We can also use this network in Docker swarm as well by passing option ‘–network host’ to the ‘docker service create’.
If we have to run a container that needs to handle a large range of ports because ‘userland-proxy’ is not created for each port.

# Docker Volume: Persistent Storage

Docker volume is a storage mechanism that is used for persistent data storage generated by Docker containers. Docker volumes are managed by Docker itself. It is better to store data in a volume rather than storing it in a container’s writable layer as it does not increase the size of the container; also, containers are ephemeral, which means container lifetime is short, and containers get destroyed, and so the data as well. Docker volume can be shared with more than one container.

Syntax:

```
docker volume COMMAND
```

Commands of Docker Volume

Below are the different commands of Docker Volume:

```
1. create: It is used to create new volumes.
```

```
2. ls: It is used to list all the volumes in a namespace.
```

```
3. inspect: It is used to know more about any of the volumes.
```

```
4. rm: It is used to remove any volume if it is no longer required.
```

```
5. prune: It is used to remove all unused volumes.
```


Command:

```
docker volume --help
```

Command:

docker volume COMMAND --help

Below is the example:

Command:

```
docker volume create --help
```


## How Does Volume Work in Docker?

We use the ‘-v’ or ‘-volume’ option to mount the Docker volume to standalone containers, and the ‘–mount’ option is used for swarm services only. However, we can use the ‘–mount’ option with the standalone containers as well in Docker version 17.06 and newer. The ‘–mount’ is simpler than ‘-v’ as it is more explicit and verbose. We must use the ‘–mount’ flag while mounting the volume to the container if we want to specify a volume driver.

Let’s understand the syntax of each flag:

```
1. -v or –volume: 
```

It has three fields separated by (:). The first field is the name of the volume and the second field is the path of the file or folder in the container where we are going to mount the volume, and the third one is optional that specify the access mode of the mounted file. We must follow the field order correctly in this option.

Below is the example:

```
-v my-vol:/etc/:ro
```

In the above example, ‘my-vol’ is the name of the volume, and ‘/etc/’ is the folder inside the container, and access mode is read-only.

```
2. –mount:
```

 It has key-value pairs, and it is separated by commas.

Below keys are used in this option:

type: This key specifies the type of the mount like bind, volume, or tmpfs. Here, we are discussing Docker volume, so the type of the mount will be volume.

source: It specifies the source of the mount, which means any path on the host; however, for named volume, we specify the name of the volume. It might be specified as ‘source’ and ‘src’.

destination: It specifies the path where we want to mount the file or directory in the container. It can be specified as ‘destination’, ‘dst’, or ‘target’.

volume-opt: This option can be used multiple times; it also takes key-value pair, which is consists of an option name and its value.

volume-driver: we can specify the volume driver using this option.
Examples to Implement Docker Volume


## Below are the examples of Docker Volume:

Scenario: We will create a volume first and verify it, and then we will check the all details about the newly created volume. We will then mount this volume to a container and then create a test file in the container at the location where we mounted the volume. We will then mount the same volume to different containers and check the test file over there to verify it worked as expected. Let’s get started.

1. Create a new volume named ‘my-vol’ and list it as below.

```
docker volume create my-vol
docker volume ls
```

2. Check all details of this volume using the ‘inspect’ command as below:

Command:

```
docker volume inspect my-vol
```

Explanation: The ‘Mountpoint’ is the location where the files or folders going to store actually. So if we browse that location, there is nothing right now. we will populate the data after mounting it to any container; then, if we browse this location, we will get the files or folders over here that we have created at the mounting location in the container.

3. Now, mount this volume to a container using the ‘-v’ flag and connect to the container using the ‘docker exec’command, create a new test file ‘test.txt’. Stop and delete this container and create a new container and connect the same volume to this container. Again, execute this new container and check if the file is available or not in this newly created container as below:

```
docker run -d -v my-vol:/root --name my-cont alpine sleep 3600
docker exec -it my-cont sh                  (Note: - we can use container ID as well.)
/  # cd /root
~ # echo “This is a test file” > test.txt
~ # cat test.txt
~ # exit
```

```
docker container stop my-cont && docker container rm my-cont
```

```
docker run -d --mount source=my-vol,target=/etc/ --name my-cont2 alpine sleep 3600
```

```
docker exec -it my-cont2 sh
/  # cat /etc/test.txt
/  # exit
```
Explanation: In the above snapshot, we can see that the file is available even after the first container got destroyed.

4. If we want to see the above file without mounting it to any container as discussed in the explanation of point 2, then we have to browse the ‘Mountpoint’ of the volume as below:

Command:

```
sudo cat /var/lib/docker/volumes/my-vol/_data/test.txt
```

5. Let’s assume that this volume is no longer required and can be deleted; we can do so using the ‘rm’ command as below:

Command:

```
docker volume rm my-vol
```

Note: we can only remove volume if it is not in use; else, we need to use the ‘-f’ option.
Output:

```
‘rm’ command Example
```

```
docker container rm my -cont2
```


6. If there are multiple volumes that need to be deleted, we use the ‘prune’ command to delete all unused volumes at once as below:

```
docker volume prune
```

```
delete all unused 
```

Explanation: In the above example, we have created 3 new volumes and did not attach any container to them it so we can use the ‘prune’ command to delete all the three volumes at once.

## Advantages of Docker Volume

We can attach volumes on both types of containers, whether it is a Linux and Windows container.
We can store volumes on separate hosts or any remote hosts or cloud providers, encrypt the contents of volumes or add more functionality using volume drivers.
We can share volumes among multiple containers safely; backup and migration of volumes are also easy.


# Docker Images

Docker Images consist of one or more read-only layers that include our application code, libraries, and dependencies needed to run the application. In other words, Images are immutable files that mean we cannot make changes to the existing image directly; either we need to re-write the Dockerfile and re-build the Docker Image with a new Dockerfile or run a container using the image and then make changes inside the container and commit the running container as a Docker Image. There are official Images available for popular OS and software such as Ubuntu, CentOS, nginx, nodejs, etc., on hub.docker.com, which is a public repository for Docker Images provided by Docker. Anyone can pull a Docker image from it; however, you must have an account on hub.docker.com in order to push images to hub.docker.com.

## How do Images Work in Docker?

As mentioned above, an image consists of multiple layers; let’s understand it with an example. We want to create our own nginx Docker Image.  It will consist of the below layers: –


```
docker build -t <name of the docker image>:<tag> <path of the Dockerfile>
```


```
docker build -t my_nginx .
```

Explanation

The above command will build a new Image with the name my_nginx, and the daemon considers the ‘latest’ tag as it is not specified and check the current working directory for Dockerfile.

It will download an ubuntu image first and run an intermediate container using ubuntu Image
Update the ubuntu image and commit a new intermediate Image and remove the intermediate container.
Run a new intermediate container using Image committed in step 2.
The same process will continue till the last line of the Dockerfile.
The last committed Image will be the final Image, and the daemon will give it a name and tag.
Below is the syntax to manage the image: –

```
docker image <command>
```

snapshot of all commands that we can use with Docker Image: –


## How to Display Docker Images?

Commands to display images that are available on host locally, all below commands will give us the same output: –

```
docker image ls
```

There are multiple options that we can use with the above command. For example, if we want to list all images, including intermediate images, we need to use -a option with the above commands: –

Here is a snippet of all options available to display Images: –


## How to Download Docker Images?

We use the pull command to download Images locally.

```
docker pull <image_name>
```

```
docker pull ubuntu
```

The above command will pull ubuntu Image from hub.docker.com to localhost. It will pull the image that has the latest tag as shown in the below snapshot: –

If we have to download a specific tag or version of any Image, we need to specify the tag while pulling the Image.

Syntax

```
docker pull <image_name>:tag
```

```
docker pull ubuntu:xenial
```

The above example will download Ubuntu image which has a xenial tag with it as shown in the below snapshot: –


If we have a private registry, then we need to give the registry name, most probably the hostname on which the 
registry container is running. Let’s understand it with an example.

1. First, we need to create a private registry using the below command: –

```
docker run -d -p 5000:5000 --restart always --name registry registry:2
```


Explanation: – above command creates a container with an image registry and expose it to port 5000 on the host as well as inside the container and set the restart option to always, which means the daemon will restart the container every time if the container is not running.

2. Retag existing Docker image with localhost:5000 as below: –

```
docker image tag ubuntu localhost:5000/ubuntu
```

Explanation: – above command retags the exiting ubuntu image with localhost:5000/ubuntu as we have exposed the container to localhost on 5000 port.

Note: – Docker image name must start with localhost:5000, and after / we can name it as we want, here we keep ubuntu itself.

3. Let’s push the image to our private registry: –

```
docker push localhost:5000/ubuntu
```

Explanation: – above command pushes the newly tagged Docker image to our private registry that is running as a container.

4. Now we remove the Docker image available locally: –

```
docker image rm localhost:5000/ubuntu
```
Explanation: – above command will untag the ubuntu Images that we have just tagged in the above step; however, we have already pushed this image to our private registry so we can run a container using ‘localhost:5000/ubuntu’.

5. Run a container using ‘localhost:5000/ubuntu’ as shown below: –

```
docker run -d localhost:5000/ubuntu sleep 3000
```

Explanation: – In the above snapshot, you can see daemon is pulling the image from ubuntu instead of library/ubuntu. Below are the containers that are running currently. We can see one of them is running using the ‘localhost:5000/ubuntu’ image.

## How to Remove Docker Images?

We can remove any Docker Images using the ‘rm’ command if it is not referenced by any container; however, we can force remove the Images even if it is referenced by any container.

Syntax

```
docker image rm <image_name>
```

or

```
docker image rm <image_id>
```

Example

```
docker image rm alpine
docker image rm 82f67be598eb
```

Explanation: – In the above snapshot, the alpine Docker image has been removed with the latest tag. Remember, if we don’t specify the tag, it will take the latest tag. In the below snapshot, we have an alpine image with tag 3.9; if we try to remove it with the command ‘docker image rm alpine’, it will throw an error ‘No such image: alpine’; either we need to specify the tag or remove using Image ID as below: –

```
docker image rm alpine:3.9
```

or

```
docker image rm 82f67be598eb
```

As mentioned above, we can remove the Images even if it is referenced by any container that might be in the running or excited state. We have to use -f to forcefully remove any Docker Image as below: –

Syntax

```
docker image rm -f <image_name>or<image_id>
```

Example

```
docker image rm -f ubuntu
```

In the above snapshot, we can see there is a container referencing the ubuntu image, and if we try to simply remove the image, the daemon is complaining about conflict; however, in the next command, using the -f  option able to remove the ubuntu Image.

## Advantages

1. Portability – Images are portable as it includes all the required dependencies and libraries to the application, so it runs exact same way on any platform like Linux, Windows, Cloud and even Raspberry Pi.

2.  Lightweight – It has a multi-layer file system that makes images extremely lightweight because each layer includes only differences from other layers.

3.   Consistency – Images have powerful characteristics of inability to change; that’s called immutability. It is very useful while testing new features of any application as it is not going to break our existing image. If something goes wrong, we can run the application again using the existing image as that is unchanged. Immutability also provides the consistency that means if the application is running as expected in the test environment, then it is going to run in the same manner in other environments as well.

4.   Sharing – We can store Images in a repository. We have a public repository hub.docker.com provided by Docker itself; however, we can create our own repository on hub.docker.com and keep our Images privately if we want. We can create our own private registry as well. It helps us to share images more easily

5.   Secure – Docker Images are secure. Every Image has its hash value. We can also digitally sign the Images, so if someone tries to run a container using an unsigned image, the daemon is not going to start the container.



# Docker Logging

Docker Logging helps to troubleshoot errors related to Docker. It is a mechanism to debug the issues if occured in our Docker environment. For example, if Docker daemon or any container running on Docker is not starting up properly then we need to check the logs to know what is causing the issue. Docker has two levels of logging one is at the Docker daemon level and another one is at the container level.

## How does Logging work in Docker?

Docker has multiple mechanisms to log information from running containers and services. We say these mechanism logging drivers. There is a default logging driver, already configured for each Docker daemon that is used by containers if we do not configure it to use any different driver. There are also logging driver plugins other than built-in logging drivers that we can implement to extend and customize Docker’s logging capabilities.

We need to update the ‘daemon.json’ file to explicitly configure the default logging driver to any other logging driver, the ‘daemon.json’ file is located in /etc/docker/ on Linux hosts or c:\programdata\docker\config\ on windows server hosts. We can set options in the daemon.json file as json object with the key ‘log-opts’ if logging driver allows doing so. We use the ‘docker log’ command to check the logs generated by any container.


1. Docker logging at daemon level

Daemon level docker logging is used to fix issues and errors that are generated by Docker daemon itself.

There are four levels of logging available at the daemon level.

Debug: It provides each and every possible information generated by the Docker daemon process.
Info: It provides all types of information and errors generated by the Docker daemon process.
Error: It provides all the errors generated by the daemon process.
Fatal: It only provides details about all the fatal errors generated by the deamon process.
We can enable Docker daemon logging by command or editing the ‘daemon.json’ file. We need to stop the Docker process in either case.

Let’s do it by the command first. So first we need to stop the Docker daemon process using the below command:

```
sudo service docker stop

Or

sudo systemctl stop docker
```

Then we need to start the Docker daemon process with the option ‘-l’ and specify the level of the logging. For example, debug, info, etc.

Code:

```
dockerd -l debug &
```

```
dockerd -l  info &
```

```
dockerd -l  info &
```

Explanation:

In the above two snapshots, we can see when we specified the ‘debug’ option, we got all the information including debug information however when we specified the ‘info’ option, there is no ‘debug’ log in it, only error, warning, and info.

We can also edit the daemon.json file located at /etc/docker to change the default daemon logging level.

We add “debug”: true in the daemon.json file as shown below and start the Docker daemon process.

Code:

```
cat /etc/docker/daemon.json
```

Output:

```
cat /etc/docker/daemon.json
```

```
dockerd
```

2. Docker logging at container level

Container level Docker logging is used to debug errors and issues related to containers or services. For example, getting an error while starting a container or container continuously crashing or stuck in loopback, etc. The default logging driver for container level logging is ‘json-file’. We can again configure the ‘daemon.json’ file to change the default setting. We can set the value of ‘log-driver’ to the name of the logging driver and also specify the log options using the ‘log-opts’ key if different logging options are available for that driver.

We use the ‘docker info’ command to know the default logging driver for containers as below.

Code:

```
docker info
```

Explanation:

In the above snapshot, we see that ‘json-file’ is set as the default logging driver. It also gives details about plugins as well such as awslogs, fuentd, syslog, etc.

Let’s change the default logging driver to ‘syslog’ and set some log options as well in the ‘daemon.json’ file.

```
sudo cat /etc/docker/daemon.json
```

Explanation:

In the above example, the default logging driver has been set to ‘syslog’ with options like tag, labels, and env that is self-explanatory. We need to restart the docker to apply these changes. First stopped the docker daemon and then started it again. If we check now using the ‘docker info’ command, we can see the default logging driver has been changed to ‘syslog’.

Code:

```
sudo systemctl stop docker
sudo systemctl start docker
docker info
```

We can also configure the logging driver per container. We can do this by passing the ‘–log-driver’ flag while starting the container. It bypasses the default logging driver configured in the ‘daemon.json’ file.

```
docker run -d --log-driver syslog alpine
```


```
run -d --log-driver syslog alpine
```

In the above example, started an alpine container and configured the container to use ‘syslog’ as the logging driver. If we want to check which logging driver is used by a container, we inspect the container as shown in the snapshot and scroll down and find the “HostConfig” key and look for the “LogConfig” type and here, it is ‘syslog’.

We can check the logs generated by the containers using ‘docker log’.

```
docker log <container_id or container_name>
```

```
docker run -d mysql
docker log 4b0ee
```


In the above snapshot, a container has been created with default logging driver and if we check the logs of the container it shows us errors and now we can understand why the container failed to start as it requires any one of the variable to be passed while running this container. So logging helps to troubleshoot the issues.




-----------------------
7. docker stop

Usage: docker stop <container id>

This command stops a running container

docker_stop - Docker Commands - Edureka

8. docker kill

Usage: docker kill <container id>

This command kills the container by stopping its execution immediately. The difference between ‘docker kill’ and ‘docker stop’ is that ‘docker stop’ gives the container time to shutdown gracefully, in situations when it is taking too much time for getting the container to stop, one can opt to kill it

docker_kill - Docker Commands - Edureka

9. docker commit

Usage: docker commit <conatainer id> <username/imagename>

This command creates a new image of an edited container on the local system

docker_commit - Docker Commands - Edureka

10. docker login

DevOps Training
This command is used to login to the docker hub repository

docker_login - Docker Commands - Edureka

11. docker push

Usage: docker push <username/image name>

This command is used to push an image to the docker hub repository

docker_push - Docker Commands - Edureka

12. docker images

This command lists all the locally stored docker images

docker_images - Docker Commands - Edureka

13. docker rm

Usage: docker rm <container id>

This command is used to delete a stopped container

docker_rm - Docker Commands - Edureka

14. docker rmi

Usage: docker rmi <image-id>

This command is used to delete an image from local storage

docker_rmi - Docker Commands - Edureka

15. docker build

Usage: docker build <path to docker file>

This command is used to build an image from a specified docker file




## Run exited docker container

docker start $(docker ps -a -q --filter "status=exited")