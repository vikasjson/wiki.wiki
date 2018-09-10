## Install MongoDB

![Alt Text](https://tecadmin.net/wp-content/uploads/2013/12/mongodb-medium-logo.png)

#### Step 1 – Add MongoDB Yum Repository
 ```
  // Add following content in yum repository configuration file mongodb.repo as per your required MongoDB version and 
     system architecture. For this article, we are using MongoDB 4.0 repository.

  CentOS and RedHat systems Only
  
  // Use Below command to edit 

  $ sudo nano /etc/yum.repos.d/mongodb.repo

  // Add this code to above file

  [MongoDB]
  name=MongoDB Repository
  baseurl=http://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.0/x86_64/
  gpgcheck=0
  enabled=1
```
#### Step 2 – Install MongoDB Server
```
// Let’s use the yum package manager to install mongodb-org package, it will automatically install all its dependencies. To install any specific revision of MongoDB specify package name with version like mongodb-org-4.0.0. The following command will install latest stable version available.

$ sudo yum install mongodb-org
```
#### Step 3 - Start the MongoDB service with the systemctl utility
```
$ sudo systemctl start mongod
```
#### Step 4 - Restart the MongoDB service 
```
$ sudo systemctl reload mongod
```
#### Step 5 - Stop the MongoDB service 
```
// The stop command halts all running mongod processes.

$ sudo systemctl stop mongod
```
#### Step 6 - Again start the MongoDB service 
```
$ sudo systemctl restart mongod
```
#### Step 7 - Check MongoDB status
```
$ sudo systemctl status mongod

// If its showing status Active (Running), means Mongodb installed successfully.
```
#### Step 8 - Start mongodb 
```
$ mongo
```
### ************** Congratulation Mongodb installed successfully ****************