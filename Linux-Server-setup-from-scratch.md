Basic server setup in Linode
--------------------------

1. Login to https://manager.linode.com 
2. Click on Add a Linode
3. Select Linode 2GB & Location: Fremont CA & click on Add Linode
4. Open Newly created Linode
5. click on Deploy Image & Select Centos7,
6. Click on Boot button
     goto settings and change linode label and display group
7. Goto cloudflare and create subdomain for that ip
8. linode-> remote access-> Reverse DNS
   Update the hostname  to nmysql1.shoppre.com

9. login to new server -> ssh root@ip
10. Deployed centos built long ago, to update all softwares
```sh
       sudo yum install epel-release -y; 
       sudo yum update;
```
11: need to create new user with pule and set Password.
```sh
    useradd pulse
    passwd pulse
    usermod pulse -aG wheel
```
**Disable root login keeping root user login open may lead to security issues, hacks**
```sh
12. 
    sudo sed -i '/#PermitRootLogin yes/c\PermitRootLogin no' /etc/ssh/sshd_config
    sudo systemctl restart sshd

12.1. 
    Edit ssh config: 
       sudo nano /etc/ssh/sshd_config
    Change this line:
       PasswordAuthentication no
    to
       PasswordAuthentication yes
    Restart daemon: 
    sudo systemctl restart sshd

```

**Now exit from root prompt and login as pulse user**

13. we need to login using pulse user after disabling the root user
```sh
    ssh pulse@nmysql1.shoppre.com
```

**now exit from current session using**

14. exit
15. ssh-copy-id pulse@nmysql1.shoppre.com
16. ssh pulse@nmysql1.shoppre.com

17. **setup IST**
```sh
sudo rm /etc/localtime
sudo ln -s /usr/share/zoneinfo/Asia/Kolkata /etc/localtime
```

**18.Hostname **
```sh
sudo hostname nmysql1.shoppre.com
```

```sh
sudo yum install git -y
git config --global user.name "$USER $(hostname)"
git config --global user.email "$USER@$(hostname)"
```

#### For git installation > v2.0 
[https://stackoverflow.com/questions/21820715/how-to-install-latest-version-of-git-on-centos-7-x-6-x](https://stackoverflow.com/questions/21820715/how-to-install-latest-version-of-git-on-centos-7-x-6-x)

**19. Generate SSH key if u like to clone any repo or to use ssh-copy-id**
```sh
ssh-keygen -t rsa -b 4096 -C "$(git config --global user.email)"
```
19a. Add ssh public key to github(tech.shoppre@gmail.com)
 https://github.com/settings/ssh/new
```sh
cat ~/.ssh/id_rsa.pub
```
**20. Ensure ssh-agent is enabled**
```sh
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
```

**21. Remove firewalld - firewalld is default security module, we use iptables**
```sh
sudo systemctl mask firewalld
sudo systemctl stop firewalld
sudo yum remove firewalld
```

**22. install iptables**
```sh
sudo yum -y install iptables-services
sudo systemctl start iptables
sudo systemctl enable iptables
```

23. IPTables works on the basis of rules
clean all rules by below commands
```sh
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
sudo iptables -F
```

**24. keep established connections**
```sh
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

25. ssh port for all
```sh
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```
**26.enable mysql port**
```sh
sudo iptables -A INPUT -p tcp --dport 3306 -j ACCEPT
```

Step 25:#loopback - means local network
```sh
sudo iptables -I INPUT 1 -i lo -j ACCEPT
sudo iptables -A INPUT -j DROP # should be always at the last - drop all other traffic
```

**26: Finally Save Rules**
```sh
sudo service iptables save
sudo systemctl restart iptables
```

**Important Note: Disable SELinux by following below url**
```sh
https://linuxize.com/post/how-to-disable-selinux-on-centos-7/
```

**27: get repo file**
```sh
wget http://dev.mysql.com/get/mysql57-community-release-el7-7.noarch.rpm
```

**28: install the repo file**
```sh
sudo yum localinstall mysql57-community-release-el7-7.noarch.rpm
```

**29: check mysql found in your repo index**
```sh
sudo yum repolist enabled | grep "mysql.-community."
```
**30: Install mysql **
```sh
sudo yum install mysql-community-server -y
```
#### Note: If you got an error for the GPG Key Verification failure then run the below command

```
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022
```

**31: start mysqld**
```sh
sudo service mysqld start
```

**step 32:# you can see auto-generated password**
```sh
grep 'temporary password' /var/log/mysqld.log
```

**33: mysql installed to computer, now we need to configure some settings**
```sh
sudo mysql_secure_installation
```

**34:  Its difficult to remember password, its easy to save in local config file**
```sh
# to remember password, save it in file 
nano ~/.my.cnf
```

**save this credentials in .my.cnf**
[mysql]
user=root
password=<password>

**sudo service mysqld restart
mysql
create a mysql user
grant persmission from app server **
```ssh
CREATE USER 'prodapi'@'<production server ip>' IDENTIFIED BY '<password you like>';
```
**38: give permissions to user**
```sh
GRANT ALL PRIVILEGES ON * . * TO 'manjeshpv'@*;
```

** keeping only one ip for a user, so production api can access only from live
metabase user is separate
dump user is separate
so you can get to know whose queries are slow**
```sh
create database shoppre_live
GRANT ALL PRIVILEGES ON . TO 'manjeshpv'@'%' IDENTIFIED BY '<your pass>';
```

** verify new server mysql connecting from your local machine **
```sh
ssh s-app;
ssh app
mysql -u manjeshpv -p -h nmysql1.shoppre.com shoppre_live
```
**copy .env to .env-new**
```sh
cd ~/shoppre/myaccount
cp .env .env-new
```

** test communication working fine**
```sh
 ssh pulse@staging-app1.shoppre.com 'ssh app "mysqldump shoppre_live addresses"'
```
** start migration**
```sh
ssh pulse@staging-app1.shoppre.com 'ssh app "mysqldump shoppre_live"' | mysql shoppre_live
```
```sh
ssh-copy-id pulse@staging-app1.shoppre.com
ssh pulse@staging-app1.shoppre.com 'ssh app "cd shoppre/myaccount; mv .env .env-old; .env-new .env"'
ssh s-app
ssh app
cd shoppre/myaccount
cd ../www
nano .env
```

** change db settings **
```sh
ssh s-app;  ssh app;
sudo nano /usr/share/nginx/html/phpmyadmin/libraries/config.default.php
```
# alt+w type 35.202.241.85 hit enter change with
nmysql1.shoppre.com




