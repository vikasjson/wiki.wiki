### Prerequisites
install php 7.2 on CentOS 7Before you install PHP 7.2 on your CentOS VPS, let’s make sure it is fully up to date. To update all your system software to the latest version you need to have root access to the server or at least you have sudo privileges with your system user. Connect to your Linux VPS via SSH and run the following command:

```sudo yum update```

The software update will take few seconds or minutes depending on what packages need to be updated. Once it is completed you can proceed with enabling the required repositories. PHP 7.2 is not provided in the default CentOS 7 repositories, so you need to enable the following:

### Enable EPEL:

```sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm```

Install yum-utils if it is not already installed.

```sudo yum install yum-utils```

### Enable the Remo repository for PHP 7.2:

```
   sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
   sudo yum-config-manager --enable remi-php72

```

Once you are done with these steps, you can go ahead and install PHP 7.2 

### Install PHP 7.2 on CentOS 7 : 
To install PHP 7.2 on your CentOS 7 VPS, run the following command:

```sudo yum install php72 php72-php-fpm php72-php-mysqlnd php72-php-opcache php72-php-xml php72-php-xmlrpc php72-php-gd php72-php-mbstring php72-php-json``` 

This will install PHP 7.2 as well as other commonly used PHP extensions. To verify PHP 7.2 is successfully installed, run the following command:

``` php72 -v```

The output should be similar to the one below:

php72 -v
PHP 7.2.10 (cli) (built: Sep 11 2018 10:09:51) ( NTS )
Copyright (c) 1997-2018 The PHP Group
Zend Engine v3.2.0, Copyright (c) 1998-2018 Zend Technologies
with Zend OPcache v7.2.10, Copyright (c) 1999-2018, by Zend Technologies

Create a symbolic link to /usr/bin/php

``` sudo ln -s /usr/bin/php72 /usr/bin/php```

### Verify again

``` php -v ```

The output should be similar to this:

php -v
PHP 7.2.10 (cli) (built: Sep 11 2018 10:09:51) ( NTS )
Copyright (c) 1997-2018 The PHP Group
Zend Engine v3.2.0, Copyright (c) 1998-2018 Zend Technologies
    with Zend OPcache v7.2.10, Copyright (c) 1999-2018, by Zend Technologies
#### Install Php-fpm

``` sudo yum --enablerepo=remi-php72 install php-fpm ```
#### Start php-fpm service
``` sudo systemctl start php-fpm ```
#### Check php-fpm Status
``` sudo systemctl status php-fpm ```
#### Enable php-fpm service
``` sudo systemctl enable php-fpm ```
#### Restart php-fpm servivce
``` sudo systemctl restart php-fpm ```
#### Again Check php-fpm Status
``` sudo systemctl status php-fpm ```

#### Install Composer - Prefer the below article
```
https://linuxize.com/post/how-to-install-and-use-composer-on-centos-7/
```


#### For Php-xml extension for Laravel if you are getting error for php-xml then install to your linux server
```
sudo yum install php-xml
```


#### For php-mbstring extension for Laravel if you are getting error for php-mbstring then install to your linux server
```
sudo yum install php-mbstring
```