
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

## Thanks 