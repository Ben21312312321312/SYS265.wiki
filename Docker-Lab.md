This lab I  figured out how to use: netplan to configure a static IP address using /etc/neplan/00-installer-config.yamlupdate cloud.cfg to save the new host name manually update the host name the hosts file Network system, DNS records, hostname, domain suffix, named sudo user, & disable remote root SSH … just via Ubuntu and not CentOS. Note: Ubuntu has different groups for admins than CentOS. (Hint: use the id command as champuser to figure out what groups your named admin should be in.



1. Locate Netplan Configuration Files

ls /etc/netplan/

sudo nano /etc/netplan/00-installer-config.yaml

network:
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
  version: 2

sudo netplan apply
ip a show eth0

<html>
<body>
<!--StartFragment-->
Command | Description
-- | --
docker --version | Check Docker version
docker ps | List running containers
docker ps -a | List all containers (including stopped ones)
docker images | Show available Docker images
docker pull <image> | Download an image from Docker Hub
docker run -d -p 80:80 <image> | Run a container in detached mode

<!--EndFragment-->
</body>
</html>


