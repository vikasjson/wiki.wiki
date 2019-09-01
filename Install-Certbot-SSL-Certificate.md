
# Installing the Certbot Let’s Encrypt Client

#### Step 1: Enable access to the EPEL repository on your server by typing:

```
sudo yum install epel-release
```

#### Step 2: Once the repository has been enabled, you can obtain the certbot-nginx package by typing:

```
sudo yum install certbot-nginx
```

#### Step 3: Get certificate using the below command and select the domain for which you want to enable the certificate:

```
sudo certbot --nginx -d example.com -d www.example.com
```

#### Step 4: Show How many certificate installed for which domain.
```
sudo certbot certificates
```

#### Step 5: Updating Diffie-Hellman Parameters:
> If you test your server using the SSL Labs Server Test now, it will only get a B grade due to weak Diffie-Hellman parameters. This effects the security of the initial key exchange between our server and its users. We can fix this by creating a new dhparam.pem file and adding it to our server block.
> Create the file using ```openssl:```

```
sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048
```

> This will take a while, up to a few minutes. When it’s done, open up the Nginx config file that contains your server block. In our example, it’s the default config file:

#### Step 6: Check ssl setting added to your nginx domain conf file or not if added then skip below setps otherwise follow below steps

```
sudo nano /etc/nginx/nginx.conf
```
> Paste the following line anywhere within the ```server``` block:

```
ssl_dhparam /etc/ssl/certs/dhparam.pem;
```

#### Step 7: Save the file and quit your editor, then verify the configuration:

```
sudo nginx -t
```
#### Step 8: If you have no errors, reload Nginx:

```
sudo systemctl reload nginx
```
## Thanks 