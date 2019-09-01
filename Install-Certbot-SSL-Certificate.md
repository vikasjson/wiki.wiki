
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
sudo certbot certonly --nginx
```

#### Step 4: Show How many certificate installed for which domain.
```
sudo certbot certificates
```

## Thanks 