# Ubuntu Static


**nano /etc/netplan/00-installer-config.yaml**

```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens33:
      addresses:
      - 172.16.16.101/24
      gateway4: 172.16.16.1
      nameservers:
        addresses:
        - 8.8.8.8
        - 8.8.4.4
        search:
        - devsecops.local
  version: 2
```

Note: After editing network, apply it using the CLI below

```
netplan apply
```

Delete all running docker images

```
docker rm -vf $(docker ps -aq)
```
