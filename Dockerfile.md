A Dockerfile is a script that automatically creates containers on the Docker platform. A Dockerfile is basically a text document that contains all the commands a user could call on the command line to assemble an image

Think of it as a shellscript. It gathered multiple commands into a single document to fulfill a single task.

build command is used to create an image from the Dockerfile.

```
docker build 
```

You can name your image as well.

```
docker build -t my-image  .
```

If your Dockerfile is placed in another path,

```
docker build -f /path/to/a/Dockerfile . 
```

## Let's first look at a Dockerfile and discuss those commands.




```
FROM debian:latest
```

add our user and group first to make sure their IDs get assigned consistently, regardless of whatever dependencies get added

```
RUN groupadd -r mysql && useradd -r -g mysql mysql

RUN apt-get update && apt-get install -y --no-install-recommends gnupg dirmngr && rm -rf /var/lib/apt/lists/*

RUN mkdir /docker-entrypoint-initdb.d
```

```
ENV MYSQL_MAJOR 8.0

ENV MYSQL_VERSION 8.0.15-1debian9
```

```
VOLUME /var/lib/mysql
```

```
# Config files
COPY config/ /etc/mysql/
COPY docker-entrypoint.sh /usr/local/bin/
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat
ENTRYPOINT ["docker-entrypoint.sh"]
EXPOSE 3306 33060
CMD ["mysqld"]
```


Here's what's being done here:

* Select the operating system.

* Create a user for MySQL.

* Update packages and install software.

* Configure the environment.

These are the steps we will use to install MySql in our Linux machine. Now it's bundled inside the dockerfile to anyone to get and create images.

Let's try to understand the purposes of these commands.

## Dockerfile Commands

*  FROM - specifies the base(parent) image. Alpine version is the minimal docker image based on Alpine Linux which is only 5mb in size.

*  RUN - runs a Linux command. Used to install packages into container, create folders, etc

*  ENV - sets environment variable. We can have multiple variables in a single dockerfile.

*  COPY - copies files and directories to the container.

*  EXPOSE - expose ports

*  ENTRYPOINT - provides command and arguments for an executing container.

*  CMD - provides a command and arguments for an executing container. There can be only one CMD.

*  VOLUME - create a directory mount point to access and store persistent data.

*  WORKDIR - sets the working directory for the instructions that follow.

*  LABEL - provides metada like maintainer.

*  ADD - Copies files and directories to the container. Can unpack compressed files.

*  ARG - Define build-time variable.

There are a few commands which are little confusing. Let's have a look at them.

## COPY vs. ADD

Both commands serve a similar purpose, to copy files into the image.

 COPY - let you copy files and directories from the host.

 ADD - does the same. Additionally it lets you use URL location and unzip files into image.

Docker documentation recommends to use COPY command.

## ENTRYPOINT vs. CMD

 CMD - allows you to set a default command which will be executed only when you run a container without specifying a command. If a Docker container runs with a command, the default command will be ignored.

---------------------

# EXERCISE 1A - Dockerfile building java apps

To install Apache Tomcat in an Ubuntu 20.04-based Docker image, you can create a Dockerfile with the following steps:

```
nano Dockerfile
```

```
# Use Ubuntu 20.04 as the base image
FROM ubuntu:20.04

# Install OpenJDK and other dependencies
RUN apt-get update && \
    apt-get install -y openjdk-11-jdk curl && \
    rm -rf /var/lib/apt/lists/*

# Set environment variables for Tomcat version and installation directory
ENV TOMCAT_VERSION=v10.1.8
ENV TOMCAT_INSTALL_DIR=/opt/tomcat

# Download and extract Apache Tomcat
RUN curl -fsSL https://downloads.apache.org/tomcat/tomcat-10/bin/apache-tomcat-10.1.8.tar.gz -o tomcat.tar.gz && \
    mkdir $TOMCAT_INSTALL_DIR && \
    tar -xf tomcat.tar.gz --strip-components=1 -C $TOMCAT_INSTALL_DIR && \
    rm tomcat.tar.gz

# Set the working directory to Tomcat bin
WORKDIR $TOMCAT_INSTALL_DIR/bin

# Set the working directory to Tomcat root
WORKDIR /usr/local/tomcat/webapps/ROOT

# Remove the default Tomcat web application
RUN rm -rf /usr/local/tomcat/webapps/ROOT/*

# Copy all files from the local webapp folder to Tomcat root
COPY ./webapp/. .

# Start Apache Tomcat
CMD ["catalina.sh", "run"]
```


Replace <version> with the desired version of Apache Tomcat https://downloads.apache.org/tomcat/. For example, you can use 9.0.57 to install the latest Tomcat 9 version in our case we install tomcat 10.

To build the Docker image, run the following command in the same directory as your Dockerfile:

```
docker build -t my-tomcat-image .
```

## After building the image, you can run a container based on it using the following command:

```
docker run -d -p 8080:8080 my-tomcat-image
```

This command will start a container based on the image you built and map port 8080 of the container to port 8080 on the host machine. You can adjust the port mapping (-p) as needed.

Now, you should be able to access Apache Tomcat by visiting http://localhost:8080 in your browser.

Note: This Dockerfile installs Apache Tomcat directly in the Ubuntu image. If you require additional customizations or configurations, you can modify the Dockerfile accordingly.