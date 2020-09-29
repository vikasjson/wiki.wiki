###login to server with pem file run this script for pulse user and disable root

sudo nano pulseinstall.sh

````
sudo yum install epel-release -y;
sudo yum update -y;
sudo useradd pulse
sudo passwd pulse
sudo usermod pulse -aG wheel
sudo sed -i 's/#PermitRootLogin yes/PermitRootLogin no/g' /etc/ssh/sshd_config
sudo sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh$
sudo systemctl restart sshd
sudo systemctl status sshd

````

##while running script give password

## exit and loin as pulse user