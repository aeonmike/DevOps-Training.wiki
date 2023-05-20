# CI / CD process concept 

the theoretical part - this presentation (article below is my cheatsheet for this presentation)
the practical part - Jenkins pipeline configuration using Jenkinsfile

Presentation content:
* CI / CD - explanation of the term.
* CI / CD - what the process looks like.
* CI / CD - advantages and disadvantages.
* Good practices - do's and don'ts.
* Jenkinsfile - what is it for?.

# Introduction

The most common source of errors in the work environment is man, especially if their work is repeatable. Therefore, every task a machine can do should be. It helps to significantly reduce the number of errors and frees human resources.

# What is Continuous Integration?

_Continuous integration_

The main point of continuous integration is to detect errors as early as possible in build process.
Continuous integration puts a great emphasis on testing automation to check that the application is not broken whenever new commits are integrated into the main branch.

# What is Continuous Delivery?

_Continuous delivery_

Continuous delivery is an extension of continuous integration. Continuous Delivery ensures that the code is ready and can be delivered at any time. Requires CI!

# What is Continuous Deployment?

Continuous deployment is very similar to Continuous delivery. The only difference is that continuous delivery require manual deployment (or more specificly approval).

_The main purpose of CD is to release automatically every good build to the users._

**CI vs CD vs CD**

# Benefits from implementing CI/CD process in projects

_Continuous Integration:_

* Detecting bug in early stage - the earlier bug is detected, the less harm it makes
* Reduces bug count.
* The development process becomes more transparent - teams is notifed when build fails and what caused it.
* Efficient - since whole process is automated, manual testing is reduced.

Continuous Delivery & Deployment:
* Reduce the risk - deployment process may get complicated. It can consist of many steps. The more complicated the process, the greater the probability of human error. By automating this process we can assure, that every deployment will look similar.
* Painless deployment, happier team.
* Reduces costs.
* A fully automated and transparent process.
* Releases may happend more frequently.

# Diagram of how CI/CD process may look like:

**code > commit changes > build > unit test > deploy to staging machine > auto tests > deploy to production**

# How to start

At the moment there is a lot of solutions for CI/CD on the market. The most popular ones are:

* Travis CI
* Circle CI
* Jenkins
* TeamCity
* Gitlab CI
* Codeship
* Bamboo

# Additional software used in CI/CD process:
* Docker
* Kubernates
* PM2
* Virtual machines
* All sorts of communication apps

# Modern CI/CD Pipeline with Jenkins


# What is Jenkins?
Jenkins is an open-source automation tool used to build and test software projects. The tool makes it more convenient for developers to integrate changes to the project. Jenkins achieves Continuous Integration with the help of plugins.

Jenkins happens to be the best fit for building a CI/CD pipeline because of its flexibility, openness, plugin-capabilities, and ease of use.



# Installing Jenkins

1. Make sure you don't have Jenkins installed from Ubuntu repositories -- you'll get problems if you try to mix it with upstream packages

  ```
  apt-get purge jenkins --auto-remove
  ```

2. Add the upstream Jenkins package repository

  ```
  {
sudo apt install openjdk-11-jdk-headless -y
sudo curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
sudo echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update -y
}
  ```

## If you got some KEY error you can test this other Key add CLI

```
{
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt update
sudo apt install jenkins
}

```
  
3. Install Jenkins and configure it not to be reachable directly
 
   ```
    {
   sudo apt-get install jenkins -y
   sudo echo 'JENKINS_ARGS="$JENKINS_ARGS --httpListenAddress=127.0.0.1 --ajp13ListenAddress=127.0.0.1"' >> /etc/default/jenkins
   sudo systemctl enable jenkins 
   sudo systemctl restart jenkins 
    }
   ```

# We have 2 options for our Web Server: Apache or Nginx

# Options 1: Install Apache Web Server

  ```
  apt-get install apache2
  ```
  
5. Install the Let's Encrypt client so you can get a free SSL certificate

  ```
  {
  apt-get install augeas-lenses build-essential ca-certificates libaugeas0 libffi-dev libssl-dev python-dev python-virtualenv
  virtualenv /opt/letsencrypt
  /opt/letsencrypt/bin/pip install -U pip setuptools wheel
  /opt/letsencrypt/bin/pip install -U letsencrypt letsencrypt-apache
  }
  ```

