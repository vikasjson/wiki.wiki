### Please follow the below steps to Install Wordpress on Nginx and centos 7

#### Note: Before installing the WordPress make sure you have installed the ["php and php-fpm"]("https://github.com/vikasjson/wiki/wiki/Install-Php-7.2") in your server

#### Step1: Download the WordPress project form https://wordpress.org using the below command.
```
$ wget https://wordpress.org/latest.zip
```
#### Step2: create nginx conf file and paste the below code and change your domain name
```
server {
  listen 80;
  server_name wp.shoppre.test;

  root /home/pulse/shoppre/wordpress;  // here change your wordpress directory location in your server
  index index.php index.html index.htm;

  location / {
    try_files $uri $uri/ /index.php?$args;
  }

  location ~ \.php$ {
    try_files $uri =404;
    include /etc/nginx/fastcgi_params;
    fastcgi_pass    127.0.0.1:9000;
    fastcgi_index   index.php;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_read_timeout 3000;
    fastcgi_buffers 16 16k;
    fastcgi_buffer_size 32k;
    #fastcgi_buffer_size 16k;
    #fastcgi_buffers 4 16k;
    #client_max_body_size 10M;
  }

}

```

#### Step3: Now type your domain in the browser and /wp-admin to configure the **DB** and **Other Settings**