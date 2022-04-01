```
Before installing the ""phpMyAdmin"" ensure that php and php-fpm
is installed to your server
``` 
[Follow this Link](https://github.com/vikasjson/wiki/wiki/Install-Php-7.2)


#### Step 1: Install Extra Packages for Enterprise Linux.
> With our LEMP platform already in place, we can begin right away with installing the phpMyAdmin software. Unfortunately, phpMyAdmin is not available in CentOS 7’s default repository.
To get the packages we need, we’ll have to add an additional repo to our system. The EPEL repo (Extra Packages for Enterprise Linux) contains many additional packages, including the phpMyAdmin package we are looking for.
Luckily, the procedure for adding the EPEL repository has gotten a lot easier. There is actually a package called epel-release that reconfigures our package manager to use the EPEL repos.
We can install that now by typing:

```
sudo yum install epel-release
```
#### Step 2: Install phpMyAdmin

```
sudo yum install phpmyadmin
```
#### step 3: Nginx conf file settings.

```
server {
  listen  80;
  server_name abc.example.com;

  root   /usr/share/phpMyAdmin;
  index  index.php index.html;

  access_log /var/log/nginx/access.log;
  error_log /var/log/nginx/error.log;

  client_max_body_size 20M;
  location / {
    try_files $uri $uri/ /index.php?$args;
  }

  location ~ \.php$ {
    try_files $uri =404;
    include /etc/nginx/fastcgi_params;
    fastcgi_pass  127.0.0.1:9000;
    fastcgi_index   index.php;
    fastcgi_param PHP_VALUE "upload_max_filesize=128M \n post_max_size=128M";
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_buffer_size 16k;
    fastcgi_buffers 4 16k;
   }
}
```

#### Step 4: Restart php-fpm and nginx.

```
sudo systemctl restart php-fpm
sudo systemctl restart nginx
```

#### Step 5: Goto browser and type your domain like https://server_domain_or_IP/phpMyAdmin and check phpMyAdmin.

#### Step 6: To Increase file upload size and request time please follow the below Docs.
```
https://stackoverflow.com/questions/38626400/phpmyadmin-import-file-size-2m-limit
```

#### Thanks