6. Generate an SSL certificate for your domain (replace `jenkins.example.com` with your domain and `you@example.com` with your email address)

  ```
  /opt/letsencrypt/bin/letsencrypt certonly -t -n --agree-tos -a apache -m you@example.com -d jenkins.example.com
  ```

7. Automate Let's Encrypt certificate renewal -- create a file `/etc/cron.weekly/letsencrypt` with the following text

  ```
  #!/bin/sh
  /opt/letsencrypt/bin/letsencrypt renew --noninteractive
  service apache2 reload
  ```

8. `chmod +x /etc/cron.weekly/letsencrypt`

8. Configure a virtual host for your Jenkins -- create a file `/etc/apache2/sites-available/jenkins.example.com.conf` (replace `jenkins.example.com` with your domain etc. here and in all further steps)

  ```
  <VirtualHost *:80>
    ServerName jenkins.example.com
    ServerAdmin you@example.com
    
    DocumentRoot /var/www/jenkins.example.com
    ErrorLog /var/log/apache2/jenkins.example.com/error.log
    CustomLog /var/log/apache2/jenkins.example.com/access.log combined
    
    RewriteEngine on
    RewriteRule ^/(.*)$ https://jenkins.example.com/$1 [R=301,L]
  </VirtualHost>
  
  <VirtualHost *:443>
    ServerName jenkins.example.com
    ServerAdmin you@example.com
    
    DocumentRoot /var/www/jenkins.example.com
    ErrorLog /var/log/apache2/jenkins.example.com/error.log
    CustomLog /var/log/apache2/jenkins.example.com/access.log combined
    
    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/jenkins.example.com/cert.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/jenkins.example.com/privkey.pem
    SSLCertificateChainFile /etc/letsencrypt/live/jenkins.example.com/chain.pem

    AllowEncodedSlashes NoDecode
    ProxyPreserveHost On
    ProxyPass / http://localhost:8080/ nocanon
    ProxyPassReverse / http://localhost:8080/
    ProxyPassReverse / http://jenkins.example.com/
    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-Port "443"

    <Proxy http://localhost:8000/>
      Order deny,allow
      Allow from all
    </Proxy>

  </VirtualHost>
  ```

9. Enable the virtual host

  ```
{
  mkdir /var/www/jenkins.example.com
  mkdir /var/log/apache2/jenkins.example.com
  a2enmod ssl proxy_http rewrite headers
  a2ensite jenkins.example.com
  systemctl reload apache2 
}
  ```
  
10. Open https://jenkins.example.com/ and continue with the setup:

  - type the initial admin password from `/var/lib/jenkins/secrets/initialAdminPassword`
  - install the plugins you want
  - create an admin user account
  - you're done!  start adding some projects or something



--------------------------------------------------------------

# Option 2: Configure Nginx as a Reverse Proxy for Jenkins

It is a good idea to use Nginx as a reverse proxy to access the Jenkins. To do so, install the Nginx using the following command:



```
apt-get install nginx -y
```

Once the nginx is installed, create an Nginx configuration file with the following command:

```
nano /etc/nginx/sites-available/jenkins.conf
```

Add the following lines:

```
server {

    listen 80;
    server_name jenkins.devsecops-academe.com;

    location / {

      proxy_set_header        Host $host;
      proxy_set_header        X-Real-IP $remote_addr;
      proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header        X-Forwarded-Proto $scheme;

      # Fix the "It appears that your reverse proxy set up is broken" error.
      proxy_pass          http://127.0.0.1:8080;
      proxy_read_timeout  90;

      proxy_redirect      http://127.0.0.1:8080 http://jenkins.devsecops-academe.com;
    }
  }
```

Save and close the file then verify the Nginx configuration using the following command:

link the config for the sites-enabled

```
{
cd /etc/nginx/sites-enabled
ln -s /etc/nginx/sites-available/jenkins.conf
}
```


```
nginx -t
```

You should get the following output:

