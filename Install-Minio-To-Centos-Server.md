

```sh
cd /usr/bin
sudo wget https://dl.minio.io/server/minio/release/linux-amd64/minio
sudo chmod +x minio
```

#### Create Systemd file
```sh
sudo nano /etc/systemd/system/minio.service
[Unit]
Description=Minio
After=syslog.target

[Service]
WorkingDirectory=/home/pulse
ExecStart=/usr/bin/minio server /home/pulse/SFS --address :8000
ExecReload=/usr/bin/kill -HUP $MAINPID
Restart=always
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=minio
User=pulse
Group=pulse

[Install]
WantedBy=multi-user.target
```

#### Create nginx file

```sh
sudo nano /etc/nginx/conf.d/staging-minio.shoppre.com.conf
server {
 listen  80;
 server_name    staging-minio.shoppre.com;
 return         301 https://$server_name$request_uri;
}

server {
 include ssl/shoppre;
 server_name    staging-minio.shoppre.com;
 client_max_body_size 20M;

  location / {
    proxy_redirect off;
    proxy_set_header   X-Real-IP         $remote_addr;
    proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_set_header   Host              $http_host;
    proxy_pass http://127.0.0.1:8000;
  }
}




sudo systemctl enable minio
sudo systemctl start minio
```

#### Minio ACCESS_KEY and SECRET_KEY
It will genereate the minio ACCESS_KEY and SECRET_KEY inside your Bucket directory whcih you have Given for file storage. In our case it will be SFS, by default Minio ACCESS_KEY and SECRET_KEY will be minioadmin:minioadmin to chenage it you need to edit this in below location.

```
nano SFS/.minio.sys/config/config.json
```
and the ACCESS_KEY and SECRET_KEY as per you and use same for login.

Thank You