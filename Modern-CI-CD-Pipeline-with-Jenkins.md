Modern CI/CD Pipeline with Jenkins

# Installing upstream Jenkins

1. Make sure you don't have Jenkins installed from Ubuntu repositories -- you'll get problems if you try to mix it with upstream packages

  ```
  apt-get purge jenkins --auto-remove
  ```

2. Add the upstream Jenkins package repository

  ```
  wget -q -O - https://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | apt-key add -
  echo deb http://pkg.jenkins-ci.org/debian binary/ > /etc/apt/sources.list.d/jenkins.list
  apt-get update
  ```
  
3. Install Jenkins and configure it not to be reachable directly
 
   ```
   apt-get install jenkins
   echo 'JENKINS_ARGS="$JENKINS_ARGS --httpListenAddress=127.0.0.1 --ajp13ListenAddress=127.0.0.1"' >> /etc/default/jenkins
   service jenkins restart
   ```

4. Install Apache

  ```
  apt-get install apache2
  ```
  
5. Install the Let's Encrypt client so you can get a free SSL certificate

  ```
  apt-get install augeas-lenses build-essential ca-certificates libaugeas0 libffi-dev libssl-dev python-dev python-virtualenv
  virtualenv /opt/letsencrypt
  /opt/letsencrypt/bin/pip install -U pip setuptools wheel
  /opt/letsencrypt/bin/pip install -U letsencrypt letsencrypt-apache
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
  mkdir /var/www/jenkins.example.com
  mkdir /var/log/apache2/jenkins.example.com
  a2enmod ssl proxy_http rewrite headers
  a2ensite jenkins.example.com
  service apache2 reload
  ```
  
10. Open https://jenkins.example.com/ and continue with the setup:

  - type the initial admin password from `/var/lib/jenkins/secrets/initialAdminPassword`
  - install the plugins you want
  - create an admin user account
  - you're done!  start adding some projects or something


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