```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Finally, restart the Nginx service with the following command:

```
systemctl restart nginx
```

# Adding Free SSL using Letsencrypt

Generate SSL for jenkins.devsecops-academe.com

```
{
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d jenkins.devsecops-academe.com
}
```

# Let access the Jenkins web 

At your linux console

```
cat /var/lib/jenkins/secrets/initialAdminPassword
```

* Open https://jenkins.devsecops-academe.com/ and continue with the setup:
* type the initial admin password from /var/lib/jenkins/secrets/initialAdminPassword
* install the plugins you want
* create an admin user account
* you're done! start adding some projects or something

------------------------------------------------------------

# Installing Jenkins using Docker Image

1. First off, we are going to install Jenkins on our local machine but containerized using docker. If you can recall, one of the advantages of Jenkins is its platform independence meaning it can run on any platform such as macOS, Windows, or Linux and still perform similarly across platforms. Let’s get right into it.


For this hands-on lab docker needs to be installed on your host machine (maybe local or on the cloud. This machine is a Linux machine). If you wish to follow along you can simply follow this link to install docker on your local machine.

Now we are going to run docker and expose the port 8080 from the container and bind it on our host machine at port 8080 as well, so we can access Jenkins on this docker container. We are going to open another port 50000 and bind it to the host machine, this port is where the Jenkins master and worker nodes would be communicating from. We are also going to run the docker container in “detached” mode so it can run as a daemon (background process). And lastly, we would mount volumes where the jobs, plugins, etc. containing Jenkins would be stored. 

Now let’s go ahead and run the following commands on our local machine

 ```
docker run -p 8080:8080 -p 50000:50000 -d -v /var/run/docker.sock:/var/run/docker.sock -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts

 ```

2. Now let’s run an interactive shell on the Jenkins container that has been created, so we can install docker inside of this Jenkins container. In order to do that, we perform the following command:


 ```
docker exec -it --user root <container id> bash
 ```


Replace <container id> with whatever your Jenkins container id is when you perform the command sudo docker ps -a

Once inside the Jenkins container, simply run this command to install docker inside of the Jenkins container:

 ```
curl https://get.docker.com/ > dockerinstall && chmod 777 dockerinstall && ./dockerinstall
 ```

3. the command above transfers the docker quick installation script from https://get.docker.com/ and runs the script which then installs docker inside of the container.

Exit out of the Jenkins container interactive shell, and run the following command to change permissions on “docker.sock” for added security.

 ```
sudo chmod 666 /var/run/docker.sock

 ```

Finally, Docker has been installed inside of the Jenkins container!

4. Now let’s navigate to our browser and connect to Jenkins at localhost:8080As you can see displayed on your browser, Jenkins requests to be unlocked with the password stored inside of the directory specified. Let’s unlock Jenkins by copying the password from the directory specified. We do that by performing the following command:

 ```
docker exec -it <container id> bash
 ```

 ```
cat var/jenkins_home/secrets/initialAdminPassword

 ```

5. On your terminal, the password would be displayed as something like this fce7b34895cf4ba0860f8d2c8fe8487a .You simply copy the password and paste it into the space provided.

Now you have been directed to the “Getting Started” page, simply select “install suggested plugins”. Now you have to wait patiently as each plugin gets installed.

Now you’ve been directed to the page where you create your user account. Enter the required information.
Now you have successfully installed docker inside of a Jenkins container, now you can successfully perform that job you have in mind that requires Docker.

# CI/CD Jenkins Scripted Pipelines	

Jenkins continually builds, tests, delivers, deploys, and integrates software and applications. It makes it easier for DevOps engineers and teams to implement continuous integration. It ensures that the end users always have the new versions and builds of the software or application.

To get started with Jenkins, you are required to have the following:

1. [GitHub](https://github.com/) account

You will use GitHub as your source code repository. You will create a GitHub repository and then push your project files to this remote repository. 

Your project will have a `Jenkinsfile` and a `Dockerfile`. The `Jenkinsfile` will define the stages for the Jenkins Pipeline.

The `Dockerfile` will have commands for building a Docker image. 

2. [Docker Hub](https://hub.docker.com/) account

Jenkins Pipeline will push the Docker image to your Docker Hub repository. In the Jenkinsfile, you will add a stage to instruct the Jenkins Pipeline to push the Docker image to your Docker Hub repository. We will create the Jenkinsfile later. Let’s start by installing Jenkins.


# Add the GitHub Credentials to Jenkins

Jenkins will use the GitHub credentials for authentication when creating the Jenkins Pipeline from the source code repository. You will add your GitHub username and password. Follow the steps shown in the images below:

1. First Step: In your Jenkins Dashboard, click `Manage Jenkins`

2. Second Step: Click `Manage Credentials`

3. Third Step: Click `New Credentials`

4. Fourth Step: Add `Username`, `Password`, `ID`, and `Description`

**Our credentials are now ready to use. The next step is to add the Docker Hub credentials to Jenkins.**


# Add the Docker Hub Credentials to Jenkins

You could use your password for your Docker Hub credentials, but it’s better to create an access token to login into Docker Hub. The Jenkins pipeline will use your Docker Hub username and access token when pushing the Docker image to the Docker Hub repository. To create the Docker Hub access token, follow the steps below:

1. First Step: Log into your Docker Hub account

2. Second Step: Click `Account Settings`

3. Third Step: Click `Security`

4. Fourth Step: Click `New Access Token`

5. Fifth Step: Add Access Token Description

After adding the access token description, click `Generate`. Copy and save the generated access token. You will go back to the Jenkins `Manage Credentials` and add the new credentials as shown below:

**Our two credentials are now ready to use. The next step is to create the Project files.**


# Creating Project Files

In your Linux Server, create a new folder named `jenkins-docker`. In the folder, create a file named `Dockerfile` without any extension and add the following Docker command:

``` 
mkdir jenkins-docker
```

```
nano Dockerfile

