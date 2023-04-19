## Step 1: Update system & install dependencies

```
sudo apt update
sudo apt upgrade -y
```
Install GitLab dependencies below:

```
sudo apt install -y ca-certificates curl openssh-server tzdata
```

## Step 2: Configure Postfix Send-Only SMTP Server

GitLab should be able to send emails to you on Git activities. Configure Postfix SMTP Server using the guide below:
Install and configure Postfix as a Send-Only SMTP Server on Ubuntu

## Step 3: Add the GitLab CE Repository

Install dependency packages required:

```
{
sudo apt update
sudo apt install curl debian-archive-keyring lsb-release ca-certificates apt-transport-https software-properties-common -y
curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
}
```

Run the script below to configure GitLab repository for Debian based systems.


Command installation output:

```
Detected operating system as Ubuntu/jammy.
Checking for curl...
Detected curl...
Checking for gpg...
Detected gpg...
Running apt-get update... done.
Installing apt-transport-https... done.
Installing /etc/apt/sources.list.d/gitlab_gitlab-ce.list...done.
Importing packagecloud gpg key... done.
Running apt-get update... done.
```

The repository is setup! You can now install packages.
The repository contents are added to:

```
cat /etc/apt/sources.list.d/gitlab_gitlab-ce.list
```

## Step 4: Install GitLab CE on Ubuntu 22.04

Once the repository has been added, install GitLab CE on Ubuntu 22.04|20.04|18.04 using the apt package manager command:

```
sudo apt update
sudo apt install gitlab-ce
```

Installation output:
`
It looks like GitLab has not been configured yet; skipping the upgrade script.

       *.                  *.
      ***                 ***
     *****               *****
    .******             *******
    ********            ********
   ,,,,,,,,,***********,,,,,,,,,
  ,,,,,,,,,,,*********,,,,,,,,,,,
  .,,,,,,,,,,,*******,,,,,,,,,,,,
      ,,,,,,,,,*****,,,,,,,,,.
         ,,,,,,,****,,,,,,
            .,,,***,,,,
                ,*,.
  


     _______ __  __          __
    / ____(_) /_/ /   ____ _/ /_
   / / __/ / __/ /   / __ `/ __ \
  / /_/ / / /_/ /___/ /_/ / /_/ /
  \____/_/\__/_____/\__,_/_.___/
  

Thank you for installing GitLab!
`
## Edit the GitLab configuration file to set hostname and other parameters:

```
sudo vim /etc/gitlab/gitlab.rb
```

external_url 'http://gitlab.devsecops-academe.com'

`Replace gitlab.example.com with valid domain for GitLab server.`


When done, start your GitLab instance by running the following command:

```
sudo gitlab-ctl reconfigure
```

All GitLab services should be started after configuration.

```
sudo gitlab-ctl status
```

BROWSE
http://gitlab.devsecops-academe.com on your browser to finish the installation of Gitlab.

```
A password for root user is randomly generated and stored for 24 hours in /etc/gitlab/initial_root_password. 
```

You can check the password with the commands below:

```
cat /etc/gitlab/initial_root_password
```

```
# WARNING: This value is valid only in the following conditions
#          1. If provided manually (either via `GITLAB_ROOT_PASSWORD` environment variable or via `gitlab_rails['initial_root_password']` setting in `gitlab.rb`, it was provided before database was seeded for the first time (usually, the first reconfigure run).
#          2. Password hasn't been changed manually, either via UI or via command line.
#
#          If the password shown here doesn't work, you must reset the admin password following 
https://docs.gitlab.com/ee/security/reset_user_password.html#reset-your-root-password.


Password: kOtOjWp7v70OjkjtadnSJAhcDbCNo9nTNGVC5UoSCyE=

# NOTE: This file will be automatically deleted in the first reconfigure run after 24 hours.
Use this password with username root to login.

```