```

_Paste the code below_

 ```

FROM alpine:3.13.5
```

_Create Jenkinsfile_

```
nano Jenkinsfile

```

_Paste the code below_

```
pipeline {
  agent any
  options {
    buildDiscarder(logRotator(numToKeepStr: '5'))
  }
  environment {
    DOCKERHUB_CREDENTIALS = credentials('dockerhub')
  }
  stages {
    stage('Build') {
      steps {
        sh 'docker build -t aeonmike/jenkins-docker-hub .'
      }
    }
    stage('Login') {
      steps {
        sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
      }
    }
    stage('Push') {
      steps {
        sh 'docker push aeonmike/jenkins-docker-hub'
      }
    }
  }
  post {
    always {
      sh 'docker logout'
    }
  }
}

This command will instruct Docker to build an Alpine-based Docker image. We have a very simple Dockerfile with only a single instruction/command. Next, create a file named `Jenkinsfile` without any extension. Open the file and the following Jenkins Pipeline stages:



 ```

The Jenkinsfile will create a Jenkins Pipeline with three stages: `Build`, `Login`, and `Push`.

**Build stage**

Here, you will use the Dockerfile to build an Alpine-based Docker image. It will name the Docker image `aeonmike/jenkins-docker-hub`. Replace this name with your Docker Hub username.

**Login stage**

At this stage you will use the `DOCKERHUB_CREDENTIALS ` credentials to login into the Docker Hub account. 

Note: My GitHub credential is named `dockerhub`. Ensure you replace this with your credentials name.

**Push stage**

Then you will push the `aeonmike/jenkins-docker-hub` Docker image to Docker Hub.

**The Jenkins Pipeline also has a post-logout action. It uses the `docker logout` to log out from your Docker Hub account. The next is to push the project files to GitHub.**

# Pushing the Project Files to GitHub

To push the Project files to GitHub, use the Git commands listed 


**Login to your Ubuntu Server with Docker**

_Install git in Ubuntu Server_

```
apt update -y
apt install git
git --version
```

**Login to you github account**

```
git config user.name aeonmike
git config user.email mike.cabalin@gmail.com
cd jenkins-docker

```

# Creating a Jenkins Job

To create a Jenkins job, follow the steps shown in the images below.


1. Step Open: Go back to the Jenkins dashboard and click `Create a job`

 
2. Second Step: Enter the item name
 
3. Third Select the `Multibranch Pipeline`, then click `OK`
 
4. Configure the Pipeline

You add the `GitHub credentials` and `Repository HTTPS URL` to configure the Jenkins pipeline:
 
**Scanning the Repository**

After configuring the Pipeline, Jenkins starts scanning the repository until it finds a `Jenkinsfile` as shown below:
 
From the image above Jenkins, Jenkins has scanned the repository and found a `Jenkinsfile` in the `main` branch. Jenkins will use `Jenkinsfile` to run the Jenkins pipeline. 

**Running the Jenkins Pipeline**

After scanning the repository, Jenkins will start the Jenkins pipeline using the `Jenkinsfile`. To get the Pipeline output, click on the `Console Output` as shown below:
 
After clicking the output, it displays the following:
 
The output above shows the Jenkins Pipeline has started running. It will then go through all the pipeline stages and implement the steps. After completing the stages, it will either output a `SUCCESS` or `FAILURE` message:
 
From the image above, our Jenkins pipeline displays a `SUCCESS` message. It shows that the Jenkins Pipeline had finished building and pushing the Docker image to Docker Hub. It finally logged out of the Docker Hub account. All the stages in the Pipeline are shown in the image below:
 
 
You can then login into your Docker Hub account to see the pushed Docker image:
 
**The Jenkins pipeline pushed the Docker image to Docker Hub. We have successfully used the Jenkins Pipeline to build and push a Docker image to Docker Hub.**



# Here's an example Jenkinsfile that pulls an image from DockerHub:

```
nano Jenkinsfile_pull
```

```
pipeline {
    agent any
    stages {
        stage('Pull Image') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'dockerhub-credentials') {
                        def imageName = 'aeonmike/myimage:latest'
                        docker.image(imageName).pull()
                    }
                }
            }
        }
    }
}

```
**In this example:**

1. The pipeline uses any available agent to run.

2. The pipeline has a single stage called "Pull Image".

3. The "Pull Image" stage has a single step, which uses the docker.withRegistry method to authenticate with DockerHub using the credentials stored in a Jenkins credential with ID 'dockerhub-credentials'.

4. The step then specifies the name of the image to pull (aeonmike/myimage:latest) and calls the pull() method on the Docker image object returned by docker.image(imageName).

**You can customize this example to fit your specific use case, such as changing the image name, credentials, and registry URL.**

--------------------
# Adding Slave Docker-node to Jenkins Master

Install Docker

```
{
  apt install -y apt-transport-https ca-certificates curl gnupg-agent software-properties-common
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
  add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
  apt update && apt install -y docker-ce=5:19.03.10~3-0~ubuntu-focal containerd.io
}
```

Install Java

```
sudo apt install openjdk-11-jdk-headless -y
```

# Access Jenkin Admin UI -> Manage -> Manage Nodes -> Add nodes

Enroll

Node running the registration

```
java -jar agent.jar -jnlpUrl https://jenkins.devsecops-academe.com/manage/computer/docker%2Dnode/jenkins-agent.jnlp -secret @secret-file -workDir "/home/jenkins" &
```


---

# Connect Kubernetes to Jenkins


## Create a service account:

```
kubectl create serviceaccount jenkins
```

Once created, Kubernetes will create a secret token bound to the service account. Using below command on the terminal list the secrets and find the secret bound to jenkins service account.

## Create a cluster role binding for the service account with the cluster role.
```
kubectl create clusterrolebinding jenkins-binding --clusterrole=cluster-admin --serviceaccount=default:jenkins
```

## Fetch the token for the service account that you created.

```
kubectl get secret
```

'Find the jenkins-token-<ID>'

`Sample showing on my RKE cluster`

```
kubectl describe secrets jenkins-token-z259g
```
We can get the CODE: and Add/Enter it on Jenkins -> Manage Accounts

------

# Use a Particular Jenkins Slave Node to run Build Process

To use a particular Jenkins slave node in running a multi-branch pipeline job, you can specify the label of the desired node in the job configuration.


1. Navigate to your Jenkins dashboard and click on "New Item" to create a new multi-branch pipeline job.

2. Enter a name for the job and select "Multi-Branch Pipeline" as the job type. Click "OK" to continue.

3. In the job configuration page, scroll down to the "Build Configuration" section and click on the "Add" button next to "Pipeline script".

4. In the "Pipeline script" dialog, select "Pipeline script from SCM" and specify the location of your Jenkinsfile in your source code repository.

5. In the "General" section of the job configuration page, scroll down to the "Advanced Project Options" and select "Restrict where this project can be run".

6. Enter the label of the desired slave node in the "Label Expression" field. For example, if your desired node has the label "linux", enter "linux" in the "Label Expression" field.

7. Click "Save" to save the job configuration.

Now, when you run the multi-branch pipeline job, **Jenkins will use the specified slave node** to execute the job.

Note that the specified slave node must have the necessary tools and dependencies installed to run the job. You can install these tools and dependencies on the node using the "Manage Jenkins" page and the "Manage Nodes" option.